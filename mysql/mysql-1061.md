# MySQL ERROR 1061 (42000): Duplicate key name 'idx_orders_customer'

An index with that name already exists on the table, or the statement uses the name twice.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1061/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1061/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1061/)

## Causes

1. [The same CREATE INDEX run again (migration or script rerun)](#1-migration-rerun-create-index)
2. [A new index on another column reuses an existing name](#2-same-name-other-column)
3. [The UNIQUE column already has an index named after it](#3-unique-column-already-made-an-index)
4. [Importing a dump on top of existing tables](#4-dump-adds-keys-after-create-table)
5. [Widening an index with CREATE INDEX](#5-adding-a-column-to-an-index)
6. [Adding a UNIQUE constraint with the name of a normal index](#6-index-to-unique-with-the-same-name)
7. [ROLLBACK did not remove the index](#7-rollback-does-not-undo-create-index)
8. [Two app servers run the same migration at startup](#8-two-servers-run-the-same-migration)
9. [One duplicate name in an ALTER TABLE that adds several indexes](#9-one-duplicate-stops-the-whole-alter)
10. [The foreign key created an index with that name](#10-foreign-key-index-has-the-name)
11. [CREATE TABLE ... LIKE already copied the indexes](#11-create-table-like-copied-the-indexes)
12. [The same key name twice in one CREATE TABLE](#12-same-name-twice-in-create-table)
13. [RENAME INDEX to a name that is taken](#13-rename-index-to-a-used-name)
14. [The names differ only in upper and lower case](#14-names-differ-only-in-case)
15. [An invisible index still holds the name](#15-invisible-index-still-has-the-name)

## 1. The same CREATE INDEX run again (migration or script rerun)
<a id="1-migration-rerun-create-index"></a>

idx_orders_customer was already created, and running CREATE INDEX idx_orders_customer ON orders (customer_id) again failed with ERROR 1061.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1061 · The same CREATE INDEX run again (migration or script rerun)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, created_at DATETIME);
CREATE INDEX idx_orders_customer ON orders (customer_id);

-- [2] Reproduce · run as lab_a · expect ERROR 1061
CREATE INDEX idx_orders_customer ON orders (customer_id);

-- [3] Check the cause · run as lab_a
SELECT INDEX_NAME, COLUMN_NAME FROM information_schema.STATISTICS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'orders' ORDER BY INDEX_NAME, SEQ_IN_INDEX;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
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

## 2. A new index on another column reuses an existing name
<a id="2-same-name-other-column"></a>

idx_orders already existed on customer_id, and ALTER TABLE orders ADD INDEX idx_orders (created_at) failed with Duplicate key name 'idx_orders'. The columns differ, but the name is the same.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1061 · A new index on another column reuses an existing name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, created_at DATETIME);
CREATE INDEX idx_orders ON orders (customer_id);

-- [2] Reproduce · run as lab_a · expect ERROR 1061
ALTER TABLE orders ADD INDEX idx_orders (created_at);

-- [3] Check the cause · run as lab_a
SELECT INDEX_NAME, COLUMN_NAME FROM information_schema.STATISTICS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'orders' ORDER BY INDEX_NAME;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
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

## 3. The UNIQUE column already has an index named after it
<a id="3-unique-column-already-made-an-index"></a>

email VARCHAR(100) UNIQUE made MySQL create an index and name it after the column: email. CREATE INDEX email ON users (email) then failed with ERROR 1061.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1061 · The UNIQUE column already has an index named after it
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, email VARCHAR(100) UNIQUE, name VARCHAR(50));
INSERT INTO users VALUES (1, 'kim@example.com', 'Kim');

-- [2] Reproduce · run as lab_a · expect ERROR 1061
CREATE INDEX email ON users (email);

-- [3] Check the cause · run as lab_a
SELECT INDEX_NAME, SEQ_IN_INDEX, COLUMN_NAME, NON_UNIQUE
FROM information_schema.STATISTICS
WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'users'
ORDER BY INDEX_NAME, SEQ_IN_INDEX;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
EXPLAIN SELECT id FROM users WHERE email = 'kim@example.com';
```

Actual error output:

```
ERROR 1061 (42000): Duplicate key name 'email'
```

After the fix:

```
+----+-------------+-------+------------+-------+---------------+-------+---------+-------+------+----------+-------------+
| id | select_type | table | partitions | type  | possible_keys | key   | key_len | ref   | rows | filtered | Extra       |
+----+-------------+-------+------------+-------+---------------+-------+---------+-------+------+----------+-------------+
|  1 | SIMPLE      | users | NULL       | const | email         | email | 403     | const |    1 |   100.00 | Using index |
+----+-------------+-------+------------+-------+---------------+-------+---------+-------+------+----------+-------------+
1 row in set, 1 warning (0.00 sec)
```

## 4. Importing a dump on top of existing tables
<a id="4-dump-adds-keys-after-create-table"></a>

This dump creates the table first and adds the key in a separate ALTER TABLE. products was already there, so CREATE TABLE IF NOT EXISTS only gave a warning, and ADD KEY idx_sku failed with Duplicate key name 'idx_sku'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1061 · Importing a dump on top of existing tables
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, sku VARCHAR(20), KEY idx_sku (sku));
INSERT INTO products VALUES (1, 'A-100');

-- [2] Reproduce · run as lab_a · expect ERROR 1061
CREATE TABLE IF NOT EXISTS products (id INT PRIMARY KEY, sku VARCHAR(20));
ALTER TABLE products ADD KEY idx_sku (sku);
INSERT IGNORE INTO products VALUES (1, 'A-100'), (2, 'B-200');

-- [3] Check the cause · run as lab_a
SHOW CREATE TABLE products\G

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
DROP TABLE IF EXISTS products;
CREATE TABLE IF NOT EXISTS products (id INT PRIMARY KEY, sku VARCHAR(20));
ALTER TABLE products ADD KEY idx_sku (sku);
INSERT IGNORE INTO products VALUES (1, 'A-100'), (2, 'B-200');
```

Actual error output:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

ERROR 1061 (42000): Duplicate key name 'idx_sku'
Query OK, 1 row affected, 1 warning (0.00 sec)
Records: 2  Duplicates: 1  Warnings: 1
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

Query OK, 0 rows affected (0.02 sec)

Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0

Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0
```

## 5. Widening an index with CREATE INDEX
<a id="5-adding-a-column-to-an-index"></a>

idx_orders_search was on customer_id only. CREATE INDEX idx_orders_search ON orders (customer_id, created_at) does not replace it; it failed with ERROR 1061.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1061 · Widening an index with CREATE INDEX
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, status VARCHAR(10), created_at DATETIME);
CREATE INDEX idx_orders_search ON orders (customer_id);

-- [2] Reproduce · run as lab_a · expect ERROR 1061
CREATE INDEX idx_orders_search ON orders (customer_id, created_at);

-- [3] Check the cause · run as lab_a
SELECT INDEX_NAME, SEQ_IN_INDEX, COLUMN_NAME, NON_UNIQUE
FROM information_schema.STATISTICS
WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'orders'
ORDER BY INDEX_NAME, SEQ_IN_INDEX;

-- [4] Fix · run as lab_a
ALTER TABLE orders
  DROP INDEX idx_orders_search,
  ADD INDEX idx_orders_search (customer_id, created_at);

-- [5] After the fix · run as lab_a · expect no error
SELECT INDEX_NAME, SEQ_IN_INDEX, COLUMN_NAME, NON_UNIQUE
FROM information_schema.STATISTICS
WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'orders'
ORDER BY INDEX_NAME, SEQ_IN_INDEX;
```

Actual error output:

```
ERROR 1061 (42000): Duplicate key name 'idx_orders_search'
```

After the fix:

```
+-------------------+--------------+-------------+------------+
| INDEX_NAME        | SEQ_IN_INDEX | COLUMN_NAME | NON_UNIQUE |
+-------------------+--------------+-------------+------------+
| idx_orders_search |            1 | customer_id |          1 |
| idx_orders_search |            2 | created_at  |          1 |
| PRIMARY           |            1 | id          |          0 |
+-------------------+--------------+-------------+------------+
3 rows in set (0.00 sec)
```

## 6. Adding a UNIQUE constraint with the name of a normal index
<a id="6-index-to-unique-with-the-same-name"></a>

users had a normal index idx_users_email. ADD CONSTRAINT idx_users_email UNIQUE (email) failed, because a UNIQUE constraint is stored as an index and shares the same names.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1061 · Adding a UNIQUE constraint with the name of a normal index
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, email VARCHAR(100), KEY idx_users_email (email));
INSERT INTO users VALUES (1, 'kim@example.com'), (2, 'lee@example.com');

-- [2] Reproduce · run as lab_a · expect ERROR 1061
ALTER TABLE users ADD CONSTRAINT idx_users_email UNIQUE (email);

-- [3] Check the cause · run as lab_a
SELECT INDEX_NAME, SEQ_IN_INDEX, COLUMN_NAME, NON_UNIQUE
FROM information_schema.STATISTICS
WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'users'
ORDER BY INDEX_NAME, SEQ_IN_INDEX;

-- [4] Fix · run as lab_a
ALTER TABLE users
  DROP INDEX idx_users_email,
  ADD CONSTRAINT idx_users_email UNIQUE (email);

-- [5] After the fix · run as lab_a · expect no error
SELECT INDEX_NAME, SEQ_IN_INDEX, COLUMN_NAME, NON_UNIQUE
FROM information_schema.STATISTICS
WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'users'
ORDER BY INDEX_NAME, SEQ_IN_INDEX;
```

Actual error output:

```
ERROR 1061 (42000): Duplicate key name 'idx_users_email'
```

After the fix:

```
+-----------------+--------------+-------------+------------+
| INDEX_NAME      | SEQ_IN_INDEX | COLUMN_NAME | NON_UNIQUE |
+-----------------+--------------+-------------+------------+
| idx_users_email |            1 | email       |          0 |
| PRIMARY         |            1 | id          |          0 |
+-----------------+--------------+-------------+------------+
2 rows in set (0.00 sec)
```

## 7. ROLLBACK did not remove the index
<a id="7-rollback-does-not-undo-create-index"></a>

The first attempt ran INSERT and CREATE INDEX inside START TRANSACTION and ended with ROLLBACK. Running CREATE INDEX idx_orders_customer again still gave ERROR 1061: in MySQL, CREATE INDEX commits the open transaction and cannot be rolled back.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1061 · ROLLBACK did not remove the index
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, status VARCHAR(10), created_at DATETIME);
START TRANSACTION;
INSERT INTO orders VALUES (1, 10, 'NEW', '2026-12-30 09:00:00');
CREATE INDEX idx_orders_customer ON orders (customer_id);
ROLLBACK;

-- [2] Reproduce · run as lab_a · expect ERROR 1061
CREATE INDEX idx_orders_customer ON orders (customer_id);

-- [3] Check the cause · run as lab_a
SELECT COUNT(*) AS rows_after_rollback FROM orders;
SELECT INDEX_NAME, SEQ_IN_INDEX, COLUMN_NAME, NON_UNIQUE
FROM information_schema.STATISTICS
WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'orders'
ORDER BY INDEX_NAME, SEQ_IN_INDEX;

-- [4] Fix · run as lab_a
DROP INDEX idx_orders_customer ON orders;
DELETE FROM orders WHERE id = 1;

-- [5] After the fix · run as lab_a · expect no error
CREATE INDEX idx_orders_customer ON orders (customer_id);
INSERT INTO orders VALUES (1, 10, 'NEW', '2026-12-30 09:00:00');
```

Actual error output:

```
ERROR 1061 (42000): Duplicate key name 'idx_orders_customer'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0

Query OK, 1 row affected (0.00 sec)
```

## 8. Two app servers run the same migration at startup
<a id="8-two-servers-run-the-same-migration"></a>

Session A has an open transaction on orders, so CREATE INDEX idx_orders_status from B and C both wait. After A commits, B creates the index and C gets ERROR 1061.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1061 · Two app servers run the same migration at startup
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, status VARCHAR(10), created_at DATETIME);
INSERT INTO orders VALUES (1, 10, 'NEW', '2026-12-30 09:00:00');

-- [2] Reproduce · expect ERROR 1061 · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
START TRANSACTION;
SELECT COUNT(*) FROM orders;
-- Session B · run as lab_a · waits (lock / still running)
CREATE INDEX idx_orders_status ON orders (status);
-- Session C · run as lab_a · waits (lock / still running)
CREATE INDEX idx_orders_status ON orders (status);
-- Session A · run as lab_a
COMMIT;
-- Session A · Check · run as lab_a
SELECT INDEX_NAME, COLUMN_NAME FROM information_schema.STATISTICS WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'orders';
DROP INDEX idx_orders_status ON orders;

-- [3] After the fix · expect no error · 2 sessions open at the same time (B, C), run in this order
-- Session B · Fix · run as lab_a
SELECT GET_LOCK('lab_a.migration', 30) AS got_lock;
-- Session C · Fix · run as lab_a · waits (lock / still running)
SELECT GET_LOCK('lab_a.migration', 30) AS got_lock;
-- Session B · run as lab_a
SET @n = (SELECT COUNT(*) FROM information_schema.STATISTICS WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'orders' AND INDEX_NAME = 'idx_orders_status');
SET @ddl = IF(@n = 0, 'CREATE INDEX idx_orders_status ON orders (status)', 'SELECT ''already migrated'' AS note');
PREPARE s FROM @ddl;
EXECUTE s;
SELECT RELEASE_LOCK('lab_a.migration') AS released;
-- Session C · run as lab_a
SET @n = (SELECT COUNT(*) FROM information_schema.STATISTICS WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'orders' AND INDEX_NAME = 'idx_orders_status');
SET @ddl = IF(@n = 0, 'CREATE INDEX idx_orders_status ON orders (status)', 'SELECT ''already migrated'' AS note');
PREPARE s FROM @ddl;
EXECUTE s;
SELECT RELEASE_LOCK('lab_a.migration') AS released;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

+----------+
| COUNT(*) |
+----------+
|        1 |
+----------+
1 row in set (0.00 sec)
[A] Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 0 rows affected (4.72 sec)
Records: 0  Duplicates: 0  Warnings: 0
[C] ERROR 1061 (42000): Duplicate key name 'idx_orders_status'
[A] +-------------------+-------------+
| INDEX_NAME        | COLUMN_NAME |
+-------------------+-------------+
| idx_orders_status | status      |
| PRIMARY           | id          |
+-------------------+-------------+
2 rows in set (0.00 sec)

Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0
```

After the fix:

```
[B] +----------+
| got_lock |
+----------+
|        1 |
+----------+
1 row in set (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
Statement prepared

Query OK, 0 rows affected (0.02 sec)
Records: 0  Duplicates: 0  Warnings: 0

+----------+
| released |
+----------+
|        1 |
+----------+
1 row in set (0.00 sec)
[C] +----------+
| got_lock |
+----------+
|        1 |
+----------+
1 row in set (2.32 sec)
[C] Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
Statement prepared

+------------------+
| note             |
+------------------+
| already migrated |
+------------------+
1 row in set (0.00 sec)

+----------+
| released |
+----------+
|        1 |
+----------+
1 row in set (0.00 sec)
```

## 9. One duplicate name in an ALTER TABLE that adds several indexes
<a id="9-one-duplicate-stops-the-whole-alter"></a>

The statement adds idx_status, idx_created and idx_customer. Only idx_customer existed, but none of the three was added.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1061 · One duplicate name in an ALTER TABLE that adds several indexes
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, status VARCHAR(10), created_at DATETIME);
CREATE INDEX idx_customer ON orders (customer_id);

-- [2] Reproduce · run as lab_a · expect ERROR 1061
ALTER TABLE orders
  ADD INDEX idx_status (status),
  ADD INDEX idx_created (created_at),
  ADD INDEX idx_customer (customer_id);

-- [3] Check the cause · run as lab_a
SELECT INDEX_NAME, SEQ_IN_INDEX, COLUMN_NAME, NON_UNIQUE
FROM information_schema.STATISTICS
WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'orders'
ORDER BY INDEX_NAME, SEQ_IN_INDEX;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE orders
  ADD INDEX idx_status (status),
  ADD INDEX idx_created (created_at);
SHOW INDEX FROM orders;
```

Actual error output:

```
ERROR 1061 (42000): Duplicate key name 'idx_customer'
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)
Records: 0  Duplicates: 0  Warnings: 0

+--------+------------+--------------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
| Table  | Non_unique | Key_name     | Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
+--------+------------+--------------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
| orders |          0 | PRIMARY      |            1 | id          | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| orders |          1 | idx_customer |            1 | customer_id | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| orders |          1 | idx_status   |            1 | status      | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| orders |          1 | idx_created  |            1 | created_at  | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
+--------+------------+--------------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
4 rows in set (0.00 sec)
```

## 10. The foreign key created an index with that name
<a id="10-foreign-key-index-has-the-name"></a>

CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) needs an index, so MySQL made one and gave it the constraint name. CREATE INDEX fk_orders_customer ON orders (created_at) then failed with ERROR 1061.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1061 · The foreign key created an index with that name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY);
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, created_at DATETIME,
  CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id));

-- [2] Reproduce · run as lab_a · expect ERROR 1061
CREATE INDEX fk_orders_customer ON orders (created_at);

-- [3] Check the cause · run as lab_a
SELECT INDEX_NAME, SEQ_IN_INDEX, COLUMN_NAME, NON_UNIQUE
FROM information_schema.STATISTICS
WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'orders'
ORDER BY INDEX_NAME, SEQ_IN_INDEX;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE INDEX idx_orders_created ON orders (created_at);
SELECT INDEX_NAME, SEQ_IN_INDEX, COLUMN_NAME, NON_UNIQUE
FROM information_schema.STATISTICS
WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'orders'
ORDER BY INDEX_NAME, SEQ_IN_INDEX;
```

Actual error output:

```
ERROR 1061 (42000): Duplicate key name 'fk_orders_customer'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0

+--------------------+--------------+-------------+------------+
| INDEX_NAME         | SEQ_IN_INDEX | COLUMN_NAME | NON_UNIQUE |
+--------------------+--------------+-------------+------------+
| fk_orders_customer |            1 | customer_id |          1 |
| idx_orders_created |            1 | created_at  |          1 |
| PRIMARY            |            1 | id          |          0 |
+--------------------+--------------+-------------+------------+
3 rows in set (0.00 sec)
```

## 11. CREATE TABLE ... LIKE already copied the indexes
<a id="11-create-table-like-copied-the-indexes"></a>

orders_2026 was made with CREATE TABLE orders_2026 LIKE orders. LIKE copies indexes and their names, so adding idx_orders_created afterwards failed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1061 · CREATE TABLE ... LIKE already copied the indexes
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, status VARCHAR(10), created_at DATETIME);
CREATE INDEX idx_orders_created ON orders (created_at);
CREATE TABLE orders_2026 LIKE orders;

-- [2] Reproduce · run as lab_a · expect ERROR 1061
CREATE INDEX idx_orders_created ON orders_2026 (created_at);

-- [3] Check the cause · run as lab_a
SELECT TABLE_NAME, INDEX_NAME, COLUMN_NAME
FROM information_schema.STATISTICS
WHERE TABLE_SCHEMA = DATABASE()
ORDER BY TABLE_NAME, INDEX_NAME;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE orders_2027 LIKE orders;
SHOW CREATE TABLE orders_2027\G
```

Actual error output:

```
ERROR 1061 (42000): Duplicate key name 'idx_orders_created'
```

After the fix:

```
Query OK, 0 rows affected (0.03 sec)

*************************** 1. row ***************************
       Table: orders_2027
Create Table: CREATE TABLE `orders_2027` (
  `id` int NOT NULL,
  `customer_id` int DEFAULT NULL,
  `status` varchar(10) DEFAULT NULL,
  `created_at` datetime DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `idx_orders_created` (`created_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci
1 row in set (0.00 sec)
```

## 12. The same key name twice in one CREATE TABLE
<a id="12-same-name-twice-in-create-table"></a>

A copied line left KEY idx_shipments in the statement twice, on order_id and on shipped_at. CREATE TABLE failed with ERROR 1061.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1061 · The same key name twice in one CREATE TABLE
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1061
CREATE TABLE shipments (
  id INT PRIMARY KEY,
  order_id INT,
  shipped_at DATETIME,
  KEY idx_shipments (order_id),
  KEY idx_shipments (shipped_at)
);

-- [2] Check the cause · run as lab_a
SELECT COUNT(*) AS shipments_tables
FROM information_schema.TABLES
WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'shipments';

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE shipments (
  id INT PRIMARY KEY,
  order_id INT,
  shipped_at DATETIME,
  KEY idx_shipments_order (order_id),
  KEY idx_shipments_shipped (shipped_at)
);
```

Actual error output:

```
ERROR 1061 (42000): Duplicate key name 'idx_shipments'
```

After the fix:

```
Query OK, 0 rows affected (0.03 sec)
```

## 13. RENAME INDEX to a name that is taken
<a id="13-rename-index-to-a-used-name"></a>

ALTER TABLE orders RENAME INDEX idx_customer_old TO idx_customer failed because idx_customer already existed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1061 · RENAME INDEX to a name that is taken
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, status VARCHAR(10), created_at DATETIME);
CREATE INDEX idx_customer_old ON orders (customer_id);
CREATE INDEX idx_customer ON orders (customer_id, created_at);

-- [2] Reproduce · run as lab_a · expect ERROR 1061
ALTER TABLE orders RENAME INDEX idx_customer_old TO idx_customer;

-- [3] Check the cause · run as lab_a
SELECT INDEX_NAME, SEQ_IN_INDEX, COLUMN_NAME, NON_UNIQUE
FROM information_schema.STATISTICS
WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'orders'
ORDER BY INDEX_NAME, SEQ_IN_INDEX;

-- [4] Fix · run as lab_a
ALTER TABLE orders DROP INDEX idx_customer_old;

-- [5] After the fix · run as lab_a · expect no error
SELECT INDEX_NAME, SEQ_IN_INDEX, COLUMN_NAME, NON_UNIQUE
FROM information_schema.STATISTICS
WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'orders'
ORDER BY INDEX_NAME, SEQ_IN_INDEX;
```

Actual error output:

```
ERROR 1061 (42000): Duplicate key name 'idx_customer'
```

After the fix:

```
+--------------+--------------+-------------+------------+
| INDEX_NAME   | SEQ_IN_INDEX | COLUMN_NAME | NON_UNIQUE |
+--------------+--------------+-------------+------------+
| idx_customer |            1 | customer_id |          1 |
| idx_customer |            2 | created_at  |          1 |
| PRIMARY      |            1 | id          |          0 |
+--------------+--------------+-------------+------------+
3 rows in set (0.00 sec)
```

## 14. The names differ only in upper and lower case
<a id="14-names-differ-only-in-case"></a>

IDX_Orders_Customer existed and CREATE INDEX idx_orders_customer failed. Index names are not case-sensitive in MySQL.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1061 · The names differ only in upper and lower case
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, status VARCHAR(10), created_at DATETIME);
CREATE INDEX IDX_Orders_Customer ON orders (customer_id);

-- [2] Reproduce · run as lab_a · expect ERROR 1061
CREATE INDEX idx_orders_customer ON orders (customer_id);

-- [3] Check the cause · run as lab_a
SELECT INDEX_NAME, INDEX_NAME = 'idx_orders_customer' AS same_name
FROM information_schema.STATISTICS
WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'orders';

-- [4] Fix · run as lab_a
ALTER TABLE orders RENAME INDEX IDX_Orders_Customer TO idx_orders_customer;

-- [5] After the fix · run as lab_a · expect no error
SELECT INDEX_NAME, SEQ_IN_INDEX, COLUMN_NAME, NON_UNIQUE
FROM information_schema.STATISTICS
WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'orders'
ORDER BY INDEX_NAME, SEQ_IN_INDEX;
```

Actual error output:

```
ERROR 1061 (42000): Duplicate key name 'idx_orders_customer'
```

After the fix:

```
+---------------------+--------------+-------------+------------+
| INDEX_NAME          | SEQ_IN_INDEX | COLUMN_NAME | NON_UNIQUE |
+---------------------+--------------+-------------+------------+
| idx_orders_customer |            1 | customer_id |          1 |
| PRIMARY             |            1 | id          |          0 |
+---------------------+--------------+-------------+------------+
2 rows in set (0.00 sec)
```

## 15. An invisible index still holds the name
<a id="15-invisible-index-still-has-the-name"></a>

idx_orders_status had been set to INVISIBLE, so the optimizer ignored it, but CREATE INDEX idx_orders_status still failed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1061 · An invisible index still holds the name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, status VARCHAR(10), created_at DATETIME);
CREATE INDEX idx_orders_status ON orders (status);
ALTER TABLE orders ALTER INDEX idx_orders_status INVISIBLE;

-- [2] Reproduce · run as lab_a · expect ERROR 1061
CREATE INDEX idx_orders_status ON orders (status);

-- [3] Check the cause · run as lab_a
SELECT INDEX_NAME, COLUMN_NAME, IS_VISIBLE
FROM information_schema.STATISTICS
WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'orders';

-- [4] Fix · run as lab_a
ALTER TABLE orders ALTER INDEX idx_orders_status VISIBLE;

-- [5] After the fix · run as lab_a · expect no error
EXPLAIN SELECT id FROM orders WHERE status = 'NEW';
```

Actual error output:

```
ERROR 1061 (42000): Duplicate key name 'idx_orders_status'
```

After the fix:

```
+----+-------------+--------+------------+------+-------------------+-------------------+---------+-------+------+----------+-------------+
| id | select_type | table  | partitions | type | possible_keys     | key               | key_len | ref   | rows | filtered | Extra       |
+----+-------------+--------+------------+------+-------------------+-------------------+---------+-------+------+----------+-------------+
|  1 | SIMPLE      | orders | NULL       | ref  | idx_orders_status | idx_orders_status | 43      | const |    1 |   100.00 | Using index |
+----+-------------+--------+------------+------+-------------------+-------------------+---------+-------+------+----------+-------------+
1 row in set, 1 warning (0.01 sec)
```

---
Source: [ErrorFixLab — 1061](https://errorfixlab.96ssg.com/en/mysql-1061/). Outputs are copied from the verification run, not written by hand.
