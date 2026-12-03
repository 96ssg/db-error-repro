# MySQL ERROR 1305 (42000): FUNCTION lab_a.addtax does not exist

MySQL looked for the function or procedure in the database shown in the message and did not find it.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1305/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1305/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1305/)

## Causes

1. [Misspelled function name](#1-function-name-typo)
2. [CALL of a procedure that lives in another database](#2-procedure-in-other-database)
3. [DROP PROCEDURE of a procedure that is not there](#3-drop-procedure-not-exists)

## 1. Misspelled function name
<a id="1-function-name-typo"></a>

The function was created as add_tax, but SELECT addtax(1000) failed with ERROR 1305 (42000): FUNCTION lab_a.addtax does not exist.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1305 · Misspelled function name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE FUNCTION lab_a.add_tax(p INT) RETURNS INT DETERMINISTIC
RETURN ROUND(p * 1.1);

-- [2] Reproduce · run as lab_a · expect ERROR 1305
SELECT addtax(1000) AS price;

-- [3] Check · run as lab_a
SELECT ROUTINE_NAME, ROUTINE_TYPE FROM information_schema.ROUTINES WHERE ROUTINE_SCHEMA = DATABASE();

-- [4] After the fix · run as lab_a · expect no error
SELECT add_tax(1000) AS price;
```

Actual error output:

```
ERROR 1305 (42000): FUNCTION lab_a.addtax does not exist
```

After the fix:

```
+-------+
| price |
+-------+
|  1100 |
+-------+
1 row in set (0.00 sec)
```

## 2. CALL of a procedure that lives in another database
<a id="2-procedure-in-other-database"></a>

close_day() was created in the shop database and lab_a had EXECUTE on it. lab_a ran CALL close_day() and got PROCEDURE lab_a.close_day does not exist: SELECT DATABASE() showed the current database was lab_a, not shop.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1305 · CALL of a procedure that lives in another database
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE PROCEDURE shop.close_day() SELECT 'closed' AS result;
GRANT EXECUTE ON shop.* TO lab_a;

-- [2] Reproduce · run as lab_a · expect ERROR 1305
CALL close_day();

-- [3] Check · run as lab_a
SELECT DATABASE();

-- [4] After the fix · run as lab_a · expect no error
CALL shop.close_day();
```

Actual error output:

```
ERROR 1305 (42000): PROCEDURE lab_a.close_day does not exist
```

After the fix:

```
+--------+
| result |
+--------+
| closed |
+--------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 3. DROP PROCEDURE of a procedure that is not there
<a id="3-drop-procedure-not-exists"></a>

DROP PROCEDURE close_day failed with ERROR 1305, and SHOW PROCEDURE STATUS WHERE Db = 'lab_a' returned an empty set. This stops deployment scripts that drop before re-creating.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1305 · DROP PROCEDURE of a procedure that is not there
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1305
DROP PROCEDURE close_day;

-- [2] Check · run as lab_a
SHOW PROCEDURE STATUS WHERE Db = 'lab_a';

-- [3] After the fix · run as lab_a · expect no error
DROP PROCEDURE IF EXISTS close_day;
SHOW WARNINGS;
```

Actual error output:

```
ERROR 1305 (42000): PROCEDURE lab_a.close_day does not exist
```

After the fix:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

+-------+------+------------------------------------------+
| Level | Code | Message                                  |
+-------+------+------------------------------------------+
| Note  | 1305 | PROCEDURE lab_a.close_day does not exist |
+-------+------+------------------------------------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1305](https://errorfixlab.96ssg.com/en/mysql-1305/). Outputs are copied from the verification run, not written by hand.
