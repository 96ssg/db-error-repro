# MySQL ERROR 3730 (HY000): Cannot drop table referenced by a foreign key constraint

Another table still has a foreign key pointing at the table you are dropping.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-3730/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-3730/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-3730/)

## Causes

1. [Dropping a parent table while a child table still references it](#1-drop-parent-table)
2. [A cleanup or re-create script drops the parent before the child](#2-drop-order-in-script)
3. [A table in another database references the table](#3-referenced-from-other-database)

## 1. Dropping a parent table while a child table still references it
<a id="1-drop-parent-table"></a>

orders.customer_id has a foreign key to customers, so DROP TABLE customers is refused even though there are no rows. The check is on the constraint, not the data.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3730 · Dropping a parent table while a child table still references it
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id));

-- [2] Reproduce · run as lab_a · expect ERROR 3730
DROP TABLE customers;

-- [3] Check · run as lab_a
SELECT table_name, constraint_name FROM information_schema.referential_constraints WHERE constraint_schema = 'lab_a' AND referenced_table_name = 'customers';

-- [4] Fix · run as lab_a
ALTER TABLE orders DROP FOREIGN KEY fk_orders_customer;

-- [5] After the fix · run as lab_a · expect no error
DROP TABLE customers;
SHOW TABLES;
```

Actual error output:

```
ERROR 3730 (HY000): Cannot drop table 'customers' referenced by a foreign key constraint 'fk_orders_customer' on table 'orders'.
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+-----------------+
| Tables_in_lab_a |
+-----------------+
| orders          |
+-----------------+
1 row in set (0.00 sec)
```

## 2. A cleanup or re-create script drops the parent before the child
<a id="2-drop-order-in-script"></a>

DROP TABLE IF EXISTS orders fails because order_lines still exists and references it. IF EXISTS only skips missing tables; it does not skip foreign key checks.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3730 · A cleanup or re-create script drops the parent before the child
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY);
CREATE TABLE order_lines (id INT PRIMARY KEY, order_id INT, CONSTRAINT fk_lines_order FOREIGN KEY (order_id) REFERENCES orders (id));

-- [2] Reproduce · run as lab_a · expect ERROR 3730
DROP TABLE IF EXISTS orders;

-- [3] Check · run as lab_a
SELECT table_name, constraint_name, referenced_table_name FROM information_schema.referential_constraints WHERE constraint_schema = 'lab_a';

-- [4] After the fix · run as lab_a · expect no error
DROP TABLE IF EXISTS order_lines, orders;
SHOW TABLES;
```

Actual error output:

```
ERROR 3730 (HY000): Cannot drop table 'orders' referenced by a foreign key constraint 'fk_lines_order' on table 'order_lines'.
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

Empty set (0.00 sec)
```

## 3. A table in another database references the table
<a id="3-referenced-from-other-database"></a>

Dropping shop.stock and shop.products together still fails: the message names fk_sales_product on table sales, which lives in the report database. The message does not show the database name, so it is easy to miss.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3730 · A table in another database references the table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.products (id INT PRIMARY KEY);
CREATE TABLE shop.stock (id INT PRIMARY KEY, product_id INT, CONSTRAINT fk_stock_product FOREIGN KEY (product_id) REFERENCES shop.products (id));
CREATE DATABASE report;
CREATE TABLE report.sales (id INT PRIMARY KEY, product_id INT, CONSTRAINT fk_sales_product FOREIGN KEY (product_id) REFERENCES shop.products (id));

-- [2] Reproduce · run as root · expect ERROR 3730
DROP TABLE shop.stock, shop.products;

-- [3] Check · run as root
SELECT constraint_schema, table_name, constraint_name FROM information_schema.referential_constraints WHERE unique_constraint_schema = 'shop' AND referenced_table_name = 'products';

-- [4] Fix · run as root
ALTER TABLE report.sales DROP FOREIGN KEY fk_sales_product;

-- [5] After the fix · run as root · expect no error
DROP TABLE shop.stock, shop.products;
SHOW TABLES FROM shop;
```

Actual error output:

```
ERROR 3730 (HY000): Cannot drop table 'products' referenced by a foreign key constraint 'fk_sales_product' on table 'sales'.
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

Empty set (0.00 sec)
```

---
Source: [ErrorFixLab — 3730](https://errorfixlab.96ssg.com/en/mysql-3730/). Outputs are copied from the verification run, not written by hand.
