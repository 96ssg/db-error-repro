# MySQL ERROR 1630 (42000): FUNCTION does not exist. Check the 'Function Name Parsing and Resolution' section

A space between a built-in function name like SUM or MAX and its opening parenthesis made MySQL read it as a stored function in the current database.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1630/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1630/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1630/)

## Causes

1. [A space between SUM and the parenthesis](#1-space-before-parenthesis)
2. [IGNORE_SPACE is not in sql_mode](#2-ignore-space-mode)

## 1. A space between SUM and the parenthesis
<a id="1-space-before-parenthesis"></a>

SELECT SUM (amount) AS total FROM orders; failed with FUNCTION lab_a.SUM does not exist. Removing the single space, SUM(amount), returned 3900.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1630 · A space between SUM and the parenthesis
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT);
INSERT INTO orders VALUES (1, 1000), (2, 2500), (3, 400);

-- [2] Reproduce · run as lab_a · expect ERROR 1630
SELECT SUM (amount) AS total FROM orders;

-- [3] Check · run as lab_a
SELECT SUM(amount) AS total FROM orders;

-- [4] After the fix · run as lab_a · expect no error
SELECT COUNT(*) AS cnt, SUM(amount) AS total, MAX(amount) AS max_amount FROM orders;
```

Actual error output:

```
ERROR 1630 (42000): FUNCTION lab_a.SUM does not exist. Check the 'Function Name Parsing and Resolution' section in the Reference Manual
```

After the fix:

```
+-----+-------+------------+
| cnt | total | max_amount |
+-----+-------+------------+
|   3 |  3900 |       2500 |
+-----+-------+------------+
1 row in set (0.00 sec)
```

## 2. IGNORE_SPACE is not in sql_mode
<a id="2-ignore-space-mode"></a>

Whether a space is allowed depends on the IGNORE_SPACE flag in sql_mode. SELECT @@sql_mode; showed the MySQL 8.4 default ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION, without IGNORE_SPACE, so MAX (amount) and MIN (amount) failed with ERROR 1630.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1630 · IGNORE_SPACE is not in sql_mode
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT);
INSERT INTO orders VALUES (1, 1000), (2, 2500), (3, 400);

-- [2] Reproduce · run as lab_a · expect ERROR 1630
SELECT MAX (amount) AS max_amount, MIN (amount) AS min_amount FROM orders;

-- [3] Check · run as lab_a
SELECT @@sql_mode;

-- [4] After the fix · run as lab_a · expect no error
SET SESSION sql_mode = CONCAT(@@sql_mode, ',IGNORE_SPACE');
SELECT MAX (amount) AS max_amount, MIN (amount) AS min_amount FROM orders;
```

Actual error output:

```
ERROR 1630 (42000): FUNCTION lab_a.MAX does not exist. Check the 'Function Name Parsing and Resolution' section in the Reference Manual
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+------------+------------+
| max_amount | min_amount |
+------------+------------+
|       2500 |        400 |
+------------+------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1630](https://errorfixlab.96ssg.com/en/mysql-1630/). Outputs are copied from the verification run, not written by hand.
