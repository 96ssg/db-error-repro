# MySQL ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails

The child row points to a parent key value that does not exist in the referenced table.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-24

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1452/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1452/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1452/)

## Causes

1. [INSERT into the child table with a parent id that does not exist](#1-missing-parent-insert)
2. [Adding a foreign key to a table that already has orphan rows](#2-add-fk-orphan-rows)
3. [LAST_INSERT_ID() used again after another INSERT](#3-last-insert-id-overwritten)
4. [Loading child data before parent data (restore or migration order)](#4-load-child-before-parent)
5. [Tree table copied with children before their parent](#5-self-reference-row-order)
6. [Seed script assumes the parent ids start at 1](#6-seed-hard-coded-id)
7. [0 used to mean "no parent" (old data or app default)](#7-zero-instead-of-null)
8. [UPDATE of a child row to a parent that does not exist](#8-update-child-missing-parent)
9. [A code with a trailing space from imported data ('JP ')](#9-trailing-space-code)
10. [Foreign key still points at the renamed old table](#10-fk-follows-renamed-table)
11. [Composite foreign key: both values exist, but not together](#11-composite-key-pair)
12. [A trigger inserts into the child table](#12-trigger-writes-child)
13. [Parent row inserted in another transaction that rolled back](#13-parent-rolled-back)

## 1. INSERT into the child table with a parent id that does not exist
<a id="1-missing-parent-insert"></a>

orders.customer_id references customers.id. Only customer 1 exists, so inserting an order for customer 2 fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · INSERT into the child table with a parent id that does not exist
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id));
INSERT INTO customers VALUES (1, 'Kim');

-- [2] Reproduce · run as lab_a · expect ERROR 1452
INSERT INTO orders VALUES (100, 2);

-- [3] Check the cause · run as lab_a
SELECT id, name FROM customers WHERE id = 2;

-- [4] Fix · run as lab_a
INSERT INTO customers VALUES (2, 'Lee');

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO orders VALUES (100, 2);
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`orders`, CONSTRAINT `fk_orders_customer` FOREIGN KEY (`customer_id`) REFERENCES `customers` (`id`))
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)
```

## 2. Adding a foreign key to a table that already has orphan rows
<a id="2-add-fk-orphan-rows"></a>

ALTER TABLE … ADD CONSTRAINT … FOREIGN KEY checks the existing rows, and one of them has no parent. The table in the message has a temporary name starting with #sql- because MySQL builds a copy of the table during the ALTER. The real table is the one in your ALTER.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · Adding a foreign key to a table that already has orphan rows
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE depts (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE emps (id INT PRIMARY KEY, dept_id INT);
INSERT INTO depts VALUES (10, 'Sales'), (20, 'IT');
INSERT INTO emps VALUES (1, 10), (2, 20), (3, 30);

-- [2] Reproduce · run as lab_a · expect ERROR 1452
ALTER TABLE emps ADD CONSTRAINT fk_emps_dept FOREIGN KEY (dept_id) REFERENCES depts (id);

-- [3] Check the cause · run as lab_a
SELECT e.id, e.dept_id FROM emps e LEFT JOIN depts d ON d.id = e.dept_id WHERE e.dept_id IS NOT NULL AND d.id IS NULL;

-- [4] Fix · run as lab_a
UPDATE emps SET dept_id = NULL WHERE id = 3;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE emps ADD CONSTRAINT fk_emps_dept FOREIGN KEY (dept_id) REFERENCES depts (id);
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`#sql-1_123`, CONSTRAINT `fk_emps_dept` FOREIGN KEY (`dept_id`) REFERENCES `depts` (`id`))
```

After the fix:

```
Query OK, 3 rows affected (0.04 sec)
Records: 3  Duplicates: 0  Warnings: 0
```

## 3. LAST_INSERT_ID() used again after another INSERT
<a id="3-last-insert-id-overwritten"></a>

The order and its first item go in, and the second item fails. LAST_INSERT_ID() returns the id from the most recent INSERT. After the first item was stored, that was the item's own id, not the order's.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · LAST_INSERT_ID() used again after another INSERT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT AUTO_INCREMENT PRIMARY KEY, customer VARCHAR(50)) AUTO_INCREMENT = 501;
CREATE TABLE order_items (id INT AUTO_INCREMENT PRIMARY KEY, order_id INT NOT NULL, item VARCHAR(50), CONSTRAINT fk_items_order FOREIGN KEY (order_id) REFERENCES orders (id));

-- [2] Reproduce · run as lab_a · expect ERROR 1452
INSERT INTO orders (customer) VALUES ('Kim');
INSERT INTO order_items (order_id, item) VALUES (LAST_INSERT_ID(), 'Pen');
INSERT INTO order_items (order_id, item) VALUES (LAST_INSERT_ID(), 'Ink');

-- [3] Check the cause · run as lab_a
SELECT o.id AS order_id, i.id AS item_id, i.item
FROM orders o LEFT JOIN order_items i ON i.order_id = o.id
WHERE o.id = 501;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO orders (customer) VALUES ('Lee');
SET @order_id = LAST_INSERT_ID();
INSERT INTO order_items (order_id, item) VALUES (@order_id, 'Pen');
INSERT INTO order_items (order_id, item) VALUES (@order_id, 'Ink');
SELECT o.customer, i.item FROM orders o JOIN order_items i ON i.order_id = o.id WHERE o.id = @order_id;
```

Actual error output:

```
Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`order_items`, CONSTRAINT `fk_items_order` FOREIGN KEY (`order_id`) REFERENCES `orders` (`id`))
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.01 sec)

+----------+------+
| customer | item |
+----------+------+
| Lee      | Pen  |
| Lee      | Ink  |
+----------+------+
2 rows in set (0.00 sec)
```

## 4. Loading child data before parent data (restore or migration order)
<a id="4-load-child-before-parent"></a>

When you load data table by table, the products may arrive before the categories. categories is still empty (COUNT(*) is 0), so product 1 with category_id 5 is rejected.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · Loading child data before parent data (restore or migration order)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE categories (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE products (id INT PRIMARY KEY, category_id INT, FOREIGN KEY (category_id) REFERENCES categories (id));

-- [2] Reproduce · run as lab_a · expect ERROR 1452
INSERT INTO products VALUES (1, 5);

-- [3] Check the cause · run as lab_a
SELECT constraint_name, table_name, referenced_table_name FROM information_schema.referential_constraints WHERE constraint_schema = DATABASE();

-- [4] Check · run as lab_a
SELECT COUNT(*) FROM categories;

-- [5] After the fix · run as lab_a · expect no error
SET FOREIGN_KEY_CHECKS = 0;
INSERT INTO products VALUES (1, 5);
INSERT INTO categories VALUES (5, 'Stationery');
SET FOREIGN_KEY_CHECKS = 1;
SELECT p.id, c.name FROM products p JOIN categories c ON c.id = p.category_id;
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`products`, CONSTRAINT `products_ibfk_1` FOREIGN KEY (`category_id`) REFERENCES `categories` (`id`))
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.01 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+----+------------+
| id | name       |
+----+------------+
|  1 | Stationery |
+----+------------+
1 row in set (0.00 sec)
```

## 5. Tree table copied with children before their parent
<a id="5-self-reference-row-order"></a>

categories.parent_id references categories.id. The copy runs in id order, so Pens (parent 9) arrives before Stationery (id 9). InnoDB checks each row as it is inserted rather than at the end of the statement, so the first row already fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · Tree table copied with children before their parent
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE categories (id INT PRIMARY KEY, name VARCHAR(50), parent_id INT, CONSTRAINT fk_categories_parent FOREIGN KEY (parent_id) REFERENCES categories (id));
CREATE TABLE old_categories (id INT PRIMARY KEY, name VARCHAR(50), parent_id INT);
INSERT INTO old_categories VALUES (1, 'Pens', 9), (2, 'Inks', 9), (9, 'Stationery', NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1452
INSERT INTO categories SELECT id, name, parent_id FROM old_categories ORDER BY id;

-- [3] Check the cause · run as lab_a
SELECT c.id, c.name, c.parent_id, p.id AS parent_in_source, c.parent_id > c.id AS parent_comes_later
FROM old_categories c LEFT JOIN old_categories p ON p.id = c.parent_id ORDER BY c.id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO categories SELECT id, name, NULL FROM old_categories;
UPDATE categories c JOIN old_categories o ON o.id = c.id SET c.parent_id = o.parent_id;
SELECT * FROM categories ORDER BY id;
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`categories`, CONSTRAINT `fk_categories_parent` FOREIGN KEY (`parent_id`) REFERENCES `categories` (`id`))
```

After the fix:

```
Query OK, 3 rows affected (0.01 sec)
Records: 3  Duplicates: 0  Warnings: 0

Query OK, 2 rows affected (0.00 sec)
Rows matched: 3  Changed: 2  Warnings: 0

+----+------------+-----------+
| id | name       | parent_id |
+----+------------+-----------+
|  1 | Pens       |         9 |
|  2 | Inks       |         9 |
|  9 | Stationery |      NULL |
+----+------------+-----------+
3 rows in set (0.00 sec)
```

## 6. Seed script assumes the parent ids start at 1
<a id="6-seed-hard-coded-id"></a>

The roles were deleted and inserted again, and the user seed still says role_id 1. DELETE does not reset AUTO_INCREMENT, so the new roles got new numbers.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · Seed script assumes the parent ids start at 1
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE roles (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(20) UNIQUE);
CREATE TABLE users (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(50), role_id INT, CONSTRAINT fk_users_role FOREIGN KEY (role_id) REFERENCES roles (id));
INSERT INTO roles (name) VALUES ('admin'), ('staff');
DELETE FROM roles;
INSERT INTO roles (name) VALUES ('admin'), ('staff');

-- [2] Reproduce · run as lab_a · expect ERROR 1452
INSERT INTO users (name, role_id) VALUES ('Kim', 1);

-- [3] Check the cause · run as lab_a
SELECT id, name FROM roles ORDER BY id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO users (name, role_id) SELECT 'Kim', id FROM roles WHERE name = 'admin';
SELECT u.name, u.role_id, r.name AS role FROM users u JOIN roles r ON r.id = u.role_id;
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`users`, CONSTRAINT `fk_users_role` FOREIGN KEY (`role_id`) REFERENCES `roles` (`id`))
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)
Records: 1  Duplicates: 0  Warnings: 0

+------+---------+-------+
| name | role_id | role  |
+------+---------+-------+
| Kim  |       3 | admin |
+------+---------+-------+
1 row in set (0.00 sec)
```

## 7. 0 used to mean "no parent" (old data or app default)
<a id="7-zero-instead-of-null"></a>

Old systems often store 0 instead of NULL when there is no referrer. Copying old_members into members fails, because there is no member with id 0.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · 0 used to mean "no parent" (old data or app default)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, name VARCHAR(50), referrer_id INT NULL, CONSTRAINT fk_referrer FOREIGN KEY (referrer_id) REFERENCES members (id));
CREATE TABLE old_members (id INT, name VARCHAR(50), referrer_id INT DEFAULT 0);
INSERT INTO old_members VALUES (1, 'Kim', 0), (2, 'Lee', 1), (3, 'Park', 0);

-- [2] Reproduce · run as lab_a · expect ERROR 1452
INSERT INTO members SELECT id, name, referrer_id FROM old_members ORDER BY id;

-- [3] Check the cause · run as lab_a
SELECT referrer_id, COUNT(*) AS cnt FROM old_members GROUP BY referrer_id ORDER BY referrer_id;
SELECT COLUMN_NAME, IS_NULLABLE FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'members' AND COLUMN_NAME = 'referrer_id';

-- [4] Fix · run as lab_a
UPDATE old_members SET referrer_id = NULL WHERE referrer_id = 0;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO members SELECT id, name, referrer_id FROM old_members ORDER BY id;
SELECT id, name, referrer_id FROM members ORDER BY id;
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`members`, CONSTRAINT `fk_referrer` FOREIGN KEY (`referrer_id`) REFERENCES `members` (`id`))
```

After the fix:

```
Query OK, 3 rows affected (0.00 sec)
Records: 3  Duplicates: 0  Warnings: 0

+----+------+-------------+
| id | name | referrer_id |
+----+------+-------------+
|  1 | Kim  |        NULL |
|  2 | Lee  |           1 |
|  3 | Park |        NULL |
+----+------+-------------+
3 rows in set (0.00 sec)
```

## 8. UPDATE of a child row to a parent that does not exist
<a id="8-update-child-missing-parent"></a>

1452 is not only for INSERT. Moving employee 2 to department 30 fails because depts has only 10 and 20. The message says Cannot add or update a child row either way.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · UPDATE of a child row to a parent that does not exist
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE depts (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE emps (id INT PRIMARY KEY, name VARCHAR(50), dept_id INT, CONSTRAINT fk_emps_dept FOREIGN KEY (dept_id) REFERENCES depts (id));
INSERT INTO depts VALUES (10, 'Sales'), (20, 'IT');
INSERT INTO emps VALUES (1, 'Kim', 10), (2, 'Lee', 10);

-- [2] Reproduce · run as lab_a · expect ERROR 1452
UPDATE emps SET dept_id = 30 WHERE id = 2;

-- [3] Check the cause · run as lab_a
SELECT id, name FROM depts ORDER BY id;

-- [4] Fix · run as lab_a
INSERT INTO depts VALUES (30, 'Marketing');

-- [5] After the fix · run as lab_a · expect no error
UPDATE emps SET dept_id = 30 WHERE id = 2;
SELECT e.id, e.name, d.name AS dept FROM emps e JOIN depts d ON d.id = e.dept_id ORDER BY e.id;
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`emps`, CONSTRAINT `fk_emps_dept` FOREIGN KEY (`dept_id`) REFERENCES `depts` (`id`))
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+------+-----------+
| id | name | dept      |
+----+------+-----------+
|  1 | Kim  | Sales     |
|  2 | Lee  | Marketing |
+----+------+-----------+
2 rows in set (0.00 sec)
```

## 9. A code with a trailing space from imported data ('JP ')
<a id="9-trailing-space-code"></a>

Copying from an import table fails, but the code looks like JP. The value actually has a trailing space, so 'JP ' does not match the parent key JP. Note that the whole INSERT ... SELECT is rolled back, so even the valid row (Kim) is not inserted.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · A code with a trailing space from imported data ('JP ')
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE countries (code VARCHAR(5) PRIMARY KEY, name VARCHAR(50));
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50), country_code VARCHAR(5), CONSTRAINT fk_cust_country FOREIGN KEY (country_code) REFERENCES countries (code));
INSERT INTO countries VALUES ('KR', 'Korea'), ('JP', 'Japan');
CREATE TABLE import_customers (id INT, name VARCHAR(50), country_code VARCHAR(5));
INSERT INTO import_customers VALUES (1, 'Kim', 'KR'), (2, 'Sato', 'JP ');

-- [2] Reproduce · run as lab_a · expect ERROR 1452
INSERT INTO customers SELECT id, name, country_code FROM import_customers;

-- [3] Check the cause · run as lab_a
SELECT id, CONCAT('[', country_code, ']') AS code, LENGTH(country_code) AS len FROM import_customers ORDER BY id;

-- [4] Fix · run as lab_a
UPDATE import_customers SET country_code = TRIM(country_code);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO customers SELECT id, name, country_code FROM import_customers;
SELECT id, name, country_code FROM customers ORDER BY id;
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`customers`, CONSTRAINT `fk_cust_country` FOREIGN KEY (`country_code`) REFERENCES `countries` (`code`))
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+------+--------------+
| id | name | country_code |
+----+------+--------------+
|  1 | Kim  | KR           |
|  2 | Sato | JP           |
+----+------+--------------+
2 rows in set (0.00 sec)
```

## 10. Foreign key still points at the renamed old table
<a id="10-fk-follows-renamed-table"></a>

The table was rebuilt as customers_new and swapped in with RENAME TABLE. Customer 2 is in customers, but the order still fails. The foreign key followed the original table to its new name, and the message shows it: REFERENCES customers_old.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · Foreign key still points at the renamed old table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id));
INSERT INTO customers VALUES (1, 'Kim');
CREATE TABLE customers_new (id INT PRIMARY KEY, name VARCHAR(100));
INSERT INTO customers_new SELECT * FROM customers;
RENAME TABLE customers TO customers_old, customers_new TO customers;
INSERT INTO customers VALUES (2, 'Lee');

-- [2] Reproduce · run as lab_a · expect ERROR 1452
INSERT INTO orders VALUES (100, 2);

-- [3] Check the cause · run as lab_a
SELECT id, name FROM customers WHERE id = 2;
SELECT CONSTRAINT_NAME, COLUMN_NAME, REFERENCED_TABLE_NAME
FROM information_schema.KEY_COLUMN_USAGE
WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'orders' AND REFERENCED_TABLE_NAME IS NOT NULL;

-- [4] Fix · run as lab_a
ALTER TABLE orders DROP FOREIGN KEY fk_orders_customer;
ALTER TABLE orders ADD CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO orders VALUES (100, 2);
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`orders`, CONSTRAINT `fk_orders_customer` FOREIGN KEY (`customer_id`) REFERENCES `customers_old` (`id`))
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)
```

## 11. Composite foreign key: both values exist, but not together
<a id="11-composite-key-pair"></a>

Company K1 exists and warehouse W02 exists, so each value looks fine on its own. The key is the pair (company, wh_code), and no warehouse has both.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · Composite foreign key: both values exist, but not together
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE warehouses (company CHAR(2), code CHAR(3), name VARCHAR(50), PRIMARY KEY (company, code));
CREATE TABLE stock (id INT PRIMARY KEY, company CHAR(2), wh_code CHAR(3), CONSTRAINT fk_stock_wh FOREIGN KEY (company, wh_code) REFERENCES warehouses (company, code));
INSERT INTO warehouses VALUES ('K1', 'W01', 'Seoul'), ('K2', 'W02', 'Busan');

-- [2] Reproduce · run as lab_a · expect ERROR 1452
INSERT INTO stock VALUES (1, 'K1', 'W02');

-- [3] Check the cause · run as lab_a
SELECT company, code, name, company = 'K1' AS company_ok, code = 'W02' AS code_ok
FROM warehouses WHERE company = 'K1' OR code = 'W02';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO stock VALUES (1, 'K2', 'W02');
SELECT s.id, w.name FROM stock s JOIN warehouses w ON w.company = s.company AND w.code = s.wh_code;
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`stock`, CONSTRAINT `fk_stock_wh` FOREIGN KEY (`company`, `wh_code`) REFERENCES `warehouses` (`company`, `code`))
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+-------+
| id | name  |
+----+-------+
|  1 | Busan |
+----+-------+
1 row in set (0.00 sec)
```

## 12. A trigger inserts into the child table
<a id="12-trigger-writes-child"></a>

The statement is an UPDATE on prices, which has no foreign key. The message names price_log instead: the AFTER UPDATE trigger writes a log row there, and its staff_id has no matching row in staff.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · A trigger inserts into the child table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE staff (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE prices (item VARCHAR(20) PRIMARY KEY, price INT);
CREATE TABLE price_log (id INT AUTO_INCREMENT PRIMARY KEY, item VARCHAR(20), staff_id INT, CONSTRAINT fk_log_staff FOREIGN KEY (staff_id) REFERENCES staff (id));
INSERT INTO staff VALUES (7, 'Kim');
INSERT INTO prices VALUES ('Pen', 500);

-- [2] Setup · run as root
CREATE TRIGGER lab_a.prices_au AFTER UPDATE ON lab_a.prices FOR EACH ROW
  INSERT INTO lab_a.price_log (item, staff_id) VALUES (NEW.item, COALESCE(@staff_id, 0));

-- [3] Reproduce · run as lab_a · expect ERROR 1452
UPDATE prices SET price = 600 WHERE item = 'Pen';

-- [4] Check the cause · run as lab_a
SELECT TRIGGER_NAME, EVENT_MANIPULATION, EVENT_OBJECT_TABLE, ACTION_STATEMENT
FROM information_schema.TRIGGERS WHERE TRIGGER_SCHEMA = 'lab_a'\G
SELECT price, @staff_id AS staff_id FROM prices WHERE item = 'Pen';

-- [5] Fix: run the corrected statement · run as lab_a · expect no error
SET @staff_id = 7;
UPDATE prices SET price = 600 WHERE item = 'Pen';
SELECT l.item, l.staff_id, s.name FROM price_log l JOIN staff s ON s.id = l.staff_id;
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`price_log`, CONSTRAINT `fk_log_staff` FOREIGN KEY (`staff_id`) REFERENCES `staff` (`id`))
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+------+----------+------+
| item | staff_id | name |
+------+----------+------+
| Pen  |        7 | Kim  |
+------+----------+------+
1 row in set (0.00 sec)
```

## 13. Parent row inserted in another transaction that rolled back
<a id="13-parent-rolled-back"></a>

Session A inserted customer 2 but had not committed. Session B's order had to wait, because MySQL could not yet tell whether the customer would stay. When A rolled back, the wait ended with 1452. In an application this happens when parent and child are saved on two different connections.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · Parent row inserted in another transaction that rolled back
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id));

-- [2] Reproduce · expect ERROR 1452 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
START TRANSACTION;
INSERT INTO customers VALUES (2, 'Lee');
-- Session B · run as lab_a · waits (lock / still running)
INSERT INTO orders VALUES (100, 2);
-- Session A · run as lab_a
ROLLBACK;

-- [3] Check the cause · run as lab_a
SELECT COUNT(*) AS customer_2 FROM customers WHERE id = 2;
SELECT COUNT(*) AS order_100 FROM orders WHERE id = 100;

-- [4] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
START TRANSACTION;
INSERT INTO customers VALUES (2, 'Lee');
-- Session B · run as lab_a · waits (lock / still running)
INSERT INTO orders VALUES (100, 2);
-- Session A · Fix · run as lab_a
COMMIT;
-- Session B · run as lab_a
SELECT o.id, c.name FROM orders o JOIN customers c ON c.id = o.customer_id;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
[A] Query OK, 0 rows affected (0.01 sec)
[B] ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`orders`, CONSTRAINT `fk_orders_customer` FOREIGN KEY (`customer_id`) REFERENCES `customers` (`id`))
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
[A] Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 1 row affected (2.31 sec)
[B] +-----+------+
| id  | name |
+-----+------+
| 100 | Lee  |
+-----+------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1452](https://errorfixlab.96ssg.com/en/mysql-1452/). Outputs are copied from the verification run, not written by hand.
