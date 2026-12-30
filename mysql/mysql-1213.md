# MySQL ERROR 1213 (40001): Deadlock found when trying to get lock; try restarting transaction

Two transactions were each waiting for a lock the other held, so InnoDB rolled one of them back.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1213/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1213/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1213/)

## Causes

1. [Two sessions update the same rows in opposite order](#1-opposite-order)
2. [Two sessions read with LOCK IN SHARE MODE, then both UPDATE](#2-shared-then-update)
3. [Insert a child row, then update the parent row (foreign key)](#3-child-insert-then-parent-total)
4. [SELECT ... FOR UPDATE finds no row, then both sessions INSERT](#4-for-update-on-a-missing-row)
5. [DELETE old rows, then INSERT new ones, for users with no rows yet](#5-delete-then-insert)
6. [UPDATE filters on a column without an index](#6-update-without-an-index)
7. [INSERT IGNORE to make sure the row exists, then UPDATE](#7-insert-ignore-then-update)
8. [Three sessions insert the same new key and the first one rolls back](#8-same-new-key-in-three-sessions)
9. [A trigger locks another table that the application never mentions](#9-trigger-updates-a-stock-table)
10. [SERIALIZABLE isolation: a plain SELECT also locks](#10-serializable-plain-select)
11. [INSERT ... SELECT report locks the rows it reads](#11-insert-select-locks-the-source)
12. [RENAME TABLE swap while a transaction is still open](#12-rename-swap-during-a-transaction)
13. [The program catches 1213 and carries on: DONE without the money](#13-program-continues-after-1213)

## 1. Two sessions update the same rows in opposite order
<a id="1-opposite-order"></a>

A money transfer: session A updated account 1 then account 2, session B updated account 2 then account 1. A's second UPDATE waited for B; when B's second UPDATE asked for account 1, B got ERROR 1213 at once and A's UPDATE completed (2.30 sec including the wait).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1213 · Two sessions update the same rows in opposite order
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE accounts (account_id INT PRIMARY KEY, balance INT);
INSERT INTO accounts VALUES (1, 1000), (2, 1000);

-- [2] Reproduce · expect ERROR 1213 · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE account_id = 1;
-- Session B · run as lab_a
START TRANSACTION;
UPDATE accounts SET balance = balance - 50 WHERE account_id = 2;
-- Session A · run as lab_a · waits (lock / still running)
UPDATE accounts SET balance = balance + 100 WHERE account_id = 2;
-- Session B · run as lab_a
UPDATE accounts SET balance = balance + 50 WHERE account_id = 1;
-- Session C · Check · run as root
SELECT name, count, status FROM information_schema.INNODB_METRICS
WHERE name = 'lock_deadlocks';

-- [3] After the fix · expect no error · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE account_id = 1;
-- Session B · Fix · run as lab_a · waits (lock / still running)
START TRANSACTION;
UPDATE accounts SET balance = balance + 50 WHERE account_id = 1;
-- Session A · run as lab_a
UPDATE accounts SET balance = balance + 100 WHERE account_id = 2;
COMMIT;
-- Session B · Fix · run as lab_a
UPDATE accounts SET balance = balance - 50 WHERE account_id = 2;
COMMIT;
-- Session C · Check · run as lab_a
SELECT account_id, balance FROM accounts;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[B] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[B] ERROR 1213 (40001): Deadlock found when trying to get lock; try restarting transaction
[A] Query OK, 1 row affected (2.30 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[C] +----------------+-------+---------+
| name           | count | status  |
+----------------+-------+---------+
| lock_deadlocks |    41 | enabled |
+----------------+-------+---------+
1 row in set (0.00 sec)
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[A] Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (2.31 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[B] Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

Query OK, 0 rows affected (0.00 sec)
[C] +------------+---------+
| account_id | balance |
+------------+---------+
|          1 |     950 |
|          2 |    1050 |
+------------+---------+
2 rows in set (0.00 sec)
```

## 2. Two sessions read with LOCK IN SHARE MODE, then both UPDATE
<a id="2-shared-then-update"></a>

A numbering table: sessions A and B both read the next number with LOCK IN SHARE MODE and both got 1. Shared locks do not block each other, but then each tried to UPDATE the row and needed an exclusive lock the other's shared lock prevented. B got ERROR 1213 and A's UPDATE went through.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1213 · Two sessions read with LOCK IN SHARE MODE, then both UPDATE
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE seq_no (name VARCHAR(20) PRIMARY KEY, next_no INT);
INSERT INTO seq_no VALUES ('INVOICE', 1);

-- [2] Reproduce · expect ERROR 1213 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
START TRANSACTION;
SELECT next_no FROM seq_no WHERE name = 'INVOICE' LOCK IN SHARE MODE;
-- Session B · run as lab_a
START TRANSACTION;
SELECT next_no FROM seq_no WHERE name = 'INVOICE' LOCK IN SHARE MODE;
-- Session A · run as lab_a · waits (lock / still running)
UPDATE seq_no SET next_no = next_no + 1 WHERE name = 'INVOICE';
-- Session B · run as lab_a
UPDATE seq_no SET next_no = next_no + 1 WHERE name = 'INVOICE';

-- [3] After the fix · expect no error · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
START TRANSACTION;
SELECT next_no FROM seq_no WHERE name = 'INVOICE' FOR UPDATE;
-- Session B · Fix · run as lab_a · waits (lock / still running)
START TRANSACTION;
SELECT next_no FROM seq_no WHERE name = 'INVOICE' FOR UPDATE;
-- Session A · run as lab_a
UPDATE seq_no SET next_no = next_no + 1 WHERE name = 'INVOICE';
COMMIT;
-- Session B · run as lab_a
UPDATE seq_no SET next_no = next_no + 1 WHERE name = 'INVOICE';
COMMIT;
-- Session C · Check · run as lab_a
SELECT name, next_no FROM seq_no;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

+---------+
| next_no |
+---------+
|       1 |
+---------+
1 row in set (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)

+---------+
| next_no |
+---------+
|       1 |
+---------+
1 row in set (0.00 sec)
[B] ERROR 1213 (40001): Deadlock found when trying to get lock; try restarting transaction
[A] Query OK, 1 row affected (2.31 sec)
Rows matched: 1  Changed: 1  Warnings: 0
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

+---------+
| next_no |
+---------+
|       1 |
+---------+
1 row in set (0.00 sec)
[A] Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

Query OK, 0 rows affected (0.01 sec)
[B] Query OK, 0 rows affected (0.00 sec)

+---------+
| next_no |
+---------+
|       2 |
+---------+
1 row in set (2.31 sec)
[B] Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

Query OK, 0 rows affected (0.00 sec)
[C] +---------+---------+
| name    | next_no |
+---------+---------+
| INVOICE |       3 |
+---------+---------+
1 row in set (0.00 sec)
```

## 3. Insert a child row, then update the parent row (foreign key)
<a id="3-child-insert-then-parent-total"></a>

Both sessions add a line to order 1 and then add the amount to orders.total. The INSERT into order_items checks the foreign key fk_items_order, and that check puts a shared lock on the parent row. Session C shows it: two S,REC_NOT_GAP locks on order 1 in orders, although nobody has touched that table yet.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1213 · Insert a child row, then update the parent row (foreign key)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (order_id INT PRIMARY KEY, total INT);
CREATE TABLE order_items (item_id INT AUTO_INCREMENT PRIMARY KEY, order_id INT NOT NULL, amount INT,
  CONSTRAINT fk_items_order FOREIGN KEY (order_id) REFERENCES orders (order_id));
INSERT INTO orders VALUES (1, 0);

-- [2] Reproduce · expect ERROR 1213 · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
START TRANSACTION;
INSERT INTO order_items (order_id, amount) VALUES (1, 300);
-- Session B · run as lab_a
START TRANSACTION;
INSERT INTO order_items (order_id, amount) VALUES (1, 500);
-- Session C · Check · run as root
SELECT index_name, lock_mode, lock_status, lock_data
FROM performance_schema.data_locks
WHERE object_schema = 'lab_a' AND object_name = 'orders' AND lock_type = 'RECORD'
ORDER BY lock_status, lock_data;
-- Session A · run as lab_a · waits (lock / still running)
UPDATE orders SET total = total + 300 WHERE order_id = 1;
-- Session B · run as lab_a
UPDATE orders SET total = total + 500 WHERE order_id = 1;

-- [3] Check the cause · run as lab_a
SELECT constraint_name, table_name, column_name, referenced_table_name
FROM information_schema.key_column_usage
WHERE table_schema = DATABASE() AND referenced_table_name = 'orders';

-- [4] After the fix · expect no error · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · Fix · run as lab_a
START TRANSACTION;
UPDATE orders SET total = total + 300 WHERE order_id = 1;
-- Session B · Fix · run as lab_a · waits (lock / still running)
START TRANSACTION;
UPDATE orders SET total = total + 500 WHERE order_id = 1;
-- Session A · run as lab_a
INSERT INTO order_items (order_id, amount) VALUES (1, 300);
COMMIT;
-- Session B · run as lab_a
INSERT INTO order_items (order_id, amount) VALUES (1, 500);
COMMIT;
-- Session C · Check · run as lab_a
SELECT o.order_id, o.total, SUM(i.amount) AS items_sum
FROM orders o JOIN order_items i ON i.order_id = o.order_id
GROUP BY o.order_id, o.total;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
[C] +------------+---------------+-------------+-----------+
| index_name | lock_mode     | lock_status | lock_data |
+------------+---------------+-------------+-----------+
| PRIMARY    | S,REC_NOT_GAP | GRANTED     | 1         |
| PRIMARY    | S,REC_NOT_GAP | GRANTED     | 1         |
+------------+---------------+-------------+-----------+
2 rows in set (0.00 sec)
[B] ERROR 1213 (40001): Deadlock found when trying to get lock; try restarting transaction
[A] Query OK, 1 row affected (1.31 sec)
Rows matched: 1  Changed: 1  Warnings: 0
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[A] Query OK, 1 row affected (0.01 sec)

Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (1.31 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[B] Query OK, 1 row affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
[C] +----------+-------+-----------+
| order_id | total | items_sum |
+----------+-------+-----------+
|        1 |   800 |       800 |
+----------+-------+-----------+
1 row in set (0.00 sec)
```

## 4. SELECT ... FOR UPDATE finds no row, then both sessions INSERT
<a id="4-for-update-on-a-missing-row"></a>

The usual "check, then insert" code. Member 20 and member 30 are different rows, so a deadlock looks impossible. But neither row exists, and FOR UPDATE on a missing row locks the gap instead. Session C shows two X,GAP locks, both on the gap before member 50.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1213 · SELECT ... FOR UPDATE finds no row, then both sessions INSERT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE coupon_use (member_id INT PRIMARY KEY, used_cnt INT);
INSERT INTO coupon_use VALUES (10, 1), (50, 1);

-- [2] Reproduce · expect ERROR 1213 · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
START TRANSACTION;
SELECT * FROM coupon_use WHERE member_id = 20 FOR UPDATE;
-- Session B · run as lab_a
START TRANSACTION;
SELECT * FROM coupon_use WHERE member_id = 30 FOR UPDATE;
-- Session C · Check · run as root
SELECT index_name, lock_mode, lock_status, lock_data
FROM performance_schema.data_locks
WHERE object_schema = 'lab_a' AND object_name = 'coupon_use' AND lock_type = 'RECORD'
ORDER BY lock_status, lock_data;
-- Session A · run as lab_a · waits (lock / still running)
INSERT INTO coupon_use VALUES (20, 1);
-- Session B · run as lab_a
INSERT INTO coupon_use VALUES (30, 1);

-- [3] After the fix · expect no error · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · Fix · run as lab_a
START TRANSACTION;
INSERT INTO coupon_use VALUES (20, 1)
ON DUPLICATE KEY UPDATE used_cnt = used_cnt + 1;
-- Session B · Fix · run as lab_a
START TRANSACTION;
INSERT INTO coupon_use VALUES (30, 1)
ON DUPLICATE KEY UPDATE used_cnt = used_cnt + 1;
-- Session A · run as lab_a
COMMIT;
-- Session B · run as lab_a
COMMIT;
-- Session C · Check · run as lab_a
SELECT * FROM coupon_use;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

Empty set (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)

Empty set (0.00 sec)
[C] +------------+-----------+-------------+-----------+
| index_name | lock_mode | lock_status | lock_data |
+------------+-----------+-------------+-----------+
| PRIMARY    | X,GAP     | GRANTED     | 50        |
| PRIMARY    | X,GAP     | GRANTED     | 50        |
+------------+-----------+-------------+-----------+
2 rows in set (0.00 sec)
[B] ERROR 1213 (40001): Deadlock found when trying to get lock; try restarting transaction
[A] Query OK, 1 row affected (1.30 sec)
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
[A] Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)
[C] +-----------+----------+
| member_id | used_cnt |
+-----------+----------+
|        10 |        1 |
|        20 |        1 |
|        30 |        1 |
|        50 |        1 |
+-----------+----------+
4 rows in set (0.00 sec)
```

## 5. DELETE old rows, then INSERT new ones, for users with no rows yet
<a id="5-delete-then-insert"></a>

Saving settings as "delete everything for this user, insert again". Users 4 and 5 are new, so both DELETEs report 0 rows affected. They still lock: session C shows two X,GAP locks before the next existing key, 9, 'theme'. Both INSERTs go into that same gap and wait for each other.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1213 · DELETE old rows, then INSERT new ones, for users with no rows yet
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE user_settings (user_id INT, name VARCHAR(20), val VARCHAR(20), PRIMARY KEY (user_id, name));
INSERT INTO user_settings VALUES (1, 'theme', 'dark'), (9, 'theme', 'light');

-- [2] Reproduce · expect ERROR 1213 · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
START TRANSACTION;
DELETE FROM user_settings WHERE user_id = 4;
-- Session B · run as lab_a
START TRANSACTION;
DELETE FROM user_settings WHERE user_id = 5;
-- Session C · Check · run as root
SELECT index_name, lock_mode, lock_status, lock_data
FROM performance_schema.data_locks
WHERE object_schema = 'lab_a' AND object_name = 'user_settings' AND lock_type = 'RECORD'
ORDER BY lock_status, lock_data;
-- Session A · run as lab_a · waits (lock / still running)
INSERT INTO user_settings VALUES (4, 'theme', 'dark');
-- Session B · run as lab_a
INSERT INTO user_settings VALUES (5, 'theme', 'dark');

-- [3] After the fix · expect no error · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · Fix · run as lab_a
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;
START TRANSACTION;
DELETE FROM user_settings WHERE user_id = 4;
-- Session B · Fix · run as lab_a
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;
START TRANSACTION;
DELETE FROM user_settings WHERE user_id = 5;
-- Session A · run as lab_a
INSERT INTO user_settings VALUES (4, 'theme', 'dark');
COMMIT;
-- Session B · run as lab_a
INSERT INTO user_settings VALUES (5, 'theme', 'dark');
COMMIT;
-- Session C · Check · run as lab_a
SELECT * FROM user_settings;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
[C] +------------+-----------+-------------+------------+
| index_name | lock_mode | lock_status | lock_data  |
+------------+-----------+-------------+------------+
| PRIMARY    | X,GAP     | GRANTED     | 9, 'theme' |
| PRIMARY    | X,GAP     | GRANTED     | 9, 'theme' |
+------------+-----------+-------------+------------+
2 rows in set (0.00 sec)
[B] ERROR 1213 (40001): Deadlock found when trying to get lock; try restarting transaction
[A] Query OK, 1 row affected (1.30 sec)
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
[A] Query OK, 1 row affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 1 row affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
[C] +---------+-------+-------+
| user_id | name  | val   |
+---------+-------+-------+
|       1 | theme | dark  |
|       4 | theme | dark  |
|       5 | theme | dark  |
|       9 | theme | light |
+---------+-------+-------+
4 rows in set (0.00 sec)
```

## 6. UPDATE filters on a column without an index
<a id="6-update-without-an-index"></a>

Each session inserts its own shipment and then updates only that shipment by tracking_no. The rows are different, but tracking_no has no index, so InnoDB reads the table row by row and tries to lock every row it passes. A stops at B's new row, B stops at A's.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1213 · UPDATE filters on a column without an index
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE shipments (ship_id INT AUTO_INCREMENT PRIMARY KEY, tracking_no VARCHAR(10), status VARCHAR(10));

-- [2] Reproduce · expect ERROR 1213 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
START TRANSACTION;
INSERT INTO shipments (tracking_no, status) VALUES ('T-101', 'READY');
-- Session B · run as lab_a
START TRANSACTION;
INSERT INTO shipments (tracking_no, status) VALUES ('T-102', 'READY');
-- Session A · run as lab_a · waits (lock / still running)
UPDATE shipments SET status = 'SENT' WHERE tracking_no = 'T-101';
-- Session B · run as lab_a
UPDATE shipments SET status = 'SENT' WHERE tracking_no = 'T-102';

-- [3] Check the cause · run as lab_a
SELECT index_name, column_name FROM information_schema.statistics
WHERE table_schema = DATABASE() AND table_name = 'shipments';

-- [4] Fix · run as lab_a
CREATE UNIQUE INDEX uk_shipments_tracking ON shipments (tracking_no);

-- [5] After the fix · expect no error · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
START TRANSACTION;
INSERT INTO shipments (tracking_no, status) VALUES ('T-101', 'READY');
-- Session B · run as lab_a
START TRANSACTION;
INSERT INTO shipments (tracking_no, status) VALUES ('T-102', 'READY');
-- Session A · run as lab_a
UPDATE shipments SET status = 'SENT' WHERE tracking_no = 'T-101';
COMMIT;
-- Session B · run as lab_a
UPDATE shipments SET status = 'SENT' WHERE tracking_no = 'T-102';
COMMIT;
-- Session C · Check · run as lab_a
SELECT tracking_no, status FROM shipments;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.01 sec)
[B] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
[B] ERROR 1213 (40001): Deadlock found when trying to get lock; try restarting transaction
[A] Query OK, 1 row affected (1.30 sec)
Rows matched: 1  Changed: 1  Warnings: 0
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
[A] Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

Query OK, 0 rows affected (0.01 sec)
[B] Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

Query OK, 0 rows affected (0.00 sec)
[C] +-------------+--------+
| tracking_no | status |
+-------------+--------+
| T-101       | SENT   |
| T-102       | SENT   |
+-------------+--------+
2 rows in set (0.00 sec)
```

## 7. INSERT IGNORE to make sure the row exists, then UPDATE
<a id="7-insert-ignore-then-update"></a>

A page counter: create /home if it is missing, then add 1. The row already exists, so INSERT IGNORE changes nothing and only gives a warning. The duplicate check still leaves a shared lock on the row; session C shows one from each session. Both UPDATEs then wait for the other's shared lock.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1213 · INSERT IGNORE to make sure the row exists, then UPDATE
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE page_views (page VARCHAR(20) PRIMARY KEY, views INT);
INSERT INTO page_views VALUES ('/home', 100);

-- [2] Reproduce · expect ERROR 1213 · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
START TRANSACTION;
INSERT IGNORE INTO page_views VALUES ('/home', 0);
-- Session B · run as lab_a
START TRANSACTION;
INSERT IGNORE INTO page_views VALUES ('/home', 0);
-- Session C · Check · run as root
SELECT index_name, lock_mode, lock_status, lock_data
FROM performance_schema.data_locks
WHERE object_schema = 'lab_a' AND object_name = 'page_views' AND lock_type = 'RECORD'
ORDER BY lock_status, lock_data;
-- Session A · run as lab_a · waits (lock / still running)
UPDATE page_views SET views = views + 1 WHERE page = '/home';
-- Session B · run as lab_a
UPDATE page_views SET views = views + 1 WHERE page = '/home';

-- [3] After the fix · expect no error · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · Fix · run as lab_a
START TRANSACTION;
INSERT INTO page_views VALUES ('/home', 1)
ON DUPLICATE KEY UPDATE views = views + 1;
-- Session B · Fix · run as lab_a · waits (lock / still running)
START TRANSACTION;
INSERT INTO page_views VALUES ('/home', 1)
ON DUPLICATE KEY UPDATE views = views + 1;
-- Session A · run as lab_a
COMMIT;
-- Session B · run as lab_a
COMMIT;
-- Session C · Check · run as lab_a
SELECT * FROM page_views;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected, 1 warning (0.00 sec)
[B] Query OK, 0 rows affected (0.01 sec)

Query OK, 0 rows affected, 1 warning (0.00 sec)
[C] +------------+---------------+-------------+-----------+
| index_name | lock_mode     | lock_status | lock_data |
+------------+---------------+-------------+-----------+
| PRIMARY    | S,REC_NOT_GAP | GRANTED     | '/home'   |
| PRIMARY    | S,REC_NOT_GAP | GRANTED     | '/home'   |
+------------+---------------+-------------+-----------+
2 rows in set (0.00 sec)
[B] ERROR 1213 (40001): Deadlock found when trying to get lock; try restarting transaction
[A] Query OK, 1 row affected (1.30 sec)
Rows matched: 1  Changed: 1  Warnings: 0
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 2 rows affected (0.00 sec)
[A] Query OK, 0 rows affected (0.01 sec)
[B] Query OK, 0 rows affected (0.00 sec)

Query OK, 2 rows affected (1.31 sec)
[B] Query OK, 0 rows affected (0.00 sec)
[C] +-------+-------+
| page  | views |
+-------+-------+
| /home |   102 |
+-------+-------+
1 row in set (0.00 sec)
```

## 8. Three sessions insert the same new key and the first one rolls back
<a id="8-same-new-key-in-three-sessions"></a>

Three batch servers all try to close 2026-12-30. The first INSERT succeeds, the other two wait for it; session C shows them as S,REC_NOT_GAP with status WAITING. When A rolls back, both waiting sessions get their shared lock at the same moment, and each then needs an exclusive lock to insert. One of them was inserted, the other got ERROR 1213.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1213 · Three sessions insert the same new key and the first one rolls back
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE daily_close (close_date DATE PRIMARY KEY, closed_by VARCHAR(10));

-- [2] Reproduce · expect ERROR 1213 · 4 sessions open at the same time (A, B, D, C), run in this order
-- Session A · run as lab_a
START TRANSACTION;
INSERT INTO daily_close VALUES ('2026-12-30', 'batch1');
-- Session B · run as lab_a · waits (lock / still running)
START TRANSACTION;
INSERT INTO daily_close VALUES ('2026-12-30', 'batch2');
-- Session D · run as lab_a · waits (lock / still running)
START TRANSACTION;
INSERT INTO daily_close VALUES ('2026-12-30', 'batch3');
-- Session C · Check · run as root
SELECT index_name, lock_mode, lock_status, lock_data
FROM performance_schema.data_locks
WHERE object_schema = 'lab_a' AND object_name = 'daily_close' AND lock_type = 'RECORD'
ORDER BY lock_status, lock_data;
-- Session A · run as lab_a
ROLLBACK;

-- [3] After the fix · expect no error · 4 sessions open at the same time (A, B, D, C), run in this order
-- Session A · Fix · run as lab_a
SELECT GET_LOCK('daily_close', 10) AS got;
START TRANSACTION;
INSERT INTO daily_close VALUES ('2026-12-30', 'batch1');
-- Session B · Fix · run as lab_a · waits (lock / still running)
SELECT GET_LOCK('daily_close', 10) AS got;
START TRANSACTION;
INSERT IGNORE INTO daily_close VALUES ('2026-12-30', 'batch2');
COMMIT;
DO RELEASE_LOCK('daily_close');
-- Session D · Fix · run as lab_a · waits (lock / still running)
SELECT GET_LOCK('daily_close', 10) AS got;
START TRANSACTION;
INSERT IGNORE INTO daily_close VALUES ('2026-12-30', 'batch3');
COMMIT;
DO RELEASE_LOCK('daily_close');
-- Session A · run as lab_a
ROLLBACK;
DO RELEASE_LOCK('daily_close');
-- Session C · Check · run as lab_a
SELECT COUNT(*) AS closed_rows FROM daily_close;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
[C] +------------+---------------+-------------+-----------+
| index_name | lock_mode     | lock_status | lock_data |
+------------+---------------+-------------+-----------+
| PRIMARY    | X,REC_NOT_GAP | GRANTED     | 1037726   |
| PRIMARY    | S,REC_NOT_GAP | WAITING     | 1037726   |
| PRIMARY    | S,REC_NOT_GAP | WAITING     | 1037726   |
+------------+---------------+-------------+-----------+
3 rows in set (0.00 sec)
[A] Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (3.21 sec)
[D] Query OK, 0 rows affected (0.00 sec)

ERROR 1213 (40001): Deadlock found when trying to get lock; try restarting transaction
```

After the fix:

```
[A] +------+
| got  |
+------+
|    1 |
+------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.01 sec)
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
[B] +------+
| got  |
+------+
|    1 |
+------+
1 row in set (2.71 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
[D] +------+
| got  |
+------+
|    1 |
+------+
1 row in set (1.31 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected, 1 warning (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
[C] +-------------+
| closed_rows |
+-------------+
|           1 |
+-------------+
1 row in set (0.00 sec)
```

## 9. A trigger locks another table that the application never mentions
<a id="9-trigger-updates-a-stock-table"></a>

The application only inserts into stock_moves, and inserts should not block each other. But a trigger subtracts the quantity from stock. Session A moves BOLT then NUT, session B moves NUT then BOLT, so through the trigger they lock the two stock rows in opposite order. ERROR 1213 is reported on a plain INSERT.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1213 · A trigger locks another table that the application never mentions
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock (item VARCHAR(10) PRIMARY KEY, qty INT);
INSERT INTO stock VALUES ('BOLT', 100), ('NUT', 100);
CREATE TABLE stock_moves (move_id INT AUTO_INCREMENT PRIMARY KEY, item VARCHAR(10), qty INT);

-- [2] Setup · run as root
CREATE TRIGGER lab_a.trg_moves_ai AFTER INSERT ON lab_a.stock_moves FOR EACH ROW
  UPDATE stock SET qty = qty + NEW.qty WHERE item = NEW.item;

-- [3] Reproduce · expect ERROR 1213 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
START TRANSACTION;
INSERT INTO stock_moves (item, qty) VALUES ('BOLT', -5);
-- Session B · run as lab_a
START TRANSACTION;
INSERT INTO stock_moves (item, qty) VALUES ('NUT', -3);
-- Session A · run as lab_a · waits (lock / still running)
INSERT INTO stock_moves (item, qty) VALUES ('NUT', -5);
-- Session B · run as lab_a
INSERT INTO stock_moves (item, qty) VALUES ('BOLT', -3);

-- [4] Check the cause · run as lab_a
SELECT trigger_name, event_object_table, action_statement
FROM information_schema.triggers
WHERE trigger_schema = DATABASE();

-- [5] After the fix · expect no error · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
START TRANSACTION;
INSERT INTO stock_moves (item, qty) VALUES ('BOLT', -5);
-- Session B · Fix · run as lab_a · waits (lock / still running)
START TRANSACTION;
INSERT INTO stock_moves (item, qty) VALUES ('BOLT', -3);
-- Session A · run as lab_a
INSERT INTO stock_moves (item, qty) VALUES ('NUT', -5);
COMMIT;
-- Session B · Fix · run as lab_a
INSERT INTO stock_moves (item, qty) VALUES ('NUT', -3);
COMMIT;
-- Session C · Check · run as lab_a
SELECT * FROM stock;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
[B] ERROR 1213 (40001): Deadlock found when trying to get lock; try restarting transaction
[A] Query OK, 1 row affected (1.30 sec)
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
[A] Query OK, 1 row affected (0.00 sec)

Query OK, 0 rows affected (0.01 sec)
[B] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (1.31 sec)
[B] Query OK, 1 row affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
[C] +------+------+
| item | qty  |
+------+------+
| BOLT |   92 |
| NUT  |   92 |
+------+------+
2 rows in set (0.00 sec)
```

## 10. SERIALIZABLE isolation: a plain SELECT also locks
<a id="10-serializable-plain-select"></a>

Both sessions look at seat 12A, see that it is free and book it. The SELECT has no locking clause, but under SERIALIZABLE, inside a transaction, it takes a shared lock anyway. Session C shows two of them on '12A'. The two UPDATEs then block each other.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1213 · SERIALIZABLE isolation: a plain SELECT also locks
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE seats (seat_no VARCHAR(5) PRIMARY KEY, booked_by VARCHAR(10));
INSERT INTO seats VALUES ('12A', NULL);

-- [2] Reproduce · expect ERROR 1213 · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
SET SESSION TRANSACTION ISOLATION LEVEL SERIALIZABLE;
START TRANSACTION;
SELECT * FROM seats WHERE seat_no = '12A';
-- Session B · run as lab_a
SET SESSION TRANSACTION ISOLATION LEVEL SERIALIZABLE;
START TRANSACTION;
SELECT * FROM seats WHERE seat_no = '12A';
-- Session C · Check · run as root
SELECT index_name, lock_mode, lock_status, lock_data
FROM performance_schema.data_locks
WHERE object_schema = 'lab_a' AND object_name = 'seats' AND lock_type = 'RECORD'
ORDER BY lock_status, lock_data;
-- Session A · run as lab_a · waits (lock / still running)
UPDATE seats SET booked_by = 'KIM' WHERE seat_no = '12A';
-- Session B · run as lab_a
UPDATE seats SET booked_by = 'LEE' WHERE seat_no = '12A';

-- [3] After the fix · expect no error · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · Fix · run as lab_a
SET SESSION TRANSACTION ISOLATION LEVEL SERIALIZABLE;
START TRANSACTION;
SELECT * FROM seats WHERE seat_no = '12A' FOR UPDATE;
-- Session B · Fix · run as lab_a · waits (lock / still running)
SET SESSION TRANSACTION ISOLATION LEVEL SERIALIZABLE;
START TRANSACTION;
SELECT * FROM seats WHERE seat_no = '12A' FOR UPDATE;
-- Session A · run as lab_a
UPDATE seats SET booked_by = 'KIM' WHERE seat_no = '12A' AND booked_by IS NULL;
COMMIT;
-- Session B · run as lab_a
UPDATE seats SET booked_by = 'LEE' WHERE seat_no = '12A' AND booked_by IS NULL;
COMMIT;
-- Session C · Check · run as lab_a
SELECT * FROM seats;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+---------+-----------+
| seat_no | booked_by |
+---------+-----------+
| 12A     | NULL      |
+---------+-----------+
1 row in set (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+---------+-----------+
| seat_no | booked_by |
+---------+-----------+
| 12A     | NULL      |
+---------+-----------+
1 row in set (0.00 sec)
[C] +------------+---------------+-------------+-----------+
| index_name | lock_mode     | lock_status | lock_data |
+------------+---------------+-------------+-----------+
| PRIMARY    | S,REC_NOT_GAP | GRANTED     | '12A'     |
| PRIMARY    | S,REC_NOT_GAP | GRANTED     | '12A'     |
+------------+---------------+-------------+-----------+
2 rows in set (0.00 sec)
[B] ERROR 1213 (40001): Deadlock found when trying to get lock; try restarting transaction
[A] Query OK, 1 row affected (1.30 sec)
Rows matched: 1  Changed: 1  Warnings: 0
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+---------+-----------+
| seat_no | booked_by |
+---------+-----------+
| 12A     | NULL      |
+---------+-----------+
1 row in set (0.00 sec)
[A] Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

Query OK, 0 rows affected (0.01 sec)
[B] Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+---------+-----------+
| seat_no | booked_by |
+---------+-----------+
| 12A     | KIM       |
+---------+-----------+
1 row in set (1.31 sec)
[B] Query OK, 0 rows affected (0.00 sec)
Rows matched: 0  Changed: 0  Warnings: 0

Query OK, 0 rows affected (0.00 sec)
[C] +---------+-----------+
| seat_no | booked_by |
+---------+-----------+
| 12A     | KIM       |
+---------+-----------+
1 row in set (0.00 sec)
```

## 11. INSERT ... SELECT report locks the rows it reads
<a id="11-insert-select-locks-the-source"></a>

Session A builds a report with INSERT INTO sales_report SELECT ... FROM sales. Unlike a normal SELECT, this locks the source rows: session C shows A holding S on sale 1 and WAITING on sale 2, which B has changed. When B goes back to sale 1, the circle is closed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1213 · INSERT ... SELECT report locks the rows it reads
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE sales (sale_id INT PRIMARY KEY, amount INT);
INSERT INTO sales VALUES (1, 100), (2, 200), (3, 300);
CREATE TABLE sales_report (run_at DATETIME, total INT);

-- [2] Reproduce · expect ERROR 1213 · 3 sessions open at the same time (B, A, C), run in this order
-- Session B · run as lab_a
START TRANSACTION;
UPDATE sales SET amount = 250 WHERE sale_id = 2;
-- Session A · run as lab_a · waits (lock / still running)
START TRANSACTION;
INSERT INTO sales_report SELECT NOW(), SUM(amount) FROM sales;
-- Session C · Check · run as root
SELECT index_name, lock_mode, lock_status, lock_data
FROM performance_schema.data_locks
WHERE object_schema = 'lab_a' AND object_name = 'sales' AND lock_type = 'RECORD'
ORDER BY lock_status, lock_data;
-- Session B · run as lab_a
UPDATE sales SET amount = 150 WHERE sale_id = 1;

-- [3] After the fix · expect no error · 3 sessions open at the same time (B, A, C), run in this order
-- Session B · run as lab_a
START TRANSACTION;
UPDATE sales SET amount = 250 WHERE sale_id = 2;
-- Session A · Fix · run as lab_a
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;
START TRANSACTION;
INSERT INTO sales_report SELECT NOW(), SUM(amount) FROM sales;
COMMIT;
-- Session B · run as lab_a
UPDATE sales SET amount = 150 WHERE sale_id = 1;
COMMIT;
-- Session C · Check · run as lab_a
SELECT total AS reported,
  (SELECT SUM(amount) FROM sales) AS total_now
FROM sales_report;
```

Actual error output:

```
[B] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[C] +------------+---------------+-------------+-----------+
| index_name | lock_mode     | lock_status | lock_data |
+------------+---------------+-------------+-----------+
| PRIMARY    | S             | GRANTED     | 1         |
| PRIMARY    | X,REC_NOT_GAP | GRANTED     | 2         |
| PRIMARY    | S             | WAITING     | 2         |
+------------+---------------+-------------+-----------+
3 rows in set (0.00 sec)
[B] Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[A] Query OK, 0 rows affected (0.00 sec)

ERROR 1213 (40001): Deadlock found when trying to get lock; try restarting transaction
```

After the fix:

```
[B] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Records: 1  Duplicates: 0  Warnings: 0

Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

Query OK, 0 rows affected (0.00 sec)
[C] +----------+-----------+
| reported | total_now |
+----------+-----------+
|      600 |       700 |
+----------+-----------+
1 row in set (0.00 sec)
```

## 12. RENAME TABLE swap while a transaction is still open
<a id="12-rename-swap-during-a-transaction"></a>

A deployment replaces price with price_new in one RENAME. Session A has only run a SELECT on price_new, but its transaction is open, so the RENAME has to wait. While waiting, it already holds the lock on price. When A then reads price, a plain SELECT fails with ERROR 1213.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1213 · RENAME TABLE swap while a transaction is still open
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE price (item VARCHAR(10) PRIMARY KEY, amt INT);
CREATE TABLE price_new (item VARCHAR(10) PRIMARY KEY, amt INT);
INSERT INTO price VALUES ('BOLT', 10);
INSERT INTO price_new VALUES ('BOLT', 12);

-- [2] Reproduce · expect ERROR 1213 · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
START TRANSACTION;
SELECT * FROM price_new;
-- Session B · run as lab_a · waits (lock / still running)
RENAME TABLE price TO price_old, price_new TO price;
-- Session C · Check · run as root
SELECT object_name, lock_type, lock_status
FROM performance_schema.metadata_locks
WHERE object_schema = 'lab_a' AND object_type = 'TABLE'
ORDER BY object_name, lock_status;
-- Session A · run as lab_a
SELECT * FROM price;
-- Session B · run as lab_a
RENAME TABLE price TO price_new, price_old TO price;

-- [3] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
START TRANSACTION;
SELECT * FROM price;
-- Session B · run as lab_a · waits (lock / still running)
RENAME TABLE price TO price_old, price_new TO price;
-- Session A · Fix · run as lab_a
COMMIT;
-- Session A · Check · run as lab_a
SELECT * FROM price;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

+------+------+
| item | amt  |
+------+------+
| BOLT |   12 |
+------+------+
1 row in set (0.00 sec)
[C] +-------------+-------------+-------------+
| object_name | lock_type   | lock_status |
+-------------+-------------+-------------+
| price       | EXCLUSIVE   | GRANTED     |
| price_new   | SHARED_READ | GRANTED     |
| price_new   | EXCLUSIVE   | PENDING     |
+-------------+-------------+-------------+
3 rows in set (0.01 sec)
[A] ERROR 1213 (40001): Deadlock found when trying to get lock; try restarting transaction
[B] Query OK, 0 rows affected (1.83 sec)
[B] Query OK, 0 rows affected (0.02 sec)
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

+------+------+
| item | amt  |
+------+------+
| BOLT |   10 |
+------+------+
1 row in set (0.00 sec)
[A] Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 0 rows affected (1.32 sec)
[A] +------+------+
| item | amt  |
+------+------+
| BOLT |   12 |
+------+------+
1 row in set (0.00 sec)
```

## 13. The program catches 1213 and carries on: DONE without the money
<a id="13-program-continues-after-1213"></a>

This is about what happens after the error. Session B took 50 from wallet 2, got ERROR 1213 on the second UPDATE, ignored it, marked transfer 501 as DONE and committed. The deadlock had already rolled back the whole transaction, including the first UPDATE, so only the status change was saved.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1213 · The program catches 1213 and carries on: DONE without the money
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE wallets (wallet_id INT PRIMARY KEY, balance INT);
INSERT INTO wallets VALUES (1, 1000), (2, 1000);
CREATE TABLE transfers (transfer_id INT PRIMARY KEY, status VARCHAR(10));
INSERT INTO transfers VALUES (501, 'READY');

-- [2] Reproduce · expect ERROR 1213 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
START TRANSACTION;
UPDATE wallets SET balance = balance - 100 WHERE wallet_id = 1;
-- Session B · run as lab_a
START TRANSACTION;
UPDATE wallets SET balance = balance - 50 WHERE wallet_id = 2;
-- Session A · run as lab_a · waits (lock / still running)
UPDATE wallets SET balance = balance + 100 WHERE wallet_id = 2;
-- Session B · run as lab_a
UPDATE wallets SET balance = balance + 50 WHERE wallet_id = 1;
-- Session B · run as lab_a
UPDATE transfers SET status = 'DONE' WHERE transfer_id = 501;
COMMIT;

-- [3] Check the cause · run as lab_a
SELECT t.transfer_id, t.status, w.wallet_id, w.balance
FROM transfers t CROSS JOIN wallets w
ORDER BY w.wallet_id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
START TRANSACTION;
SELECT wallet_id, balance FROM wallets WHERE wallet_id IN (1, 2) ORDER BY wallet_id FOR UPDATE;
UPDATE wallets SET balance = balance - 50 WHERE wallet_id = 2;
UPDATE wallets SET balance = balance + 50 WHERE wallet_id = 1;
UPDATE transfers SET status = 'DONE' WHERE transfer_id = 501;
COMMIT;
SELECT wallet_id, balance FROM wallets;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[B] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[B] ERROR 1213 (40001): Deadlock found when trying to get lock; try restarting transaction
[A] Query OK, 1 row affected (1.31 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[B] Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

Query OK, 0 rows affected (0.00 sec)
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+-----------+---------+
| wallet_id | balance |
+-----------+---------+
|         1 |    1000 |
|         2 |    1000 |
+-----------+---------+
2 rows in set (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

Query OK, 0 rows affected (0.00 sec)
Rows matched: 1  Changed: 0  Warnings: 0

Query OK, 0 rows affected (0.00 sec)

+-----------+---------+
| wallet_id | balance |
+-----------+---------+
|         1 |    1050 |
|         2 |     950 |
+-----------+---------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1213](https://errorfixlab.96ssg.com/en/mysql-1213/). Outputs are copied from the verification run, not written by hand.
