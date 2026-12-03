# MySQL ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails

Rows in a child table still reference the parent row you are deleting or whose key you are changing.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1451/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1451/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1451/)

## Causes

1. [Deleting a parent row that still has child rows](#1-delete-parent-with-children)
2. [Changing a parent key value that child rows reference](#2-update-parent-key)
3. [Deleting header rows (orders) that have detail rows (order lines)](#3-delete-order-with-lines-cascade)
4. [ON DELETE CASCADE is set, but a grandchild table blocks it](#4-cascade-blocked-by-grandchild)
5. [Deleting a manager row in a self-referencing table](#5-self-referencing-manager)

## 1. Deleting a parent row that still has child rows
<a id="1-delete-parent-with-children"></a>

Customer 1 has two orders (10 and 11) in orders. The foreign key has no ON DELETE action, so MySQL refuses to delete the customer.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1451 · Deleting a parent row that still has child rows
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO orders VALUES (10, 1), (11, 1);

-- [2] Reproduce · run as lab_a · expect ERROR 1451
DELETE FROM customers WHERE id = 1;

-- [3] Check · run as lab_a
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
Query OK, 1 row affected (0.01 sec)

+----+------+
| id | name |
+----+------+
|  2 | Lee  |
+----+------+
1 row in set (0.00 sec)
```

## 2. Changing a parent key value that child rows reference
<a id="2-update-parent-key"></a>

Employee 1 references department code SL. Renaming the code to SALES would leave the employee pointing at a value that no longer exists, so the UPDATE fails with the same 1451.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1451 · Changing a parent key value that child rows reference
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE depts (code VARCHAR(10) PRIMARY KEY, name VARCHAR(50));
CREATE TABLE emps (id INT PRIMARY KEY, dept_code VARCHAR(10), CONSTRAINT fk_emps_dept FOREIGN KEY (dept_code) REFERENCES depts (code));
INSERT INTO depts VALUES ('SL', 'Sales');
INSERT INTO emps VALUES (1, 'SL');

-- [2] Reproduce · run as lab_a · expect ERROR 1451
UPDATE depts SET code = 'SALES' WHERE code = 'SL';

-- [3] Fix · run as lab_a
ALTER TABLE emps DROP FOREIGN KEY fk_emps_dept;
ALTER TABLE emps ADD CONSTRAINT fk_emps_dept FOREIGN KEY (dept_code) REFERENCES depts (code) ON UPDATE CASCADE;

-- [4] After the fix · run as lab_a · expect no error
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

## 3. Deleting header rows (orders) that have detail rows (order lines)
<a id="3-delete-order-with-lines-cascade"></a>

Deleting canceled orders fails because order 1 still has two lines in order_lines. This header/detail pattern is the most common place to hit 1451 in business systems.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1451 · Deleting header rows (orders) that have detail rows (order lines)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, status VARCHAR(10));
CREATE TABLE order_lines (id INT PRIMARY KEY, order_id INT, item VARCHAR(20), CONSTRAINT fk_lines_order FOREIGN KEY (order_id) REFERENCES orders (id));
INSERT INTO orders VALUES (1, 'CANCELED'), (2, 'PAID');
INSERT INTO order_lines VALUES (1, 1, 'pen'), (2, 1, 'cup'), (3, 2, 'book');

-- [2] Reproduce · run as lab_a · expect ERROR 1451
DELETE FROM orders WHERE status = 'CANCELED';

-- [3] Fix · run as lab_a
ALTER TABLE order_lines DROP FOREIGN KEY fk_lines_order;
ALTER TABLE order_lines ADD CONSTRAINT fk_lines_order FOREIGN KEY (order_id) REFERENCES orders (id) ON DELETE CASCADE;

-- [4] After the fix · run as lab_a · expect no error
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

## 4. ON DELETE CASCADE is set, but a grandchild table blocks it
<a id="4-cascade-blocked-by-grandchild"></a>

orders → order_lines is ON DELETE CASCADE, so deleting an order should delete its lines. Yet deleting order 1 failed with 1451, and the table in the message is not a child of orders but shipments (constraint fk_ship_line).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1451 · ON DELETE CASCADE is set, but a grandchild table blocks it
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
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

## 5. Deleting a manager row in a self-referencing table
<a id="5-self-referencing-manager"></a>

employees.manager_id references id in the same table. Deleting employee 1 (Kim) failed with 1451 because Lee and Park report to employee 1. In the message, both the child table and the referenced table are employees.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1451 · Deleting a manager row in a self-referencing table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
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

---
Source: [ErrorFixLab — 1451](https://errorfixlab.96ssg.com/en/mysql-1451/). Outputs are copied from the verification run, not written by hand.
