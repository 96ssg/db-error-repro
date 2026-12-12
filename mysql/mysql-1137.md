# MySQL ERROR 1137 (HY000): Can't reopen table

A TEMPORARY table can be referenced only once per query; using it twice (self-join, subquery, UNION) fails.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1137/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1137/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1137/)

## Causes

1. [Self-joining a temporary table](#1-temp-table-self-join)
2. [Reading the same temporary table in a subquery](#2-temp-table-in-subquery)
3. [UNION over the same temporary table](#3-temp-table-union)

## 1. Self-joining a temporary table
<a id="1-temp-table-self-join"></a>

Monthly totals were put into tmp_sales, then joined to itself (cur and prev) to compare October and November. MySQL failed with Can't reopen table: 'cur' — the message shows the alias, not the table name.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1137 · Self-joining a temporary table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE sales (id INT PRIMARY KEY, region VARCHAR(10), month INT, amount INT);
INSERT INTO sales VALUES (1, 'Seoul', 10, 100), (2, 'Seoul', 11, 130), (3, 'Busan', 10, 80), (4, 'Busan', 11, 60);

-- [2] Reproduce · run as lab_a · expect ERROR 1137
CREATE TEMPORARY TABLE tmp_sales AS
  SELECT region, month, SUM(amount) AS total FROM sales GROUP BY region, month;
SELECT cur.region, prev.total AS oct, cur.total AS nov
  FROM tmp_sales cur
  JOIN tmp_sales prev ON prev.region = cur.region AND prev.month = cur.month - 1;

-- [3] Check · run as lab_a
CREATE TEMPORARY TABLE tmp_sales AS
  SELECT region, month, SUM(amount) AS total FROM sales GROUP BY region, month;
CREATE TEMPORARY TABLE tmp_sales_prev AS SELECT * FROM tmp_sales;
SELECT COUNT(*) FROM tmp_sales_prev;

-- [4] After the fix · run as lab_a · expect no error
CREATE TEMPORARY TABLE tmp_sales AS
  SELECT region, month, SUM(amount) AS total FROM sales GROUP BY region, month;
CREATE TEMPORARY TABLE tmp_sales_prev AS SELECT * FROM tmp_sales;
SELECT cur.region, prev.total AS oct, cur.total AS nov
  FROM tmp_sales cur
  JOIN tmp_sales_prev prev ON prev.region = cur.region AND prev.month = cur.month - 1
 ORDER BY cur.region;
```

Actual error output:

```
Query OK, 4 rows affected (0.00 sec)
Records: 4  Duplicates: 0  Warnings: 0

ERROR 1137 (HY000): Can't reopen table: 'cur'
```

After the fix:

```
Query OK, 4 rows affected (0.00 sec)
Records: 4  Duplicates: 0  Warnings: 0

Query OK, 4 rows affected (0.00 sec)
Records: 4  Duplicates: 0  Warnings: 0

+--------+------+------+
| region | oct  | nov  |
+--------+------+------+
| Busan  |   80 |   60 |
| Seoul  |  100 |  130 |
+--------+------+------+
2 rows in set (0.01 sec)
```

## 2. Reading the same temporary table in a subquery
<a id="2-temp-table-in-subquery"></a>

SELECT ... FROM tmp_nov WHERE amount > (SELECT AVG(amount) FROM tmp_nov) uses tmp_nov twice and failed with ERROR 1137.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1137 · Reading the same temporary table in a subquery
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE sales (id INT PRIMARY KEY, region VARCHAR(10), month INT, amount INT);
INSERT INTO sales VALUES (1, 'Seoul', 10, 100), (2, 'Seoul', 11, 130), (3, 'Busan', 10, 80), (4, 'Busan', 11, 60);

-- [2] Reproduce · run as lab_a · expect ERROR 1137
CREATE TEMPORARY TABLE tmp_nov AS SELECT id, region, amount FROM sales WHERE month = 11;
SELECT id, region, amount
  FROM tmp_nov
 WHERE amount > (SELECT AVG(amount) FROM tmp_nov);

-- [3] Check · run as lab_a
CREATE TEMPORARY TABLE tmp_nov AS SELECT id, region, amount FROM sales WHERE month = 11;
SELECT AVG(amount) INTO @avg_nov FROM tmp_nov;
SELECT @avg_nov;

-- [4] After the fix · run as lab_a · expect no error
CREATE TEMPORARY TABLE tmp_nov AS SELECT id, region, amount FROM sales WHERE month = 11;
SELECT AVG(amount) INTO @avg_nov FROM tmp_nov;
SELECT id, region, amount
  FROM tmp_nov
 WHERE amount > @avg_nov;
```

Actual error output:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

ERROR 1137 (HY000): Can't reopen table: 'tmp_nov'
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

Query OK, 1 row affected (0.00 sec)

+----+--------+--------+
| id | region | amount |
+----+--------+--------+
|  2 | Seoul  |    130 |
+----+--------+--------+
1 row in set (0.00 sec)
```

## 3. UNION over the same temporary table
<a id="3-temp-table-union"></a>

Detail rows plus a TOTAL row were built with UNION ALL, both sides reading tmp_sales. That is two references, so ERROR 1137.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1137 · UNION over the same temporary table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE sales (id INT PRIMARY KEY, region VARCHAR(10), month INT, amount INT);
INSERT INTO sales VALUES (1, 'Seoul', 10, 100), (2, 'Seoul', 11, 130), (3, 'Busan', 10, 80), (4, 'Busan', 11, 60);

-- [2] Reproduce · run as lab_a · expect ERROR 1137
CREATE TEMPORARY TABLE tmp_sales AS SELECT region, month, amount FROM sales;
SELECT region, amount FROM tmp_sales WHERE month = 10
UNION ALL
SELECT 'TOTAL', SUM(amount) FROM tmp_sales WHERE month = 10;

-- [3] Fix · run as lab_a
CREATE TABLE work_sales AS SELECT region, month, amount FROM sales;

-- [4] After the fix · run as lab_a · expect no error
SELECT region, amount FROM work_sales WHERE month = 10
UNION ALL
SELECT 'TOTAL', SUM(amount) FROM work_sales WHERE month = 10;
```

Actual error output:

```
Query OK, 4 rows affected (0.00 sec)
Records: 4  Duplicates: 0  Warnings: 0

ERROR 1137 (HY000): Can't reopen table: 'tmp_sales'
```

After the fix:

```
+--------+--------+
| region | amount |
+--------+--------+
| Seoul  |    100 |
| Busan  |     80 |
| TOTAL  |    180 |
+--------+--------+
3 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1137](https://errorfixlab.96ssg.com/en/mysql-1137/). Outputs are copied from the verification run, not written by hand.
