# MySQL ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails

The child row points to a parent key value that does not exist in the referenced table.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-25

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1452/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1452/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1452/)

## Causes

1. [INSERT into the child table with a parent id that does not exist](#1-missing-parent-insert)
2. [Adding a foreign key to a table that already has orphan rows](#2-add-fk-orphan-rows)
3. [Adding a NOT NULL foreign key column to a table that already has rows](#3-add-not-null-fk-column)
4. [LAST_INSERT_ID() used again after another INSERT](#4-last-insert-id-overwritten)
5. [INSERT IGNORE skipped the parent, so LAST_INSERT_ID() was 0](#5-insert-ignore-skipped-parent)
6. [INSERT without a column list put the ids in the wrong columns](#6-values-in-wrong-order)
7. [Loading child data before parent data (restore or migration order)](#7-load-child-before-parent)
8. [Tree table copied with children before their parent](#8-self-reference-row-order)
9. [Seed script assumes the parent ids start at 1](#9-seed-hard-coded-id)
10. [REPLACE INTO gave the parent row a new id](#10-replace-changes-parent-id)
11. [0 used to mean "no parent" (old data or app default)](#11-zero-instead-of-null)
12. [The column DEFAULT is a value the parent does not have](#12-column-default-not-in-parent)
13. [UPDATE of a child row to a parent that does not exist](#13-update-child-missing-parent)
14. [A code with a trailing space from imported data ('JP ')](#14-trailing-space-code)
15. [Leading zeros were lost from a code (001 became 1)](#15-leading-zero-lost)
16. [The foreign key references a different column than you expect](#16-fk-references-other-column)
17. [Foreign key still points at the renamed old table](#17-fk-follows-renamed-table)
18. [The foreign key points to a table in another database](#18-fk-points-to-other-database)
19. [Composite foreign key: both values exist, but not together](#19-composite-key-pair)
20. [UUID_TO_BIN() was called with a different swap flag](#20-uuid-swap-flag-mismatch)
21. [A trigger inserts into the child table](#21-trigger-writes-child)
22. [Parent row inserted in another transaction that rolled back](#22-parent-rolled-back)
23. [Another session deleted the parent between your check and your INSERT](#23-parent-deleted-meanwhile)

## 1. INSERT into the child table with a parent id that does not exist
<a id="1-missing-parent-insert"></a>

orders.customer_id references customers.id. Only customer 1 exists, so inserting an order for customer 2 fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · INSERT into the child table with a parent id that does not exist
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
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
Query OK, 1 row affected (0.01 sec)
```

## 2. Adding a foreign key to a table that already has orphan rows
<a id="2-add-fk-orphan-rows"></a>

ALTER TABLE … ADD CONSTRAINT … FOREIGN KEY checks the existing rows, and one of them has no parent. The table in the message has a temporary name starting with #sql- because MySQL builds a copy of the table during the ALTER. The real table is the one in your ALTER.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · Adding a foreign key to a table that already has orphan rows
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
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
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`#sql-1_21c`, CONSTRAINT `fk_emps_dept` FOREIGN KEY (`dept_id`) REFERENCES `depts` (`id`))
```

After the fix:

```
Query OK, 3 rows affected (0.04 sec)
Records: 3  Duplicates: 0  Warnings: 0
```

## 3. Adding a NOT NULL foreign key column to a table that already has rows
<a id="3-add-not-null-fk-column"></a>

sales already had 2 rows. A new store_id INT NOT NULL column has to hold something in those rows, and for INT that is 0. No store has id 0, so adding the constraint in the same ALTER failed. The message names a temporary table (its name starts with #sql-) instead of sales.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · Adding a NOT NULL foreign key column to a table that already has rows
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stores (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE sales (id INT PRIMARY KEY, amount INT);
INSERT INTO stores (name) VALUES ('Main'), ('Annex');
INSERT INTO sales VALUES (1, 500), (2, 800);

-- [2] Reproduce · run as lab_a · expect ERROR 1452
ALTER TABLE sales
  ADD COLUMN store_id INT NOT NULL,
  ADD CONSTRAINT fk_sales_store FOREIGN KEY (store_id) REFERENCES stores (id);

-- [3] Check the cause · run as lab_a
SELECT COUNT(*) AS existing_rows FROM sales;
SELECT COUNT(*) AS store_zero FROM stores WHERE id = 0;
SELECT COUNT(*) AS store_id_column FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'sales' AND COLUMN_NAME = 'store_id';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE sales ADD COLUMN store_id INT NULL;
UPDATE sales SET store_id = 1;
ALTER TABLE sales
  MODIFY store_id INT NOT NULL,
  ADD CONSTRAINT fk_sales_store FOREIGN KEY (store_id) REFERENCES stores (id);
SELECT s.id, s.amount, t.name AS store FROM sales s JOIN stores t ON t.id = s.store_id ORDER BY s.id;
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`#sql-1_227`, CONSTRAINT `fk_sales_store` FOREIGN KEY (`store_id`) REFERENCES `stores` (`id`))
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0

Query OK, 2 rows affected (0.00 sec)
Rows matched: 2  Changed: 2  Warnings: 0

Query OK, 2 rows affected (0.04 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+--------+-------+
| id | amount | store |
+----+--------+-------+
|  1 |    500 | Main  |
|  2 |    800 | Main  |
+----+--------+-------+
2 rows in set (0.01 sec)
```

## 4. LAST_INSERT_ID() used again after another INSERT
<a id="4-last-insert-id-overwritten"></a>

The order and its first item go in, and the second item fails. LAST_INSERT_ID() returns the id from the most recent INSERT. After the first item was stored, that was the item's own id, not the order's.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · LAST_INSERT_ID() used again after another INSERT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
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
Query OK, 1 row affected (0.01 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

+----------+------+
| customer | item |
+----------+------+
| Lee      | Pen  |
| Lee      | Ink  |
+----------+------+
2 rows in set (0.00 sec)
```

## 5. INSERT IGNORE skipped the parent, so LAST_INSERT_ID() was 0
<a id="5-insert-ignore-skipped-parent"></a>

The tag linux already existed, so INSERT IGNORE added nothing (0 rows affected, 1 warning). No new id was generated, LAST_INSERT_ID() returned 0, and post_tags was given tag 0.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · INSERT IGNORE skipped the parent, so LAST_INSERT_ID() was 0
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE tags (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(30) UNIQUE);
CREATE TABLE post_tags (post_id INT, tag_id INT, PRIMARY KEY (post_id, tag_id), CONSTRAINT fk_pt_tag FOREIGN KEY (tag_id) REFERENCES tags (id));
INSERT INTO tags (name) VALUES ('mysql'), ('linux');

-- [2] Reproduce · run as lab_a · expect ERROR 1452
INSERT IGNORE INTO tags (name) VALUES ('linux');
INSERT INTO post_tags VALUES (10, LAST_INSERT_ID());

-- [3] Check the cause · run as lab_a
INSERT IGNORE INTO tags (name) VALUES ('linux');
SELECT LAST_INSERT_ID() AS last_id;
SELECT id, name FROM tags WHERE name = 'linux';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO tags (name) VALUES ('linux') ON DUPLICATE KEY UPDATE id = LAST_INSERT_ID(id);
SELECT LAST_INSERT_ID() AS last_id;
INSERT INTO post_tags VALUES (10, LAST_INSERT_ID());
SELECT p.post_id, t.name FROM post_tags p JOIN tags t ON t.id = p.tag_id;
```

Actual error output:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`post_tags`, CONSTRAINT `fk_pt_tag` FOREIGN KEY (`tag_id`) REFERENCES `tags` (`id`))
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+---------+
| last_id |
+---------+
|       2 |
+---------+
1 row in set (0.00 sec)

Query OK, 1 row affected (0.00 sec)

+---------+-------+
| post_id | name  |
+---------+-------+
|      10 | linux |
+---------+-------+
1 row in set (0.00 sec)
```

## 6. INSERT without a column list put the ids in the wrong columns
<a id="6-values-in-wrong-order"></a>

The values were meant as order 1, customer 7, product 501. The table is defined as id, product_id, customer_id, so 7 went into product_id. Both ids exist, only in the other table, and the message names fk_orders_product.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · INSERT without a column list put the ids in the wrong columns
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE products (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE orders (id INT PRIMARY KEY, product_id INT, customer_id INT,
  CONSTRAINT fk_orders_product FOREIGN KEY (product_id) REFERENCES products (id),
  CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id));
INSERT INTO customers VALUES (7, 'Kim');
INSERT INTO products VALUES (501, 'Pen');

-- [2] Reproduce · run as lab_a · expect ERROR 1452
INSERT INTO orders VALUES (1, 7, 501);

-- [3] Check the cause · run as lab_a
SELECT ORDINAL_POSITION, COLUMN_NAME FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'orders' ORDER BY ORDINAL_POSITION;
SELECT 'customers' AS found_in, id, name FROM customers WHERE id IN (7, 501)
UNION ALL
SELECT 'products', id, name FROM products WHERE id IN (7, 501);

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO orders (id, customer_id, product_id) VALUES (1, 7, 501);
SELECT o.id, c.name AS customer, p.name AS product
FROM orders o JOIN customers c ON c.id = o.customer_id JOIN products p ON p.id = o.product_id;
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`orders`, CONSTRAINT `fk_orders_product` FOREIGN KEY (`product_id`) REFERENCES `products` (`id`))
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+----------+---------+
| id | customer | product |
+----+----------+---------+
|  1 | Kim      | Pen     |
+----+----------+---------+
1 row in set (0.00 sec)
```

## 7. Loading child data before parent data (restore or migration order)
<a id="7-load-child-before-parent"></a>

When you load data table by table, the products may arrive before the categories. categories is still empty (COUNT(*) is 0), so product 1 with category_id 5 is rejected.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · Loading child data before parent data (restore or migration order)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE categories (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE products (id INT PRIMARY KEY, category_id INT, FOREIGN KEY (category_id) REFERENCES categories (id));

-- [2] Reproduce · run as lab_a · expect ERROR 1452
INSERT INTO products VALUES (1, 5);

-- [3] Check the cause · run as lab_a
SELECT COUNT(*) AS category_rows FROM categories;
SELECT constraint_name, table_name, referenced_table_name FROM information_schema.referential_constraints WHERE constraint_schema = DATABASE();

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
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

Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+----+------------+
| id | name       |
+----+------------+
|  1 | Stationery |
+----+------------+
1 row in set (0.00 sec)
```

## 8. Tree table copied with children before their parent
<a id="8-self-reference-row-order"></a>

categories.parent_id references categories.id. The copy runs in id order, so Pens (parent 9) arrives before Stationery (id 9). InnoDB checks each row as it is inserted rather than at the end of the statement, so the first row already fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · Tree table copied with children before their parent
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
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

## 9. Seed script assumes the parent ids start at 1
<a id="9-seed-hard-coded-id"></a>

The roles were deleted and inserted again, and the user seed still says role_id 1. DELETE does not reset AUTO_INCREMENT, so the new roles got new numbers.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · Seed script assumes the parent ids start at 1
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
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

## 10. REPLACE INTO gave the parent row a new id
<a id="10-replace-changes-parent-id"></a>

Brand ACM was created as id 1. REPLACE INTO with the same unique code removed that row and inserted a new one, so its id became 2. Code that still remembers 1 fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · REPLACE INTO gave the parent row a new id
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE brands (id INT AUTO_INCREMENT PRIMARY KEY, code VARCHAR(10) UNIQUE, name VARCHAR(50));
CREATE TABLE items (id INT PRIMARY KEY, brand_id INT, CONSTRAINT fk_items_brand FOREIGN KEY (brand_id) REFERENCES brands (id));
INSERT INTO brands (code, name) VALUES ('ACM', 'Acme');
REPLACE INTO brands (code, name) VALUES ('ACM', 'Acme Corp');

-- [2] Reproduce · run as lab_a · expect ERROR 1452
INSERT INTO items VALUES (100, 1);

-- [3] Check the cause · run as lab_a
SELECT id, code, name FROM brands WHERE code = 'ACM';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO items SELECT 100, id FROM brands WHERE code = 'ACM';
INSERT INTO brands (code, name) VALUES ('ACM', 'Acme Inc') ON DUPLICATE KEY UPDATE name = 'Acme Inc';
SELECT i.id, i.brand_id, b.name FROM items i JOIN brands b ON b.id = i.brand_id;
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`items`, CONSTRAINT `fk_items_brand` FOREIGN KEY (`brand_id`) REFERENCES `brands` (`id`))
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
Records: 1  Duplicates: 0  Warnings: 0

Query OK, 2 rows affected (0.00 sec)

+-----+----------+----------+
| id  | brand_id | name     |
+-----+----------+----------+
| 100 |        2 | Acme Inc |
+-----+----------+----------+
1 row in set (0.00 sec)
```

## 11. 0 used to mean "no parent" (old data or app default)
<a id="11-zero-instead-of-null"></a>

Old systems often store 0 instead of NULL when there is no referrer. Copying old_members into members fails, because there is no member with id 0.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · 0 used to mean "no parent" (old data or app default)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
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

## 12. The column DEFAULT is a value the parent does not have
<a id="12-column-default-not-in-parent"></a>

The INSERT never mentions status_id, yet the message is about it. The column is NOT NULL DEFAULT 0, so 0 was written, and statuses has only 1 and 2.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · The column DEFAULT is a value the parent does not have
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE statuses (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE tickets (id INT AUTO_INCREMENT PRIMARY KEY, title VARCHAR(50), status_id INT NOT NULL DEFAULT 0,
  CONSTRAINT fk_tickets_status FOREIGN KEY (status_id) REFERENCES statuses (id));
INSERT INTO statuses VALUES (1, 'open'), (2, 'closed');

-- [2] Reproduce · run as lab_a · expect ERROR 1452
INSERT INTO tickets (title) VALUES ('Printer');

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_DEFAULT, IS_NULLABLE FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'tickets' AND COLUMN_NAME = 'status_id';
SELECT id, name FROM statuses ORDER BY id;

-- [4] Fix · run as lab_a
ALTER TABLE tickets ALTER COLUMN status_id SET DEFAULT 1;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO tickets (title) VALUES ('Printer');
SELECT t.title, s.name AS status FROM tickets t JOIN statuses s ON s.id = t.status_id;
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`tickets`, CONSTRAINT `fk_tickets_status` FOREIGN KEY (`status_id`) REFERENCES `statuses` (`id`))
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+---------+--------+
| title   | status |
+---------+--------+
| Printer | open   |
+---------+--------+
1 row in set (0.00 sec)
```

## 13. UPDATE of a child row to a parent that does not exist
<a id="13-update-child-missing-parent"></a>

1452 is not only for INSERT. Moving employee 2 to department 30 fails because depts has only 10 and 20. The message says Cannot add or update a child row either way.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · UPDATE of a child row to a parent that does not exist
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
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

## 14. A code with a trailing space from imported data ('JP ')
<a id="14-trailing-space-code"></a>

Copying from an import table fails, but the code looks like JP. The value actually has a trailing space, so 'JP ' does not match the parent key JP. Note that the whole INSERT ... SELECT is rolled back, so even the valid row (Kim) is not inserted.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · A code with a trailing space from imported data ('JP ')
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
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

## 15. Leading zeros were lost from a code (001 became 1)
<a id="15-leading-zero-lost"></a>

The parent key is text: 001 and 012. The imported file has 1 and 12. As numbers they are equal, but the foreign key compares strings.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · Leading zeros were lost from a code (001 became 1)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE branches (code VARCHAR(5) PRIMARY KEY, name VARCHAR(50));
CREATE TABLE staff (id INT PRIMARY KEY, branch_code VARCHAR(5), CONSTRAINT fk_staff_branch FOREIGN KEY (branch_code) REFERENCES branches (code));
INSERT INTO branches VALUES ('001', 'Seoul'), ('012', 'Busan');
CREATE TABLE import_staff (id INT, branch_code VARCHAR(5));
INSERT INTO import_staff VALUES (1, '1'), (2, '12');

-- [2] Reproduce · run as lab_a · expect ERROR 1452
INSERT INTO staff SELECT id, branch_code FROM import_staff;

-- [3] Check the cause · run as lab_a
SELECT i.id, i.branch_code AS imported, b.code AS same_number_in_parent
FROM import_staff i LEFT JOIN branches b ON CAST(b.code AS UNSIGNED) = CAST(i.branch_code AS UNSIGNED) ORDER BY i.id;

-- [4] Fix · run as lab_a
UPDATE import_staff SET branch_code = LPAD(branch_code, 3, '0');

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO staff SELECT id, branch_code FROM import_staff;
SELECT s.id, s.branch_code, b.name FROM staff s JOIN branches b ON b.code = s.branch_code ORDER BY s.id;
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`staff`, CONSTRAINT `fk_staff_branch` FOREIGN KEY (`branch_code`) REFERENCES `branches` (`code`))
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+-------------+-------+
| id | branch_code | name  |
+----+-------------+-------+
|  1 | 001         | Seoul |
|  2 | 012         | Busan |
+----+-------------+-------+
2 rows in set (0.00 sec)
```

## 16. The foreign key references a different column than you expect
<a id="16-fk-references-other-column"></a>

Customer id 1 exists, but the end of the message says REFERENCES customers (customer_no). The foreign key compares customer_id with the customer number 9001, not with id.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · The foreign key references a different column than you expect
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT AUTO_INCREMENT PRIMARY KEY, customer_no INT NOT NULL UNIQUE, name VARCHAR(50));
CREATE TABLE invoices (id INT PRIMARY KEY, customer_id INT, CONSTRAINT fk_inv_customer FOREIGN KEY (customer_id) REFERENCES customers (customer_no));
INSERT INTO customers (customer_no, name) VALUES (9001, 'Kim');

-- [2] Reproduce · run as lab_a · expect ERROR 1452
INSERT INTO invoices VALUES (1, 1);

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, REFERENCED_TABLE_NAME, REFERENCED_COLUMN_NAME
FROM information_schema.KEY_COLUMN_USAGE
WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'invoices' AND REFERENCED_TABLE_NAME IS NOT NULL;
SELECT id, customer_no, name FROM customers;

-- [4] Fix · run as lab_a
ALTER TABLE invoices DROP FOREIGN KEY fk_inv_customer;
ALTER TABLE invoices ADD CONSTRAINT fk_inv_customer_id FOREIGN KEY (customer_id) REFERENCES customers (id);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO invoices VALUES (1, 1);
SELECT i.id, c.customer_no, c.name FROM invoices i JOIN customers c ON c.id = i.customer_id;
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`invoices`, CONSTRAINT `fk_inv_customer` FOREIGN KEY (`customer_id`) REFERENCES `customers` (`customer_no`))
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+-------------+------+
| id | customer_no | name |
+----+-------------+------+
|  1 |        9001 | Kim  |
+----+-------------+------+
1 row in set (0.00 sec)
```

## 17. Foreign key still points at the renamed old table
<a id="17-fk-follows-renamed-table"></a>

The table was rebuilt as customers_new and swapped in with RENAME TABLE. Customer 2 is in customers, but the order still fails. The foreign key followed the original table to its new name, and the message shows it: REFERENCES customers_old.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · Foreign key still points at the renamed old table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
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
Query OK, 1 row affected (0.01 sec)
```

## 18. The foreign key points to a table in another database
<a id="18-fk-points-to-other-database"></a>

customers in the current database has id 2, but the foreign key references shop_old.customers, which has only id 1. Look at the message: it stops at a foreign key constraint fails and shows no table or constraint name. This account has no privileges on shop_old.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · The foreign key points to a table in another database
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop_old;
CREATE TABLE shop_old.customers (id INT PRIMARY KEY, name VARCHAR(50));
INSERT INTO shop_old.customers VALUES (1, 'Kim');
CREATE TABLE lab_a.customers (id INT PRIMARY KEY, name VARCHAR(50));
INSERT INTO lab_a.customers VALUES (1, 'Kim'), (2, 'Lee');
CREATE TABLE lab_a.orders (id INT PRIMARY KEY, customer_id INT, CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES shop_old.customers (id));

-- [2] Reproduce · run as lab_a · expect ERROR 1452
INSERT INTO orders VALUES (100, 2);

-- [3] Check the cause · run as lab_a
SELECT id, name FROM customers WHERE id = 2;
SELECT CONSTRAINT_NAME, REFERENCED_TABLE_SCHEMA, REFERENCED_TABLE_NAME
FROM information_schema.KEY_COLUMN_USAGE
WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'orders' AND REFERENCED_TABLE_NAME IS NOT NULL;
SHOW GRANTS;

-- [4] Fix · run as lab_a
ALTER TABLE orders DROP FOREIGN KEY fk_orders_customer;
ALTER TABLE orders ADD CONSTRAINT fk_orders_customer2 FOREIGN KEY (customer_id) REFERENCES customers (id);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO orders VALUES (100, 2);
SELECT o.id, c.name FROM orders o JOIN customers c ON c.id = o.customer_id;
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+-----+------+
| id  | name |
+-----+------+
| 100 | Lee  |
+-----+------+
1 row in set (0.00 sec)
```

## 19. Composite foreign key: both values exist, but not together
<a id="19-composite-key-pair"></a>

Company K1 exists and warehouse W02 exists, so each value looks fine on its own. The key is the pair (company, wh_code), and no warehouse has both.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · Composite foreign key: both values exist, but not together
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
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

## 20. UUID_TO_BIN() was called with a different swap flag
<a id="20-uuid-swap-flag-mismatch"></a>

The account was saved with UUID_TO_BIN(uuid, 1), which moves the time parts to the front. The login used UUID_TO_BIN(uuid). The UUID text is identical, but the 16 bytes are not.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · UUID_TO_BIN() was called with a different swap flag
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE accounts (id BINARY(16) PRIMARY KEY, name VARCHAR(50));
CREATE TABLE logins (id INT PRIMARY KEY, account_id BINARY(16), CONSTRAINT fk_logins_account FOREIGN KEY (account_id) REFERENCES accounts (id));
INSERT INTO accounts VALUES (UUID_TO_BIN('6ccd780c-baba-1026-9564-5b8c656024db', 1), 'Kim');

-- [2] Reproduce · run as lab_a · expect ERROR 1452
INSERT INTO logins VALUES (1, UUID_TO_BIN('6ccd780c-baba-1026-9564-5b8c656024db'));

-- [3] Check the cause · run as lab_a
SELECT name, HEX(id) AS stored_hex FROM accounts;
SELECT HEX(UUID_TO_BIN('6ccd780c-baba-1026-9564-5b8c656024db')) AS without_flag,
       HEX(UUID_TO_BIN('6ccd780c-baba-1026-9564-5b8c656024db', 1)) AS with_flag_1\G

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO logins VALUES (1, UUID_TO_BIN('6ccd780c-baba-1026-9564-5b8c656024db', 1));
SELECT l.id, a.name, BIN_TO_UUID(l.account_id, 1) AS account FROM logins l JOIN accounts a ON a.id = l.account_id;
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`logins`, CONSTRAINT `fk_logins_account` FOREIGN KEY (`account_id`) REFERENCES `accounts` (`id`))
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+------+--------------------------------------+
| id | name | account                              |
+----+------+--------------------------------------+
|  1 | Kim  | 6ccd780c-baba-1026-9564-5b8c656024db |
+----+------+--------------------------------------+
1 row in set (0.00 sec)
```

## 21. A trigger inserts into the child table
<a id="21-trigger-writes-child"></a>

The statement is an UPDATE on prices, which has no foreign key. The message names price_log instead: the AFTER UPDATE trigger writes a log row there, and its staff_id has no matching row in staff.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · A trigger inserts into the child table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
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

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+------+----------+------+
| item | staff_id | name |
+------+----------+------+
| Pen  |        7 | Kim  |
+------+----------+------+
1 row in set (0.00 sec)
```

## 22. Parent row inserted in another transaction that rolled back
<a id="22-parent-rolled-back"></a>

Session A inserted customer 2 but had not committed. Session B's order had to wait, because MySQL could not yet tell whether the customer would stay. When A rolled back, the wait ended with 1452. In an application this happens when parent and child are saved on two different connections.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · Parent row inserted in another transaction that rolled back
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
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
[B] Query OK, 1 row affected (2.30 sec)
[B] +-----+------+
| id  | name |
+-----+------+
| 100 | Lee  |
+-----+------+
1 row in set (0.00 sec)
```

## 23. Another session deleted the parent between your check and your INSERT
<a id="23-parent-deleted-meanwhile"></a>

Session B looked up coupon 5 and saw Winter. Session A had already deleted it but not committed, so B still saw the old row. B's INSERT then waited for A, and when A committed it ended with 1452.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · Another session deleted the parent between your check and your INSERT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE coupons (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE coupon_uses (id INT PRIMARY KEY, coupon_id INT, CONSTRAINT fk_use_coupon FOREIGN KEY (coupon_id) REFERENCES coupons (id));

-- [2] Reproduce · expect ERROR 1452 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
INSERT INTO coupons VALUES (5, 'Winter');
START TRANSACTION;
DELETE FROM coupons WHERE id = 5;
-- Session B · run as lab_a
SELECT id, name FROM coupons WHERE id = 5;
-- Session B · run as lab_a · waits (lock / still running)
INSERT INTO coupon_uses VALUES (1, 5);
-- Session A · run as lab_a
COMMIT;

-- [3] Check the cause · run as lab_a
SELECT COUNT(*) AS coupon_5 FROM coupons WHERE id = 5;

-- [4] Fix · run as lab_a
INSERT INTO coupons VALUES (5, 'Winter');

-- [5] After the fix · expect no error · 2 sessions open at the same time (B, A), run in this order
-- Session B · run as lab_a
START TRANSACTION;
SELECT id, name FROM coupons WHERE id = 5 FOR SHARE;
-- Session A · run as lab_a · waits (lock / still running)
UPDATE coupons SET name = 'Winter (closed)' WHERE id = 5;
-- Session B · run as lab_a
INSERT INTO coupon_uses VALUES (1, 5);
COMMIT;
-- Session B · run as lab_a
SELECT u.id, c.name FROM coupon_uses u JOIN coupons c ON c.id = u.coupon_id;
```

Actual error output:

```
[A] Query OK, 1 row affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
[B] +----+--------+
| id | name   |
+----+--------+
|  5 | Winter |
+----+--------+
1 row in set (0.00 sec)
[A] Query OK, 0 rows affected (0.00 sec)
[B] ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`coupon_uses`, CONSTRAINT `fk_use_coupon` FOREIGN KEY (`coupon_id`) REFERENCES `coupons` (`id`))
```

After the fix:

```
[B] Query OK, 0 rows affected (0.00 sec)

+----+--------+
| id | name   |
+----+--------+
|  5 | Winter |
+----+--------+
1 row in set (0.00 sec)
[B] Query OK, 1 row affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
[A] Query OK, 1 row affected (2.31 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[B] +----+-----------------+
| id | name            |
+----+-----------------+
|  1 | Winter (closed) |
+----+-----------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1452](https://errorfixlab.96ssg.com/en/mysql-1452/). Outputs are copied from the verification run, not written by hand.
