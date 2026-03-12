# Redis 分布式锁与多进程安全实战 (FastAPI + Uvicorn)

## 一、 核心痛点：多进程架构下的连接池陷阱

在 Uvicorn + Gunicorn (Pre-fork 模式) 架构下，全局初始化网络连接是极其危险的操作。

### 1. 为什么不能在全局初始化连接池？
* **OS Fork 机制**：Gunicorn 主进程 `fork` 出多个 Worker 子进程时，会连同内存和**操作系统文件描述符 (FD, Socket 句柄)** 一起复制。
* **串包灾难**：如果在主进程全局代码中建立真实的 TCP 连接，所有子进程将共享同一个物理 TCP 通道。并发请求时，子进程 A 发送的命令结果，可能会被子进程 B 的 `read()` 读走，导致数据错乱。
* **事件循环 (Event Loop) 错乱**：全局初始化的异步对象会绑定到临时的 Event Loop，等到真正处理 HTTP 请求时，会抛出 `Task attached to a different loop` 致命错误。

### 2. Lifespan 最佳实践 (多进程安全)
**唯一正确解**：使用 FastAPI 的 `@asynccontextmanager` 生命周期钩子。该钩子在子进程独立启动后、真正接客前执行，保证每个 Worker 拥有独立、安全的连接池。

```python
import redis.asyncio as redis
from contextlib import asynccontextmanager
from fastapi import FastAPI
from typing import Optional

_redis_client: Optional[redis.Redis] = None

@asynccontextmanager
async def lifespan(app: FastAPI):
    global _redis_client
    # 1. 进程启动时：独立初始化连接池
    # max_connections: 控制并发上限
    # health_check_interval: 应用层 Keep-Alive，防止防火墙掐断空闲 TCP 连接
    _redis_client = redis.from_url(
        "redis://localhost:6379/0", 
        decode_responses=True, 
        max_connections=20,
        health_check_interval=30 
    )
    yield  # 挂起，应用开始处理 HTTP 请求
    
    # 2. 进程关闭时：优雅释放连接池
    if _redis_client:
        await _redis_client.close()

app = FastAPI(lifespan=lifespan)

# 全局单例获取方法
def get_redis() -> redis.Redis:
    if _redis_client is None:
        raise RuntimeError("Redis client not initialized")
    return _redis_client
```

---

## 二、 分布式锁的演进与看门狗 (Watchdog) 机制

在分布式系统中控制并发（如防连点、防止 Agent 重复执行），标准方案是 Redis 分布式锁。

### 1. 基础版：SET NX EX (存在误删漏洞)

* **指令**：`SET lock_key "locked" NX EX 5`
* **致命漏洞**：如果业务执行了 6 秒，锁在第 5 秒自动过期被别人抢走。第 6 秒业务执行完调用 `DEL lock_key`，会**把别人的锁删掉**，导致并发防线彻底崩溃。

### 2. 进阶版：UUID 校验防误删

* **原理**：将 Value 设置为唯一的 UUID。释放锁时，必须判断 Value 是自己的 UUID 才能删除。
* **原子性要求**：判断和删除必须是原子操作，否则会有并发间隙。**必须使用 Lua 脚本**。

### 3. 终极版：看门狗自动续期 (Watchdog)

* **适用场景**：业务耗时极度不确定（如调用大模型推理，可能 2 秒，可能 60 秒）。
* **原理**：获取锁后，启动一个后台协程（看门狗）。看门狗每隔 `Expire / 2` 的时间，使用 Lua 脚本给锁重新续期。主业务执行完毕或崩溃时，取消看门狗协程。

---

## 三、 工业级 Watchdog 分布式锁代码实现

利用 Python 的异步上下文管理器 (`__aenter__` 和 `__aexit__`) 封装，实现极简调用。

```python
import asyncio
import uuid
from loguru import logger
from typing import Optional

# Lua：只有 UUID 匹配时才执行 DEL
RELEASE_LUA = """
if redis.call("get", KEYS[1]) == ARGV[1] then
    return redis.call("del", KEYS[1])
else
    return 0
end
"""

# Lua：只有 UUID 匹配时才执行 EXPIRE
RENEW_LUA = """
if redis.call("get", KEYS[1]) == ARGV[1] then
    return redis.call("expire", KEYS[1], ARGV[2])
else
    return 0
end
"""

class RedisWatchdogLock:
    def __init__(self, redis_client, lock_key: str, expire: int = 5):
        self.redis_client = redis_client
        self.lock_key = lock_key
        self.expire = expire
        self.lock_value = uuid.uuid4().hex  # 全局唯一身份证明
        self._acquired = False
        self._watchdog_task: Optional[asyncio.Task] = None

    async def __aenter__(self):
        """进入 with 块：尝试抢锁并启动看门狗"""
        self._acquired = await self.redis_client.set(
            self.lock_key, 
            self.lock_value, 
            nx=True, 
            ex=self.expire
        )
        if self._acquired:
            # 抢锁成功，去后台悄悄启动看门狗，不阻塞主线程
            self._watchdog_task = asyncio.create_task(self._watchdog())
        return self._acquired

    async def _watchdog(self):
        """看门狗后台协程：定期续命"""
        renew_interval = self.expire / 2.0  
        try:
            while True:
                await asyncio.sleep(renew_interval)
                script = self.redis_client.register_script(RENEW_LUA)
                res = await script(keys=[self.lock_key], args=[self.lock_value, self.expire])
                if not res:
                    logger.warning(f"锁 [{self.lock_key}] 意外丢失")
                    break
        except asyncio.CancelledError:
            # 正常退出信号，不打印错误
            pass

    async def __aexit__(self, exc_type, exc_val, exc_tb):
        """离开 with 块：停用看门狗并安全释放锁 (即使业务抛出异常也会必定执行)"""
        if self._acquired:
            # 1. 杀掉看门狗
            if self._watchdog_task and not self._watchdog_task.done():
                self._watchdog_task.cancel()
                try:
                    # 等待看门狗协程彻底结束，防止 Fastapi 报 pending 警告
                    await self._watchdog_task
                except asyncio.CancelledError:
                    pass

            # 2. 安全释放锁
            try:
                script = self.redis_client.register_script(RELEASE_LUA)
                await script(keys=[self.lock_key], args=[self.lock_value])
            except Exception as e:
                logger.error(f"释放锁异常: {e}")

```

---

## 四、 FastAPI 接口实战应用

在业务代码中，彻底抛弃繁琐的 `try...finally`，使用 `async with` 优雅防抖。

```python
from fastapi import APIRouter, Depends
# 假设 get_redis 和 RedisWatchdogLock 已经导入

router = APIRouter()

@router.post("/create_task")
async def create_task(app_id: str, subject_id: str):
    redis_client = get_redis()
    lock_key = f"agent:lock:create:{app_id}:{subject_id}"

    # 自动获取锁 -> 启动看门狗 -> 退出时自动停止看门狗并释放锁
    async with RedisWatchdogLock(redis_client, lock_key, expire=5) as acquired:
        if not acquired:
            return {"code": 500, "msg": "正在处理中，请勿频繁操作"}
        
        # 即使下面这段代码执行了 60 秒，看门狗也会自动将其续期，保证锁不丢
        # 即使这里抛出了 Exception 异常，__aexit__ 也能保证锁被安全删除
        await do_heavy_database_work()
        
        return {"code": 200, "msg": "创建成功"}

```
