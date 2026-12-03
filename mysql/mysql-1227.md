# MySQL ERROR 1227 (42000): Access denied; you need (at least one of) the SUPER or SET_ANY_DEFINER privilege(s) for this operation

A normal account tried something only an admin may do: set another user as DEFINER, or change a global variable.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1227/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1227/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1227/)

## Causes

1. [Importing a view with DEFINER set to another user](#1-dump-view-definer)
2. [Creating a procedure with DEFINER set to another user](#2-dump-procedure-definer)
3. [SET GLOBAL from a normal account](#3-set-global-variable)

## 1. Importing a view with DEFINER set to another user
<a id="1-dump-view-definer"></a>

Views in a dump from another server usually come as CREATE ALGORITHM=UNDEFINED DEFINER=admin@% SQL SECURITY DEFINER VIEW …. Running that as lab_a failed with ERROR 1227 and SUPER or SET_ANY_DEFINER, because lab_a is not admin.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1227 · Importing a view with DEFINER set to another user
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT);
INSERT INTO orders VALUES (1, 1000), (2, 2500);

-- [2] Reproduce · run as lab_a · expect ERROR 1227
CREATE ALGORITHM=UNDEFINED DEFINER=`admin`@`%` SQL SECURITY DEFINER VIEW v_order_total AS
SELECT SUM(amount) AS total FROM orders;

-- [3] Check · run as lab_a
SELECT CURRENT_USER();

-- [4] After the fix · run as lab_a · expect no error
CREATE ALGORITHM=UNDEFINED SQL SECURITY DEFINER VIEW v_order_total AS
SELECT SUM(amount) AS total FROM orders;
SELECT TABLE_NAME, DEFINER FROM information_schema.VIEWS WHERE TABLE_SCHEMA = DATABASE();
SELECT * FROM v_order_total;
```

Actual error output:

```
ERROR 1227 (42000): Access denied; you need (at least one of) the SUPER or SET_ANY_DEFINER privilege(s) for this operation
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+---------------+---------+
| TABLE_NAME    | DEFINER |
+---------------+---------+
| v_order_total | lab_a@% |
+---------------+---------+
1 row in set (0.00 sec)

+-------+
| total |
+-------+
|  3500 |
+-------+
1 row in set (0.00 sec)
```

## 2. Creating a procedure with DEFINER set to another user
<a id="2-dump-procedure-definer"></a>

Stored procedures are checked the same way. CREATE DEFINER=admin@% PROCEDURE order_count() … failed with the same ERROR 1227.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1227 · Creating a procedure with DEFINER set to another user
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT);
INSERT INTO orders VALUES (1, 1000), (2, 2500);

-- [2] Reproduce · run as lab_a · expect ERROR 1227
CREATE DEFINER=`admin`@`%` PROCEDURE order_count()
SELECT COUNT(*) AS cnt FROM orders;

-- [3] Check · run as root
SHOW GRANTS FOR 'lab_a'@'%';

-- [4] After the fix · run as lab_a · expect no error
CREATE DEFINER=CURRENT_USER PROCEDURE order_count()
SELECT COUNT(*) AS cnt FROM orders;
CALL order_count();
```

Actual error output:

```
ERROR 1227 (42000): Access denied; you need (at least one of) the SUPER or SET_ANY_DEFINER privilege(s) for this operation
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+-----+
| cnt |
+-----+
|   2 |
+-----+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 3. SET GLOBAL from a normal account
<a id="3-set-global-variable"></a>

SET GLOBAL sql_mode = … from lab_a failed with ERROR 1227, this time naming SUPER or SYSTEM_VARIABLES_ADMIN. @@GLOBAL.sql_mode stayed at the default value.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1227 · SET GLOBAL from a normal account
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1227
SET GLOBAL sql_mode = CONCAT(@@sql_mode, ',NO_UNSIGNED_SUBTRACTION');

-- [2] Check · run as lab_a
SELECT @@GLOBAL.sql_mode AS global_mode;

-- [3] After the fix · run as lab_a · expect no error
SET SESSION sql_mode = CONCAT(@@sql_mode, ',NO_UNSIGNED_SUBTRACTION');
SELECT @@SESSION.sql_mode LIKE '%NO_UNSIGNED_SUBTRACTION%' AS session_changed,
       @@GLOBAL.sql_mode LIKE '%NO_UNSIGNED_SUBTRACTION%' AS global_changed;
```

Actual error output:

```
ERROR 1227 (42000): Access denied; you need (at least one of) the SUPER or SYSTEM_VARIABLES_ADMIN privilege(s) for this operation
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+-----------------+----------------+
| session_changed | global_changed |
+-----------------+----------------+
|               1 |              0 |
+-----------------+----------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1227](https://errorfixlab.96ssg.com/en/mysql-1227/). Outputs are copied from the verification run, not written by hand.
