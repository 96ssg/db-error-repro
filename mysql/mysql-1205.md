# MySQL ERROR 1205 (HY000): Lock wait timeout exceeded; try restarting transaction

Another transaction holds a lock on the row you need and did not finish within innodb_lock_wait_timeout.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1205/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1205/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1205/)

## Causes

1. [Another session updated the row and has not committed](#1-uncommitted-update)
2. [The WHERE column has no index, so UPDATE locks rows it does not change](#2-no-index-where)
3. [SELECT ... FOR UPDATE keeps the row locked until the transaction ends](#3-select-for-update)
4. [FOR UPDATE on a row that does not exist locks the gap, so INSERTs wait](#4-gap-lock-empty-range)

## 1. Another session updated the row and has not committed
<a id="1-uncommitted-update"></a>

Session A ran START TRANSACTION and updated item 1 without committing. Session B's UPDATE on the same row waited, and after 5 seconds it failed with ERROR 1205.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1205 · Another session updated the row and has not committed
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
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

Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[B] Query OK, 0 rows affected (0.00 sec)
[C] *************************** 1. row ***************************
                 waiting_pid: 15
               waiting_query: UPDATE stock SET qty = qty - 2 WHERE item_id = 1
                blocking_pid: 14
              blocking_query: NULL
sql_kill_blocking_connection: KILL 14
1 row in set (0.01 sec)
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

## 2. The WHERE column has no index, so UPDATE locks rows it does not change
<a id="2-no-index-where"></a>

orders.customer has no index. Session A updated customer = 'kim' (not committed) and session B updated customer = 'lee', a different row. B still waited and got ERROR 1205.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1205 · The WHERE column has no index, so UPDATE locks rows it does not change
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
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

-- [3] Fix · run as lab_a
CREATE INDEX orders_customer_ix ON orders (customer);

-- [4] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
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

Query OK, 1 row affected (0.01 sec)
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
[B] Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[A] Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)
```

## 3. SELECT ... FOR UPDATE keeps the row locked until the transaction ends
<a id="3-select-for-update"></a>

A numbering table: session A read the next invoice number with SELECT ... FOR UPDATE and did not finish its transaction. Session B ran the same FOR UPDATE query and timed out with ERROR 1205.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1205 · SELECT ... FOR UPDATE keeps the row locked until the transaction ends
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE seq_no (name VARCHAR(20) PRIMARY KEY, next_no INT);
INSERT INTO seq_no VALUES ('INVOICE', 1);

-- [2] Reproduce · expect ERROR 1205 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
START TRANSACTION;
SELECT next_no FROM seq_no WHERE name = 'INVOICE' FOR UPDATE;
-- Session B · run as lab_a
SET innodb_lock_wait_timeout = 5;
-- Session B · run as lab_a · waits (lock / still running)
START TRANSACTION;
SELECT next_no FROM seq_no WHERE name = 'INVOICE' FOR UPDATE;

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
[A] Query OK, 0 rows affected (0.01 sec)

+---------+
| next_no |
+---------+
|       1 |
+---------+
1 row in set (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)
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

## 4. FOR UPDATE on a row that does not exist locks the gap, so INSERTs wait
<a id="4-gap-lock-empty-range"></a>

Room 101 has bookings only on Dec 1 and Dec 10. Session A checked "is Dec 5 booked?" with SELECT ... FOR UPDATE and got Empty set. No row was locked, yet when session B inserted a booking for a different day, Dec 7, it waited and failed with ERROR 1205.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1205 · FOR UPDATE on a row that does not exist locks the gap, so INSERTs wait
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE bookings (id INT AUTO_INCREMENT PRIMARY KEY, room_id INT NOT NULL, day DATE NOT NULL, KEY bookings_room_day_ix (room_id, day));
INSERT INTO bookings (room_id, day) VALUES (101, '2026-12-01'), (101, '2026-12-10');

-- [2] Reproduce · expect ERROR 1205 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
START TRANSACTION;
SELECT id FROM bookings WHERE room_id = 101 AND day = '2026-12-05' FOR UPDATE;
-- Session B · run as lab_a
SET innodb_lock_wait_timeout = 5;
-- Session B · run as lab_a · waits (lock / still running)
START TRANSACTION;
INSERT INTO bookings (room_id, day) VALUES (101, '2026-12-07');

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

Query OK, 0 rows affected (0.01 sec)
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

---
Source: [ErrorFixLab — 1205](https://errorfixlab.96ssg.com/en/mysql-1205/). Outputs are copied from the verification run, not written by hand.
