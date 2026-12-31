# MySQL ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails

Rows in a child table still reference the parent row you are deleting or whose key you are changing.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-31

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1451/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1451/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1451/)

## Causes

1. [Deleting a parent row that still has child rows](#1-delete-parent-with-children)
2. [Deleting header rows (orders) that have detail rows (order lines)](#2-delete-order-with-lines-cascade)
3. [Changing a parent key value that child rows reference](#3-update-parent-key)
4. [The child table is in another database](#4-child-in-another-database)
5. [A cleanup query also picks customers with orders in another status](#5-cleanup-with-not-in-subquery)
6. [REPLACE INTO used to rename a parent row](#6-replace-into-parent-row)
7. [Deleting a parent that is only an optional reference (a coupon)](#7-optional-reference-set-null)
8. [ON DELETE CASCADE is set, but a grandchild table blocks it](#8-cascade-blocked-by-grandchild)
9. [Deleting parent and child in one multi-table DELETE](#9-multi-table-delete-order)
10. [Deleting a manager row in a self-referencing table](#10-self-referencing-manager)
11. [Deleting parent and child rows of a tree table in one statement](#11-delete-tree-in-one-statement)
12. [A duplicate cleanup deletes a duplicate row that has orders](#12-dedupe-removes-referenced-row)

## 1. Deleting a parent row that still has child rows
<a id="1-delete-parent-with-children"></a>

Customer 1 has two orders (10 and 11) in orders. The foreign key has no ON DELETE action, so MySQL refuses to delete the customer.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1451 · Deleting a parent row that still has child rows
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO orders VALUES (10, 1), (11, 1);

-- [2] Reproduce · run as lab_a · expect ERROR 1451
DELETE FROM customers WHERE id = 1;

-- [3] Check the cause · run as lab_a
SELECT table_name, constraint_name, delete_rule
FROM information_schema.referential_constraints
WHERE constraint_schema = DATABASE() AND referenced_table_name = 'customers';
SELECT id, customer_id FROM orders WHERE customer_id = 1;

-- [4] Fix · run as lab_a
DELETE FROM orders WHERE customer_id = 1;

-- [5] After the fix · run as lab_a · expect no error
DELETE FROM customers WHERE id = 1;
SELECT * FROM customers;
```

Actual error output:

```
ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails (`lab_a`.`orders`, CONSTRAINT `fk_orders_customer` FOREIGN KEY (`customer_id`) REFERENCES `customers` (`id`))
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+------+
| id | name |
+----+------+
|  2 | Lee  |
+----+------+
1 row in set (0.00 sec)
```

## 2. Deleting header rows (orders) that have detail rows (order lines)
<a id="2-delete-order-with-lines-cascade"></a>

Deleting canceled orders fails because order 1 still has two lines in order_lines. This header/detail pattern is the most common place to hit 1451 in business systems.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1451 · Deleting header rows (orders) that have detail rows (order lines)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, status VARCHAR(10));
CREATE TABLE order_lines (id INT PRIMARY KEY, order_id INT, item VARCHAR(20), CONSTRAINT fk_lines_order FOREIGN KEY (order_id) REFERENCES orders (id));
INSERT INTO orders VALUES (1, 'CANCELED'), (2, 'PAID');
INSERT INTO order_lines VALUES (1, 1, 'pen'), (2, 1, 'cup'), (3, 2, 'book');

-- [2] Reproduce · run as lab_a · expect ERROR 1451
DELETE FROM orders WHERE status = 'CANCELED';

-- [3] Check the cause · run as lab_a
SELECT constraint_name, delete_rule
FROM information_schema.referential_constraints
WHERE constraint_schema = DATABASE() AND table_name = 'order_lines';
SELECT o.id, o.status, COUNT(l.id) AS lines_left
FROM orders o JOIN order_lines l ON l.order_id = o.id
WHERE o.status = 'CANCELED' GROUP BY o.id, o.status;

-- [4] Fix · run as lab_a
ALTER TABLE order_lines DROP FOREIGN KEY fk_lines_order;
ALTER TABLE order_lines ADD CONSTRAINT fk_lines_order FOREIGN KEY (order_id) REFERENCES orders (id) ON DELETE CASCADE;

-- [5] After the fix · run as lab_a · expect no error
DELETE FROM orders WHERE status = 'CANCELED';
SELECT * FROM order_lines ORDER BY id;
```

Actual error output:

```
ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails (`lab_a`.`order_lines`, CONSTRAINT `fk_lines_order` FOREIGN KEY (`order_id`) REFERENCES `orders` (`id`))
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+----------+------+
| id | order_id | item |
+----+----------+------+
|  3 |        2 | book |
+----+----------+------+
1 row in set (0.00 sec)
```

## 3. Changing a parent key value that child rows reference
<a id="3-update-parent-key"></a>

Employee 1 references department code SL. Renaming the code to SALES would leave the employee pointing at a value that no longer exists, so the UPDATE fails with the same 1451.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1451 · Changing a parent key value that child rows reference
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE depts (code VARCHAR(10) PRIMARY KEY, name VARCHAR(50));
CREATE TABLE emps (id INT PRIMARY KEY, dept_code VARCHAR(10), CONSTRAINT fk_emps_dept FOREIGN KEY (dept_code) REFERENCES depts (code));
INSERT INTO depts VALUES ('SL', 'Sales');
INSERT INTO emps VALUES (1, 'SL');

-- [2] Reproduce · run as lab_a · expect ERROR 1451
UPDATE depts SET code = 'SALES' WHERE code = 'SL';

-- [3] Check the cause · run as lab_a
SELECT constraint_name, update_rule, delete_rule
FROM information_schema.referential_constraints
WHERE constraint_schema = DATABASE() AND table_name = 'emps';
SELECT id, dept_code FROM emps WHERE dept_code = 'SL';

-- [4] Fix · run as lab_a
ALTER TABLE emps DROP FOREIGN KEY fk_emps_dept;
ALTER TABLE emps ADD CONSTRAINT fk_emps_dept FOREIGN KEY (dept_code) REFERENCES depts (code) ON UPDATE CASCADE;

-- [5] After the fix · run as lab_a · expect no error
UPDATE depts SET code = 'SALES' WHERE code = 'SL';
SELECT id, dept_code FROM emps;
```

Actual error output:

```
ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails (`lab_a`.`emps`, CONSTRAINT `fk_emps_dept` FOREIGN KEY (`dept_code`) REFERENCES `depts` (`code`))
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+-----------+
| id | dept_code |
+----+-----------+
|  1 | SALES     |
+----+-----------+
1 row in set (0.00 sec)
```

## 4. The child table is in another database
<a id="4-child-in-another-database"></a>

Customer 1 was deleted in shop, but the child in the message is billing.invoices. Looking only at the tables in shop will not find it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1451 · The child table is in another database
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE DATABASE billing;
CREATE TABLE shop.customers (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE billing.invoices (id INT PRIMARY KEY, customer_id INT, amount INT,
  FOREIGN KEY (customer_id) REFERENCES shop.customers (id));
INSERT INTO shop.customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO billing.invoices VALUES (500, 1, 12000);

-- [2] Reproduce · run as root · expect ERROR 1451
USE shop;
DELETE FROM customers WHERE id = 1;

-- [3] Check the cause · run as root
SELECT constraint_schema, table_name, constraint_name, delete_rule
FROM information_schema.referential_constraints
WHERE unique_constraint_schema = 'shop' AND referenced_table_name = 'customers';

-- [4] Fix · run as root
DELETE FROM billing.invoices WHERE customer_id = 1;

-- [5] After the fix · run as root · expect no error
USE shop;
DELETE FROM customers WHERE id = 1;
SELECT * FROM customers;
```

Actual error output:

```
ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails (`billing`.`invoices`, CONSTRAINT `invoices_ibfk_1` FOREIGN KEY (`customer_id`) REFERENCES `shop`.`customers` (`id`))
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+------+
| id | name |
+----+------+
|  2 | Lee  |
+----+------+
1 row in set (0.00 sec)
```

## 5. A cleanup query also picks customers with orders in another status
<a id="5-cleanup-with-not-in-subquery"></a>

The goal was to delete customers with no orders (3, Park), using NOT IN (... WHERE status = 'OPEN'). That condition really means "no open orders", so customer 2 (Lee) with a CLOSED order was included, and that order raised 1451.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1451 · A cleanup query also picks customers with orders in another status
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, status VARCHAR(10), CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee'), (3, 'Park');
INSERT INTO orders VALUES (10, 1, 'OPEN'), (11, 2, 'CLOSED');

-- [2] Reproduce · run as lab_a · expect ERROR 1451
DELETE FROM customers
WHERE id NOT IN (SELECT customer_id FROM orders WHERE status = 'OPEN');

-- [3] Check the cause · run as lab_a
SELECT c.id, c.name, o.id AS order_id, o.status
FROM customers c LEFT JOIN orders o ON o.customer_id = c.id
WHERE c.id NOT IN (SELECT customer_id FROM orders WHERE status = 'OPEN');

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
DELETE FROM customers
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = customers.id);
SELECT * FROM customers ORDER BY id;
```

Actual error output:

```
ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails (`lab_a`.`orders`, CONSTRAINT `fk_orders_customer` FOREIGN KEY (`customer_id`) REFERENCES `customers` (`id`))
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+------+
| id | name |
+----+------+
|  1 | Kim  |
|  2 | Lee  |
+----+------+
2 rows in set (0.00 sec)
```

## 6. REPLACE INTO used to rename a parent row
<a id="6-replace-into-parent-row"></a>

REPLACE INTO was used just to change customer 1's name, and it failed with 1451. REPLACE deletes the row with the same key and inserts a new one, so it is blocked at the delete step because order 10 points at that customer. There is no DELETE in the statement, which makes this one confusing.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1451 · REPLACE INTO used to rename a parent row
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO orders VALUES (10, 1);

-- [2] Reproduce · run as lab_a · expect ERROR 1451
REPLACE INTO customers VALUES (1, 'Kim Minsu');

-- [3] Check the cause · run as lab_a
SELECT id, customer_id FROM orders WHERE customer_id = 1;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO customers VALUES (1, 'Kim Minsu') AS new
  ON DUPLICATE KEY UPDATE name = new.name;
SELECT * FROM customers ORDER BY id;
SELECT id, customer_id FROM orders;
```

Actual error output:

```
ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails (`lab_a`.`orders`, CONSTRAINT `fk_orders_customer` FOREIGN KEY (`customer_id`) REFERENCES `customers` (`id`))
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)

+----+-----------+
| id | name      |
+----+-----------+
|  1 | Kim Minsu |
|  2 | Lee       |
+----+-----------+
2 rows in set (0.00 sec)

+----+-------------+
| id | customer_id |
+----+-------------+
| 10 |           1 |
+----+-------------+
1 row in set (0.00 sec)
```

## 7. Deleting a parent that is only an optional reference (a coupon)
<a id="7-optional-reference-set-null"></a>

Deleting expired coupons failed because order 100 uses coupon WINTER25. An order does not need a coupon, but the foreign key has no ON DELETE option, so the delete is blocked.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1451 · Deleting a parent that is only an optional reference (a coupon)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE coupons (id INT PRIMARY KEY, code VARCHAR(20), expires DATE);
CREATE TABLE orders (id INT PRIMARY KEY, coupon_id INT NULL, CONSTRAINT fk_orders_coupon FOREIGN KEY (coupon_id) REFERENCES coupons (id));
INSERT INTO coupons VALUES (1, 'WINTER25', '2025-02-28'), (2, 'NEWYEAR', '2027-01-31');
INSERT INTO orders VALUES (100, 1), (101, NULL), (102, 2);

-- [2] Reproduce · run as lab_a · expect ERROR 1451
DELETE FROM coupons WHERE expires < '2026-01-01';

-- [3] Check the cause · run as lab_a
SELECT o.id AS order_id, c.code, c.expires
FROM orders o JOIN coupons c ON c.id = o.coupon_id
WHERE c.expires < '2026-01-01';
SELECT is_nullable FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'orders' AND column_name = 'coupon_id';

-- [4] Fix · run as lab_a
ALTER TABLE orders DROP FOREIGN KEY fk_orders_coupon;
ALTER TABLE orders ADD CONSTRAINT fk_orders_coupon FOREIGN KEY (coupon_id) REFERENCES coupons (id) ON DELETE SET NULL;

-- [5] After the fix · run as lab_a · expect no error
DELETE FROM coupons WHERE expires < '2026-01-01';
SELECT * FROM orders ORDER BY id;
```

Actual error output:

```
ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails (`lab_a`.`orders`, CONSTRAINT `fk_orders_coupon` FOREIGN KEY (`coupon_id`) REFERENCES `coupons` (`id`))
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+-----+-----------+
| id  | coupon_id |
+-----+-----------+
| 100 |      NULL |
| 101 |      NULL |
| 102 |         2 |
+-----+-----------+
3 rows in set (0.00 sec)
```

## 8. ON DELETE CASCADE is set, but a grandchild table blocks it
<a id="8-cascade-blocked-by-grandchild"></a>

orders → order_lines is ON DELETE CASCADE, so deleting an order should delete its lines. Yet deleting order 1 failed with 1451, and the table in the message is not a child of orders but shipments (constraint fk_ship_line).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1451 · ON DELETE CASCADE is set, but a grandchild table blocks it
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, status VARCHAR(10));
CREATE TABLE order_lines (id INT PRIMARY KEY, order_id INT,
  CONSTRAINT fk_lines_order FOREIGN KEY (order_id) REFERENCES orders (id) ON DELETE CASCADE);
CREATE TABLE shipments (id INT PRIMARY KEY, line_id INT,
  CONSTRAINT fk_ship_line FOREIGN KEY (line_id) REFERENCES order_lines (id));
INSERT INTO orders VALUES (1, 'CANCELED'), (2, 'PAID');
INSERT INTO order_lines VALUES (11, 1), (12, 1), (21, 2);
INSERT INTO shipments VALUES (100, 12);

-- [2] Reproduce · run as lab_a · expect ERROR 1451
DELETE FROM orders WHERE id = 1;

-- [3] Check the cause · run as lab_a
SELECT table_name, constraint_name, referenced_table_name, delete_rule
FROM information_schema.referential_constraints
WHERE constraint_schema = DATABASE()
ORDER BY table_name;
SELECT s.id AS shipment_id, s.line_id, l.order_id
FROM shipments s JOIN order_lines l ON l.id = s.line_id
WHERE l.order_id = 1;

-- [4] Fix · run as lab_a
DELETE s FROM shipments s JOIN order_lines l ON l.id = s.line_id WHERE l.order_id = 1;

-- [5] After the fix · run as lab_a · expect no error
DELETE FROM orders WHERE id = 1;
SELECT * FROM order_lines ORDER BY id;
```

Actual error output:

```
ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails (`lab_a`.`shipments`, CONSTRAINT `fk_ship_line` FOREIGN KEY (`line_id`) REFERENCES `order_lines` (`id`))
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+----------+
| id | order_id |
+----+----------+
| 21 |        2 |
+----+----------+
1 row in set (0.00 sec)
```

## 9. Deleting parent and child in one multi-table DELETE
<a id="9-multi-table-delete-order"></a>

DELETE c, o FROM customers c JOIN orders o ... was meant to remove a customer and their orders in one statement, but it failed with 1451. The child table is in the same statement, yet MySQL tried to delete the customer row first and hit the orders that were still there.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1451 · Deleting parent and child in one multi-table DELETE
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO orders VALUES (10, 1), (11, 1), (12, 2);

-- [2] Reproduce · run as lab_a · expect ERROR 1451
DELETE c, o FROM customers c JOIN orders o ON o.customer_id = c.id
WHERE c.id = 1;

-- [3] Check the cause · run as lab_a
EXPLAIN DELETE c, o FROM customers c JOIN orders o ON o.customer_id = c.id
WHERE c.id = 1;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
START TRANSACTION;
DELETE FROM orders WHERE customer_id = 1;
DELETE FROM customers WHERE id = 1;
COMMIT;
SELECT * FROM customers;
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails (`lab_a`.`orders`, CONSTRAINT `fk_orders_customer` FOREIGN KEY (`customer_id`) REFERENCES `customers` (`id`))
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 2 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+----+------+
| id | name |
+----+------+
|  2 | Lee  |
+----+------+
1 row in set (0.00 sec)

+----+-------------+
| id | customer_id |
+----+-------------+
| 12 |           2 |
+----+-------------+
1 row in set (0.00 sec)
```

## 10. Deleting a manager row in a self-referencing table
<a id="10-self-referencing-manager"></a>

employees.manager_id references id in the same table. Deleting employee 1 (Kim) failed with 1451 because Lee and Park report to employee 1. In the message, both the child table and the referenced table are employees.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1451 · Deleting a manager row in a self-referencing table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE employees (id INT PRIMARY KEY, name VARCHAR(20), manager_id INT,
  CONSTRAINT fk_emp_manager FOREIGN KEY (manager_id) REFERENCES employees (id));
INSERT INTO employees VALUES (1, 'Kim', NULL);
INSERT INTO employees VALUES (2, 'Lee', 1), (3, 'Park', 1);

-- [2] Reproduce · run as lab_a · expect ERROR 1451
DELETE FROM employees WHERE id = 1;

-- [3] Check the cause · run as lab_a
SELECT id, name, manager_id FROM employees WHERE manager_id = 1;

-- [4] Fix · run as lab_a
UPDATE employees SET manager_id = NULL WHERE manager_id = 1;

-- [5] After the fix · run as lab_a · expect no error
DELETE FROM employees WHERE id = 1;
SELECT * FROM employees ORDER BY id;
```

Actual error output:

```
ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails (`lab_a`.`employees`, CONSTRAINT `fk_emp_manager` FOREIGN KEY (`manager_id`) REFERENCES `employees` (`id`))
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+------+------------+
| id | name | manager_id |
+----+------+------------+
|  2 | Lee  |       NULL |
|  3 | Park |       NULL |
+----+------+------------+
2 rows in set (0.00 sec)
```

## 11. Deleting parent and child rows of a tree table in one statement
<a id="11-delete-tree-in-one-statement"></a>

Food (1) → Fruit (2) → Apple (3) were deleted with one WHERE id IN (1, 2, 3), and it failed with 1451. All three were going to be deleted, but MySQL checks the foreign key row by row, so deleting row 1 is blocked while row 2 still exists.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1451 · Deleting parent and child rows of a tree table in one statement
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE categories (id INT PRIMARY KEY, name VARCHAR(20), parent_id INT,
  CONSTRAINT fk_cat_parent FOREIGN KEY (parent_id) REFERENCES categories (id));
INSERT INTO categories VALUES (1, 'Food', NULL);
INSERT INTO categories VALUES (2, 'Fruit', 1);
INSERT INTO categories VALUES (3, 'Apple', 2);
INSERT INTO categories VALUES (4, 'Books', NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1451
DELETE FROM categories WHERE id IN (1, 2, 3);

-- [3] Check the cause · run as lab_a
SELECT id, name, parent_id FROM categories ORDER BY id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
DELETE FROM categories WHERE id IN (1, 2, 3) ORDER BY id DESC;
SELECT * FROM categories;
```

Actual error output:

```
ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails (`lab_a`.`categories`, CONSTRAINT `fk_cat_parent` FOREIGN KEY (`parent_id`) REFERENCES `categories` (`id`))
```

After the fix:

```
Query OK, 3 rows affected (0.00 sec)

+----+-------+-----------+
| id | name  | parent_id |
+----+-------+-----------+
|  4 | Books |      NULL |
+----+-------+-----------+
1 row in set (0.00 sec)
```

## 12. A duplicate cleanup deletes a duplicate row that has orders
<a id="12-dedupe-removes-referenced-row"></a>

A cleanup DELETE that removes the higher id among customers with the same email (1 and 2) failed with 1451. Customer 2, the row to be deleted, had order 11.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1451 · A duplicate cleanup deletes a duplicate row that has orders
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, email VARCHAR(50));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id));
INSERT INTO customers VALUES (1, 'kim@example.com'), (2, 'kim@example.com'), (3, 'lee@example.com');
INSERT INTO orders VALUES (10, 1), (11, 2);

-- [2] Reproduce · run as lab_a · expect ERROR 1451
DELETE c FROM customers c
JOIN customers k ON k.email = c.email AND k.id < c.id;

-- [3] Check the cause · run as lab_a
SELECT c.id AS duplicate_id, k.id AS keep_id, o.id AS order_id
FROM customers c
JOIN customers k ON k.email = c.email AND k.id < c.id
JOIN orders o ON o.customer_id = c.id;

-- [4] Fix · run as lab_a
UPDATE orders o
JOIN customers c ON c.id = o.customer_id
JOIN customers k ON k.email = c.email AND k.id < c.id
SET o.customer_id = k.id;

-- [5] After the fix · run as lab_a · expect no error
DELETE c FROM customers c
JOIN customers k ON k.email = c.email AND k.id < c.id;
SELECT * FROM customers ORDER BY id;
SELECT * FROM orders ORDER BY id;
```

Actual error output:

```
ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails (`lab_a`.`orders`, CONSTRAINT `fk_orders_customer` FOREIGN KEY (`customer_id`) REFERENCES `customers` (`id`))
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+-----------------+
| id | email           |
+----+-----------------+
|  1 | kim@example.com |
|  3 | lee@example.com |
+----+-----------------+
2 rows in set (0.00 sec)

+----+-------------+
| id | customer_id |
+----+-------------+
| 10 |           1 |
| 11 |           1 |
+----+-------------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1451](https://errorfixlab.96ssg.com/en/mysql-1451/). Outputs are copied from the verification run, not written by hand.
