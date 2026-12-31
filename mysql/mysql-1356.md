# MySQL ERROR 1356 (HY000): View 'lab_a.customer_v' references invalid table(s) or column(s) or function(s) or definer/invoker of view lack rights to use them

Something the view depends on is gone or no longer accessible to the view's definer.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-31

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1356/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1356/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1356/)

## Causes

1. [A column used by the view was renamed](#1-column-renamed)
2. [The base table was renamed (or dropped)](#2-base-table-renamed)
3. [The view's DEFINER lost the privilege on the base table](#3-definer-lost-privilege)
4. [A SELECT * view after a column was dropped](#4-star-view-lost-a-column)
5. [The view reads another view that was dropped](#5-inner-view-dropped)
6. [A UNION view still includes a monthly table that was cleaned up](#6-oldest-monthly-table-dropped)
7. [The table was swapped for a new copy that lacks a column](#7-swapped-in-table-misses-a-column)
8. [The view calls a stored function that no longer exists](#8-stored-function-dropped)
9. [The column was renamed, and only the function used it](#9-column-renamed-inside-the-function)
10. [mysqldump stops with 1356 on a view nobody uses](#10-backup-stops-at-a-forgotten-view)
11. [The DEFINER account was dropped and created again](#11-definer-recreated-without-grants)
12. [SQL SECURITY INVOKER: the reader also needs the table](#12-invoker-view-needs-the-table-right-too)
13. [The definer's privilege comes from a role that is not a default role](#13-definer-right-comes-from-an-inactive-role)
14. [The definer lost EXECUTE on a function in the view](#14-definer-cannot-run-the-function)
15. [Column-level privileges leave out one column of the view](#15-column-grant-leaves-out-one-column)
16. [sys.innodb_lock_waits as a user other than root](#16-sys-innodb-lock-waits-as-an-app-user)

## 1. A column used by the view was renamed
<a id="1-column-renamed"></a>

customer_v selects phone, and then customers.phone was renamed to mobile. The view still refers to phone.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1356 · A column used by the view was renamed
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (cust_id INT PRIMARY KEY, cust_name VARCHAR(50), phone VARCHAR(20));
INSERT INTO customers VALUES (1, 'Kim', '010-1111-2222');
CREATE VIEW customer_v AS SELECT cust_id, cust_name, phone FROM customers;
ALTER TABLE customers RENAME COLUMN phone TO mobile;

-- [2] Reproduce · run as lab_a · expect ERROR 1356
SELECT * FROM customer_v;

-- [3] Check the cause · run as lab_a
CHECK TABLE customer_v;

-- [4] Fix · run as lab_a
CREATE OR REPLACE VIEW customer_v AS SELECT cust_id, cust_name, mobile AS phone FROM customers;

-- [5] After the fix · run as lab_a · expect no error
SELECT * FROM customer_v;
```

Actual error output:

```
ERROR 1356 (HY000): View 'lab_a.customer_v' references invalid table(s) or column(s) or function(s) or definer/invoker of view lack rights to use them
```

After the fix:

```
+---------+-----------+---------------+
| cust_id | cust_name | phone         |
+---------+-----------+---------------+
|       1 | Kim       | 010-1111-2222 |
+---------+-----------+---------------+
1 row in set (0.00 sec)
```

## 2. The base table was renamed (or dropped)
<a id="2-base-table-renamed"></a>

order_sum_v reads from orders, which was renamed to orders_2026 (for example, when archiving a year). The view still points to orders.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1356 · The base table was renamed (or dropped)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (order_id INT PRIMARY KEY, amount INT);
INSERT INTO orders VALUES (1, 100), (2, 200);
CREATE VIEW order_sum_v AS SELECT COUNT(*) AS cnt, SUM(amount) AS total FROM orders;
RENAME TABLE orders TO orders_2026;

-- [2] Reproduce · run as lab_a · expect ERROR 1356
SELECT * FROM order_sum_v;

-- [3] Check the cause · run as lab_a
SELECT table_name, table_type FROM information_schema.tables WHERE table_schema = DATABASE() ORDER BY table_name;

-- [4] Fix · run as lab_a
CREATE OR REPLACE VIEW order_sum_v AS SELECT COUNT(*) AS cnt, SUM(amount) AS total FROM orders_2026;

-- [5] After the fix · run as lab_a · expect no error
SELECT * FROM order_sum_v;
```

Actual error output:

```
ERROR 1356 (HY000): View 'lab_a.order_sum_v' references invalid table(s) or column(s) or function(s) or definer/invoker of view lack rights to use them
```

After the fix:

```
+-----+-------+
| cnt | total |
+-----+-------+
|   2 |   300 |
+-----+-------+
1 row in set (0.00 sec)
```

## 3. The view's DEFINER lost the privilege on the base table
<a id="3-definer-lost-privilege"></a>

lab_b created order_report_v on shop.orders while it had SELECT. Later the SELECT privilege was revoked. The view runs with the definer's rights (SQL SECURITY DEFINER), so it fails even for its owner.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1356 · The view's DEFINER lost the privilege on the base table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (order_id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 100), (2, 200);
GRANT SELECT ON shop.orders TO lab_b;

-- [2] Setup · run as lab_b
CREATE VIEW order_report_v AS SELECT order_id, amount FROM shop.orders;

-- [3] Setup · run as root
REVOKE SELECT ON shop.orders FROM lab_b;

-- [4] Reproduce · run as lab_b · expect ERROR 1356
SELECT * FROM order_report_v;

-- [5] Check the cause · run as lab_b
SELECT definer, security_type FROM information_schema.views WHERE table_name = 'order_report_v';
SHOW GRANTS;

-- [6] Fix · run as root
GRANT SELECT ON shop.orders TO lab_b;

-- [7] After the fix · run as lab_b · expect no error
SELECT * FROM order_report_v;
```

Actual error output:

```
ERROR 1356 (HY000): View 'lab_b.order_report_v' references invalid table(s) or column(s) or function(s) or definer/invoker of view lack rights to use them
```

After the fix:

```
+----------+--------+
| order_id | amount |
+----------+--------+
|        1 |    100 |
|        2 |    200 |
+----------+--------+
2 rows in set (0.00 sec)
```

## 4. A SELECT * view after a column was dropped
<a id="4-star-view-lost-a-column"></a>

SELECT * is not kept as a star. MySQL wrote out the three columns when the view was created, fax included. After fax was dropped, even a query that asks only for cust_id and cust_name fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1356 · A SELECT * view after a column was dropped
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (cust_id INT PRIMARY KEY, cust_name VARCHAR(50), fax VARCHAR(20));
INSERT INTO customers VALUES (1, 'Kim', NULL), (2, 'Lee', NULL);
CREATE VIEW customer_all_v AS SELECT * FROM customers;
ALTER TABLE customers DROP COLUMN fax;

-- [2] Reproduce · run as lab_a · expect ERROR 1356
SELECT cust_id, cust_name FROM customer_all_v;

-- [3] Check the cause · run as lab_a
SELECT view_definition FROM information_schema.views WHERE table_name = 'customer_all_v';

-- [4] Fix · run as lab_a
CREATE OR REPLACE VIEW customer_all_v AS SELECT * FROM customers;

-- [5] After the fix · run as lab_a · expect no error
SELECT cust_id, cust_name FROM customer_all_v;
```

Actual error output:

```
ERROR 1356 (HY000): View 'lab_a.customer_all_v' references invalid table(s) or column(s) or function(s) or definer/invoker of view lack rights to use them
```

After the fix:

```
+---------+-----------+
| cust_id | cust_name |
+---------+-----------+
|       1 | Kim       |
|       2 | Lee       |
+---------+-----------+
2 rows in set (0.00 sec)
```

## 5. The view reads another view that was dropped
<a id="5-inner-view-dropped"></a>

paid_total_v is built on paid_orders_v. DROP VIEW removed the inner view without a warning, and the error names only the outer one.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1356 · The view reads another view that was dropped
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (order_id INT PRIMARY KEY, status VARCHAR(10), amount INT);
INSERT INTO orders VALUES (1, 'paid', 100), (2, 'cancelled', 200), (3, 'paid', 50);
CREATE VIEW paid_orders_v AS SELECT order_id, amount FROM orders WHERE status = 'paid';
CREATE VIEW paid_total_v AS SELECT SUM(amount) AS total FROM paid_orders_v;
DROP VIEW paid_orders_v;

-- [2] Reproduce · run as lab_a · expect ERROR 1356
SELECT * FROM paid_total_v;

-- [3] Check the cause · run as lab_a
SELECT u.view_name, u.table_schema, u.table_name AS missing_table
FROM information_schema.view_table_usage u
LEFT JOIN information_schema.tables t
  ON t.table_schema = u.table_schema AND t.table_name = u.table_name
WHERE u.view_schema = DATABASE() AND t.table_name IS NULL;

-- [4] Fix · run as lab_a
CREATE VIEW paid_orders_v AS SELECT order_id, amount FROM orders WHERE status = 'paid';

-- [5] After the fix · run as lab_a · expect no error
SELECT * FROM paid_total_v;
```

Actual error output:

```
ERROR 1356 (HY000): View 'lab_a.paid_total_v' references invalid table(s) or column(s) or function(s) or definer/invoker of view lack rights to use them
```

After the fix:

```
+-------+
| total |
+-------+
|   150 |
+-------+
1 row in set (0.00 sec)
```

## 6. A UNION view still includes a monthly table that was cleaned up
<a id="6-oldest-monthly-table-dropped"></a>

The query wants only December, but the view opens all of its tables. Dropping sales_202510 broke every month.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1356 · A UNION view still includes a monthly table that was cleaned up
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE sales_202510 (id INT PRIMARY KEY, amount INT);
CREATE TABLE sales_202511 (id INT PRIMARY KEY, amount INT);
CREATE TABLE sales_202512 (id INT PRIMARY KEY, amount INT);
INSERT INTO sales_202511 VALUES (1, 300);
INSERT INTO sales_202512 VALUES (1, 500);
CREATE VIEW sales_recent_v AS
  SELECT '2025-10' AS month, amount FROM sales_202510
  UNION ALL SELECT '2025-11', amount FROM sales_202511
  UNION ALL SELECT '2025-12', amount FROM sales_202512;
DROP TABLE sales_202510;

-- [2] Reproduce · run as lab_a · expect ERROR 1356
SELECT * FROM sales_recent_v WHERE month = '2025-12';

-- [3] Check the cause · run as lab_a
SELECT u.view_name, u.table_schema, u.table_name AS missing_table
FROM information_schema.view_table_usage u
LEFT JOIN information_schema.tables t
  ON t.table_schema = u.table_schema AND t.table_name = u.table_name
WHERE u.view_schema = DATABASE() AND t.table_name IS NULL;

-- [4] Fix · run as lab_a
CREATE OR REPLACE VIEW sales_recent_v AS
  SELECT '2025-11' AS month, amount FROM sales_202511
  UNION ALL SELECT '2025-12', amount FROM sales_202512;

-- [5] After the fix · run as lab_a · expect no error
SELECT * FROM sales_recent_v WHERE month = '2025-12';
```

Actual error output:

```
ERROR 1356 (HY000): View 'lab_a.sales_recent_v' references invalid table(s) or column(s) or function(s) or definer/invoker of view lack rights to use them
```

After the fix:

```
+---------+--------+
| month   | amount |
+---------+--------+
| 2025-12 |    500 |
+---------+--------+
1 row in set (0.00 sec)
```

## 7. The table was swapped for a new copy that lacks a column
<a id="7-swapped-in-table-misses-a-column"></a>

orders_new was filled and renamed to orders. The name exists, so it looks fine, but the copy was made without coupon_code.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1356 · The table was swapped for a new copy that lacks a column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (order_id INT PRIMARY KEY, amount INT, coupon_code VARCHAR(20));
INSERT INTO orders VALUES (1, 100, 'WELCOME');
CREATE VIEW coupon_orders_v AS SELECT order_id, coupon_code FROM orders WHERE coupon_code IS NOT NULL;
CREATE TABLE orders_new (order_id BIGINT PRIMARY KEY, amount INT);
INSERT INTO orders_new SELECT order_id, amount FROM orders;
RENAME TABLE orders TO orders_old, orders_new TO orders;

-- [2] Reproduce · run as lab_a · expect ERROR 1356
SELECT * FROM coupon_orders_v;

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name FROM information_schema.columns WHERE table_schema = DATABASE() AND table_name IN ('orders', 'orders_old') ORDER BY table_name, ordinal_position;

-- [4] Fix · run as lab_a
ALTER TABLE orders ADD COLUMN coupon_code VARCHAR(20);
UPDATE orders o JOIN orders_old p ON p.order_id = o.order_id SET o.coupon_code = p.coupon_code;

-- [5] After the fix · run as lab_a · expect no error
SELECT * FROM coupon_orders_v;
```

Actual error output:

```
ERROR 1356 (HY000): View 'lab_a.coupon_orders_v' references invalid table(s) or column(s) or function(s) or definer/invoker of view lack rights to use them
```

After the fix:

```
+----------+-------------+
| order_id | coupon_code |
+----------+-------------+
|        1 | WELCOME     |
+----------+-------------+
1 row in set (0.00 sec)
```

## 8. The view calls a stored function that no longer exists
<a id="8-stored-function-dropped"></a>

The table and its columns are all there. What is missing is with_vat, a function called in the view.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1356 · The view calls a stored function that no longer exists
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE items (item_id INT PRIMARY KEY, price INT);
INSERT INTO items VALUES (1, 1000), (2, 2500);

-- [2] Setup · run as root
CREATE FUNCTION lab_a.with_vat(p INT) RETURNS INT DETERMINISTIC RETURN ROUND(p * 1.1);

-- [3] Setup · run as lab_a
CREATE VIEW item_price_v AS SELECT item_id, with_vat(price) AS price_vat FROM items;

-- [4] Setup · run as root
DROP FUNCTION lab_a.with_vat;

-- [5] Reproduce · run as lab_a · expect ERROR 1356
SELECT * FROM item_price_v;

-- [6] Check the cause · run as lab_a
SELECT view_definition FROM information_schema.views WHERE table_name = 'item_price_v';
SELECT routine_name FROM information_schema.routines WHERE routine_schema = DATABASE();

-- [7] Fix · run as root
CREATE FUNCTION lab_a.with_vat(p INT) RETURNS INT DETERMINISTIC RETURN ROUND(p * 1.1);

-- [8] After the fix · run as lab_a · expect no error
SELECT * FROM item_price_v;
```

Actual error output:

```
ERROR 1356 (HY000): View 'lab_a.item_price_v' references invalid table(s) or column(s) or function(s) or definer/invoker of view lack rights to use them
```

After the fix:

```
+---------+-----------+
| item_id | price_vat |
+---------+-----------+
|       1 |      1100 |
|       2 |      2750 |
+---------+-----------+
2 rows in set (0.00 sec)
```

## 9. The column was renamed, and only the function used it
<a id="9-column-renamed-inside-the-function"></a>

The view reads orders, which did not change. It calls customer_name(), and that function still selects cust_name, a column renamed to full_name. The message says nothing about the function.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1356 · The column was renamed, and only the function used it
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (cust_id INT PRIMARY KEY, cust_name VARCHAR(50));
CREATE TABLE orders (order_id INT PRIMARY KEY, cust_id INT);
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO orders VALUES (10, 1), (11, 2);

-- [2] Setup · run as root
CREATE FUNCTION lab_a.customer_name(p_id INT) RETURNS VARCHAR(50) READS SQL DATA
  RETURN (SELECT cust_name FROM lab_a.customers WHERE cust_id = p_id);

-- [3] Setup · run as lab_a
CREATE VIEW order_list_v AS SELECT order_id, customer_name(cust_id) AS customer FROM orders;
ALTER TABLE customers RENAME COLUMN cust_name TO full_name;

-- [4] Reproduce · run as lab_a · expect ERROR 1356
SELECT * FROM order_list_v;

-- [5] Check the cause · run as root
SELECT specific_name FROM information_schema.view_routine_usage WHERE table_name = 'order_list_v';
SELECT routine_definition FROM information_schema.routines WHERE routine_name = 'customer_name';
SELECT column_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'customers' ORDER BY ordinal_position;

-- [6] Fix · run as root
DROP FUNCTION lab_a.customer_name;
CREATE FUNCTION lab_a.customer_name(p_id INT) RETURNS VARCHAR(50) READS SQL DATA
  RETURN (SELECT full_name FROM lab_a.customers WHERE cust_id = p_id);

-- [7] After the fix · run as lab_a · expect no error
SELECT * FROM order_list_v;
```

Actual error output:

```
ERROR 1356 (HY000): View 'lab_a.order_list_v' references invalid table(s) or column(s) or function(s) or definer/invoker of view lack rights to use them
```

After the fix:

```
+----------+----------+
| order_id | customer |
+----------+----------+
|       10 | Kim      |
|       11 | Lee      |
+----------+----------+
2 rows in set (0.00 sec)
```

## 10. mysqldump stops with 1356 on a view nobody uses
<a id="10-backup-stops-at-a-forgotten-view"></a>

SHOW FIELDS is the statement mysqldump quotes when a view is broken. The forgotten view here is old_coupon_v, whose table was dropped long ago.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1356 · mysqldump stops with 1356 on a view nobody uses
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, email VARCHAR(50));
CREATE TABLE coupons_2019 (id INT PRIMARY KEY, member_id INT);
CREATE VIEW member_v AS SELECT id, email FROM members;
CREATE VIEW old_coupon_v AS SELECT id, member_id FROM coupons_2019;
DROP TABLE coupons_2019;

-- [2] Reproduce · run as lab_a · expect ERROR 1356
SHOW FIELDS FROM old_coupon_v;

-- [3] Check the cause · run as lab_a
SELECT table_name AS broken_view FROM information_schema.tables
WHERE table_schema = DATABASE() AND table_comment LIKE '%references invalid%';

-- [4] Fix · run as lab_a
DROP VIEW old_coupon_v;

-- [5] After the fix · run as lab_a · expect no error
SHOW FULL TABLES;
SHOW FIELDS FROM member_v;
```

Actual error output:

```
ERROR 1356 (HY000): View 'lab_a.old_coupon_v' references invalid table(s) or column(s) or function(s) or definer/invoker of view lack rights to use them
```

After the fix:

```
+-----------------+------------+
| Tables_in_lab_a | Table_type |
+-----------------+------------+
| member_v        | VIEW       |
| members         | BASE TABLE |
+-----------------+------------+
2 rows in set (0.00 sec)

+-------+-------------+------+-----+---------+-------+
| Field | Type        | Null | Key | Default | Extra |
+-------+-------------+------+-----+---------+-------+
| id    | int         | NO   |     | NULL    |       |
| email | varchar(50) | YES  |     | NULL    |       |
+-------+-------------+------+-----+---------+-------+
2 rows in set (0.00 sec)
```

## 11. The DEFINER account was dropped and created again
<a id="11-definer-recreated-without-grants"></a>

The view runs as report@%. The account exists again, but the grants went away with DROP USER, so the view cannot read shop.orders.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1356 · The DEFINER account was dropped and created again
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (order_id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 100), (2, 200);
CREATE USER 'report'@'%' IDENTIFIED BY 'Rep_1234';
GRANT SELECT ON shop.orders TO 'report'@'%';
CREATE DEFINER = 'report'@'%' VIEW shop.daily_v AS SELECT COUNT(*) AS cnt, SUM(amount) AS total FROM shop.orders;
GRANT SELECT ON shop.daily_v TO lab_a;
DROP USER 'report'@'%';
CREATE USER 'report'@'%' IDENTIFIED BY 'New_5678';

-- [2] Reproduce · run as lab_a · expect ERROR 1356
SELECT * FROM shop.daily_v;

-- [3] Check the cause · run as root
SELECT definer FROM information_schema.views WHERE table_name = 'daily_v';
SHOW GRANTS FOR 'report'@'%';

-- [4] Fix · run as root
GRANT SELECT ON shop.orders TO 'report'@'%';

-- [5] After the fix · run as lab_a · expect no error
SELECT * FROM shop.daily_v;
```

Actual error output:

```
ERROR 1356 (HY000): View 'shop.daily_v' references invalid table(s) or column(s) or function(s) or definer/invoker of view lack rights to use them
```

After the fix:

```
+-----+-------+
| cnt | total |
+-----+-------+
|   2 |   300 |
+-----+-------+
1 row in set (0.00 sec)
```

## 12. SQL SECURITY INVOKER: the reader also needs the table
<a id="12-invoker-view-needs-the-table-right-too"></a>

lab_a was granted SELECT on the view, which is usually enough. This view is INVOKER, so it runs with the reader's privileges, and lab_a has none on shop.employees.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1356 · SQL SECURITY INVOKER: the reader also needs the table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.employees (emp_id INT PRIMARY KEY, emp_name VARCHAR(20), salary INT);
INSERT INTO shop.employees VALUES (1, 'Kim', 5000), (2, 'Lee', 6000);
CREATE SQL SECURITY INVOKER VIEW shop.employee_v AS SELECT emp_id, emp_name FROM shop.employees;
GRANT SELECT ON shop.employee_v TO lab_a;

-- [2] Reproduce · run as lab_a · expect ERROR 1356
SELECT * FROM shop.employee_v;

-- [3] Check the cause · run as lab_a
SELECT security_type FROM information_schema.views WHERE table_name = 'employee_v';
SHOW GRANTS;

-- [4] Fix · run as root
ALTER SQL SECURITY DEFINER VIEW shop.employee_v AS SELECT emp_id, emp_name FROM shop.employees;

-- [5] After the fix · run as lab_a · expect no error
SELECT * FROM shop.employee_v;
```

Actual error output:

```
ERROR 1356 (HY000): View 'shop.employee_v' references invalid table(s) or column(s) or function(s) or definer/invoker of view lack rights to use them
```

After the fix:

```
+--------+----------+
| emp_id | emp_name |
+--------+----------+
|      1 | Kim      |
|      2 | Lee      |
+--------+----------+
2 rows in set (0.00 sec)
```

## 13. The definer's privilege comes from a role that is not a default role
<a id="13-definer-right-comes-from-an-inactive-role"></a>

The same session reads shop.orders directly and then fails on the view. SET ROLE applies to the session. The view checks its definer separately, and there the role is not active.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1356 · The definer's privilege comes from a role that is not a default role
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (order_id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 100), (2, 200);
CREATE ROLE shop_read;
GRANT SELECT ON shop.orders TO shop_read;
GRANT shop_read TO lab_b;

-- [2] Setup · run as lab_b
SET ROLE shop_read;
CREATE VIEW order_report_v AS SELECT order_id, amount FROM shop.orders;

-- [3] Reproduce · run as lab_b · expect ERROR 1356
SET ROLE shop_read;
SELECT * FROM shop.orders;
SELECT * FROM order_report_v;

-- [4] Check the cause · run as root
SELECT * FROM mysql.default_roles;
SHOW GRANTS FOR lab_b;

-- [5] Fix · run as root
SET DEFAULT ROLE shop_read TO lab_b;

-- [6] After the fix · run as lab_b · expect no error
SET ROLE shop_read;
SELECT * FROM shop.orders;
SELECT * FROM order_report_v;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

+----------+--------+
| order_id | amount |
+----------+--------+
|        1 |    100 |
|        2 |    200 |
+----------+--------+
2 rows in set (0.00 sec)

ERROR 1356 (HY000): View 'lab_b.order_report_v' references invalid table(s) or column(s) or function(s) or definer/invoker of view lack rights to use them
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+----------+--------+
| order_id | amount |
+----------+--------+
|        1 |    100 |
|        2 |    200 |
+----------+--------+
2 rows in set (0.00 sec)

+----------+--------+
| order_id | amount |
+----------+--------+
|        1 |    100 |
|        2 |    200 |
+----------+--------+
2 rows in set (0.00 sec)
```

## 14. The definer lost EXECUTE on a function in the view
<a id="14-definer-cannot-run-the-function"></a>

shop.with_vat still exists, and lab_b owns the table. Only the right to run the function was revoked, and the error is the same as if it had been dropped.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1356 · The definer lost EXECUTE on a function in the view
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE FUNCTION shop.with_vat(p INT) RETURNS INT DETERMINISTIC RETURN ROUND(p * 1.1);
GRANT EXECUTE ON FUNCTION shop.with_vat TO lab_b;

-- [2] Setup · run as lab_b
CREATE TABLE items (item_id INT PRIMARY KEY, price INT);
INSERT INTO items VALUES (1, 1000), (2, 2500);
CREATE VIEW item_price_v AS SELECT item_id, shop.with_vat(price) AS price_vat FROM items;

-- [3] Setup · run as root
REVOKE EXECUTE ON FUNCTION shop.with_vat FROM lab_b;

-- [4] Reproduce · run as lab_b · expect ERROR 1356
SELECT * FROM item_price_v;

-- [5] Check the cause · run as lab_b
SELECT view_definition FROM information_schema.views WHERE table_name = 'item_price_v';
SHOW GRANTS;

-- [6] Fix · run as root
GRANT EXECUTE ON FUNCTION shop.with_vat TO lab_b;

-- [7] After the fix · run as lab_b · expect no error
SELECT * FROM item_price_v;
```

Actual error output:

```
ERROR 1356 (HY000): View 'lab_b.item_price_v' references invalid table(s) or column(s) or function(s) or definer/invoker of view lack rights to use them
```

After the fix:

```
+---------+-----------+
| item_id | price_vat |
+---------+-----------+
|       1 |      1100 |
|       2 |      2750 |
+---------+-----------+
2 rows in set (0.00 sec)
```

## 15. Column-level privileges leave out one column of the view
<a id="15-column-grant-leaves-out-one-column"></a>

SELECT on the whole table was replaced with SELECT on two columns. emp_name still works through the view. The query fails as soon as it includes salary.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1356 · Column-level privileges leave out one column of the view
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE hr;
CREATE TABLE hr.employees (emp_id INT PRIMARY KEY, emp_name VARCHAR(20), salary INT);
INSERT INTO hr.employees VALUES (1, 'Kim', 5000), (2, 'Lee', 6000);
GRANT SELECT ON hr.employees TO lab_b;

-- [2] Setup · run as lab_b
CREATE VIEW payroll_v AS SELECT emp_name, salary FROM hr.employees;

-- [3] Setup · run as root
REVOKE SELECT ON hr.employees FROM lab_b;
GRANT SELECT (emp_id, emp_name) ON hr.employees TO lab_b;

-- [4] Reproduce · run as lab_b · expect ERROR 1356
SELECT emp_name FROM payroll_v;
SELECT emp_name, salary FROM payroll_v;

-- [5] Check the cause · run as lab_b
SELECT view_definition FROM information_schema.views WHERE table_name = 'payroll_v';
SHOW GRANTS;

-- [6] Fix · run as lab_b
CREATE OR REPLACE VIEW payroll_v AS SELECT emp_id, emp_name FROM hr.employees;

-- [7] After the fix · run as lab_b · expect no error
SELECT * FROM payroll_v;
```

Actual error output:

```
+----------+
| emp_name |
+----------+
| Kim      |
| Lee      |
+----------+
2 rows in set (0.00 sec)

ERROR 1356 (HY000): View 'lab_b.payroll_v' references invalid table(s) or column(s) or function(s) or definer/invoker of view lack rights to use them
```

After the fix:

```
+--------+----------+
| emp_id | emp_name |
+--------+----------+
|      1 | Kim      |
|      2 | Lee      |
+--------+----------+
2 rows in set (0.00 sec)
```

## 16. sys.innodb_lock_waits as a user other than root
<a id="16-sys-innodb-lock-waits-as-an-app-user"></a>

The sys view is not broken. It is an INVOKER view over performance_schema and also calls functions in sys, so SELECT on sys alone is not enough.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1356 · sys.innodb_lock_waits as a user other than root
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
GRANT SELECT ON sys.* TO lab_a;

-- [2] Reproduce · run as lab_a · expect ERROR 1356
SELECT waiting_pid, blocking_pid, wait_age_secs FROM sys.innodb_lock_waits;

-- [3] Check the cause · run as lab_a
SELECT security_type FROM information_schema.views WHERE table_schema = 'sys' AND table_name = 'innodb_lock_waits';
SHOW GRANTS;

-- [4] Fix · run as root
GRANT SELECT ON performance_schema.* TO lab_a;
GRANT EXECUTE ON sys.* TO lab_a;
GRANT PROCESS ON *.* TO lab_a;

-- [5] After the fix · run as lab_a · expect no error
SELECT waiting_pid, blocking_pid, wait_age_secs FROM sys.innodb_lock_waits;
```

Actual error output:

```
ERROR 1356 (HY000): View 'sys.innodb_lock_waits' references invalid table(s) or column(s) or function(s) or definer/invoker of view lack rights to use them
```

After the fix:

```
Empty set (0.00 sec)
```

---
Source: [ErrorFixLab — 1356](https://errorfixlab.96ssg.com/en/mysql-1356/). Outputs are copied from the verification run, not written by hand.
