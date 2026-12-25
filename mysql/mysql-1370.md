# MySQL ERROR 1370 (42000): execute command denied to user for routine

The user running the routine has no EXECUTE privilege on it.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-25

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1370/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1370/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1370/)

## Causes

1. [The user has SELECT on the database but no EXECUTE](#1-call-procedure-without-execute)
2. [A stored function is used inside a SELECT](#2-function-in-select)
3. [An SQL SECURITY INVOKER procedure calls another routine](#3-invoker-procedure-calls-another)

## 1. The user has SELECT on the database but no EXECUTE
<a id="1-call-procedure-without-execute"></a>

lab_b could read tables in shop but CALL shop.order_total(); failed with ERROR 1370 for routine shop.order_total.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1370 · The user has SELECT on the database but no EXECUTE
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 1200), (2, 800);
CREATE PROCEDURE shop.order_total() SELECT SUM(amount) AS total FROM shop.orders;
GRANT SELECT ON shop.* TO lab_b@'%';

-- [2] Reproduce · run as lab_b · expect ERROR 1370
CALL shop.order_total();

-- [3] Check the cause · run as root
SELECT TABLE_SCHEMA, PRIVILEGE_TYPE FROM information_schema.SCHEMA_PRIVILEGES
WHERE GRANTEE LIKE '%lab_b%' AND TABLE_SCHEMA = 'shop';

-- [4] Fix · run as root
GRANT EXECUTE ON PROCEDURE shop.order_total TO lab_b@'%';

-- [5] After the fix · run as lab_b · expect no error
CALL shop.order_total();
```

Actual error output:

```
ERROR 1370 (42000): execute command denied to user 'lab_b'@'%' for routine 'shop.order_total'
```

After the fix:

```
+-------+
| total |
+-------+
|  2000 |
+-------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 2. A stored function is used inside a SELECT
<a id="2-function-in-select"></a>

The query only reads shop.orders, which lab_b may do, but it also calls shop.with_vat(). Calling a function needs EXECUTE too, so the whole SELECT failed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1370 · A stored function is used inside a SELECT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 1200), (2, 800);
CREATE FUNCTION shop.with_vat(p INT) RETURNS INT DETERMINISTIC RETURN ROUND(p * 1.1);
GRANT SELECT ON shop.* TO lab_b@'%';

-- [2] Reproduce · run as lab_b · expect ERROR 1370
SELECT id, amount, shop.with_vat(amount) AS amount_vat FROM shop.orders;

-- [3] Check the cause · run as root
SELECT ROUTINE_NAME, ROUTINE_TYPE FROM information_schema.ROUTINES WHERE ROUTINE_SCHEMA = 'shop';
SELECT TABLE_SCHEMA, PRIVILEGE_TYPE FROM information_schema.SCHEMA_PRIVILEGES
WHERE GRANTEE LIKE '%lab_b%' AND TABLE_SCHEMA = 'shop';

-- [4] Fix · run as root
GRANT EXECUTE ON FUNCTION shop.with_vat TO lab_b@'%';

-- [5] After the fix · run as lab_b · expect no error
SELECT id, amount, shop.with_vat(amount) AS amount_vat FROM shop.orders;
```

Actual error output:

```
ERROR 1370 (42000): execute command denied to user 'lab_b'@'%' for routine 'shop.with_vat'
```

After the fix:

```
+----+--------+------------+
| id | amount | amount_vat |
+----+--------+------------+
|  1 |   1200 |       1320 |
|  2 |    800 |        880 |
+----+--------+------------+
2 rows in set (0.00 sec)
```

## 3. An SQL SECURITY INVOKER procedure calls another routine
<a id="3-invoker-procedure-calls-another"></a>

lab_b had EXECUTE on daily_report, but the error named shop.order_total, the procedure it calls. daily_report runs with the caller's privileges, and lab_b cannot run order_total.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1370 · An SQL SECURITY INVOKER procedure calls another routine
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 1200), (2, 800);
CREATE PROCEDURE shop.order_total() SELECT SUM(amount) AS total FROM shop.orders;
CREATE PROCEDURE shop.daily_report() SQL SECURITY INVOKER CALL shop.order_total();
GRANT EXECUTE ON PROCEDURE shop.daily_report TO lab_b@'%';

-- [2] Reproduce · run as lab_b · expect ERROR 1370
CALL shop.daily_report();

-- [3] Check the cause · run as root
SELECT ROUTINE_NAME, SECURITY_TYPE, DEFINER FROM information_schema.ROUTINES WHERE ROUTINE_SCHEMA = 'shop';

-- [4] Fix · run as root
ALTER PROCEDURE shop.daily_report SQL SECURITY DEFINER;

-- [5] After the fix · run as lab_b · expect no error
CALL shop.daily_report();
```

Actual error output:

```
ERROR 1370 (42000): execute command denied to user 'lab_b'@'%' for routine 'shop.order_total'
```

After the fix:

```
+-------+
| total |
+-------+
|  2000 |
+-------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

---
Source: [ErrorFixLab — 1370](https://errorfixlab.96ssg.com/en/mysql-1370/). Outputs are copied from the verification run, not written by hand.
