# MySQL ERROR 1701 (42000): Cannot truncate a table referenced in a foreign key constraint

TRUNCATE was run on a table that another table's foreign key references. The rows do not matter.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1701/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1701/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1701/)

## Causes

1. [TRUNCATE on a parent table that has child rows](#1-truncate-parent-with-children)
2. [The child table is empty and TRUNCATE still fails](#2-truncate-parent-child-empty)
3. [Child first, then parent, to reset test data and IDs](#3-reset-ids-for-test-data)
4. [ON DELETE CASCADE does not make TRUNCATE work](#4-on-delete-cascade-is-ignored)
5. [The table is a child and also a parent](#5-middle-table-of-three)
6. [Another foreign key blocks it after you removed one](#6-several-tables-reference-it)
7. [An archived copy of the child still holds the foreign key](#7-archived-table-still-has-the-key)
8. [The child table is in another database](#8-child-in-another-database)
9. [A batch job empties and reloads a code table](#9-nightly-reload-of-a-code-table)
10. [FOREIGN_KEY_CHECKS = 0 was set in a different connection](#10-checks-turned-off-in-another-connection)
11. [SET GLOBAL does not change sessions that are already open](#11-set-global-does-not-reach-open-sessions)
12. [SET @FOREIGN_KEY_CHECKS creates a user variable](#12-at-sign-makes-it-a-user-variable)
13. [TRUNCATE failed inside a transaction, and ROLLBACK did not bring the rows back](#13-truncate-inside-a-transaction)
14. [A procedure that truncates every table stops at the first parent](#14-procedure-that-empties-every-table)

## 1. TRUNCATE on a parent table that has child rows
<a id="1-truncate-parent-with-children"></a>

orders holds 2 rows that reference customers, so TRUNCATE TABLE customers was refused with the constraint name orders_ibfk_1.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1701 · TRUNCATE on a parent table that has child rows
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(30));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, FOREIGN KEY (customer_id) REFERENCES customers (id));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO orders VALUES (10, 1), (11, 2);

-- [2] Reproduce · run as lab_a · expect ERROR 1701
TRUNCATE TABLE customers;

-- [3] Check the cause · run as lab_a
SELECT TABLE_SCHEMA, TABLE_NAME, CONSTRAINT_NAME, REFERENCED_TABLE_NAME
FROM information_schema.KEY_COLUMN_USAGE
WHERE REFERENCED_TABLE_SCHEMA = 'lab_a' AND REFERENCED_TABLE_NAME = 'customers';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET FOREIGN_KEY_CHECKS = 0;
TRUNCATE TABLE orders;
TRUNCATE TABLE customers;
SET FOREIGN_KEY_CHECKS = 1;
SELECT (SELECT COUNT(*) FROM customers) AS customers, (SELECT COUNT(*) FROM orders) AS orders;
```

Actual error output:

```
ERROR 1701 (42000): Cannot truncate a table referenced in a foreign key constraint (`lab_a`.`orders`, CONSTRAINT `orders_ibfk_1`)
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.02 sec)

Query OK, 0 rows affected (0.02 sec)

Query OK, 0 rows affected (0.00 sec)

+-----------+--------+
| customers | orders |
+-----------+--------+
|         0 |      0 |
+-----------+--------+
1 row in set (0.00 sec)
```

## 2. The child table is empty and TRUNCATE still fails
<a id="2-truncate-parent-child-empty"></a>

SELECT COUNT(*) FROM orders returned 0 just before, and TRUNCATE TABLE customers failed anyway. MySQL looks at the foreign key definition, not at the rows.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1701 · The child table is empty and TRUNCATE still fails
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(30));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, FOREIGN KEY (customer_id) REFERENCES customers (id));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');

-- [2] Reproduce · run as lab_a · expect ERROR 1701
SELECT COUNT(*) FROM orders;
TRUNCATE TABLE customers;

-- [3] Check the cause · run as lab_a
SELECT TABLE_SCHEMA, TABLE_NAME, CONSTRAINT_NAME, REFERENCED_TABLE_NAME
FROM information_schema.KEY_COLUMN_USAGE
WHERE REFERENCED_TABLE_SCHEMA = 'lab_a' AND REFERENCED_TABLE_NAME = 'customers';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
DELETE FROM customers;
SELECT COUNT(*) FROM customers;
```

Actual error output:

```
+----------+
| COUNT(*) |
+----------+
|        0 |
+----------+
1 row in set (0.00 sec)

ERROR 1701 (42000): Cannot truncate a table referenced in a foreign key constraint (`lab_a`.`orders`, CONSTRAINT `orders_ibfk_1`)
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)

+----------+
| COUNT(*) |
+----------+
|        0 |
+----------+
1 row in set (0.00 sec)
```

## 3. Child first, then parent, to reset test data and IDs
<a id="3-reset-ids-for-test-data"></a>

The script used the right order for DELETE: posts first, then users. The first TRUNCATE worked and the second still failed, so the script stopped half way with posts empty and users full.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1701 · Child first, then parent, to reset test data and IDs
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE posts (id INT AUTO_INCREMENT PRIMARY KEY, user_id INT, title VARCHAR(20),
  CONSTRAINT fk_posts_user FOREIGN KEY (user_id) REFERENCES users (id));
INSERT INTO users (name) VALUES ('ann'), ('bob'), ('eve');
INSERT INTO posts (user_id, title) VALUES (1, 'hello'), (3, 'bye');

-- [2] Reproduce · run as lab_a · expect ERROR 1701
TRUNCATE TABLE posts;
TRUNCATE TABLE users;

-- [3] Check the cause · run as lab_a
SELECT TABLE_SCHEMA, TABLE_NAME, CONSTRAINT_NAME, REFERENCED_TABLE_NAME
FROM information_schema.KEY_COLUMN_USAGE
WHERE REFERENCED_TABLE_SCHEMA = 'lab_a' AND REFERENCED_TABLE_NAME = 'users';
SELECT (SELECT COUNT(*) FROM posts) AS posts, (SELECT COUNT(*) FROM users) AS users;

-- [4] Fix · run as lab_a
DELETE FROM users;
ALTER TABLE users AUTO_INCREMENT = 1;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO users (name) VALUES ('test-user');
INSERT INTO posts (user_id, title) VALUES (1, 'first post');
SELECT u.id AS user_id, u.name, p.id AS post_id FROM users u JOIN posts p ON p.user_id = u.id;
```

Actual error output:

```
Query OK, 0 rows affected (0.03 sec)

ERROR 1701 (42000): Cannot truncate a table referenced in a foreign key constraint (`lab_a`.`posts`, CONSTRAINT `fk_posts_user`)
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

Query OK, 1 row affected (0.00 sec)

+---------+-----------+---------+
| user_id | name      | post_id |
+---------+-----------+---------+
|       1 | test-user |       1 |
+---------+-----------+---------+
1 row in set (0.00 sec)
```

## 4. ON DELETE CASCADE does not make TRUNCATE work
<a id="4-on-delete-cascade-is-ignored"></a>

cart_items has ON DELETE CASCADE, so emptying carts looks like it should empty the items as well. TRUNCATE does not delete row by row, so the cascade never runs and the statement is refused.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1701 · ON DELETE CASCADE does not make TRUNCATE work
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE carts (id INT PRIMARY KEY, owner VARCHAR(20));
CREATE TABLE cart_items (id INT PRIMARY KEY, cart_id INT, item VARCHAR(20),
  CONSTRAINT fk_items_cart FOREIGN KEY (cart_id) REFERENCES carts (id) ON DELETE CASCADE);
INSERT INTO carts VALUES (1, 'ann'), (2, 'bob');
INSERT INTO cart_items VALUES (1, 1, 'pen'), (2, 1, 'ink'), (3, 2, 'desk');

-- [2] Reproduce · run as lab_a · expect ERROR 1701
TRUNCATE TABLE carts;

-- [3] Check the cause · run as lab_a
SELECT CONSTRAINT_NAME, TABLE_NAME, REFERENCED_TABLE_NAME, DELETE_RULE
FROM information_schema.REFERENTIAL_CONSTRAINTS WHERE CONSTRAINT_SCHEMA = 'lab_a';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
DELETE FROM carts;
SELECT (SELECT COUNT(*) FROM carts) AS carts, (SELECT COUNT(*) FROM cart_items) AS cart_items;
```

Actual error output:

```
ERROR 1701 (42000): Cannot truncate a table referenced in a foreign key constraint (`lab_a`.`cart_items`, CONSTRAINT `fk_items_cart`)
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)

+-------+------------+
| carts | cart_items |
+-------+------------+
|     0 |          0 |
+-------+------------+
1 row in set (0.00 sec)
```

## 5. The table is a child and also a parent
<a id="5-middle-table-of-three"></a>

orders is the child of customers, so truncating it seems safe. It is also the parent of order_items, and that second relation blocked it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1701 · The table is a child and also a parent
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(30));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, FOREIGN KEY (customer_id) REFERENCES customers (id));
CREATE TABLE order_items (id INT PRIMARY KEY, order_id INT, item VARCHAR(20),
  CONSTRAINT fk_items_order FOREIGN KEY (order_id) REFERENCES orders (id));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO orders VALUES (10, 1), (11, 2);
INSERT INTO order_items VALUES (100, 10, 'pen'), (101, 11, 'ink');

-- [2] Reproduce · run as lab_a · expect ERROR 1701
TRUNCATE TABLE orders;

-- [3] Check the cause · run as lab_a
SELECT TABLE_SCHEMA, TABLE_NAME, CONSTRAINT_NAME, REFERENCED_TABLE_NAME
FROM information_schema.KEY_COLUMN_USAGE
WHERE REFERENCED_TABLE_SCHEMA = 'lab_a';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET FOREIGN_KEY_CHECKS = 0;
TRUNCATE TABLE order_items;
TRUNCATE TABLE orders;
SET FOREIGN_KEY_CHECKS = 1;
SELECT (SELECT COUNT(*) FROM customers) AS customers, (SELECT COUNT(*) FROM orders) AS orders,
  (SELECT COUNT(*) FROM order_items) AS order_items;
```

Actual error output:

```
ERROR 1701 (42000): Cannot truncate a table referenced in a foreign key constraint (`lab_a`.`order_items`, CONSTRAINT `fk_items_order`)
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.03 sec)

Query OK, 0 rows affected (0.03 sec)

Query OK, 0 rows affected (0.00 sec)

+-----------+--------+-------------+
| customers | orders | order_items |
+-----------+--------+-------------+
|         2 |      0 |           0 |
+-----------+--------+-------------+
1 row in set (0.00 sec)
```

## 6. Another foreign key blocks it after you removed one
<a id="6-several-tables-reference-it"></a>

fk_prices_product had already been dropped, yet TRUNCATE TABLE products failed again, now naming fk_reviews_product. The message shows one constraint at a time, so removing them one by one means meeting the error once per child.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1701 · Another foreign key blocks it after you removed one
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE prices (id INT PRIMARY KEY, product_id INT, CONSTRAINT fk_prices_product FOREIGN KEY (product_id) REFERENCES products (id));
CREATE TABLE reviews (id INT PRIMARY KEY, product_id INT, CONSTRAINT fk_reviews_product FOREIGN KEY (product_id) REFERENCES products (id));
CREATE TABLE stock (id INT PRIMARY KEY, product_id INT, CONSTRAINT fk_stock_product FOREIGN KEY (product_id) REFERENCES products (id));
INSERT INTO products VALUES (1, 'Desk');
INSERT INTO prices VALUES (1, 1);
INSERT INTO reviews VALUES (1, 1);
INSERT INTO stock VALUES (1, 1);
ALTER TABLE prices DROP FOREIGN KEY fk_prices_product;

-- [2] Reproduce · run as lab_a · expect ERROR 1701
TRUNCATE TABLE products;

-- [3] Check the cause · run as lab_a
SELECT TABLE_SCHEMA, TABLE_NAME, CONSTRAINT_NAME, REFERENCED_TABLE_NAME
FROM information_schema.KEY_COLUMN_USAGE
WHERE REFERENCED_TABLE_SCHEMA = 'lab_a' AND REFERENCED_TABLE_NAME = 'products';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET FOREIGN_KEY_CHECKS = 0;
TRUNCATE TABLE prices;
TRUNCATE TABLE reviews;
TRUNCATE TABLE stock;
TRUNCATE TABLE products;
SET FOREIGN_KEY_CHECKS = 1;
SELECT (SELECT COUNT(*) FROM products) AS products, (SELECT COUNT(*) FROM prices) AS prices,
  (SELECT COUNT(*) FROM reviews) AS reviews, (SELECT COUNT(*) FROM stock) AS stock;
```

Actual error output:

```
ERROR 1701 (42000): Cannot truncate a table referenced in a foreign key constraint (`lab_a`.`reviews`, CONSTRAINT `fk_reviews_product`)
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.03 sec)

Query OK, 0 rows affected (0.02 sec)

Query OK, 0 rows affected (0.03 sec)

Query OK, 0 rows affected (0.02 sec)

Query OK, 0 rows affected (0.00 sec)

+----------+--------+---------+-------+
| products | prices | reviews | stock |
+----------+--------+---------+-------+
|        0 |      0 |       0 |     0 |
+----------+--------+---------+-------+
1 row in set (0.01 sec)
```

## 7. An archived copy of the child still holds the foreign key
<a id="7-archived-table-still-has-the-key"></a>

orders was rotated: CREATE TABLE orders_new LIKE orders, then RENAME. The foreign key stayed with the old table, now orders_2025, and LIKE did not copy it to the new one. The live orders is not what blocks TRUNCATE.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1701 · An archived copy of the child still holds the foreign key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(30));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, FOREIGN KEY (customer_id) REFERENCES customers (id));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO orders VALUES (10, 1), (11, 2);
CREATE TABLE orders_new LIKE orders;
RENAME TABLE orders TO orders_2025, orders_new TO orders;

-- [2] Reproduce · run as lab_a · expect ERROR 1701
TRUNCATE TABLE customers;

-- [3] Check the cause · run as lab_a
SELECT TABLE_SCHEMA, TABLE_NAME, CONSTRAINT_NAME, REFERENCED_TABLE_NAME
FROM information_schema.KEY_COLUMN_USAGE
WHERE REFERENCED_TABLE_SCHEMA = 'lab_a' AND REFERENCED_TABLE_NAME = 'customers';
SHOW CREATE TABLE orders\G

-- [4] Fix · run as lab_a
ALTER TABLE orders_2025 DROP FOREIGN KEY orders_2025_ibfk_1;

-- [5] After the fix · run as lab_a · expect no error
TRUNCATE TABLE customers;
SELECT (SELECT COUNT(*) FROM customers) AS customers, (SELECT COUNT(*) FROM orders_2025) AS orders_2025;
```

Actual error output:

```
ERROR 1701 (42000): Cannot truncate a table referenced in a foreign key constraint (`lab_a`.`orders_2025`, CONSTRAINT `orders_2025_ibfk_1`)
```

After the fix:

```
Query OK, 0 rows affected (0.03 sec)

+-----------+-------------+
| customers | orders_2025 |
+-----------+-------------+
|         0 |           2 |
+-----------+-------------+
1 row in set (0.00 sec)
```

## 8. The child table is in another database
<a id="8-child-in-another-database"></a>

The message names lab_b.coupons, a table in a different database. When lab_a searched information_schema for tables referencing customers, it got 0, because it has no privileges on lab_b. Only the error message gave the answer.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1701 · The child table is in another database
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(30));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');

-- [2] Setup · run as root
CREATE TABLE lab_b.coupons (id INT PRIMARY KEY, customer_id INT,
  CONSTRAINT fk_coupon_customer FOREIGN KEY (customer_id) REFERENCES lab_a.customers (id));
INSERT INTO lab_b.coupons VALUES (1, 1);

-- [3] Reproduce · run as lab_a · expect ERROR 1701
TRUNCATE TABLE customers;
SELECT COUNT(*) AS visible_to_lab_a FROM information_schema.KEY_COLUMN_USAGE WHERE REFERENCED_TABLE_NAME = 'customers';

-- [4] Check the cause · run as root
SELECT TABLE_SCHEMA, TABLE_NAME, CONSTRAINT_NAME, REFERENCED_TABLE_NAME
FROM information_schema.KEY_COLUMN_USAGE
WHERE REFERENCED_TABLE_SCHEMA = 'lab_a' AND REFERENCED_TABLE_NAME = 'customers';

-- [5] Fix · run as lab_b
DELETE FROM coupons;

-- [6] After the fix · run as lab_a · expect no error
DELETE FROM customers;
SELECT COUNT(*) FROM customers;
```

Actual error output:

```
ERROR 1701 (42000): Cannot truncate a table referenced in a foreign key constraint (`lab_b`.`coupons`, CONSTRAINT `fk_coupon_customer`)
+------------------+
| visible_to_lab_a |
+------------------+
|                0 |
+------------------+
1 row in set (0.00 sec)
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)

+----------+
| COUNT(*) |
+----------+
|        0 |
+----------+
1 row in set (0.00 sec)
```

## 9. A batch job empties and reloads a code table
<a id="9-nightly-reload-of-a-code-table"></a>

grades is reloaded every night from grades_staging with TRUNCATE and INSERT. Since members.grade got a foreign key, the first step fails. Members are in use, so emptying them is not an option.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1701 · A batch job empties and reloads a code table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE grades (code VARCHAR(5) PRIMARY KEY, label VARCHAR(20));
CREATE TABLE members (id INT PRIMARY KEY, grade VARCHAR(5), CONSTRAINT fk_member_grade FOREIGN KEY (grade) REFERENCES grades (code));
INSERT INTO grades VALUES ('G', 'Gold'), ('S', 'Silver'), ('X', 'Unused');
INSERT INTO members VALUES (1, 'G'), (2, 'S');
CREATE TABLE grades_staging (code VARCHAR(5) PRIMARY KEY, label VARCHAR(20));
INSERT INTO grades_staging VALUES ('G', 'Gold+'), ('S', 'Silver'), ('B', 'Bronze');

-- [2] Reproduce · run as lab_a · expect ERROR 1701
TRUNCATE TABLE grades;

-- [3] Check the cause · run as lab_a
SELECT TABLE_SCHEMA, TABLE_NAME, CONSTRAINT_NAME, REFERENCED_TABLE_NAME
FROM information_schema.KEY_COLUMN_USAGE
WHERE REFERENCED_TABLE_SCHEMA = 'lab_a' AND REFERENCED_TABLE_NAME = 'grades';
SELECT grade, COUNT(*) FROM members GROUP BY grade;

-- [4] Fix · run as lab_a
INSERT INTO grades (code, label)
  SELECT code, label FROM grades_staging AS s
  ON DUPLICATE KEY UPDATE label = s.label;
DELETE FROM grades WHERE code NOT IN (SELECT code FROM grades_staging);

-- [5] After the fix · run as lab_a · expect no error
SELECT code, label FROM grades ORDER BY code;
SELECT m.id, g.label FROM members m JOIN grades g ON g.code = m.grade ORDER BY m.id;
```

Actual error output:

```
ERROR 1701 (42000): Cannot truncate a table referenced in a foreign key constraint (`lab_a`.`members`, CONSTRAINT `fk_member_grade`)
```

After the fix:

```
+------+--------+
| code | label  |
+------+--------+
| B    | Bronze |
| G    | Gold+  |
| S    | Silver |
+------+--------+
3 rows in set (0.00 sec)

+----+--------+
| id | label  |
+----+--------+
|  1 | Gold+  |
|  2 | Silver |
+----+--------+
2 rows in set (0.00 sec)
```

## 10. FOREIGN_KEY_CHECKS = 0 was set in a different connection
<a id="10-checks-turned-off-in-another-connection"></a>

Session A turned checks off, session B ran the TRUNCATE. This happens when an application takes a new connection from its pool for each statement, or when two editor tabs use separate connections. In B the value was still 1.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1701 · FOREIGN_KEY_CHECKS = 0 was set in a different connection
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(30));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, FOREIGN KEY (customer_id) REFERENCES customers (id));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO orders VALUES (10, 1), (11, 2);

-- [2] Reproduce · expect ERROR 1701 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
SET FOREIGN_KEY_CHECKS = 0;
SELECT @@foreign_key_checks;
-- Session B · run as lab_a
TRUNCATE TABLE customers;
-- Session B · Check · run as lab_a
SELECT @@foreign_key_checks;

-- [3] After the fix · expect no error · 2 sessions open at the same time (B, A), run in this order
-- Session B · Fix · run as lab_a
SET FOREIGN_KEY_CHECKS = 0;
TRUNCATE TABLE orders;
TRUNCATE TABLE customers;
SET FOREIGN_KEY_CHECKS = 1;
-- Session A · Check · run as lab_a
SELECT (SELECT COUNT(*) FROM customers) AS customers, (SELECT COUNT(*) FROM orders) AS orders;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

+----------------------+
| @@foreign_key_checks |
+----------------------+
|                    0 |
+----------------------+
1 row in set (0.00 sec)
[B] ERROR 1701 (42000): Cannot truncate a table referenced in a foreign key constraint (`lab_a`.`orders`, CONSTRAINT `orders_ibfk_1`)
[B] +----------------------+
| @@foreign_key_checks |
+----------------------+
|                    1 |
+----------------------+
1 row in set (0.00 sec)
```

After the fix:

```
[B] Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.02 sec)

Query OK, 0 rows affected (0.03 sec)

Query OK, 0 rows affected (0.00 sec)
[A] +-----------+--------+
| customers | orders |
+-----------+--------+
|         0 |      0 |
+-----------+--------+
1 row in set (0.00 sec)
```

## 11. SET GLOBAL does not change sessions that are already open
<a id="11-set-global-does-not-reach-open-sessions"></a>

An administrator ran SET GLOBAL foreign_key_checks = 0 while session A was connected. A's TRUNCATE failed all the same: the global value was 0 and A's own value was still 1. A session copies the global value once, when it connects.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1701 · SET GLOBAL does not change sessions that are already open
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(30));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, FOREIGN KEY (customer_id) REFERENCES customers (id));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO orders VALUES (10, 1), (11, 2);

-- [2] Reproduce · expect ERROR 1701 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
SELECT @@global.foreign_key_checks, @@session.foreign_key_checks;
-- Session B · run as root
SET GLOBAL foreign_key_checks = 0;
-- Session A · run as lab_a
TRUNCATE TABLE customers;
-- Session A · Check · run as lab_a
SELECT @@global.foreign_key_checks, @@session.foreign_key_checks;
-- Session B · Check · run as root
SET GLOBAL foreign_key_checks = 1;

-- [3] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · Fix · run as lab_a
SET FOREIGN_KEY_CHECKS = 0;
TRUNCATE TABLE orders;
TRUNCATE TABLE customers;
SET FOREIGN_KEY_CHECKS = 1;
-- Session A · Check · run as lab_a
SELECT (SELECT COUNT(*) FROM customers) AS customers, (SELECT COUNT(*) FROM orders) AS orders;
-- Session B · Check · run as root
SELECT @@global.foreign_key_checks;
```

Actual error output:

```
[A] +-----------------------------+------------------------------+
| @@global.foreign_key_checks | @@session.foreign_key_checks |
+-----------------------------+------------------------------+
|                           1 |                            1 |
+-----------------------------+------------------------------+
1 row in set (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)
[A] ERROR 1701 (42000): Cannot truncate a table referenced in a foreign key constraint (`lab_a`.`orders`, CONSTRAINT `orders_ibfk_1`)
[A] +-----------------------------+------------------------------+
| @@global.foreign_key_checks | @@session.foreign_key_checks |
+-----------------------------+------------------------------+
|                           0 |                            1 |
+-----------------------------+------------------------------+
1 row in set (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.03 sec)

Query OK, 0 rows affected (0.02 sec)

Query OK, 0 rows affected (0.00 sec)
[A] +-----------+--------+
| customers | orders |
+-----------+--------+
|         0 |      0 |
+-----------+--------+
1 row in set (0.00 sec)
[B] +-----------------------------+
| @@global.foreign_key_checks |
+-----------------------------+
|                           1 |
+-----------------------------+
1 row in set (0.00 sec)
```

## 12. SET @FOREIGN_KEY_CHECKS creates a user variable
<a id="12-at-sign-makes-it-a-user-variable"></a>

One @ too many: SET @FOREIGN_KEY_CHECKS = 0 returned Query OK, but it created a user variable with that name. The real setting, @@FOREIGN_KEY_CHECKS, was still 1 and TRUNCATE failed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1701 · SET @FOREIGN_KEY_CHECKS creates a user variable
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(30));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, FOREIGN KEY (customer_id) REFERENCES customers (id));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO orders VALUES (10, 1), (11, 2);

-- [2] Reproduce · run as lab_a · expect ERROR 1701
SET @FOREIGN_KEY_CHECKS = 0;
TRUNCATE TABLE customers;
SELECT @FOREIGN_KEY_CHECKS, @@FOREIGN_KEY_CHECKS;

-- [3] Fix · run as lab_a
SET FOREIGN_KEY_CHECKS = 0;
SELECT @@FOREIGN_KEY_CHECKS;

-- [4] After the fix · run as lab_a · expect no error
SET FOREIGN_KEY_CHECKS = 0;
TRUNCATE TABLE orders;
TRUNCATE TABLE customers;
SET FOREIGN_KEY_CHECKS = 1;
SELECT (SELECT COUNT(*) FROM customers) AS customers, (SELECT COUNT(*) FROM orders) AS orders;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1701 (42000): Cannot truncate a table referenced in a foreign key constraint (`lab_a`.`orders`, CONSTRAINT `orders_ibfk_1`)
+---------------------+----------------------+
| @FOREIGN_KEY_CHECKS | @@FOREIGN_KEY_CHECKS |
+---------------------+----------------------+
|                   0 |                    1 |
+---------------------+----------------------+
1 row in set (0.00 sec)
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.03 sec)

Query OK, 0 rows affected (0.02 sec)

Query OK, 0 rows affected (0.00 sec)

+-----------+--------+
| customers | orders |
+-----------+--------+
|         0 |      0 |
+-----------+--------+
1 row in set (0.00 sec)
```

## 13. TRUNCATE failed inside a transaction, and ROLLBACK did not bring the rows back
<a id="13-truncate-inside-a-transaction"></a>

The plan was safe on paper: START TRANSACTION, delete the orders, truncate the customers, ROLLBACK if anything goes wrong. TRUNCATE did fail, but it had already committed the transaction. ROLLBACK said Query OK and the 2 orders were gone.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1701 · TRUNCATE failed inside a transaction, and ROLLBACK did not bring the rows back
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(30));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, FOREIGN KEY (customer_id) REFERENCES customers (id));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO orders VALUES (10, 1), (11, 2);

-- [2] Reproduce · run as lab_a · expect ERROR 1701
START TRANSACTION;
DELETE FROM orders;
TRUNCATE TABLE customers;
ROLLBACK;

-- [3] Check the cause · run as lab_a
SELECT (SELECT COUNT(*) FROM customers) AS customers, (SELECT COUNT(*) FROM orders) AS orders;

-- [4] Fix · run as lab_a
INSERT INTO orders VALUES (10, 1), (11, 2);

-- [5] After the fix · run as lab_a · expect no error
START TRANSACTION;
DELETE FROM orders;
DELETE FROM customers;
SELECT (SELECT COUNT(*) FROM customers) AS customers, (SELECT COUNT(*) FROM orders) AS orders;
ROLLBACK;
SELECT (SELECT COUNT(*) FROM customers) AS customers, (SELECT COUNT(*) FROM orders) AS orders;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 2 rows affected (0.00 sec)

ERROR 1701 (42000): Cannot truncate a table referenced in a foreign key constraint (`lab_a`.`orders`, CONSTRAINT `orders_ibfk_1`)
Query OK, 0 rows affected (0.00 sec)
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 2 rows affected (0.00 sec)

Query OK, 2 rows affected (0.00 sec)

+-----------+--------+
| customers | orders |
+-----------+--------+
|         0 |      0 |
+-----------+--------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+-----------+--------+
| customers | orders |
+-----------+--------+
|         2 |      2 |
+-----------+--------+
1 row in set (0.00 sec)
```

## 14. A procedure that truncates every table stops at the first parent
<a id="14-procedure-that-empties-every-table"></a>

reset_all_tables loops over the tables in alphabetical order. audit_log was emptied, customers raised ERROR 1701, and the loop ended there with orders untouched.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1701 · A procedure that truncates every table stops at the first parent
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE audit_log (id INT PRIMARY KEY, note VARCHAR(20));
INSERT INTO audit_log VALUES (1, 'login');
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(30));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, FOREIGN KEY (customer_id) REFERENCES customers (id));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO orders VALUES (10, 1), (11, 2);
DELIMITER //
CREATE PROCEDURE reset_all_tables()
BEGIN
  DECLARE done INT DEFAULT 0;
  DECLARE t VARCHAR(64);
  DECLARE cur CURSOR FOR SELECT TABLE_NAME FROM information_schema.TABLES
    WHERE TABLE_SCHEMA = DATABASE() AND TABLE_TYPE = 'BASE TABLE' ORDER BY TABLE_NAME;
  DECLARE CONTINUE HANDLER FOR NOT FOUND SET done = 1;
  OPEN cur;
  read_loop: LOOP
    FETCH cur INTO t;
    IF done THEN LEAVE read_loop; END IF;
    SET @s = CONCAT('TRUNCATE TABLE `', t, '`');
    PREPARE stmt FROM @s;
    EXECUTE stmt;
    DEALLOCATE PREPARE stmt;
  END LOOP;
  CLOSE cur;
END//
DELIMITER ;

-- [2] Reproduce · run as lab_a · expect ERROR 1701
CALL reset_all_tables();

-- [3] Check the cause · run as lab_a
SELECT TABLE_SCHEMA, TABLE_NAME, CONSTRAINT_NAME, REFERENCED_TABLE_NAME
FROM information_schema.KEY_COLUMN_USAGE
WHERE REFERENCED_TABLE_SCHEMA = 'lab_a';
SELECT (SELECT COUNT(*) FROM audit_log) AS audit_log, (SELECT COUNT(*) FROM customers) AS customers,
  (SELECT COUNT(*) FROM orders) AS orders;

-- [4] Fix · run as lab_a
DROP PROCEDURE reset_all_tables;
DELIMITER //
CREATE PROCEDURE reset_all_tables()
BEGIN
  DECLARE done INT DEFAULT 0;
  DECLARE t VARCHAR(64);
  DECLARE cur CURSOR FOR SELECT TABLE_NAME FROM information_schema.TABLES
    WHERE TABLE_SCHEMA = DATABASE() AND TABLE_TYPE = 'BASE TABLE' ORDER BY TABLE_NAME;
  DECLARE CONTINUE HANDLER FOR NOT FOUND SET done = 1;
  DECLARE EXIT HANDLER FOR SQLEXCEPTION BEGIN SET FOREIGN_KEY_CHECKS = 1; RESIGNAL; END;
  SET FOREIGN_KEY_CHECKS = 0;
  OPEN cur;
  read_loop: LOOP
    FETCH cur INTO t;
    IF done THEN LEAVE read_loop; END IF;
    SET @s = CONCAT('TRUNCATE TABLE `', t, '`');
    PREPARE stmt FROM @s;
    EXECUTE stmt;
    DEALLOCATE PREPARE stmt;
  END LOOP;
  CLOSE cur;
  SET FOREIGN_KEY_CHECKS = 1;
END//
DELIMITER ;

-- [5] After the fix · run as lab_a · expect no error
CALL reset_all_tables();
SELECT @@FOREIGN_KEY_CHECKS AS checks, (SELECT COUNT(*) FROM audit_log) AS audit_log,
  (SELECT COUNT(*) FROM customers) AS customers, (SELECT COUNT(*) FROM orders) AS orders;
```

Actual error output:

```
ERROR 1701 (42000): Cannot truncate a table referenced in a foreign key constraint (`lab_a`.`orders`, CONSTRAINT `orders_ibfk_1`)
```

After the fix:

```
Query OK, 0 rows affected (0.07 sec)

+--------+-----------+-----------+--------+
| checks | audit_log | customers | orders |
+--------+-----------+-----------+--------+
|      1 |         0 |         0 |      0 |
+--------+-----------+-----------+--------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1701](https://errorfixlab.96ssg.com/en/mysql-1701/). Outputs are copied from the verification run, not written by hand.
