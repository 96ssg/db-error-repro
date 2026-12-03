# MySQL ERROR 1690 (22003): BIGINT UNSIGNED value is out of range

A subtraction involving an UNSIGNED column produced a negative number, which an unsigned result cannot hold.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1690/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1690/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1690/)

## Causes

1. [Subtracting a number from an UNSIGNED column in SELECT](#1-unsigned-column-minus)
2. [An UPDATE that would make stock negative](#2-update-below-zero)
3. [Subtracting one UNSIGNED column from another](#3-unsigned-columns-difference)

## 1. Subtracting a number from an UNSIGNED column in SELECT
<a id="1-unsigned-column-minus"></a>

stock.qty is int unsigned (checked with SHOW COLUMNS FROM stock LIKE 'qty';). Item 1 has qty 3, so SELECT item_id, qty - 5 AS after_out FROM stock; would give -2, and the whole query failed with ERROR 1690.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1690 · Subtracting a number from an UNSIGNED column in SELECT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock (item_id INT PRIMARY KEY, qty INT UNSIGNED);
INSERT INTO stock VALUES (1, 3), (2, 10);

-- [2] Reproduce · run as lab_a · expect ERROR 1690
SELECT item_id, qty - 5 AS after_out FROM stock;

-- [3] Check · run as lab_a
SHOW COLUMNS FROM stock LIKE 'qty';

-- [4] After the fix · run as lab_a · expect no error
SELECT item_id, CAST(qty AS SIGNED) - 5 AS after_out FROM stock ORDER BY item_id;
```

Actual error output:

```
ERROR 1690 (22003): BIGINT UNSIGNED value is out of range in '(`lab_a`.`stock`.`qty` - 5)'
```

After the fix:

```
+---------+-----------+
| item_id | after_out |
+---------+-----------+
|       1 |        -2 |
|       2 |         5 |
+---------+-----------+
2 rows in set (0.00 sec)
```

## 2. An UPDATE that would make stock negative
<a id="2-update-below-zero"></a>

Item 1 has qty 3. UPDATE stock SET qty = qty - 5 WHERE item_id = 1; failed with ERROR 1690, and the row stayed at 3.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1690 · An UPDATE that would make stock negative
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock (item_id INT PRIMARY KEY, qty INT UNSIGNED);
INSERT INTO stock VALUES (1, 3), (2, 10);

-- [2] Reproduce · run as lab_a · expect ERROR 1690
UPDATE stock SET qty = qty - 5 WHERE item_id = 1;

-- [3] Check · run as lab_a
SELECT item_id, qty FROM stock WHERE item_id = 1;

-- [4] After the fix · run as lab_a · expect no error
UPDATE stock SET qty = qty - 5 WHERE item_id = 1 AND qty >= 5;
UPDATE stock SET qty = qty - 5 WHERE item_id = 2 AND qty >= 5;
SELECT item_id, qty FROM stock ORDER BY item_id;
```

Actual error output:

```
ERROR 1690 (22003): BIGINT UNSIGNED value is out of range in '(`lab_a`.`stock`.`qty` - 5)'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)
Rows matched: 0  Changed: 0  Warnings: 0

Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+---------+------+
| item_id | qty  |
+---------+------+
|       1 |    3 |
|       2 |    5 |
+---------+------+
2 rows in set (0.00 sec)
```

## 3. Subtracting one UNSIGNED column from another
<a id="3-unsigned-columns-difference"></a>

target and actual are both INT UNSIGNED. In October actual (120) was above target (100), so target - actual would be -20 and the query failed with ERROR 1690. The message shows both columns.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1690 · Subtracting one UNSIGNED column from another
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE sales_plan (month CHAR(7) PRIMARY KEY, target INT UNSIGNED, actual INT UNSIGNED);
INSERT INTO sales_plan VALUES ('2026-10', 100, 120), ('2026-11', 100, 80);

-- [2] Reproduce · run as lab_a · expect ERROR 1690
SELECT month, target - actual AS shortfall FROM sales_plan;

-- [3] Check · run as lab_a
SELECT @@sql_mode;

-- [4] After the fix · run as lab_a · expect no error
SET SESSION sql_mode = CONCAT(@@sql_mode, ',NO_UNSIGNED_SUBTRACTION');
SELECT month, target - actual AS shortfall FROM sales_plan ORDER BY month;
```

Actual error output:

```
ERROR 1690 (22003): BIGINT UNSIGNED value is out of range in '(`lab_a`.`sales_plan`.`target` - `lab_a`.`sales_plan`.`actual`)'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+---------+-----------+
| month   | shortfall |
+---------+-----------+
| 2026-10 |       -20 |
| 2026-11 |        20 |
+---------+-----------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1690](https://errorfixlab.96ssg.com/en/mysql-1690/). Outputs are copied from the verification run, not written by hand.
