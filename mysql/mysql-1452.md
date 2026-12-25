# MySQL ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails

The child row points to a parent key value that does not exist in the referenced table.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-25

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1452/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1452/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1452/)

## Causes

1. [INSERT into the child table with a parent id that does not exist](#1-missing-parent-insert)
2. [Adding a foreign key to a table that already has orphan rows](#2-add-fk-orphan-rows)
3. [Adding a NOT NULL foreign key column to a table that already has rows](#3-add-not-null-fk-column)
4. [LAST_INSERT_ID() used again after another INSERT](#4-last-insert-id-overwritten)
5. [Parent and child inserted on different connections, so LAST_INSERT_ID() was 0](#5-last-insert-id-other-connection)
6. [Parent inserted with an explicit id, so LAST_INSERT_ID() did not change](#6-last-insert-id-explicit-id)
7. [INSERT IGNORE skipped the parent, so LAST_INSERT_ID() was 0](#7-insert-ignore-skipped-parent)
8. [An optional value saved as an empty string instead of NULL](#8-empty-string-code)
9. [0 used to mean "no parent" (old data or app default)](#9-zero-instead-of-null)
10. [INSERT without a column list put the ids in the wrong columns](#10-values-in-wrong-order)
11. [Two foreign keys fail but the message names only one](#11-two-foreign-keys-one-reported)
12. [Loading child data before parent data (restore or migration order)](#12-load-child-before-parent)
13. [Windows line endings (CRLF) in the CSV left \r on the code](#13-csv-carriage-return)
14. [Copying orphan rows that were loaded with checks off](#14-copy-rows-loaded-unchecked)
15. [Tree table copied with children before their parent](#15-self-reference-row-order)
16. [Two tables reference each other, so neither row can go first](#16-circular-foreign-keys)
17. [Seed script assumes the parent ids start at 1](#17-seed-hard-coded-id)
18. [Parent rows deleted and inserted again got new ids](#18-parents-deleted-and-reinserted)
19. [REPLACE INTO gave the parent row a new id](#19-replace-changes-parent-id)
20. [The column DEFAULT is a value the parent does not have](#20-column-default-not-in-parent)
21. [UPDATE of a child row to a parent that does not exist](#21-update-child-missing-parent)
22. [A code with a trailing space from imported data ('JP ')](#22-trailing-space-code)
23. [Leading zeros were lost from a code (001 became 1)](#23-leading-zero-lost)
24. [A case-sensitive collation treats usd and USD as different](#24-case-sensitive-code)
25. [A large BIGINT id lost its last digit in a floating-point type](#25-big-id-rounded)
26. [The foreign key references a different column than you expect](#26-fk-references-other-column)
27. [Foreign key still points at the renamed old table](#27-fk-follows-renamed-table)
28. [The foreign key points to a table in another database](#28-fk-points-to-other-database)
29. [Composite foreign key: both values exist, but not together](#29-composite-key-pair)
30. [UUID_TO_BIN() was called with a different swap flag](#30-uuid-swap-flag-mismatch)
31. [The foreign key is on a generated column read from JSON](#31-generated-column-from-json)
32. [A BEFORE INSERT trigger filled in a parent id that does not exist](#32-before-trigger-sets-parent)
33. [A trigger inserts into the child table](#33-trigger-writes-child)
34. [Parent row inserted in another transaction that rolled back](#34-parent-rolled-back)
35. [Another session deleted the parent between your check and your INSERT](#35-parent-deleted-meanwhile)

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
Query OK, 1 row affected (0.00 sec)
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
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`#sql-1_278`, CONSTRAINT `fk_emps_dept` FOREIGN KEY (`dept_id`) REFERENCES `depts` (`id`))
```

After the fix:

```
Query OK, 3 rows affected (0.03 sec)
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
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`#sql-1_283`, CONSTRAINT `fk_sales_store` FOREIGN KEY (`store_id`) REFERENCES `stores` (`id`))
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
2 rows in set (0.00 sec)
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
Query OK, 1 row affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.01 sec)

Query OK, 1 row affected (0.00 sec)

+----------+------+
| customer | item |
+----------+------+
| Lee      | Pen  |
| Lee      | Ink  |
+----------+------+
2 rows in set (0.00 sec)
```

## 5. Parent and child inserted on different connections, so LAST_INSERT_ID() was 0
<a id="5-last-insert-id-other-connection"></a>

Session A inserted the order and got id 1. The item was inserted by session B, and LAST_INSERT_ID() is kept per connection, so B saw 0. This happens when a connection pool hands out a different connection for each statement.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · Parent and child inserted on different connections, so LAST_INSERT_ID() was 0
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT AUTO_INCREMENT PRIMARY KEY, customer VARCHAR(20));
CREATE TABLE order_items (order_id INT, item VARCHAR(20), CONSTRAINT fk_items_order FOREIGN KEY (order_id) REFERENCES orders (id));

-- [2] Reproduce · expect ERROR 1452 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
INSERT INTO orders (customer) VALUES ('Kim');
SELECT LAST_INSERT_ID() AS id_in_a;
-- Session B · run as lab_a
SELECT LAST_INSERT_ID() AS id_in_b;
INSERT INTO order_items VALUES (LAST_INSERT_ID(), 'Pen');

-- [3] Check the cause · run as lab_a
SELECT LAST_INSERT_ID() AS id_in_new_connection;
SELECT COUNT(*) > 0 AS order_saved FROM orders WHERE customer = 'Kim';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO orders (customer) VALUES ('Lee');
INSERT INTO order_items VALUES (LAST_INSERT_ID(), 'Pen');
SELECT o.customer, i.item FROM orders o JOIN order_items i ON i.order_id = o.id;
```

Actual error output:

```
[A] Query OK, 1 row affected (0.00 sec)

+---------+
| id_in_a |
+---------+
|       1 |
+---------+
1 row in set (0.00 sec)
[B] +---------+
| id_in_b |
+---------+
|       0 |
+---------+
1 row in set (0.00 sec)

ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`order_items`, CONSTRAINT `fk_items_order` FOREIGN KEY (`order_id`) REFERENCES `orders` (`id`))
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

Query OK, 1 row affected (0.00 sec)

+----------+------+
| customer | item |
+----------+------+
| Lee      | Pen  |
+----------+------+
1 row in set (0.00 sec)
```

## 6. Parent inserted with an explicit id, so LAST_INSERT_ID() did not change
<a id="6-last-insert-id-explicit-id"></a>

The customer was inserted with id 9001 written in the statement, then the address used LAST_INSERT_ID(). That function only returns ids generated by AUTO_INCREMENT. Nothing was generated here, so the address got 0.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · Parent inserted with an explicit id, so LAST_INSERT_ID() did not change
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE addresses (customer_id INT, city VARCHAR(20), CONSTRAINT fk_addr_customer FOREIGN KEY (customer_id) REFERENCES customers (id));

-- [2] Reproduce · run as lab_a · expect ERROR 1452
START TRANSACTION;
INSERT INTO customers (id, name) VALUES (9001, 'Kim');
INSERT INTO addresses VALUES (LAST_INSERT_ID(), 'Seoul');

-- [3] Check the cause · run as lab_a
START TRANSACTION;
INSERT INTO customers (id, name) VALUES (9001, 'Kim');
SELECT LAST_INSERT_ID() AS last_id;
SELECT id, name FROM customers;
ROLLBACK;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
START TRANSACTION;
INSERT INTO customers (id, name) VALUES (9001, 'Kim');
INSERT INTO addresses VALUES (9001, 'Seoul');
INSERT INTO customers (name) VALUES ('Lee');
INSERT INTO addresses VALUES (LAST_INSERT_ID(), 'Busan');
COMMIT;
SELECT c.id, c.name, a.city FROM customers c JOIN addresses a ON a.customer_id = c.id ORDER BY c.id;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`addresses`, CONSTRAINT `fk_addr_customer` FOREIGN KEY (`customer_id`) REFERENCES `customers` (`id`))
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+------+------+-------+
| id   | name | city  |
+------+------+-------+
| 9001 | Kim  | Seoul |
| 9002 | Lee  | Busan |
+------+------+-------+
2 rows in set (0.00 sec)
```

## 7. INSERT IGNORE skipped the parent, so LAST_INSERT_ID() was 0
<a id="7-insert-ignore-skipped-parent"></a>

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
Query OK, 0 rows affected, 1 warning (0.01 sec)

ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`post_tags`, CONSTRAINT `fk_pt_tag` FOREIGN KEY (`tag_id`) REFERENCES `tags` (`id`))
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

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

## 8. An optional value saved as an empty string instead of NULL
<a id="8-empty-string-code"></a>

The order had no coupon, and the blank form field was saved as is. A foreign key skips NULL, but '' is a value, so MySQL looks for a coupon whose code is ''.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · An optional value saved as an empty string instead of NULL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE coupons (code VARCHAR(10) PRIMARY KEY, discount INT);
INSERT INTO coupons VALUES ('WELCOME', 10);
CREATE TABLE orders (id INT PRIMARY KEY, coupon_code VARCHAR(10) NULL, CONSTRAINT fk_orders_coupon FOREIGN KEY (coupon_code) REFERENCES coupons (code));

-- [2] Reproduce · run as lab_a · expect ERROR 1452
INSERT INTO orders (id, coupon_code) VALUES (100, '');

-- [3] Check the cause · run as lab_a
SELECT '' IS NULL AS blank_is_null;
SELECT COUNT(*) AS blank_coupon FROM coupons WHERE code = '';
SHOW COLUMNS FROM orders LIKE 'coupon_code';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO orders (id, coupon_code) VALUES (100, NULLIF('', '')), (101, NULLIF('WELCOME', ''));
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`orders`, CONSTRAINT `fk_orders_coupon` FOREIGN KEY (`coupon_code`) REFERENCES `coupons` (`code`))
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+-----+-------------+
| id  | coupon_code |
+-----+-------------+
| 100 | NULL        |
| 101 | WELCOME     |
+-----+-------------+
2 rows in set (0.00 sec)
```

## 9. 0 used to mean "no parent" (old data or app default)
<a id="9-zero-instead-of-null"></a>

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

## 10. INSERT without a column list put the ids in the wrong columns
<a id="10-values-in-wrong-order"></a>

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

## 11. Two foreign keys fail but the message names only one
<a id="11-two-foreign-keys-one-reported"></a>

The order used customer 5 and product 77, and neither existed. The first message names only fk_orders_customer. After adding the customer, the same INSERT failed with 1452 again, this time on fk_orders_product. It looks as if the fix did nothing, but it is a different constraint.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · Two foreign keys fail but the message names only one
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE products (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, product_id INT,
  CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id),
  CONSTRAINT fk_orders_product FOREIGN KEY (product_id) REFERENCES products (id));

-- [2] Reproduce · run as lab_a · expect ERROR 1452
START TRANSACTION;
INSERT INTO orders VALUES (100, 5, 77);
INSERT INTO customers VALUES (5, 'Kim');
INSERT INTO orders VALUES (100, 5, 77);

-- [3] Check the cause · run as lab_a
SELECT CONSTRAINT_NAME, COLUMN_NAME, REFERENCED_TABLE_NAME, REFERENCED_COLUMN_NAME
FROM information_schema.KEY_COLUMN_USAGE
WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'orders' AND REFERENCED_TABLE_NAME IS NOT NULL
ORDER BY CONSTRAINT_NAME;
SELECT EXISTS (SELECT 1 FROM customers WHERE id = 5) AS customer_5,
       EXISTS (SELECT 1 FROM products WHERE id = 77) AS product_77;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
START TRANSACTION;
INSERT INTO customers VALUES (5, 'Kim');
INSERT INTO products VALUES (77, 'Pen');
INSERT INTO orders VALUES (100, 5, 77);
COMMIT;
SELECT o.id, c.name AS customer, p.name AS product
FROM orders o JOIN customers c ON c.id = o.customer_id JOIN products p ON p.id = o.product_id;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`orders`, CONSTRAINT `fk_orders_customer` FOREIGN KEY (`customer_id`) REFERENCES `customers` (`id`))
Query OK, 1 row affected (0.00 sec)

ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`orders`, CONSTRAINT `fk_orders_product` FOREIGN KEY (`product_id`) REFERENCES `products` (`id`))
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+-----+----------+---------+
| id  | customer | product |
+-----+----------+---------+
| 100 | Kim      | Pen     |
+-----+----------+---------+
1 row in set (0.00 sec)
```

## 12. Loading child data before parent data (restore or migration order)
<a id="12-load-child-before-parent"></a>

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

## 13. Windows line endings (CRLF) in the CSV left \r on the code
<a id="13-csv-carriage-return"></a>

The lines in the file end with \r\n, but it was read with LINES TERMINATED BY '\n'. The leftover \r stuck to the last column, so MySQL looked for KR\r, not KR. You cannot see that character on screen.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · Windows line endings (CRLF) in the CSV left \r on the code
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE countries (code VARCHAR(5) PRIMARY KEY, name VARCHAR(30));
INSERT INTO countries VALUES ('KR', 'Korea'), ('JP', 'Japan');
CREATE TABLE members (id INT PRIMARY KEY, name VARCHAR(20), country_code VARCHAR(5), CONSTRAINT fk_members_country FOREIGN KEY (country_code) REFERENCES countries (code));

-- [2] Setup · run as root
\! printf '1,Kim,KR\r\n2,Sato,JP\r\n' > /var/lib/mysql-files/members.csv

-- [3] Reproduce · run as root · expect ERROR 1452
LOAD DATA INFILE '/var/lib/mysql-files/members.csv' INTO TABLE lab_a.members
FIELDS TERMINATED BY ',' LINES TERMINATED BY '\n';

-- [4] Check the cause · run as root
CREATE TEMPORARY TABLE lab_a.raw_members (id INT, name VARCHAR(20), country_code VARCHAR(5));
LOAD DATA INFILE '/var/lib/mysql-files/members.csv' INTO TABLE lab_a.raw_members
FIELDS TERMINATED BY ',' LINES TERMINATED BY '\n';
SELECT id, name, LENGTH(country_code) AS len, HEX(country_code) AS hex FROM lab_a.raw_members;

-- [5] Fix: run the corrected statement · run as root · expect no error
LOAD DATA INFILE '/var/lib/mysql-files/members.csv' INTO TABLE lab_a.members
FIELDS TERMINATED BY ',' LINES TERMINATED BY '\r\n';
SELECT m.name, c.name AS country FROM lab_a.members m JOIN lab_a.countries c ON c.code = m.country_code ORDER BY m.id;
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`members`, CONSTRAINT `fk_members_country` FOREIGN KEY (`country_code`) REFERENCES `countries` (`code`))
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Deleted: 0  Skipped: 0  Warnings: 0

+------+---------+
| name | country |
+------+---------+
| Kim  | Korea   |
| Sato | Japan   |
+------+---------+
2 rows in set (0.00 sec)
```

## 14. Copying orphan rows that were loaded with checks off
<a id="14-copy-rows-loaded-unchecked"></a>

These orders were loaded with FOREIGN_KEY_CHECKS = 0, and order 101 points to customer 7, who does not exist. Turning the checks back on does not look at existing rows, and even an UPDATE of memo succeeded. The bad row only surfaced when it was copied into an archive table with the same foreign key.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · Copying orphan rows that were loaded with checks off
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, memo VARCHAR(20), CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id));
CREATE TABLE orders_archive (id INT PRIMARY KEY, customer_id INT, memo VARCHAR(20), CONSTRAINT fk_archive_customer FOREIGN KEY (customer_id) REFERENCES customers (id));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
SET FOREIGN_KEY_CHECKS = 0;
INSERT INTO orders VALUES (100, 1, NULL), (101, 7, NULL), (102, 2, NULL);
SET FOREIGN_KEY_CHECKS = 1;
UPDATE orders SET memo = 'checked';

-- [2] Reproduce · run as lab_a · expect ERROR 1452
INSERT INTO orders_archive SELECT * FROM orders;

-- [3] Check the cause · run as lab_a
SELECT o.id, o.customer_id, o.memo
FROM orders o LEFT JOIN customers c ON c.id = o.customer_id
WHERE o.customer_id IS NOT NULL AND c.id IS NULL;
SELECT COUNT(*) AS archived FROM orders_archive;

-- [4] Fix · run as lab_a
UPDATE orders o LEFT JOIN customers c ON c.id = o.customer_id
SET o.customer_id = NULL
WHERE o.customer_id IS NOT NULL AND c.id IS NULL;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO orders_archive SELECT * FROM orders;
SELECT * FROM orders_archive ORDER BY id;
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`orders_archive`, CONSTRAINT `fk_archive_customer` FOREIGN KEY (`customer_id`) REFERENCES `customers` (`id`))
```

After the fix:

```
Query OK, 3 rows affected (0.00 sec)
Records: 3  Duplicates: 0  Warnings: 0

+-----+-------------+---------+
| id  | customer_id | memo    |
+-----+-------------+---------+
| 100 |           1 | checked |
| 101 |        NULL | checked |
| 102 |           2 | checked |
+-----+-------------+---------+
3 rows in set (0.00 sec)
```

## 15. Tree table copied with children before their parent
<a id="15-self-reference-row-order"></a>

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
Query OK, 3 rows affected (0.00 sec)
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

## 16. Two tables reference each other, so neither row can go first
<a id="16-circular-foreign-keys"></a>

Every department needs a manager and every employee needs a department. Insert the department first and employee 1 is missing; insert the employee first and department 10 is missing. A transaction does not help, because each statement is checked immediately: both failed with 1452.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · Two tables reference each other, so neither row can go first
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE departments (id INT PRIMARY KEY, name VARCHAR(20), manager_id INT NOT NULL);
CREATE TABLE employees (id INT PRIMARY KEY, name VARCHAR(20), dept_id INT NOT NULL, CONSTRAINT fk_emp_dept FOREIGN KEY (dept_id) REFERENCES departments (id));
ALTER TABLE departments ADD CONSTRAINT fk_dept_manager FOREIGN KEY (manager_id) REFERENCES employees (id);

-- [2] Reproduce · run as lab_a · expect ERROR 1452
START TRANSACTION;
INSERT INTO departments VALUES (10, 'Sales', 1);
INSERT INTO employees VALUES (1, 'Kim', 10);

-- [3] Check the cause · run as lab_a
SELECT k.TABLE_NAME, k.COLUMN_NAME, k.REFERENCED_TABLE_NAME, c.IS_NULLABLE
FROM information_schema.KEY_COLUMN_USAGE k
JOIN information_schema.COLUMNS c USING (TABLE_SCHEMA, TABLE_NAME, COLUMN_NAME)
WHERE k.TABLE_SCHEMA = 'lab_a' AND k.REFERENCED_TABLE_NAME IS NOT NULL
ORDER BY k.TABLE_NAME;

-- [4] Fix · run as lab_a
ALTER TABLE departments MODIFY manager_id INT NULL;

-- [5] After the fix · run as lab_a · expect no error
START TRANSACTION;
INSERT INTO departments VALUES (10, 'Sales', NULL);
INSERT INTO employees VALUES (1, 'Kim', 10);
UPDATE departments SET manager_id = 1 WHERE id = 10;
COMMIT;
SELECT d.name AS dept, e.name AS manager FROM departments d JOIN employees e ON e.id = d.manager_id;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`departments`, CONSTRAINT `fk_dept_manager` FOREIGN KEY (`manager_id`) REFERENCES `employees` (`id`))
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`employees`, CONSTRAINT `fk_emp_dept` FOREIGN KEY (`dept_id`) REFERENCES `departments` (`id`))
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.01 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

Query OK, 0 rows affected (0.00 sec)

+-------+---------+
| dept  | manager |
+-------+---------+
| Sales | Kim     |
+-------+---------+
1 row in set (0.00 sec)
```

## 17. Seed script assumes the parent ids start at 1
<a id="17-seed-hard-coded-id"></a>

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

## 18. Parent rows deleted and inserted again got new ids
<a id="18-parents-deleted-and-reinserted"></a>

All three categories were deleted and inserted again with the same names. DELETE does not reset AUTO_INCREMENT, so Food is no longer id 2, but the product data still said 2.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · Parent rows deleted and inserted again got new ids
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE categories (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(20));
INSERT INTO categories (name) VALUES ('Book'), ('Food'), ('Toy');
CREATE TABLE products (id INT PRIMARY KEY, name VARCHAR(20), category_id INT, CONSTRAINT fk_products_category FOREIGN KEY (category_id) REFERENCES categories (id));
DELETE FROM categories;
INSERT INTO categories (name) VALUES ('Book'), ('Food'), ('Toy');

-- [2] Reproduce · run as lab_a · expect ERROR 1452
INSERT INTO products VALUES (1, 'Rice', 2);

-- [3] Check the cause · run as lab_a
SELECT id, name FROM categories ORDER BY id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO products SELECT 1, 'Rice', id FROM categories WHERE name = 'Food';
SELECT p.name, p.category_id, c.name AS category FROM products p JOIN categories c ON c.id = p.category_id;
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`products`, CONSTRAINT `fk_products_category` FOREIGN KEY (`category_id`) REFERENCES `categories` (`id`))
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
Records: 1  Duplicates: 0  Warnings: 0

+------+-------------+----------+
| name | category_id | category |
+------+-------------+----------+
| Rice |           5 | Food     |
+------+-------------+----------+
1 row in set (0.00 sec)
```

## 19. REPLACE INTO gave the parent row a new id
<a id="19-replace-changes-parent-id"></a>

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

## 20. The column DEFAULT is a value the parent does not have
<a id="20-column-default-not-in-parent"></a>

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
Query OK, 1 row affected (0.01 sec)

+---------+--------+
| title   | status |
+---------+--------+
| Printer | open   |
+---------+--------+
1 row in set (0.00 sec)
```

## 21. UPDATE of a child row to a parent that does not exist
<a id="21-update-child-missing-parent"></a>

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
Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+------+-----------+
| id | name | dept      |
+----+------+-----------+
|  1 | Kim  | Sales     |
|  2 | Lee  | Marketing |
+----+------+-----------+
2 rows in set (0.00 sec)
```

## 22. A code with a trailing space from imported data ('JP ')
<a id="22-trailing-space-code"></a>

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

## 23. Leading zeros were lost from a code (001 became 1)
<a id="23-leading-zero-lost"></a>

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

## 24. A case-sensitive collation treats usd and USD as different
<a id="24-case-sensitive-code"></a>

The currency table has USD, and the payment used usd. Both columns use the utf8mb4_bin collation, where a different case is a different value.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · A case-sensitive collation treats usd and USD as different
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE currencies (code VARCHAR(3) CHARACTER SET utf8mb4 COLLATE utf8mb4_bin PRIMARY KEY, name VARCHAR(20));
INSERT INTO currencies VALUES ('USD', 'US Dollar'), ('KRW', 'Won');
CREATE TABLE payments (id INT PRIMARY KEY, currency VARCHAR(3) CHARACTER SET utf8mb4 COLLATE utf8mb4_bin, CONSTRAINT fk_pay_currency FOREIGN KEY (currency) REFERENCES currencies (code));

-- [2] Reproduce · run as lab_a · expect ERROR 1452
INSERT INTO payments VALUES (1, 'usd');

-- [3] Check the cause · run as lab_a
SELECT code, code = 'usd' AS exact_match, LOWER(code) = 'usd' AS match_ignoring_case FROM currencies;
SELECT TABLE_NAME, COLUMN_NAME, COLLATION_NAME FROM information_schema.COLUMNS
WHERE TABLE_SCHEMA = 'lab_a' AND COLUMN_NAME IN ('code', 'currency') ORDER BY TABLE_NAME;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO payments VALUES (1, UPPER('usd'));
SELECT p.id, c.name FROM payments p JOIN currencies c ON c.code = p.currency;
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`payments`, CONSTRAINT `fk_pay_currency` FOREIGN KEY (`currency`) REFERENCES `currencies` (`code`))
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+-----------+
| id | name      |
+----+-----------+
|  1 | US Dollar |
+----+-----------+
1 row in set (0.00 sec)
```

## 25. A large BIGINT id lost its last digit in a floating-point type
<a id="25-big-id-rounded"></a>

The user's id is 9007199254740993, but the value arrived after passing through DOUBLE. DOUBLE cannot tell every integer of this size apart, so the last digit changed. JavaScript numbers are double precision too and have the same limit; here it was reproduced in SQL with CAST(... AS DOUBLE).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · A large BIGINT id lost its last digit in a floating-point type
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id BIGINT PRIMARY KEY, name VARCHAR(20));
INSERT INTO users VALUES (9007199254740993, 'Kim');
CREATE TABLE posts (id INT PRIMARY KEY, user_id BIGINT, CONSTRAINT fk_posts_user FOREIGN KEY (user_id) REFERENCES users (id));

-- [2] Reproduce · run as lab_a · expect ERROR 1452
INSERT INTO posts VALUES (1, CAST(9007199254740993 AS DOUBLE));

-- [3] Check the cause · run as lab_a
SELECT id, CAST(CAST(id AS DOUBLE) AS SIGNED) AS id_via_double FROM users;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO posts VALUES (1, '9007199254740993');
SELECT p.id, p.user_id, u.name FROM posts p JOIN users u ON u.id = p.user_id;
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`posts`, CONSTRAINT `fk_posts_user` FOREIGN KEY (`user_id`) REFERENCES `users` (`id`))
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+------------------+------+
| id | user_id          | name |
+----+------------------+------+
|  1 | 9007199254740993 | Kim  |
+----+------------------+------+
1 row in set (0.00 sec)
```

## 26. The foreign key references a different column than you expect
<a id="26-fk-references-other-column"></a>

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
Query OK, 1 row affected (0.01 sec)

+----+-------------+------+
| id | customer_no | name |
+----+-------------+------+
|  1 |        9001 | Kim  |
+----+-------------+------+
1 row in set (0.00 sec)
```

## 27. Foreign key still points at the renamed old table
<a id="27-fk-follows-renamed-table"></a>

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

## 28. The foreign key points to a table in another database
<a id="28-fk-points-to-other-database"></a>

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

## 29. Composite foreign key: both values exist, but not together
<a id="29-composite-key-pair"></a>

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

## 30. UUID_TO_BIN() was called with a different swap flag
<a id="30-uuid-swap-flag-mismatch"></a>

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
Query OK, 1 row affected (0.00 sec)

+----+------+--------------------------------------+
| id | name | account                              |
+----+------+--------------------------------------+
|  1 | Kim  | 6ccd780c-baba-1026-9564-5b8c656024db |
+----+------+--------------------------------------+
1 row in set (0.00 sec)
```

## 31. The foreign key is on a generated column read from JSON
<a id="31-generated-column-from-json"></a>

The INSERT only lists id and payload, yet the message names store_id. That is a generated column that stores a value taken from the JSON, and store 7 inside the JSON is not in stores.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · The foreign key is on a generated column read from JSON
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stores (id INT PRIMARY KEY, name VARCHAR(20));
INSERT INTO stores VALUES (1, 'Seoul'), (2, 'Busan');
CREATE TABLE events (id INT PRIMARY KEY, payload JSON,
  store_id INT GENERATED ALWAYS AS (payload->>'$.store_id') STORED,
  CONSTRAINT fk_events_store FOREIGN KEY (store_id) REFERENCES stores (id));

-- [2] Reproduce · run as lab_a · expect ERROR 1452
INSERT INTO events (id, payload) VALUES (1, '{"type": "visit", "store_id": 7}');

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, EXTRA, GENERATION_EXPRESSION FROM information_schema.COLUMNS
WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'events' AND COLUMN_NAME = 'store_id';
SELECT JSON_UNQUOTE(JSON_EXTRACT('{"type": "visit", "store_id": 7}', '$.store_id')) AS store_id_in_json;
SELECT * FROM stores;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO events (id, payload) VALUES (1, '{"type": "visit", "store_id": 2}'), (2, '{"type": "login"}');
SELECT id, payload, store_id FROM events;
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`events`, CONSTRAINT `fk_events_store` FOREIGN KEY (`store_id`) REFERENCES `stores` (`id`))
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+----------------------------------+----------+
| id | payload                          | store_id |
+----+----------------------------------+----------+
|  1 | {"type": "visit", "store_id": 2} |        2 |
|  2 | {"type": "login"}                |     NULL |
+----+----------------------------------+----------+
2 rows in set (0.00 sec)
```

## 32. A BEFORE INSERT trigger filled in a parent id that does not exist
<a id="32-before-trigger-sets-parent"></a>

branch_id was given as NULL, which a foreign key should ignore. But a trigger replaced the NULL with 1, and there is no branch 1.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · A BEFORE INSERT trigger filled in a parent id that does not exist
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE branches (id INT PRIMARY KEY, name VARCHAR(20));
INSERT INTO branches VALUES (10, 'Seoul'), (20, 'Busan');
CREATE TABLE sales (id INT PRIMARY KEY, branch_id INT, amount INT, CONSTRAINT fk_sales_branch FOREIGN KEY (branch_id) REFERENCES branches (id));

-- [2] Setup · run as root
CREATE TRIGGER lab_a.trg_sales_branch BEFORE INSERT ON lab_a.sales FOR EACH ROW SET NEW.branch_id = COALESCE(NEW.branch_id, 1);

-- [3] Reproduce · run as lab_a · expect ERROR 1452
INSERT INTO sales (id, branch_id, amount) VALUES (1, NULL, 5000);

-- [4] Check the cause · run as lab_a
SELECT TRIGGER_NAME, ACTION_TIMING, EVENT_MANIPULATION, ACTION_STATEMENT
FROM information_schema.TRIGGERS
WHERE EVENT_OBJECT_SCHEMA = 'lab_a' AND EVENT_OBJECT_TABLE = 'sales';
SELECT * FROM branches;

-- [5] Fix · run as root
DROP TRIGGER lab_a.trg_sales_branch;
CREATE TRIGGER lab_a.trg_sales_branch BEFORE INSERT ON lab_a.sales FOR EACH ROW SET NEW.branch_id = COALESCE(NEW.branch_id, 10);

-- [6] After the fix · run as lab_a · expect no error
INSERT INTO sales (id, branch_id, amount) VALUES (1, NULL, 5000);
SELECT s.id, s.branch_id, b.name FROM sales s JOIN branches b ON b.id = s.branch_id;
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`sales`, CONSTRAINT `fk_sales_branch` FOREIGN KEY (`branch_id`) REFERENCES `branches` (`id`))
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+-----------+-------+
| id | branch_id | name  |
+----+-----------+-------+
|  1 |        10 | Seoul |
+----+-----------+-------+
1 row in set (0.00 sec)
```

## 33. A trigger inserts into the child table
<a id="33-trigger-writes-child"></a>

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

Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+------+----------+------+
| item | staff_id | name |
+------+----------+------+
| Pen  |        7 | Kim  |
+------+----------+------+
1 row in set (0.00 sec)
```

## 34. Parent row inserted in another transaction that rolled back
<a id="34-parent-rolled-back"></a>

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
[A] Query OK, 0 rows affected (0.00 sec)
[B] ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`orders`, CONSTRAINT `fk_orders_customer` FOREIGN KEY (`customer_id`) REFERENCES `customers` (`id`))
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
[A] Query OK, 0 rows affected (0.01 sec)
[B] Query OK, 1 row affected (2.31 sec)
[B] +-----+------+
| id  | name |
+-----+------+
| 100 | Lee  |
+-----+------+
1 row in set (0.00 sec)
```

## 35. Another session deleted the parent between your check and your INSERT
<a id="35-parent-deleted-meanwhile"></a>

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
[A] Query OK, 1 row affected (0.01 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
[B] +----+--------+
| id | name   |
+----+--------+
|  5 | Winter |
+----+--------+
1 row in set (0.00 sec)
[A] Query OK, 0 rows affected (0.01 sec)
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

Query OK, 0 rows affected (0.01 sec)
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
