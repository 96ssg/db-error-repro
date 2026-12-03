# MySQL ERROR 1061 (42000): Duplicate key name 'idx_orders_customer'

An index with that name already exists on the table.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1061/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1061/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1061/)

## Causes

1. [The same CREATE INDEX run again (migration or script rerun)](#1-migration-rerun-create-index)
2. [A new index on another column reusing an existing name](#2-same-name-other-column)

## 1. The same CREATE INDEX run again (migration or script rerun)
<a id="1-migration-rerun-create-index"></a>

idx_orders_customer was already created, and running CREATE INDEX idx_orders_customer ON orders (customer_id) again failed with ERROR 1061. information_schema.STATISTICS showed the index on customer_id.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1061 · The same CREATE INDEX run again (migration or script rerun)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, created_at DATETIME);
CREATE INDEX idx_orders_customer ON orders (customer_id);

-- [2] Reproduce · run as lab_a · expect ERROR 1061
CREATE INDEX idx_orders_customer ON orders (customer_id);

-- [3] Check · run as lab_a
SELECT INDEX_NAME, COLUMN_NAME FROM information_schema.STATISTICS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'orders' ORDER BY INDEX_NAME, SEQ_IN_INDEX;

-- [4] After the fix · run as lab_a · expect no error
SET @exists = (SELECT COUNT(*) FROM information_schema.STATISTICS WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'orders' AND INDEX_NAME = 'idx_orders_customer');
SET @ddl = IF(@exists = 0, 'CREATE INDEX idx_orders_customer ON orders (customer_id)', 'SELECT ''index already exists'' AS note');
PREPARE stmt FROM @ddl;
EXECUTE stmt;
DEALLOCATE PREPARE stmt;
```

Actual error output:

```
ERROR 1061 (42000): Duplicate key name 'idx_orders_customer'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
Statement prepared

+----------------------+
| note                 |
+----------------------+
| index already exists |
+----------------------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 2. A new index on another column reusing an existing name
<a id="2-same-name-other-column"></a>

idx_orders already existed on customer_id, and ALTER TABLE orders ADD INDEX idx_orders (created_at) failed with Duplicate key name 'idx_orders'. The columns are different, but the name is the same.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1061 · A new index on another column reusing an existing name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, created_at DATETIME);
CREATE INDEX idx_orders ON orders (customer_id);

-- [2] Reproduce · run as lab_a · expect ERROR 1061
ALTER TABLE orders ADD INDEX idx_orders (created_at);

-- [3] Check · run as lab_a
SELECT INDEX_NAME, COLUMN_NAME FROM information_schema.STATISTICS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'orders' ORDER BY INDEX_NAME;

-- [4] After the fix · run as lab_a · expect no error
ALTER TABLE orders ADD INDEX idx_orders_created_at (created_at);
SELECT INDEX_NAME, COLUMN_NAME FROM information_schema.STATISTICS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'orders' ORDER BY INDEX_NAME;
```

Actual error output:

```
ERROR 1061 (42000): Duplicate key name 'idx_orders'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0

+-----------------------+-------------+
| INDEX_NAME            | COLUMN_NAME |
+-----------------------+-------------+
| idx_orders            | customer_id |
| idx_orders_created_at | created_at  |
| PRIMARY               | id          |
+-----------------------+-------------+
3 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1061](https://errorfixlab.96ssg.com/en/mysql-1061/). Outputs are copied from the verification run, not written by hand.
