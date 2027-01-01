# MySQL ERROR 1205 (HY000): Lock wait timeout exceeded; try restarting transaction

Another transaction holds a lock you need and did not release it before the wait limit.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2027-01-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1205/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1205/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1205/)

## Causes

1. [Another session updated the row and has not committed](#1-uncommitted-update)
2. [autocommit is off, so a single UPDATE stays uncommitted](#2-autocommit-off)
3. [The WHERE column has no index, so UPDATE locks rows it does not change](#3-no-index-where)
4. [A VARCHAR column is compared with a number, so its index is not used](#4-number-compared-with-varchar)
5. [SELECT ... FOR UPDATE keeps the row locked until the transaction ends](#5-select-for-update)
6. [A batch updates the whole table in one transaction](#6-batch-in-one-transaction)
7. [The program commits after the error and saves only half](#7-half-saved-after-the-timeout)
8. [One request uses two connections and blocks itself](#8-same-request-two-connections)
9. [Inserting a child row waits for the parent row (foreign key)](#9-child-insert-waits-for-parent)
10. [FOR UPDATE on a row that does not exist locks the gap, so INSERTs wait](#10-gap-lock-empty-range)
11. [Queue workers all wait for the same first job](#11-queue-workers-without-skip-locked)
12. [Two sessions insert the same unique value](#12-same-unique-value-inserted-twice)
13. [A trigger makes every INSERT update the same total row](#13-trigger-updates-one-total-row)
14. [INSERT ... SELECT locks the table it reads from](#14-insert-select-locks-the-source)
15. [ROLLBACK TO SAVEPOINT undoes the change but keeps the lock](#15-rollback-to-savepoint-keeps-the-lock)
16. [ALTER TABLE waits for an open transaction that only read the table](#16-alter-table-waits-for-a-reader)
17. [LOCK TABLES is held, for example by a backup script](#17-lock-tables-during-backup)
18. [A prepared XA transaction holds the lock with no session](#18-prepared-xa-transaction-without-a-session)

## 1. Another session updated the row and has not committed
<a id="1-uncommitted-update"></a>

Session A ran START TRANSACTION and updated item 1 without committing. Session B's UPDATE on the same row waited, and after 5 seconds it failed with ERROR 1205.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1205 · Another session updated the row and has not committed
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock (item_id INT PRIMARY KEY, qty INT);
INSERT INTO stock VALUES (1, 100), (2, 50);

-- [2] Reproduce · expect ERROR 1205 · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
START TRANSACTION;
UPDATE stock SET qty = qty - 1 WHERE item_id = 1;
-- Session B · run as lab_a
SET innodb_lock_wait_timeout = 5;
-- Session B · run as lab_a · waits (lock / still running)
UPDATE stock SET qty = qty - 2 WHERE item_id = 1;
-- Session C · Check · run as root
SELECT waiting_pid, waiting_query, blocking_pid, blocking_query, sql_kill_blocking_connection
FROM sys.innodb_lock_waits\G

-- [3] After the fix · expect no error · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
START TRANSACTION;
UPDATE stock SET qty = qty - 1 WHERE item_id = 1;
-- Session B · run as lab_a
SET innodb_lock_wait_timeout = 5;
-- Session B · run as lab_a · waits (lock / still running)
UPDATE stock SET qty = qty - 2 WHERE item_id = 1;
-- Session A · Fix · run as lab_a
COMMIT;
-- Session C · Check · run as lab_a
SELECT item_id, qty FROM stock;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[B] Query OK, 0 rows affected (0.00 sec)
[C] *************************** 1. row ***************************
                 waiting_pid: 484
               waiting_query: UPDATE stock SET qty = qty - 2 WHERE item_id = 1
                blocking_pid: 483
              blocking_query: NULL
sql_kill_blocking_connection: KILL 483
1 row in set (0.00 sec)
[B] ERROR 1205 (HY000): Lock wait timeout exceeded; try restarting transaction
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[B] Query OK, 0 rows affected (0.00 sec)
[A] Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 1 row affected (2.31 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[C] +---------+------+
| item_id | qty  |
+---------+------+
|       1 |   97 |
|       2 |   50 |
+---------+------+
2 rows in set (0.00 sec)
```

## 2. autocommit is off, so a single UPDATE stays uncommitted
<a id="2-autocommit-off"></a>

Session A never typed START TRANSACTION. It had SET autocommit = 0, updated item 1 and even read back the new price 1100, so the change looked saved. It was not committed, and session B's UPDATE on item 1 failed with ERROR 1205.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1205 · autocommit is off, so a single UPDATE stays uncommitted
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE prices (item_id INT PRIMARY KEY, price INT);
INSERT INTO prices VALUES (1, 1000), (2, 2000);

-- [2] Reproduce · expect ERROR 1205 · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
SET autocommit = 0;
UPDATE prices SET price = 1100 WHERE item_id = 1;
SELECT price FROM prices WHERE item_id = 1;
-- Session B · run as lab_a
SET innodb_lock_wait_timeout = 3;
-- Session B · run as lab_a · waits (lock / still running)
UPDATE prices SET price = 1200 WHERE item_id = 1;
-- Session C · Check · run as root
SELECT p.id, p.command, t.trx_state, t.trx_rows_modified, v.variable_value AS autocommit
FROM information_schema.innodb_trx t
JOIN information_schema.processlist p ON p.id = t.trx_mysql_thread_id
JOIN performance_schema.threads th ON th.processlist_id = p.id
JOIN performance_schema.variables_by_thread v ON v.thread_id = th.thread_id AND v.variable_name = 'autocommit'
ORDER BY t.trx_rows_modified DESC;

-- [3] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · Fix · run as lab_a
SET autocommit = 1;
-- Session A · run as lab_a
UPDATE prices SET price = 1100 WHERE item_id = 1;
-- Session B · run as lab_a
SET innodb_lock_wait_timeout = 3;
-- Session B · run as lab_a
UPDATE prices SET price = 1200 WHERE item_id = 1;
-- Session B · Check · run as lab_a
SELECT price FROM prices WHERE item_id = 1;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+-------+
| price |
+-------+
|  1100 |
+-------+
1 row in set (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)
[C] +-----+---------+-----------+-------------------+------------+
| id  | command | trx_state | trx_rows_modified | autocommit |
+-----+---------+-----------+-------------------+------------+
| 507 | Sleep   | RUNNING   |                 1 | OFF        |
| 508 | Query   | LOCK WAIT |                 0 | ON         |
+-----+---------+-----------+-------------------+------------+
2 rows in set, 1 warning (0.00 sec)
[B] ERROR 1205 (HY000): Lock wait timeout exceeded; try restarting transaction
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)
[A] Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[B] Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[B] +-------+
| price |
+-------+
|  1200 |
+-------+
1 row in set (0.00 sec)
```

## 3. The WHERE column has no index, so UPDATE locks rows it does not change
<a id="3-no-index-where"></a>

orders.customer has no index. Session A updated customer = 'kim' (not committed) and session B updated customer = 'lee', a different row. B still waited and got ERROR 1205.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1205 · The WHERE column has no index, so UPDATE locks rows it does not change
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (order_id INT PRIMARY KEY, customer VARCHAR(20), status VARCHAR(10));
INSERT INTO orders VALUES (1, 'kim', 'NEW'), (2, 'lee', 'NEW'), (3, 'park', 'NEW');

-- [2] Reproduce · expect ERROR 1205 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
START TRANSACTION;
UPDATE orders SET status = 'PAID' WHERE customer = 'kim';
-- Session B · run as lab_a
SET innodb_lock_wait_timeout = 5;
-- Session B · run as lab_a · waits (lock / still running)
UPDATE orders SET status = 'PAID' WHERE customer = 'lee';

-- [3] Check the cause · run as lab_a
EXPLAIN UPDATE orders SET status = 'PAID' WHERE customer = 'lee'\G

-- [4] Fix · run as lab_a
CREATE INDEX orders_customer_ix ON orders (customer);

-- [5] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
START TRANSACTION;
UPDATE orders SET status = 'PAID' WHERE customer = 'kim';
-- Session B · run as lab_a
SET innodb_lock_wait_timeout = 5;
-- Session B · run as lab_a
UPDATE orders SET status = 'PAID' WHERE customer = 'lee';
-- Session A · run as lab_a
COMMIT;
-- Session B · run as lab_a
COMMIT;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[B] Query OK, 0 rows affected (0.00 sec)
[B] ERROR 1205 (HY000): Lock wait timeout exceeded; try restarting transaction
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[B] Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[A] Query OK, 0 rows affected (0.01 sec)
[B] Query OK, 0 rows affected (0.00 sec)
```

## 4. A VARCHAR column is compared with a number, so its index is not used
<a id="4-number-compared-with-varchar"></a>

tracking_no is VARCHAR and has a unique index, but session A wrote tracking_no = 5001 without quotes. That locked parcel 5003 too, and session B's UPDATE for '5003' failed with ERROR 1205.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1205 · A VARCHAR column is compared with a number, so its index is not used
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE parcels (id INT PRIMARY KEY, tracking_no VARCHAR(20) NOT NULL, status VARCHAR(10), UNIQUE KEY parcels_tracking_uk (tracking_no));
INSERT INTO parcels VALUES (1, '5001', 'READY'), (2, '5002', 'READY'), (3, '5003', 'READY');

-- [2] Reproduce · expect ERROR 1205 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
START TRANSACTION;
UPDATE parcels SET status = 'SENT' WHERE tracking_no = 5001;
-- Session B · run as lab_a
SET innodb_lock_wait_timeout = 3;
-- Session B · run as lab_a · waits (lock / still running)
UPDATE parcels SET status = 'SENT' WHERE tracking_no = '5003';

-- [3] Check the cause · run as lab_a
EXPLAIN UPDATE parcels SET status = 'SENT' WHERE tracking_no = 5001\G
EXPLAIN UPDATE parcels SET status = 'SENT' WHERE tracking_no = '5001'\G

-- [4] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · Fix · run as lab_a
START TRANSACTION;
UPDATE parcels SET status = 'SENT' WHERE tracking_no = '5001';
-- Session B · run as lab_a
SET innodb_lock_wait_timeout = 3;
-- Session B · run as lab_a
UPDATE parcels SET status = 'SENT' WHERE tracking_no = '5003';
-- Session A · run as lab_a
COMMIT;
-- Session B · Check · run as lab_a
SELECT tracking_no, status FROM parcels;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[B] Query OK, 0 rows affected (0.00 sec)
[B] ERROR 1205 (HY000): Lock wait timeout exceeded; try restarting transaction
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[B] Query OK, 0 rows affected (0.01 sec)
[B] Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[A] Query OK, 0 rows affected (0.00 sec)
[B] +-------------+--------+
| tracking_no | status |
+-------------+--------+
| 5001        | SENT   |
| 5002        | READY  |
| 5003        | SENT   |
+-------------+--------+
3 rows in set (0.00 sec)
```

## 5. SELECT ... FOR UPDATE keeps the row locked until the transaction ends
<a id="5-select-for-update"></a>

A numbering table: session A read the next invoice number with SELECT ... FOR UPDATE and did not finish its transaction. Session B ran the same FOR UPDATE query and timed out with ERROR 1205.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1205 · SELECT ... FOR UPDATE keeps the row locked until the transaction ends
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE seq_no (name VARCHAR(20) PRIMARY KEY, next_no INT);
INSERT INTO seq_no VALUES ('INVOICE', 1);

-- [2] Reproduce · expect ERROR 1205 · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
START TRANSACTION;
SELECT next_no FROM seq_no WHERE name = 'INVOICE' FOR UPDATE;
-- Session B · run as lab_a
SET innodb_lock_wait_timeout = 5;
-- Session B · run as lab_a · waits (lock / still running)
START TRANSACTION;
SELECT next_no FROM seq_no WHERE name = 'INVOICE' FOR UPDATE;
-- Session C · Check · run as root
SELECT waiting_query, locked_table_name, locked_index, blocking_trx_age, blocking_query
FROM sys.innodb_lock_waits\G

-- [3] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
START TRANSACTION;
SELECT next_no FROM seq_no WHERE name = 'INVOICE' FOR UPDATE;
UPDATE seq_no SET next_no = next_no + 1 WHERE name = 'INVOICE';
-- Session B · run as lab_a
SET innodb_lock_wait_timeout = 5;
-- Session B · run as lab_a · waits (lock / still running)
START TRANSACTION;
SELECT next_no FROM seq_no WHERE name = 'INVOICE' FOR UPDATE;
-- Session A · Fix · run as lab_a
COMMIT;
-- Session B · run as lab_a
COMMIT;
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
[C] *************************** 1. row ***************************
    waiting_query: SELECT next_no FROM seq_no WHERE name = 'INVOICE' FOR UPDATE
locked_table_name: seq_no
     locked_index: PRIMARY
 blocking_trx_age: 00:00:03
   blocking_query: NULL
1 row in set (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)

ERROR 1205 (HY000): Lock wait timeout exceeded; try restarting transaction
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

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[B] Query OK, 0 rows affected (0.00 sec)
[A] Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)

+---------+
| next_no |
+---------+
|       2 |
+---------+
1 row in set (2.30 sec)
[B] Query OK, 0 rows affected (0.00 sec)
```

## 6. A batch updates the whole table in one transaction
<a id="6-batch-in-one-transaction"></a>

Session A raised the price of all 3,000 goods with one UPDATE and had not committed. Session B wanted to change only item 2500 and failed with ERROR 1205.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1205 · A batch updates the whole table in one transaction
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE goods (id INT PRIMARY KEY, price INT);
SET SESSION cte_max_recursion_depth = 5000;
INSERT INTO goods WITH RECURSIVE n (i) AS (SELECT 1 UNION ALL SELECT i + 1 FROM n WHERE i < 3000) SELECT i, 1000 FROM n;

-- [2] Reproduce · expect ERROR 1205 · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
START TRANSACTION;
UPDATE goods SET price = price * 1.1;
-- Session B · run as lab_a
SET innodb_lock_wait_timeout = 3;
-- Session B · run as lab_a · waits (lock / still running)
UPDATE goods SET price = 900 WHERE id = 2500;
-- Session C · Check · run as root
SELECT trx_mysql_thread_id, trx_state, trx_rows_locked, trx_rows_modified
FROM information_schema.innodb_trx ORDER BY trx_rows_modified DESC;

-- [3] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · Fix · run as lab_a
START TRANSACTION;
UPDATE goods SET price = price * 1.1 WHERE id BETWEEN 1 AND 1000;
-- Session B · run as lab_a
SET innodb_lock_wait_timeout = 3;
-- Session B · run as lab_a
UPDATE goods SET price = 900 WHERE id = 2500;
-- Session A · Fix · run as lab_a
COMMIT;
START TRANSACTION;
UPDATE goods SET price = price * 1.1 WHERE id BETWEEN 1001 AND 2000;
COMMIT;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 3000 rows affected (0.01 sec)
Rows matched: 3000  Changed: 3000  Warnings: 0
[B] Query OK, 0 rows affected (0.00 sec)
[C] +---------------------+-----------+-----------------+-------------------+
| trx_mysql_thread_id | trx_state | trx_rows_locked | trx_rows_modified |
+---------------------+-----------+-----------------+-------------------+
|                 594 | RUNNING   |            3006 |              3000 |
|                 595 | LOCK WAIT |               1 |                 0 |
+---------------------+-----------+-----------------+-------------------+
2 rows in set (0.00 sec)
[B] ERROR 1205 (HY000): Lock wait timeout exceeded; try restarting transaction
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1000 rows affected (0.00 sec)
Rows matched: 1000  Changed: 1000  Warnings: 0
[B] Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 1000 rows affected (0.01 sec)
Rows matched: 1000  Changed: 1000  Warnings: 0

Query OK, 0 rows affected (0.00 sec)
```

## 7. The program commits after the error and saves only half
<a id="7-half-saved-after-the-timeout"></a>

Session B inserted shipment 501 and then tried to subtract 3 from stock. The stock UPDATE failed with ERROR 1205, but B ran COMMIT anyway and got Query OK.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1205 · The program commits after the error and saves only half
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE inventory (item_id INT PRIMARY KEY, qty INT);
CREATE TABLE shipments (id INT PRIMARY KEY, item_id INT, qty INT);
INSERT INTO inventory VALUES (1, 10);

-- [2] Reproduce · expect ERROR 1205 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
START TRANSACTION;
UPDATE inventory SET qty = qty - 1 WHERE item_id = 1;
-- Session B · run as lab_a
SET innodb_lock_wait_timeout = 3;
-- Session B · run as lab_a
START TRANSACTION;
REPLACE INTO shipments (id, item_id, qty) VALUES (501, 1, 3);
-- Session B · run as lab_a · waits (lock / still running)
UPDATE inventory SET qty = qty - 3 WHERE item_id = 1;
-- Session B · run as lab_a
COMMIT;

-- [3] Check the cause · run as lab_a
SELECT qty FROM inventory WHERE item_id = 1;
SELECT id, item_id, qty FROM shipments;
SHOW VARIABLES LIKE 'innodb_rollback_on_timeout';

-- [4] Fix · run as lab_a
DELETE FROM shipments WHERE id = 501;

-- [5] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
START TRANSACTION;
UPDATE inventory SET qty = qty - 1 WHERE item_id = 1;
-- Session B · run as lab_a
START TRANSACTION;
REPLACE INTO shipments (id, item_id, qty) VALUES (501, 1, 3);
-- Session B · Fix · run as lab_a
ROLLBACK;
-- Session A · run as lab_a
COMMIT;
-- Session B · Fix · run as lab_a
START TRANSACTION;
REPLACE INTO shipments (id, item_id, qty) VALUES (501, 1, 3);
UPDATE inventory SET qty = qty - 3 WHERE item_id = 1;
COMMIT;
-- Session B · Check · run as lab_a
SELECT (SELECT qty FROM inventory WHERE item_id = 1) AS qty, (SELECT SUM(qty) FROM shipments) AS shipped;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[B] Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
[B] ERROR 1205 (HY000): Lock wait timeout exceeded; try restarting transaction
[B] Query OK, 0 rows affected (0.00 sec)
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[B] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)
[A] Query OK, 0 rows affected (0.01 sec)
[B] Query OK, 0 rows affected (0.01 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

Query OK, 0 rows affected (0.00 sec)
[B] +------+---------+
| qty  | shipped |
+------+---------+
|    6 |       3 |
+------+---------+
1 row in set (0.00 sec)
```

## 8. One request uses two connections and blocks itself
<a id="8-same-request-two-connections"></a>

Connection A changed member 7's grade inside a transaction. Before committing, the same piece of work opened connection B to add points to the same member. B waited for A, and A could not commit until B returned. ERROR 1205 ended it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1205 · One request uses two connections and blocks itself
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, grade VARCHAR(10), points INT);
INSERT INTO members VALUES (7, 'SILVER', 100);

-- [2] Reproduce · expect ERROR 1205 · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
START TRANSACTION;
UPDATE members SET grade = 'GOLD' WHERE id = 7;
-- Session B · run as lab_a
SET innodb_lock_wait_timeout = 3;
-- Session B · run as lab_a · waits (lock / still running)
UPDATE members SET points = points + 50 WHERE id = 7;
-- Session C · Check · run as root
SELECT b.user AS blocking_user, b.host AS blocking_host, w.user AS waiting_user, w.host AS waiting_host
FROM sys.innodb_lock_waits l
JOIN information_schema.processlist b ON b.id = l.blocking_pid
JOIN information_schema.processlist w ON w.id = l.waiting_pid;

-- [3] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
START TRANSACTION;
UPDATE members SET grade = 'GOLD' WHERE id = 7;
-- Session A · Fix · run as lab_a
UPDATE members SET points = points + 50 WHERE id = 7;
COMMIT;
-- Session B · Check · run as lab_a
SELECT grade, points FROM members WHERE id = 7;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[B] Query OK, 0 rows affected (0.00 sec)
[C] +---------------+-----------------+--------------+-----------------+
| blocking_user | blocking_host   | waiting_user | waiting_host    |
+---------------+-----------------+--------------+-----------------+
| lab_a         | 127.0.0.1:54154 | lab_a        | 127.0.0.1:54156 |
+---------------+-----------------+--------------+-----------------+
1 row in set, 2 warnings (0.01 sec)
[B] ERROR 1205 (HY000): Lock wait timeout exceeded; try restarting transaction
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[A] Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

Query OK, 0 rows affected (0.00 sec)
[B] +-------+--------+
| grade | points |
+-------+--------+
| GOLD  |    150 |
+-------+--------+
1 row in set (0.00 sec)
```

## 9. Inserting a child row waits for the parent row (foreign key)
<a id="9-child-insert-waits-for-parent"></a>

Session A increased order_count on customer 1. Session B only inserted into sales, a different table, and still failed with ERROR 1205.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1205 · Inserting a child row waits for the parent row (foreign key)
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20), order_count INT);
CREATE TABLE sales (id INT AUTO_INCREMENT PRIMARY KEY, customer_id INT NOT NULL, amount INT, CONSTRAINT sales_customer_fk FOREIGN KEY (customer_id) REFERENCES customers (id));
INSERT INTO customers VALUES (1, 'kim', 0);

-- [2] Reproduce · expect ERROR 1205 · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
START TRANSACTION;
UPDATE customers SET order_count = order_count + 1 WHERE id = 1;
-- Session B · run as lab_a
SET innodb_lock_wait_timeout = 3;
-- Session B · run as lab_a · waits (lock / still running)
INSERT INTO sales (customer_id, amount) VALUES (1, 5000);
-- Session C · Check · run as root
SELECT waiting_query, locked_table_name, waiting_lock_mode, blocking_lock_mode
FROM sys.innodb_lock_waits\G

-- [3] Fix · run as lab_a
CREATE TABLE customer_stats (customer_id INT PRIMARY KEY, order_count INT);
INSERT INTO customer_stats SELECT id, order_count FROM customers;
ALTER TABLE customers DROP COLUMN order_count;

-- [4] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
START TRANSACTION;
UPDATE customer_stats SET order_count = order_count + 1 WHERE customer_id = 1;
-- Session B · run as lab_a
SET innodb_lock_wait_timeout = 3;
-- Session B · run as lab_a
INSERT INTO sales (customer_id, amount) VALUES (1, 5000);
-- Session A · run as lab_a
COMMIT;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[B] Query OK, 0 rows affected (0.00 sec)
[C] *************************** 1. row ***************************
     waiting_query: INSERT INTO sales (customer_id, amount) VALUES (1, 5000)
 locked_table_name: customers
 waiting_lock_mode: S,REC_NOT_GAP
blocking_lock_mode: X,REC_NOT_GAP
1 row in set (0.00 sec)
[B] ERROR 1205 (HY000): Lock wait timeout exceeded; try restarting transaction
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[B] Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 1 row affected (0.01 sec)
[A] Query OK, 0 rows affected (0.01 sec)
```

## 10. FOR UPDATE on a row that does not exist locks the gap, so INSERTs wait
<a id="10-gap-lock-empty-range"></a>

Room 101 has bookings only on Dec 1 and Dec 10. Session A checked "is Dec 5 booked?" with SELECT ... FOR UPDATE and got Empty set. No row was locked, yet when session B inserted a booking for a different day, Dec 7, it waited and failed with ERROR 1205.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1205 · FOR UPDATE on a row that does not exist locks the gap, so INSERTs wait
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE bookings (id INT AUTO_INCREMENT PRIMARY KEY, room_id INT NOT NULL, day DATE NOT NULL, KEY bookings_room_day_ix (room_id, day));
INSERT INTO bookings (room_id, day) VALUES (101, '2026-12-01'), (101, '2026-12-10');

-- [2] Reproduce · expect ERROR 1205 · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
START TRANSACTION;
SELECT id FROM bookings WHERE room_id = 101 AND day = '2026-12-05' FOR UPDATE;
-- Session B · run as lab_a
SET innodb_lock_wait_timeout = 5;
-- Session B · run as lab_a · waits (lock / still running)
START TRANSACTION;
INSERT INTO bookings (room_id, day) VALUES (101, '2026-12-07');
-- Session C · Check · run as root
SELECT object_name, index_name, lock_mode, lock_status, lock_data
FROM performance_schema.data_locks WHERE lock_type = 'RECORD'
ORDER BY lock_status, index_name, lock_data;

-- [3] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · Fix · run as lab_a
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;
-- Session A · run as lab_a
START TRANSACTION;
SELECT id FROM bookings WHERE room_id = 101 AND day = '2026-12-05' FOR UPDATE;
-- Session B · Fix · run as lab_a
SET innodb_lock_wait_timeout = 5;
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;
-- Session B · run as lab_a
START TRANSACTION;
INSERT INTO bookings (room_id, day) VALUES (101, '2026-12-07');
COMMIT;
-- Session A · run as lab_a
SELECT room_id, day FROM bookings WHERE room_id = 101 ORDER BY day;
COMMIT;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

Empty set (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)
[C] +-------------+----------------------+------------------------+-------------+-----------------+
| object_name | index_name           | lock_mode              | lock_status | lock_data       |
+-------------+----------------------+------------------------+-------------+-----------------+
| bookings    | bookings_room_day_ix | X,GAP                  | GRANTED     | 101, 1037706, 2 |
| bookings    | bookings_room_day_ix | X,GAP,INSERT_INTENTION | WAITING     | 101, 1037706, 2 |
+-------------+----------------------+------------------------+-------------+-----------------+
2 rows in set (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)

ERROR 1205 (HY000): Lock wait timeout exceeded; try restarting transaction
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)
[A] Query OK, 0 rows affected (0.00 sec)

Empty set (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
[A] +---------+------------+
| room_id | day        |
+---------+------------+
|     101 | 2026-12-01 |
|     101 | 2026-12-07 |
|     101 | 2026-12-10 |
+---------+------------+
3 rows in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 11. Queue workers all wait for the same first job
<a id="11-queue-workers-without-skip-locked"></a>

Two workers run the same query: take the first READY job with LIMIT 1 FOR UPDATE. Worker A got job 1. Jobs 2 and 3 were free, but worker B did not move on to them. It waited for job 1 and failed with ERROR 1205.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1205 · Queue workers all wait for the same first job
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE jobs (id INT PRIMARY KEY, status VARCHAR(10) NOT NULL, KEY jobs_status_ix (status));
INSERT INTO jobs VALUES (1, 'READY'), (2, 'READY'), (3, 'READY');

-- [2] Reproduce · expect ERROR 1205 · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
START TRANSACTION;
SELECT id FROM jobs WHERE status = 'READY' ORDER BY id LIMIT 1 FOR UPDATE;
-- Session B · run as lab_a
SET innodb_lock_wait_timeout = 3;
-- Session B · run as lab_a · waits (lock / still running)
START TRANSACTION;
SELECT id FROM jobs WHERE status = 'READY' ORDER BY id LIMIT 1 FOR UPDATE;
-- Session C · Check · run as root
SELECT object_name, index_name, lock_mode, lock_status, lock_data
FROM performance_schema.data_locks WHERE lock_type = 'RECORD'
ORDER BY lock_status, index_name, lock_data;

-- [3] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · Fix · run as lab_a
START TRANSACTION;
SELECT id FROM jobs WHERE status = 'READY' ORDER BY id LIMIT 1 FOR UPDATE SKIP LOCKED;
-- Session B · run as lab_a
SET innodb_lock_wait_timeout = 3;
-- Session B · Fix · run as lab_a
START TRANSACTION;
SELECT id FROM jobs WHERE status = 'READY' ORDER BY id LIMIT 1 FOR UPDATE SKIP LOCKED;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

+----+
| id |
+----+
|  1 |
+----+
1 row in set (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)
[C] +-------------+----------------+---------------+-------------+------------+
| object_name | index_name     | lock_mode     | lock_status | lock_data  |
+-------------+----------------+---------------+-------------+------------+
| jobs        | jobs_status_ix | X             | GRANTED     | 'READY', 1 |
| jobs        | PRIMARY        | X,REC_NOT_GAP | GRANTED     | 1          |
| jobs        | jobs_status_ix | X             | WAITING     | 'READY', 1 |
+-------------+----------------+---------------+-------------+------------+
3 rows in set (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)

ERROR 1205 (HY000): Lock wait timeout exceeded; try restarting transaction
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

+----+
| id |
+----+
|  1 |
+----+
1 row in set (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)

+----+
| id |
+----+
|  2 |
+----+
1 row in set (0.00 sec)
```

## 12. Two sessions insert the same unique value
<a id="12-same-unique-value-inserted-twice"></a>

Session A inserted coupon NEWYEAR and did not commit. Session B inserted the same code. MySQL could not yet say whether it was a duplicate, because A might roll back, so B waited and failed with ERROR 1205.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1205 · Two sessions insert the same unique value
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE coupons (id INT AUTO_INCREMENT PRIMARY KEY, code VARCHAR(20) NOT NULL, used INT NOT NULL, UNIQUE KEY coupons_code_uk (code));

-- [2] Reproduce · expect ERROR 1205 · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
START TRANSACTION;
INSERT INTO coupons (code, used) VALUES ('NEWYEAR', 1);
-- Session B · run as lab_a
SET innodb_lock_wait_timeout = 3;
-- Session B · run as lab_a · waits (lock / still running)
INSERT INTO coupons (code, used) VALUES ('NEWYEAR', 1);
-- Session C · Check · run as root
SELECT object_name, index_name, lock_mode, lock_status, lock_data
FROM performance_schema.data_locks WHERE lock_type = 'RECORD'
ORDER BY lock_status, index_name, lock_data;

-- [3] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
START TRANSACTION;
INSERT INTO coupons (code, used) VALUES ('NEWYEAR', 1)
  ON DUPLICATE KEY UPDATE used = used + 1;
-- Session B · run as lab_a
SET innodb_lock_wait_timeout = 3;
-- Session B · run as lab_a · waits (lock / still running)
INSERT INTO coupons (code, used) VALUES ('NEWYEAR', 1)
  ON DUPLICATE KEY UPDATE used = used + 1;
-- Session A · Fix · run as lab_a
COMMIT;
-- Session B · Check · run as lab_a
SELECT code, used FROM coupons;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.01 sec)
[B] Query OK, 0 rows affected (0.00 sec)
[C] +-------------+-----------------+---------------+-------------+--------------+
| object_name | index_name      | lock_mode     | lock_status | lock_data    |
+-------------+-----------------+---------------+-------------+--------------+
| coupons     | coupons_code_uk | X,REC_NOT_GAP | GRANTED     | 'NEWYEAR', 1 |
| coupons     | coupons_code_uk | S             | WAITING     | 'NEWYEAR', 1 |
+-------------+-----------------+---------------+-------------+--------------+
2 rows in set (0.00 sec)
[B] ERROR 1205 (HY000): Lock wait timeout exceeded; try restarting transaction
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)
[A] Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 2 rows affected (1.31 sec)
[B] +---------+------+
| code    | used |
+---------+------+
| NEWYEAR |    2 |
+---------+------+
1 row in set (0.00 sec)
```

## 13. A trigger makes every INSERT update the same total row
<a id="13-trigger-updates-one-total-row"></a>

Two sessions inserted different receipts, which should not conflict. But a trigger adds each amount to one row in daily_total, so the second INSERT waited for the first and failed with ERROR 1205.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1205 · A trigger makes every INSERT update the same total row
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE receipts (id INT AUTO_INCREMENT PRIMARY KEY, day DATE, amount INT);
CREATE TABLE daily_total (day DATE PRIMARY KEY, total INT);
INSERT INTO daily_total VALUES ('2027-01-02', 0);

-- [2] Setup · run as root
CREATE TRIGGER lab_a.receipts_ai AFTER INSERT ON lab_a.receipts FOR EACH ROW
  UPDATE lab_a.daily_total SET total = total + NEW.amount WHERE day = NEW.day;

-- [3] Reproduce · expect ERROR 1205 · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
START TRANSACTION;
INSERT INTO receipts (day, amount) VALUES ('2027-01-02', 3000);
-- Session B · run as lab_a
SET innodb_lock_wait_timeout = 3;
-- Session B · run as lab_a · waits (lock / still running)
INSERT INTO receipts (day, amount) VALUES ('2027-01-02', 7000);
-- Session C · Check · run as root
SELECT waiting_query, locked_table_name, locked_index FROM sys.innodb_lock_waits\G

-- [4] Check the cause · run as root
SELECT trigger_name, event_object_table, action_statement
FROM information_schema.triggers WHERE trigger_schema = 'lab_a'\G

-- [5] Fix · run as root
DROP TRIGGER lab_a.receipts_ai;
DROP TABLE lab_a.daily_total;
CREATE INDEX receipts_day_ix ON lab_a.receipts (day);
CREATE VIEW lab_a.daily_total AS SELECT day, SUM(amount) AS total FROM lab_a.receipts GROUP BY day;

-- [6] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
START TRANSACTION;
INSERT INTO receipts (day, amount) VALUES ('2027-01-02', 3000);
-- Session B · run as lab_a
SET innodb_lock_wait_timeout = 3;
-- Session B · run as lab_a
INSERT INTO receipts (day, amount) VALUES ('2027-01-02', 7000);
-- Session A · run as lab_a
COMMIT;
-- Session B · Check · run as lab_a
SELECT day, total FROM daily_total;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)
[C] *************************** 1. row ***************************
    waiting_query: UPDATE lab_a.daily_total SET t ... NEW.amount WHERE day = NEW.day
locked_table_name: daily_total
     locked_index: PRIMARY
1 row in set (0.00 sec)
[B] ERROR 1205 (HY000): Lock wait timeout exceeded; try restarting transaction
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 1 row affected (0.00 sec)
[A] Query OK, 0 rows affected (0.01 sec)
[B] +------------+-------+
| day        | total |
+------------+-------+
| 2027-01-02 | 10000 |
+------------+-------+
1 row in set (0.00 sec)
```

## 14. INSERT ... SELECT locks the table it reads from
<a id="14-insert-select-locks-the-source"></a>

Session A only copied ledger into ledger_copy. A plain SELECT would not block anyone, but session B's UPDATE on ledger failed with ERROR 1205.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1205 · INSERT ... SELECT locks the table it reads from
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE ledger (id INT PRIMARY KEY, amount INT);
INSERT INTO ledger VALUES (1, 100), (2, 200), (3, 300);
CREATE TABLE ledger_copy LIKE ledger;

-- [2] Reproduce · expect ERROR 1205 · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
START TRANSACTION;
INSERT INTO ledger_copy SELECT id, amount FROM ledger;
-- Session B · run as lab_a
SET innodb_lock_wait_timeout = 3;
-- Session B · run as lab_a · waits (lock / still running)
UPDATE ledger SET amount = 250 WHERE id = 2;
-- Session C · Check · run as root
SELECT object_name, index_name, lock_mode, lock_status, lock_data
FROM performance_schema.data_locks WHERE lock_type = 'RECORD'
ORDER BY lock_status, index_name, lock_data;

-- [3] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · Fix · run as lab_a
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;
-- Session A · run as lab_a
START TRANSACTION;
INSERT INTO ledger_copy SELECT id, amount FROM ledger;
-- Session B · run as lab_a
SET innodb_lock_wait_timeout = 3;
-- Session B · run as lab_a
UPDATE ledger SET amount = 250 WHERE id = 2;
-- Session A · run as lab_a
COMMIT;
SELECT id, amount FROM ledger_copy;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 3 rows affected (0.01 sec)
Records: 3  Duplicates: 0  Warnings: 0
[B] Query OK, 0 rows affected (0.00 sec)
[C] +-------------+------------+---------------+-------------+------------------------+
| object_name | index_name | lock_mode     | lock_status | lock_data              |
+-------------+------------+---------------+-------------+------------------------+
| ledger      | PRIMARY    | S             | GRANTED     | 1                      |
| ledger      | PRIMARY    | S             | GRANTED     | 2                      |
| ledger      | PRIMARY    | S             | GRANTED     | 3                      |
| ledger      | PRIMARY    | S             | GRANTED     | supremum pseudo-record |
| ledger      | PRIMARY    | X,REC_NOT_GAP | WAITING     | 2                      |
+-------------+------------+---------------+-------------+------------------------+
5 rows in set (0.00 sec)
[B] ERROR 1205 (HY000): Lock wait timeout exceeded; try restarting transaction
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 3 rows affected (0.00 sec)
Records: 3  Duplicates: 0  Warnings: 0
[B] Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[A] Query OK, 0 rows affected (0.00 sec)

+----+--------+
| id | amount |
+----+--------+
|  1 |    100 |
|  2 |    200 |
|  3 |    300 |
+----+--------+
3 rows in set (0.01 sec)
```

## 15. ROLLBACK TO SAVEPOINT undoes the change but keeps the lock
<a id="15-rollback-to-savepoint-keeps-the-lock"></a>

Session A took seat 12, set a savepoint, took seat 11, and then gave seat 11 back with ROLLBACK TO SAVEPOINT. The change was gone, yet session B could not take seat 11 and failed with ERROR 1205.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1205 · ROLLBACK TO SAVEPOINT undoes the change but keeps the lock
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE seats (seat_no INT PRIMARY KEY, holder VARCHAR(20));
INSERT INTO seats VALUES (11, NULL), (12, NULL);

-- [2] Reproduce · expect ERROR 1205 · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
START TRANSACTION;
UPDATE seats SET holder = 'kim' WHERE seat_no = 12;
SAVEPOINT second_seat;
UPDATE seats SET holder = 'kim' WHERE seat_no = 11;
ROLLBACK TO SAVEPOINT second_seat;
-- Session B · run as lab_a
SET innodb_lock_wait_timeout = 3;
-- Session B · run as lab_a · waits (lock / still running)
UPDATE seats SET holder = 'lee' WHERE seat_no = 11;
-- Session C · Check · run as root
SELECT trx_mysql_thread_id, trx_state, trx_rows_locked, trx_rows_modified
FROM information_schema.innodb_trx ORDER BY trx_started;

-- [3] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
START TRANSACTION;
UPDATE seats SET holder = 'kim' WHERE seat_no = 12;
SAVEPOINT second_seat;
UPDATE seats SET holder = 'kim' WHERE seat_no = 11;
-- Session A · Fix · run as lab_a
ROLLBACK;
-- Session B · run as lab_a
SET innodb_lock_wait_timeout = 3;
-- Session B · run as lab_a
UPDATE seats SET holder = 'lee' WHERE seat_no = 11;
-- Session B · Check · run as lab_a
SELECT seat_no, holder FROM seats;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)
[C] +---------------------+-----------+-----------------+-------------------+
| trx_mysql_thread_id | trx_state | trx_rows_locked | trx_rows_modified |
+---------------------+-----------+-----------------+-------------------+
|                 803 | RUNNING   |               2 |                 1 |
|                 804 | LOCK WAIT |               1 |                 0 |
+---------------------+-----------+-----------------+-------------------+
2 rows in set (0.00 sec)
[B] ERROR 1205 (HY000): Lock wait timeout exceeded; try restarting transaction
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[A] Query OK, 0 rows affected (0.01 sec)
[B] Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[B] +---------+--------+
| seat_no | holder |
+---------+--------+
|      11 | lee    |
|      12 | NULL   |
+---------+--------+
2 rows in set (0.00 sec)
```

## 16. ALTER TABLE waits for an open transaction that only read the table
<a id="16-alter-table-waits-for-a-reader"></a>

Session A ran a plain SELECT on contracts inside a transaction and left it open. Session B's ALTER TABLE ... ADD COLUMN failed with the same ERROR 1205, although no row was locked.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1205 · ALTER TABLE waits for an open transaction that only read the table
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE contracts (id INT PRIMARY KEY, title VARCHAR(50));
INSERT INTO contracts VALUES (1, 'lease');

-- [2] Reproduce · expect ERROR 1205 · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
START TRANSACTION;
SELECT id, title FROM contracts;
-- Session B · run as lab_a
SET lock_wait_timeout = 3;
-- Session B · run as lab_a · waits (lock / still running)
ALTER TABLE contracts ADD COLUMN signed_on DATE;
-- Session C · Check · run as root
SELECT COUNT(*) AS row_lock_waits FROM sys.innodb_lock_waits;
SELECT waiting_query, waiting_lock_type, blocking_pid, blocking_lock_type, sql_kill_blocking_connection
FROM sys.schema_table_lock_waits WHERE waiting_pid <> blocking_pid\G

-- [3] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
START TRANSACTION;
SELECT id, title FROM contracts;
-- Session B · run as lab_a
SET lock_wait_timeout = 3;
-- Session B · run as lab_a · waits (lock / still running)
ALTER TABLE contracts ADD COLUMN signed_on DATE;
-- Session A · Fix · run as lab_a
COMMIT;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

+----+-------+
| id | title |
+----+-------+
|  1 | lease |
+----+-------+
1 row in set (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)
[C] +----------------+
| row_lock_waits |
+----------------+
|              0 |
+----------------+
1 row in set (0.00 sec)

*************************** 1. row ***************************
               waiting_query: ALTER TABLE contracts ADD COLUMN signed_on DATE
           waiting_lock_type: EXCLUSIVE
                blocking_pid: 826
          blocking_lock_type: SHARED_READ
sql_kill_blocking_connection: KILL 826
1 row in set (0.00 sec)
[B] ERROR 1205 (HY000): Lock wait timeout exceeded; try restarting transaction
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

+----+-------+
| id | title |
+----+-------+
|  1 | lease |
+----+-------+
1 row in set (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)
[A] Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 0 rows affected (1.31 sec)
Records: 0  Duplicates: 0  Warnings: 0
```

## 17. LOCK TABLES is held, for example by a backup script
<a id="17-lock-tables-during-backup"></a>

Session A ran LOCK TABLES notices READ and was still reading. Reads by others are allowed, but session B's UPDATE waited and failed with ERROR 1205.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1205 · LOCK TABLES is held, for example by a backup script
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE notices (id INT PRIMARY KEY, title VARCHAR(50));
INSERT INTO notices VALUES (1, 'holiday');

-- [2] Reproduce · expect ERROR 1205 · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
LOCK TABLES notices READ;
SELECT COUNT(*) FROM notices;
-- Session B · run as lab_a
SET lock_wait_timeout = 3;
-- Session B · run as lab_a · waits (lock / still running)
UPDATE notices SET title = 'new year' WHERE id = 1;
-- Session C · Check · run as root
SELECT p.id, p.state, p.info FROM information_schema.processlist p WHERE p.state LIKE 'Waiting for%';
SELECT object_name, lock_type, lock_duration, lock_status
FROM performance_schema.metadata_locks WHERE object_schema = 'lab_a';

-- [3] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · Fix · run as lab_a
SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ;
START TRANSACTION WITH CONSISTENT SNAPSHOT;
SELECT COUNT(*) FROM notices;
-- Session B · run as lab_a
SET lock_wait_timeout = 3;
-- Session B · run as lab_a
UPDATE notices SET title = 'new year' WHERE id = 1;
-- Session A · Check · run as lab_a
SELECT title FROM notices;
COMMIT;
SELECT title FROM notices;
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
[B] Query OK, 0 rows affected (0.00 sec)
[C] +-----+---------------------------------+----------------------------------------------------+
| id  | state                           | info                                               |
+-----+---------------------------------+----------------------------------------------------+
| 850 | Waiting for table metadata lock | UPDATE notices SET title = 'new year' WHERE id = 1 |
+-----+---------------------------------+----------------------------------------------------+
1 row in set, 1 warning (0.00 sec)

+-------------+------------------+---------------+-------------+
| object_name | lock_type        | lock_duration | lock_status |
+-------------+------------------+---------------+-------------+
| notices     | SHARED_READ_ONLY | TRANSACTION   | GRANTED     |
| notices     | SHARED_WRITE     | TRANSACTION   | PENDING     |
+-------------+------------------+---------------+-------------+
2 rows in set (0.00 sec)
[B] ERROR 1205 (HY000): Lock wait timeout exceeded; try restarting transaction
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+----------+
| COUNT(*) |
+----------+
|        1 |
+----------+
1 row in set (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[A] +---------+
| title   |
+---------+
| holiday |
+---------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+----------+
| title    |
+----------+
| new year |
+----------+
1 row in set (0.00 sec)
```

## 18. A prepared XA transaction holds the lock with no session
<a id="18-prepared-xa-transaction-without-a-session"></a>

Account 1 was locked, but there was no connection to kill. A distributed transaction had reached XA PREPARE and its client had gone away without XA COMMIT or XA ROLLBACK. The lock stayed, and every UPDATE on the account failed with ERROR 1205.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1205 · A prepared XA transaction holds the lock with no session
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE accounts (id INT PRIMARY KEY, balance INT);
INSERT INTO accounts VALUES (1, 1000);

-- [2] Setup · run as lab_a
XA START 'transfer-77';
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
XA END 'transfer-77';
XA PREPARE 'transfer-77';

-- [3] Reproduce · run as lab_a · expect ERROR 1205
SET innodb_lock_wait_timeout = 3;
UPDATE accounts SET balance = balance + 50 WHERE id = 1;

-- [4] Check the cause · run as root
SELECT trx_mysql_thread_id, trx_state, trx_rows_locked, trx_rows_modified
FROM information_schema.innodb_trx;
XA RECOVER;

-- [5] Fix · run as root
XA ROLLBACK 'transfer-77';

-- [6] After the fix · run as lab_a · expect no error
SET innodb_lock_wait_timeout = 3;
UPDATE accounts SET balance = balance + 50 WHERE id = 1;
SELECT balance FROM accounts WHERE id = 1;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1205 (HY000): Lock wait timeout exceeded; try restarting transaction
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+---------+
| balance |
+---------+
|    1050 |
+---------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1205](https://errorfixlab.96ssg.com/en/mysql-1205/). Outputs are copied from the verification run, not written by hand.
