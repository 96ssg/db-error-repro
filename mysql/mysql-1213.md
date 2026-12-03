# MySQL ERROR 1213 (40001): Deadlock found when trying to get lock; try restarting transaction

Two transactions were each waiting for a lock the other held, so InnoDB rolled one of them back.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1213/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1213/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1213/)

## Causes

1. [Two sessions update the same rows in opposite order](#1-opposite-order)
2. [Two sessions read with LOCK IN SHARE MODE, then both UPDATE](#2-shared-then-update)

## 1. Two sessions update the same rows in opposite order
<a id="1-opposite-order"></a>

A money transfer: session A updated account 1 then account 2, session B updated account 2 then account 1. A's second UPDATE waited for B; when B's second UPDATE asked for account 1, B got ERROR 1213 at once and A's UPDATE completed (2.30 sec including the wait).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1213 · Two sessions update the same rows in opposite order
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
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
| lock_deadlocks |     9 | enabled |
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
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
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

---
Source: [ErrorFixLab — 1213](https://errorfixlab.96ssg.com/en/mysql-1213/). Outputs are copied from the verification run, not written by hand.
