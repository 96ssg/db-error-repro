# MySQL ERROR 1356 (HY000): View 'lab_a.customer_v' references invalid table(s) or column(s) or function(s) or definer/invoker of view lack rights to use them

Something the view depends on is gone or no longer accessible to the view's definer.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1356/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1356/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1356/)

## Causes

1. [A column used by the view was renamed](#1-column-renamed)
2. [The base table was renamed (or dropped)](#2-base-table-renamed)
3. [The view's DEFINER lost the privilege on the base table](#3-definer-lost-privilege)

## 1. A column used by the view was renamed
<a id="1-column-renamed"></a>

customer_v selects phone, and then customers.phone was renamed to mobile. The view still refers to phone.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1356 · A column used by the view was renamed
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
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
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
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
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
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

---
Source: [ErrorFixLab — 1356](https://errorfixlab.96ssg.com/en/mysql-1356/). Outputs are copied from the verification run, not written by hand.
