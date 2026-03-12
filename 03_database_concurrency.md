# 数据库核心笔记：竞态条件、事务与原子性防坑指南

## 一、 核心问题：竞态条件 (Race Condition)

这是所有并发数据错乱的万恶之源。

### 1. 典型场景：读-改-写 (Read-Modify-Write)
假设数据库里余额 `balance = 100`。
* **过程**：
    1.  线程 A 读取余额 -> 100。
    2.  线程 B 读取余额 -> 100。
    3.  线程 A 计算 `100 - 10`，写入 `90`。
    4.  线程 B 计算 `100 - 20`，写入 `80`。
* **结果**：余额变成了 80。
* **预期**：应该是 70 (100 - 10 - 20)。
* **本质**：**丢失更新 (Lost Update)**。线程 B 的提交覆盖了线程 A 的提交。

---

## 二、 事务 (Transaction) 的局限性

很多开发者误以为“开了事务”就能解决并发冲突，这是**错误**的。

### 1. 事务能保证什么？(ACID)
* **Atomicity (原子性)**：一堆 SQL 要么全成功，要么全失败。
    * *作用*：防止代码报错或断电时，A 扣了钱但 B 没收到。
* **Consistency (一致性)**：数据符合约束（如外键、唯一性）。

### 2. 事务不能保证什么？
* 默认隔离级别下，事务**不能防止逻辑上的“丢失更新”**。
* 上面的例子中，A 和 B 的事务都能正常 Commit，数据库认为这是两次合法的写入，后写的赢。

---

## 三、 并发冲突的解决方案

### 1. 方案 A：原子更新 (Atomic Update) —— 推荐
不把数据拿到应用层算，直接让数据库算。
* **SQL**：`UPDATE account SET balance = balance - 10 WHERE id = 1;`
* **原理**：数据库会对单行 SQL 自动加锁。
* **适用**：简单的计数器、余额扣减。

### 2. 方案 B：悲观锁 (Pessimistic Locking)
在“读”的时候就锁住，别人连读都不行。
* **SQL**：
    ```sql
    BEGIN;
    SELECT * FROM account WHERE id = 1 FOR UPDATE; -- 重点：FOR UPDATE
    -- Python 代码计算...
    UPDATE account SET ...;
    COMMIT;
    ```
* **缺点**：性能差，容易死锁。
* **适用**：强一致性要求极高、并发量不大的场景。

### 3. 方案 C：乐观锁 (Optimistic Locking)
假设冲突不会发生，最后更新时检查版本。
* **实现**：给表加一个 `version` 字段。
* **SQL**：
    ```sql
    -- 1. 先查
    SELECT balance, version FROM account WHERE id=1; -- 假设 version=5
    -- 2. 更新时检查 version 是否依旧是 5
    UPDATE account SET balance=90, version=6 
    WHERE id=1 AND version=5;
    ```
* **逻辑**：如果影响行数为 0，说明被别人插队了，报错或重试。
* **适用**：读多写少的互联网高并发场景。

---

## 四、 数据库开发防坑经验 (Top 5)

### 1. 幂等性 (Idempotency) —— 防手抖
* **问题**：用户网络卡顿，狂点 5 次“支付”按钮。原子更新会导致扣 5 次钱。
* **解法**：**利用数据库唯一约束 (Unique Constraint)**。
    * 建立 `transaction_logs` 表，将 `order_id` 设为 Unique Key。
    * 操作前先 `INSERT`，重复提交会报 `Duplicate Entry` 错误，直接捕获忽略。

### 2. CAS 机制 (Compare And Swap) —— 防超卖
* **问题**：`balance = balance - 100` 不检查余额是否足够。
* **解法**：**带条件的原子更新**。
    ```sql
    UPDATE account 
    SET balance = balance - 100 
    WHERE id = 1 AND balance >= 100; -- 守门员
    ```
    * 检查受影响行数 (`row_count`)。如果为 0，说明余额不足。

### 3. 软删除 (Soft Delete) —— 给自己留后路
* **问题**：`DELETE` 是物理删除，删错无法恢复，且会导致索引重建开销。
* **解法**：加 `is_deleted` 字段。
    * 删除 = `UPDATE ... SET is_deleted = 1`。
    * 查询 = `SELECT ... WHERE is_deleted = 0`。

### 4. 时区 (Timezone) —— 跨国噩梦
* **铁律**：**数据库永远只存 UTC 时间**。
* **类型**：Postgres 使用 `TIMESTAMPTZ`。
* **展示**：只有在前端展示给用户时，才转换为用户的本地时区。

### 5. 外键 (Foreign Keys) —— 数据底裤
* **问题**：删除了 User，结果 User 的 Orders 还在，变成孤儿数据。
* **解法**：设置物理外键，并配置 `ON DELETE CASCADE` (级联删除) 或 `RESTRICT` (禁止删除)。