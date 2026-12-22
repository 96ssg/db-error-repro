# MySQL ERROR 1365 (22012): Division by 0

An INSERT or UPDATE calculated a value by dividing by zero, and strict SQL mode turned that into an error.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1365/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1365/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1365/)

## Causes

1. [INSERT ... SELECT computes amount / qty and one row has qty = 0](#1-insert-select-zero-qty)
2. [UPDATE calculates a rate and one row has target = 0](#2-update-rate-zero-target)

## 1. INSERT ... SELECT computes amount / qty and one row has qty = 0
<a id="1-insert-select-zero-qty"></a>

Unit prices are copied with amount / qty. Line 2 has qty = 0, so the whole INSERT ... SELECT fails and no rows are inserted.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1365 · INSERT ... SELECT computes amount / qty and one row has qty = 0
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE order_lines (line_id INT PRIMARY KEY, amount DECIMAL(10,2) NOT NULL, qty INT NOT NULL);
INSERT INTO order_lines VALUES (1, 30000, 3), (2, 0, 0), (3, 12000, 4);
CREATE TABLE unit_prices (line_id INT PRIMARY KEY, unit_price DECIMAL(10,2));

-- [2] Reproduce · run as lab_a · expect ERROR 1365
INSERT INTO unit_prices (line_id, unit_price)
SELECT line_id, amount / qty FROM order_lines;

-- [3] Check the cause · run as lab_a
SELECT line_id, amount, qty FROM order_lines WHERE qty = 0;

-- [4] Fix · run as lab_a
INSERT INTO unit_prices (line_id, unit_price)
SELECT line_id, amount / NULLIF(qty, 0) FROM order_lines;

-- [5] After the fix · run as lab_a · expect no error
SELECT * FROM unit_prices ORDER BY line_id;
```

Actual error output:

```
ERROR 1365 (22012): Division by 0
```

After the fix:

```
+---------+------------+
| line_id | unit_price |
+---------+------------+
|       1 |   10000.00 |
|       2 |       NULL |
|       3 |    3000.00 |
+---------+------------+
3 rows in set (0.00 sec)
```

## 2. UPDATE calculates a rate and one row has target = 0
<a id="2-update-rate-zero-target"></a>

achieve_pct = actual * 100 / target is updated for every team. Team B has target = 0, so the UPDATE fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1365 · UPDATE calculates a rate and one row has target = 0
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE sales_targets (team VARCHAR(20) PRIMARY KEY, target INT NOT NULL, actual INT NOT NULL, achieve_pct DECIMAL(6,1));
INSERT INTO sales_targets (team, target, actual) VALUES ('A', 1000, 850), ('B', 0, 120), ('C', 500, 610);

-- [2] Reproduce · run as lab_a · expect ERROR 1365
UPDATE sales_targets SET achieve_pct = actual * 100 / target;

-- [3] Check the cause · run as lab_a
SELECT team, target, actual FROM sales_targets WHERE target = 0;

-- [4] Fix · run as lab_a
UPDATE sales_targets SET achieve_pct = actual * 100 / target WHERE target <> 0;

-- [5] After the fix · run as lab_a · expect no error
SELECT * FROM sales_targets ORDER BY team;
```

Actual error output:

```
ERROR 1365 (22012): Division by 0
```

After the fix:

```
+------+--------+--------+-------------+
| team | target | actual | achieve_pct |
+------+--------+--------+-------------+
| A    |   1000 |    850 |        85.0 |
| B    |      0 |    120 |        NULL |
| C    |    500 |    610 |       122.0 |
+------+--------+--------+-------------+
3 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1365](https://errorfixlab.96ssg.com/en/mysql-1365/). Outputs are copied from the verification run, not written by hand.
