# MySQL ERROR 1365 (22012): Division by 0

Some row's divisor became 0 inside a data-changing statement (or a function, trigger or generated column), and strict SQL mode turned it into an error.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2027-01-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1365/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1365/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1365/)

## Causes

1. [INSERT ... SELECT computes amount / qty and one row has qty = 0](#1-insert-select-zero-qty)
2. [UPDATE calculates a rate and one row has target = 0](#2-update-rate-zero-target)
3. [DELETE computes sold / stock in WHERE and one row has stock = 0](#3-delete-where-ratio)
4. [Dividing by a per-department head count when a new department has no employees](#4-count-of-an-empty-group)
5. [Share of a department total with SUM() OVER, where one department totals 0](#5-share-of-a-zero-total)
6. [Month-over-month growth with LAG() when the previous month is 0](#6-growth-rate-with-lag)
7. [Dividing by DATEDIFF() nights when a stay checks in and out on the same day](#7-datediff-same-day)
8. [UPDATE … JOIN divides by an exchange rate stored as a 0 placeholder](#8-exchange-rate-placeholder-zero)
9. [Dividing by a string column that contains an empty string](#9-empty-string-as-divisor)
10. [Dividing by a ROUND()ed value that rounds down to 0](#10-divisor-rounded-to-zero)
11. [INSERT … ON DUPLICATE KEY UPDATE divides by hits + misses while both are 0](#11-on-duplicate-key-update-ratio)
12. [Calling a stored function that divides, from a plain SELECT](#12-stored-function-divides)
13. [A procedure assigns SET v = a / b and receives 0 as a parameter](#13-procedure-parameter-zero)
14. [A BEFORE INSERT trigger divides NEW values](#14-before-insert-trigger)
15. [A STORED generated column divides, and a row with a 0 divisor is inserted](#15-stored-generated-column)
16. [Adding a STORED generated column to a table that already has 0 divisors](#16-add-stored-column-to-existing-rows)
17. [Creating an index on a VIRTUAL generated column while some row has a 0 divisor](#17-index-on-virtual-column)
18. [A view queries fine, but CREATE TABLE … AS SELECT from it fails](#18-create-table-from-a-view)

## 1. INSERT ... SELECT computes amount / qty and one row has qty = 0
<a id="1-insert-select-zero-qty"></a>

Unit prices are copied with amount / qty. Line 2 has qty = 0, so the whole INSERT ... SELECT fails and no rows are inserted.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1365 · INSERT ... SELECT computes amount / qty and one row has qty = 0
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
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
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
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

## 3. DELETE computes sold / stock in WHERE and one row has stock = 0
<a id="3-delete-where-ratio"></a>

The WHERE sold / stock < 0.1 cleanup should drop slow sellers. Product 3 has stock = 0, so the whole DELETE fails and nothing is removed. The division does not have to be a stored value; a division inside the WHERE of a data-change statement is enough.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1365 · DELETE computes sold / stock in WHERE and one row has stock = 0
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, sold INT, stock INT);
INSERT INTO products VALUES (1, 2, 100), (2, 50, 60), (3, 0, 0);

-- [2] Reproduce · run as lab_a · expect ERROR 1365
DELETE FROM products WHERE sold / stock < 0.1;

-- [3] Check the cause · run as lab_a
SELECT id, sold, stock FROM products WHERE stock = 0;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
DELETE FROM products WHERE sold / NULLIF(stock, 0) < 0.1;
SELECT * FROM products ORDER BY id;
```

Actual error output:

```
ERROR 1365 (22012): Division by 0
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+------+-------+
| id | sold | stock |
+----+------+-------+
|  2 |   50 |    60 |
|  3 |    0 |     0 |
+----+------+-------+
2 rows in set (0.00 sec)
```

## 4. Dividing by a per-department head count when a new department has no employees
<a id="4-count-of-an-empty-group"></a>

budget / (SELECT COUNT(*) FROM emps …) computes budget per head. Department 20 (newteam) has no employees, so COUNT(*) is 0 and the INSERT fails as a whole.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1365 · Dividing by a per-department head count when a new department has no employees
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE depts (dept_id INT PRIMARY KEY, name VARCHAR(10), budget INT);
INSERT INTO depts VALUES (10, 'sales', 9000000), (20, 'newteam', 3000000);
CREATE TABLE emps (emp_id INT PRIMARY KEY, dept_id INT);
INSERT INTO emps VALUES (1, 10), (2, 10), (3, 10);
CREATE TABLE budget_per_head (dept_id INT, per_head INT);

-- [2] Reproduce · run as lab_a · expect ERROR 1365
INSERT INTO budget_per_head
SELECT d.dept_id, d.budget / (SELECT COUNT(*) FROM emps e WHERE e.dept_id = d.dept_id)
FROM depts d;

-- [3] Check the cause · run as lab_a
SELECT d.dept_id, d.name, COUNT(e.emp_id) AS heads
FROM depts d LEFT JOIN emps e ON e.dept_id = d.dept_id GROUP BY d.dept_id, d.name;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO budget_per_head
SELECT d.dept_id, d.budget / NULLIF((SELECT COUNT(*) FROM emps e WHERE e.dept_id = d.dept_id), 0)
FROM depts d;
SELECT * FROM budget_per_head ORDER BY dept_id;
```

Actual error output:

```
ERROR 1365 (22012): Division by 0
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+---------+----------+
| dept_id | per_head |
+---------+----------+
|      10 |  3000000 |
|      20 |     NULL |
+---------+----------+
2 rows in set (0.00 sec)
```

## 5. Share of a department total with SUM() OVER, where one department totals 0
<a id="5-share-of-a-zero-total"></a>

amount * 100 / SUM(amount) OVER (PARTITION BY dept) stores each item's share. Every SALES item is 0, so the partition total is 0. Dividing by a window function result raises 1365 the same way.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1365 · Share of a department total with SUM() OVER, where one department totals 0
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE expenses (dept CHAR(5), item VARCHAR(10), amount INT);
INSERT INTO expenses VALUES ('SALES', 'travel', 0), ('SALES', 'meals', 0), ('IT', 'cloud', 800), ('IT', 'books', 200);
CREATE TABLE expense_share (dept CHAR(5), item VARCHAR(10), share_pct DECIMAL(5,1));

-- [2] Reproduce · run as lab_a · expect ERROR 1365
INSERT INTO expense_share
SELECT dept, item, amount * 100 / SUM(amount) OVER (PARTITION BY dept) FROM expenses;

-- [3] Check the cause · run as lab_a
SELECT dept, SUM(amount) AS dept_total FROM expenses GROUP BY dept;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO expense_share
SELECT dept, item, amount * 100 / NULLIF(SUM(amount) OVER (PARTITION BY dept), 0) FROM expenses;
SELECT * FROM expense_share ORDER BY dept, item;
```

Actual error output:

```
ERROR 1365 (22012): Division by 0
```

After the fix:

```
Query OK, 4 rows affected (0.01 sec)
Records: 4  Duplicates: 0  Warnings: 0

+-------+--------+-----------+
| dept  | item   | share_pct |
+-------+--------+-----------+
| IT    | books  |      20.0 |
| IT    | cloud  |      80.0 |
| SALES | meals  |      NULL |
| SALES | travel |      NULL |
+-------+--------+-----------+
4 rows in set (0.00 sec)
```

## 6. Month-over-month growth with LAG() when the previous month is 0
<a id="6-growth-rate-with-lag"></a>

(sales - LAG(sales)) * 100 / LAG(sales) stores monthly growth. The month before 2026-11 (2026-10) had 0 sales, so the INSERT fails. The first month is fine because LAG is NULL there; the problem is the month after a zero month.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1365 · Month-over-month growth with LAG() when the previous month is 0
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE monthly_sales (ym CHAR(7) PRIMARY KEY, sales INT);
INSERT INTO monthly_sales VALUES ('2026-10', 0), ('2026-11', 500), ('2026-12', 600);
CREATE TABLE growth (ym CHAR(7), growth_pct DECIMAL(8,1));

-- [2] Reproduce · run as lab_a · expect ERROR 1365
INSERT INTO growth
SELECT ym, (sales - LAG(sales) OVER (ORDER BY ym)) * 100 / LAG(sales) OVER (ORDER BY ym)
FROM monthly_sales;

-- [3] Check the cause · run as lab_a
SELECT ym, sales, LAG(sales) OVER (ORDER BY ym) AS prev_sales FROM monthly_sales;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO growth
SELECT ym, (sales - LAG(sales) OVER (ORDER BY ym)) * 100 / NULLIF(LAG(sales) OVER (ORDER BY ym), 0)
FROM monthly_sales;
SELECT * FROM growth ORDER BY ym;
```

Actual error output:

```
ERROR 1365 (22012): Division by 0
```

After the fix:

```
Query OK, 3 rows affected (0.00 sec)
Records: 3  Duplicates: 0  Warnings: 0

+---------+------------+
| ym      | growth_pct |
+---------+------------+
| 2026-10 |       NULL |
| 2026-11 |       NULL |
| 2026-12 |       20.0 |
+---------+------------+
3 rows in set (0.00 sec)
```

## 7. Dividing by DATEDIFF() nights when a stay checks in and out on the same day
<a id="7-datediff-same-day"></a>

amount / DATEDIFF(check_out, check_in) gives the nightly rate. Stay 2 checks in and out on 2026-12-31, so DATEDIFF is 0.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1365 · Dividing by DATEDIFF() nights when a stay checks in and out on the same day
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stays (id INT PRIMARY KEY, amount INT, check_in DATE, check_out DATE, per_night INT);
INSERT INTO stays (id, amount, check_in, check_out) VALUES (1, 240000, '2026-12-24', '2026-12-26'), (2, 90000, '2026-12-31', '2026-12-31');

-- [2] Reproduce · run as lab_a · expect ERROR 1365
UPDATE stays SET per_night = amount / DATEDIFF(check_out, check_in);

-- [3] Check the cause · run as lab_a
SELECT id, check_in, check_out, DATEDIFF(check_out, check_in) AS nights FROM stays;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
UPDATE stays SET per_night = amount / GREATEST(DATEDIFF(check_out, check_in), 1);
SELECT * FROM stays ORDER BY id;
```

Actual error output:

```
ERROR 1365 (22012): Division by 0
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Rows matched: 2  Changed: 2  Warnings: 0

+----+--------+------------+------------+-----------+
| id | amount | check_in   | check_out  | per_night |
+----+--------+------------+------------+-----------+
|  1 | 240000 | 2026-12-24 | 2026-12-26 |    120000 |
|  2 |  90000 | 2026-12-31 | 2026-12-31 |     90000 |
+----+--------+------------+------------+-----------+
2 rows in set (0.00 sec)
```

## 8. UPDATE … JOIN divides by an exchange rate stored as a 0 placeholder
<a id="8-exchange-rate-placeholder-zero"></a>

The rate table has JPY as 0 because the real rate has not been loaded yet. The UPDATE JOIN converting amount_krw / krw_per_unit fails on that row, and the USD invoice is not updated either.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1365 · UPDATE … JOIN divides by an exchange rate stored as a 0 placeholder
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE fx_rates (currency CHAR(3) PRIMARY KEY, krw_per_unit DECIMAL(10,2));
INSERT INTO fx_rates VALUES ('USD', 1450.00), ('JPY', 0);
CREATE TABLE invoices (id INT PRIMARY KEY, currency CHAR(3), amount_krw DECIMAL(12,2), amount_fx DECIMAL(12,2));
INSERT INTO invoices (id, currency, amount_krw) VALUES (1, 'USD', 145000), (2, 'JPY', 93000);

-- [2] Reproduce · run as lab_a · expect ERROR 1365
UPDATE invoices i JOIN fx_rates r ON r.currency = i.currency
SET i.amount_fx = i.amount_krw / r.krw_per_unit;

-- [3] Check the cause · run as lab_a
SELECT currency, krw_per_unit FROM fx_rates WHERE krw_per_unit = 0;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
UPDATE invoices i JOIN fx_rates r ON r.currency = i.currency
SET i.amount_fx = i.amount_krw / r.krw_per_unit
WHERE r.krw_per_unit <> 0;
SELECT * FROM invoices ORDER BY id;
```

Actual error output:

```
ERROR 1365 (22012): Division by 0
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+----------+------------+-----------+
| id | currency | amount_krw | amount_fx |
+----+----------+------------+-----------+
|  1 | USD      |  145000.00 |    100.00 |
|  2 | JPY      |   93000.00 |      NULL |
+----+----------+------------+-----------+
2 rows in set (0.00 sec)
```

## 9. Dividing by a string column that contains an empty string
<a id="9-empty-string-as-divisor"></a>

qty_text came from a CSV and is VARCHAR. Row 2 is an empty string, which converts to 0, so amount / qty_text fails with 1365. It shows up as a division error, not a Truncated incorrect conversion error.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1365 · Dividing by a string column that contains an empty string
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE import_rows (id INT PRIMARY KEY, amount INT, qty_text VARCHAR(10));
INSERT INTO import_rows VALUES (1, 30000, '3'), (2, 12000, '');
CREATE TABLE import_clean (id INT, unit_price INT);

-- [2] Reproduce · run as lab_a · expect ERROR 1365
INSERT INTO import_clean SELECT id, amount / qty_text FROM import_rows;

-- [3] Check the cause · run as lab_a
SELECT id, qty_text, qty_text = '' AS is_empty, qty_text + 0 AS as_number FROM import_rows;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO import_clean SELECT id, amount / NULLIF(qty_text, '') FROM import_rows;
SELECT * FROM import_clean ORDER BY id;
```

Actual error output:

```
ERROR 1365 (22012): Division by 0
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+------+------------+
| id   | unit_price |
+------+------------+
|    1 |      10000 |
|    2 |       NULL |
+------+------------+
2 rows in set (0.00 sec)
```

## 10. Dividing by a ROUND()ed value that rounds down to 0
<a id="10-divisor-rounded-to-zero"></a>

The weight column holds no zeros, but the statement divides by ROUND(weight_kg, 1). Parcel 2 weighs 0.040 kg, which rounds to 0.0. Looking at the stored values you will not find a 0.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1365 · Dividing by a ROUND()ed value that rounds down to 0
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE parcels (id INT PRIMARY KEY, fee INT, weight_kg DECIMAL(8,3), fee_per_kg INT);
INSERT INTO parcels (id, fee, weight_kg) VALUES (1, 4000, 2.500), (2, 3000, 0.040);

-- [2] Reproduce · run as lab_a · expect ERROR 1365
UPDATE parcels SET fee_per_kg = fee / ROUND(weight_kg, 1);

-- [3] Check the cause · run as lab_a
SELECT id, weight_kg, ROUND(weight_kg, 1) AS rounded FROM parcels;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
UPDATE parcels SET fee_per_kg = fee / weight_kg;
SELECT * FROM parcels ORDER BY id;
```

Actual error output:

```
ERROR 1365 (22012): Division by 0
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Rows matched: 2  Changed: 2  Warnings: 0

+----+------+-----------+------------+
| id | fee  | weight_kg | fee_per_kg |
+----+------+-----------+------------+
|  1 | 4000 |     2.500 |       1600 |
|  2 | 3000 |     0.040 |      75000 |
+----+------+-----------+------------+
2 rows in set (0.00 sec)
```

## 11. INSERT … ON DUPLICATE KEY UPDATE divides by hits + misses while both are 0
<a id="11-on-duplicate-key-update-ratio"></a>

Updating the existing menu row computes hit_pct = hits * 100 / (hits + misses). Both counters are 0, so the UPDATE part raises 1365.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1365 · INSERT … ON DUPLICATE KEY UPDATE divides by hits + misses while both are 0
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE cache_stats (cache_key VARCHAR(20) PRIMARY KEY, hits INT, misses INT, hit_pct DECIMAL(5,1));
INSERT INTO cache_stats (cache_key, hits, misses) VALUES ('menu', 0, 0);

-- [2] Reproduce · run as lab_a · expect ERROR 1365
INSERT INTO cache_stats (cache_key, hits, misses) VALUES ('menu', 0, 0)
ON DUPLICATE KEY UPDATE hit_pct = hits * 100 / (hits + misses);

-- [3] Check the cause · run as lab_a
SELECT cache_key, hits, misses, hits + misses AS total FROM cache_stats;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO cache_stats (cache_key, hits, misses) VALUES ('menu', 0, 0)
ON DUPLICATE KEY UPDATE hit_pct = hits * 100 / NULLIF(hits + misses, 0);
SELECT * FROM cache_stats;
```

Actual error output:

```
ERROR 1365 (22012): Division by 0
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+-----------+------+--------+---------+
| cache_key | hits | misses | hit_pct |
+-----------+------+--------+---------+
| menu      |    0 |      0 |    NULL |
+-----------+------+--------+---------+
1 row in set (0.00 sec)
```

## 12. Calling a stored function that divides, from a plain SELECT
<a id="12-stored-function-divides"></a>

Written directly in the SELECT, amount / qty just gives NULL for order 102 with 1 warning. Calling unit_price(), which does the same division, stops the SELECT with 1365.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1365 · Calling a stored function that divides, from a plain SELECT
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (order_id INT PRIMARY KEY, amount DECIMAL(10,2), qty INT);
INSERT INTO orders VALUES (101, 30000, 3), (102, 0, 0), (103, 12000, 4);

-- [2] Setup · run as root
CREATE FUNCTION lab_a.unit_price(p_amount DECIMAL(10,2), p_qty INT) RETURNS DECIMAL(10,2) DETERMINISTIC
RETURN p_amount / p_qty;

-- [3] Reproduce · run as lab_a · expect ERROR 1365
SELECT order_id, amount / qty AS direct FROM orders;
SELECT order_id, unit_price(amount, qty) AS by_function FROM orders;

-- [4] Check the cause · run as lab_a
SELECT routine_name, sql_mode FROM information_schema.routines
WHERE routine_schema = 'lab_a' AND routine_name = 'unit_price';

-- [5] Fix · run as root
DROP FUNCTION lab_a.unit_price;
CREATE FUNCTION lab_a.unit_price(p_amount DECIMAL(10,2), p_qty INT) RETURNS DECIMAL(10,2) DETERMINISTIC
RETURN p_amount / NULLIF(p_qty, 0);

-- [6] After the fix · run as lab_a · expect no error
SELECT order_id, unit_price(amount, qty) AS by_function FROM orders;
```

Actual error output:

```
+----------+--------------+
| order_id | direct       |
+----------+--------------+
|      101 | 10000.000000 |
|      102 |         NULL |
|      103 |  3000.000000 |
+----------+--------------+
3 rows in set, 1 warning (0.00 sec)

ERROR 1365 (22012): Division by 0
```

After the fix:

```
+----------+-------------+
| order_id | by_function |
+----------+-------------+
|      101 |    10000.00 |
|      102 |        NULL |
|      103 |     3000.00 |
+----------+-------------+
3 rows in set (0.00 sec)
```

## 13. A procedure assigns SET v = a / b and receives 0 as a parameter
<a id="13-procedure-parameter-zero"></a>

per_day(90000, 3) returns 30000.00. per_day(90000, 0) stops at SET v = p_total / p_days with 1365. No table is written; the assignment inside the procedure is enough.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1365 · A procedure assigns SET v = a / b and receives 0 as a parameter
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
DELIMITER //
CREATE PROCEDURE per_day(IN p_total INT, IN p_days INT)
BEGIN
  DECLARE v DECIMAL(10,2);
  SET v = p_total / p_days;
  SELECT v AS per_day;
END//
DELIMITER ;

-- [2] Reproduce · run as lab_a · expect ERROR 1365
CALL per_day(90000, 3);
CALL per_day(90000, 0);

-- [3] Check the cause · run as lab_a
SELECT routine_name, sql_mode FROM information_schema.routines
WHERE routine_schema = 'lab_a' AND routine_name = 'per_day';

-- [4] Fix · run as lab_a
DROP PROCEDURE per_day;
DELIMITER //
CREATE PROCEDURE per_day(IN p_total INT, IN p_days INT)
BEGIN
  DECLARE v DECIMAL(10,2);
  IF p_days <> 0 THEN
    SET v = p_total / p_days;
  END IF;
  SELECT v AS per_day;
END//
DELIMITER ;

-- [5] After the fix · run as lab_a · expect no error
CALL per_day(90000, 0);
```

Actual error output:

```
+----------+
| per_day  |
+----------+
| 30000.00 |
+----------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

ERROR 1365 (22012): Division by 0
```

After the fix:

```
+---------+
| per_day |
+---------+
|    NULL |
+---------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.01 sec)
```

## 14. A BEFORE INSERT trigger divides NEW values
<a id="14-before-insert-trigger"></a>

The INSERT itself has no division. The trigger receipts_unit computes NEW.amount / NEW.qty, qty is 0, and the INSERT fails with 1365.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1365 · A BEFORE INSERT trigger divides NEW values
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE receipts (id INT PRIMARY KEY, amount INT, qty INT, unit_price DECIMAL(10,2));

-- [2] Setup · run as root
CREATE TRIGGER lab_a.receipts_unit BEFORE INSERT ON lab_a.receipts
FOR EACH ROW SET NEW.unit_price = NEW.amount / NEW.qty;

-- [3] Reproduce · run as lab_a · expect ERROR 1365
INSERT INTO receipts (id, amount, qty) VALUES (1, 5000, 0);

-- [4] Check the cause · run as lab_a
SELECT trigger_name, action_timing, event_manipulation, action_statement
FROM information_schema.triggers WHERE event_object_table = 'receipts';

-- [5] Fix · run as root
DROP TRIGGER lab_a.receipts_unit;
CREATE TRIGGER lab_a.receipts_unit BEFORE INSERT ON lab_a.receipts
FOR EACH ROW SET NEW.unit_price = NEW.amount / NULLIF(NEW.qty, 0);

-- [6] After the fix · run as lab_a · expect no error
INSERT INTO receipts (id, amount, qty) VALUES (1, 5000, 0);
SELECT * FROM receipts;
```

Actual error output:

```
ERROR 1365 (22012): Division by 0
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+--------+------+------------+
| id | amount | qty  | unit_price |
+----+--------+------+------------+
|  1 |   5000 |    0 |       NULL |
+----+--------+------+------------+
1 row in set (0.00 sec)
```

## 15. A STORED generated column divides, and a row with a 0 divisor is inserted
<a id="15-stored-generated-column"></a>

ctr is a STORED column computed as clicks * 100 / views. Inserting a row with views = 0 raises 1365 even though the INSERT has no division in it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1365 · A STORED generated column divides, and a row with a 0 divisor is inserted
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE campaigns (id INT PRIMARY KEY, clicks INT, views INT,
  ctr DECIMAL(6,2) AS (clicks * 100 / views) STORED);
INSERT INTO campaigns (id, clicks, views) VALUES (1, 30, 1000);

-- [2] Reproduce · run as lab_a · expect ERROR 1365
INSERT INTO campaigns (id, clicks, views) VALUES (2, 0, 0);

-- [3] Check the cause · run as lab_a
SELECT column_name, extra, generation_expression FROM information_schema.columns
WHERE table_schema = 'lab_a' AND table_name = 'campaigns' AND column_name = 'ctr';

-- [4] Fix · run as lab_a
ALTER TABLE campaigns MODIFY ctr DECIMAL(6,2) AS (clicks * 100 / NULLIF(views, 0)) STORED;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO campaigns (id, clicks, views) VALUES (2, 0, 0);
SELECT * FROM campaigns;
```

Actual error output:

```
ERROR 1365 (22012): Division by 0
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+--------+-------+------+
| id | clicks | views | ctr  |
+----+--------+-------+------+
|  1 |     30 |  1000 | 3.00 |
|  2 |      0 |     0 | NULL |
+----+--------+-------+------+
2 rows in set (0.00 sec)
```

## 16. Adding a STORED generated column to a table that already has 0 divisors
<a id="16-add-stored-column-to-existing-rows"></a>

ALTER TABLE stock ADD turnover … AS (sold / on_hand) STORED computes and stores the value for every existing row. Item 2 has on_hand = 0, so the ALTER fails and no column is added.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1365 · Adding a STORED generated column to a table that already has 0 divisors
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock (item_id INT PRIMARY KEY, sold INT, on_hand INT);
INSERT INTO stock VALUES (1, 40, 200), (2, 15, 0), (3, 90, 30);

-- [2] Reproduce · run as lab_a · expect ERROR 1365
ALTER TABLE stock ADD turnover DECIMAL(8,2) AS (sold / on_hand) STORED;

-- [3] Check the cause · run as lab_a
SELECT item_id, sold, on_hand FROM stock WHERE on_hand = 0;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE stock ADD turnover DECIMAL(8,2) AS (sold / NULLIF(on_hand, 0)) STORED;
SELECT * FROM stock ORDER BY item_id;
```

Actual error output:

```
ERROR 1365 (22012): Division by 0
```

After the fix:

```
Query OK, 3 rows affected (0.04 sec)
Records: 3  Duplicates: 0  Warnings: 0

+---------+------+---------+----------+
| item_id | sold | on_hand | turnover |
+---------+------+---------+----------+
|       1 |   40 |     200 |     0.20 |
|       2 |   15 |       0 |     NULL |
|       3 |   90 |      30 |     3.00 |
+---------+------+---------+----------+
3 rows in set (0.00 sec)
```

## 17. Creating an index on a VIRTUAL generated column while some row has a 0 divisor
<a id="17-index-on-virtual-column"></a>

Adding the VIRTUAL column turnover raised no error because nothing is stored. Building an index has to compute every row, and that is when 1365 appears.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1365 · Creating an index on a VIRTUAL generated column while some row has a 0 divisor
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock (item_id INT PRIMARY KEY, sold INT, on_hand INT);
INSERT INTO stock VALUES (1, 40, 200), (2, 15, 0);
ALTER TABLE stock ADD turnover DECIMAL(8,2) AS (sold / on_hand) VIRTUAL;

-- [2] Reproduce · run as lab_a · expect ERROR 1365
ALTER TABLE stock ADD INDEX ix_turnover (turnover);

-- [3] Check the cause · run as lab_a
SELECT * FROM stock;
SHOW WARNINGS;

-- [4] Fix · run as lab_a
ALTER TABLE stock DROP COLUMN turnover,
  ADD turnover DECIMAL(8,2) AS (sold / NULLIF(on_hand, 0)) VIRTUAL;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE stock ADD INDEX ix_turnover (turnover);
```

Actual error output:

```
ERROR 1365 (22012): Division by 0
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0
```

## 18. A view queries fine, but CREATE TABLE … AS SELECT from it fails
<a id="18-create-table-from-a-view"></a>

The view v_unit uses amount / qty as is. SELECT * FROM v_unit returns NULL for line 2 with 1 warning. CREATE TABLE unit_backup AS SELECT from the same view stores data, so it raises 1365.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1365 · A view queries fine, but CREATE TABLE … AS SELECT from it fails
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE order_lines (line_id INT PRIMARY KEY, amount INT, qty INT);
INSERT INTO order_lines VALUES (1, 30000, 3), (2, 0, 0);
CREATE VIEW v_unit AS SELECT line_id, amount / qty AS unit_price FROM order_lines;

-- [2] Reproduce · run as lab_a · expect ERROR 1365
SELECT * FROM v_unit;
CREATE TABLE unit_backup AS SELECT * FROM v_unit;

-- [3] Check the cause · run as lab_a
SELECT * FROM v_unit;
SHOW WARNINGS;

-- [4] Fix · run as lab_a
CREATE OR REPLACE VIEW v_unit AS SELECT line_id, amount / NULLIF(qty, 0) AS unit_price FROM order_lines;

-- [5] After the fix · run as lab_a · expect no error
CREATE TABLE unit_backup AS SELECT * FROM v_unit;
SELECT * FROM unit_backup ORDER BY line_id;
```

Actual error output:

```
+---------+------------+
| line_id | unit_price |
+---------+------------+
|       1 | 10000.0000 |
|       2 |       NULL |
+---------+------------+
2 rows in set, 1 warning (0.00 sec)

ERROR 1365 (22012): Division by 0
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+---------+------------+
| line_id | unit_price |
+---------+------------+
|       1 | 10000.0000 |
|       2 |       NULL |
+---------+------------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1365](https://errorfixlab.96ssg.com/en/mysql-1365/). Outputs are copied from the verification run, not written by hand.
