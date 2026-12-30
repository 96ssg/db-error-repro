# MySQL ERROR 1215 (HY000): Cannot add foreign key constraint

Either the table is TEMPORARY, or an existing child table is waiting for the parent you are creating and the two do not fit.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1215/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1215/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1215/)

## Causes

1. [The child exists already and the parent has a different type](#1-parent-created-last-with-another-type)
2. [A foreign key on a TEMPORARY table](#2-temporary-table-with-a-foreign-key)
3. [The dump adds the primary key in a later ALTER TABLE](#3-dump-adds-the-primary-key-later)
4. [The parent was dropped and recreated with a slightly different type](#4-parent-dropped-and-recreated-as-unsigned)
5. [The parent is created in another character set (latin1 and utf8mb4)](#5-parent-has-another-character-set)
6. [Same character set, different collation](#6-parent-has-another-collation)
7. [The child references a column name the parent does not have](#7-referenced-column-has-another-name)
8. [The parent is restored from a backup with CREATE TABLE … AS SELECT](#8-parent-restored-with-create-as-select)
9. [The composite primary key lists the columns in another order](#9-composite-key-in-another-order)
10. [The new parent uses an id as primary key and the old key lost its UNIQUE](#10-surrogate-id-replaced-the-natural-key)
11. [A forgotten child table in another database](#11-forgotten-child-in-another-database)
12. [ALTER TABLE hits a temporary table with the same name](#12-alter-a-temporary-table)
13. [A temporary copy of a tree table that references itself](#13-temporary-tree-table)

## 1. The child exists already and the parent has a different type
<a id="1-parent-created-last-with-another-type"></a>

orders was created first, with checks off and user_id INT. Creating users with id BIGINT then failed with ERROR 1215. The second attempt, with checks off, said what was wrong: user_id and id in fk_orders_user are incompatible.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1215 · The child exists already and the parent has a different type
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SET FOREIGN_KEY_CHECKS = 0;
CREATE TABLE orders (id INT AUTO_INCREMENT PRIMARY KEY, user_id INT,
  CONSTRAINT fk_orders_user FOREIGN KEY (user_id) REFERENCES users (id));
SET FOREIGN_KEY_CHECKS = 1;

-- [2] Reproduce · run as lab_a · expect ERROR 1215
CREATE TABLE users (id BIGINT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(30));
SET FOREIGN_KEY_CHECKS = 0;
CREATE TABLE users (id BIGINT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(30));

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, constraint_name, referenced_column_name
  FROM information_schema.key_column_usage
 WHERE referenced_table_schema = 'lab_a' AND referenced_table_name = 'users'
 ORDER BY table_name, ordinal_position;
SELECT table_name, column_name, column_type, character_set_name, collation_name
  FROM information_schema.columns
 WHERE table_schema = 'lab_a' AND table_name = 'orders' AND column_name = 'user_id';

-- [4] Fix · run as lab_a
ALTER TABLE orders DROP FOREIGN KEY fk_orders_user, MODIFY user_id BIGINT;

-- [5] After the fix · run as lab_a · expect no error
CREATE TABLE users (id BIGINT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(30));
ALTER TABLE orders ADD CONSTRAINT fk_orders_user FOREIGN KEY (user_id) REFERENCES users (id);
INSERT INTO users (name) VALUES ('Kim');
INSERT INTO orders (user_id) VALUES (1);
SELECT o.id, u.name FROM orders o JOIN users u ON u.id = o.user_id;
```

Actual error output:

```
ERROR 1215 (HY000): Cannot add foreign key constraint
Query OK, 0 rows affected (0.00 sec)

ERROR 3780 (HY000): Referencing column 'user_id' and referenced column 'id' in foreign key constraint 'fk_orders_user' are incompatible.
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

Query OK, 0 rows affected (0.04 sec)
Records: 0  Duplicates: 0  Warnings: 0

Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

+----+------+
| id | name |
+----+------+
|  1 | Kim  |
+----+------+
1 row in set (0.00 sec)
```

## 2. A foreign key on a TEMPORARY table
<a id="2-temporary-table-with-a-foreign-key"></a>

cart_work references products (id), a normal primary key of the same type. Nothing is wrong with the parent. The word TEMPORARY is the cause: MySQL does not put foreign keys on temporary tables.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1215 · A foreign key on a TEMPORARY table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, name VARCHAR(30));
INSERT INTO products VALUES (1, 'Desk'), (2, 'Chair');

-- [2] Reproduce · run as lab_a · expect ERROR 1215
CREATE TEMPORARY TABLE cart_work (product_id INT, qty INT,
  FOREIGN KEY (product_id) REFERENCES products (id));

-- [3] Check the cause · run as lab_a
SHOW CREATE TABLE products\G

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TEMPORARY TABLE cart_work (product_id INT, qty INT, KEY (product_id));
INSERT INTO cart_work VALUES (1, 3), (9, 1);
SELECT w.product_id, w.qty FROM cart_work w LEFT JOIN products p ON p.id = w.product_id WHERE p.id IS NULL;
```

Actual error output:

```
ERROR 1215 (HY000): Cannot add foreign key constraint
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+------------+------+
| product_id | qty  |
+------------+------+
|          9 |    1 |
+------------+------+
1 row in set (0.00 sec)
```

## 3. The dump adds the primary key in a later ALTER TABLE
<a id="3-dump-adds-the-primary-key-later"></a>

Some dumps create the table first and add keys at the end of the file. Here invoice was already waiting for customer (id), so CREATE TABLE customer without a key failed, and the ALTER TABLE after it reported ERROR 1146 because the table was never created.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1215 · The dump adds the primary key in a later ALTER TABLE
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SET FOREIGN_KEY_CHECKS = 0;
CREATE TABLE invoice (id INT PRIMARY KEY, customer_id INT,
  CONSTRAINT fk_invoice_customer FOREIGN KEY (customer_id) REFERENCES customer (id));
SET FOREIGN_KEY_CHECKS = 1;

-- [2] Reproduce · run as lab_a · expect ERROR 1215
CREATE TABLE customer (id INT NOT NULL, name VARCHAR(30));
ALTER TABLE customer ADD PRIMARY KEY (id);

-- [3] Check the cause · run as lab_a
SHOW TABLES;
SELECT table_name, column_name, constraint_name, referenced_column_name
  FROM information_schema.key_column_usage
 WHERE referenced_table_schema = 'lab_a' AND referenced_table_name = 'customer'
 ORDER BY table_name, ordinal_position;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE customer (id INT NOT NULL, name VARCHAR(30), PRIMARY KEY (id));
INSERT INTO customer VALUES (7, 'Lee');
INSERT INTO invoice VALUES (1, 7);
SELECT i.id, c.name FROM invoice i JOIN customer c ON c.id = i.customer_id;
```

Actual error output:

```
ERROR 1215 (HY000): Cannot add foreign key constraint
ERROR 1146 (42S02): Table 'lab_a.customer' doesn't exist
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

+----+------+
| id | name |
+----+------+
|  1 | Lee  |
+----+------+
1 row in set (0.00 sec)
```

## 4. The parent was dropped and recreated with a slightly different type
<a id="4-parent-dropped-and-recreated-as-unsigned"></a>

member was dropped with checks off. Its child login_log stayed, and so did fk_log_member. The new member has id INT UNSIGNED, while member_id is a signed INT, and that is enough for ERROR 1215.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1215 · The parent was dropped and recreated with a slightly different type
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE member (id INT PRIMARY KEY, email VARCHAR(50));
CREATE TABLE login_log (id INT PRIMARY KEY, member_id INT,
  CONSTRAINT fk_log_member FOREIGN KEY (member_id) REFERENCES member (id));
SET FOREIGN_KEY_CHECKS = 0;
DROP TABLE member;
SET FOREIGN_KEY_CHECKS = 1;

-- [2] Reproduce · run as lab_a · expect ERROR 1215
CREATE TABLE member (id INT UNSIGNED PRIMARY KEY, email VARCHAR(50));

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, constraint_name, referenced_column_name
  FROM information_schema.key_column_usage
 WHERE referenced_table_schema = 'lab_a' AND referenced_table_name = 'member'
 ORDER BY table_name, ordinal_position;
SELECT table_name, column_name, column_type, character_set_name, collation_name
  FROM information_schema.columns
 WHERE table_schema = 'lab_a' AND table_name = 'login_log' AND column_name = 'member_id';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE member (id INT PRIMARY KEY, email VARCHAR(50));
INSERT INTO member VALUES (1, 'kim@example.com');
INSERT INTO login_log VALUES (10, 1);
SELECT l.id, m.email FROM login_log l JOIN member m ON m.id = l.member_id;
```

Actual error output:

```
ERROR 1215 (HY000): Cannot add foreign key constraint
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

+----+-----------------+
| id | email           |
+----+-----------------+
| 10 | kim@example.com |
+----+-----------------+
1 row in set (0.00 sec)
```

## 5. The parent is created in another character set (latin1 and utf8mb4)
<a id="5-parent-has-another-character-set"></a>

Both columns are CHAR(2), but city is utf8mb4 and the script for country ends in DEFAULT CHARSET = latin1. Text columns in a foreign key must have the same character set.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1215 · The parent is created in another character set (latin1 and utf8mb4)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SET FOREIGN_KEY_CHECKS = 0;
CREATE TABLE city (id INT PRIMARY KEY, country_code CHAR(2),
  CONSTRAINT fk_city_country FOREIGN KEY (country_code) REFERENCES country (code)) DEFAULT CHARSET = utf8mb4;
SET FOREIGN_KEY_CHECKS = 1;

-- [2] Reproduce · run as lab_a · expect ERROR 1215
CREATE TABLE country (code CHAR(2) PRIMARY KEY, name VARCHAR(30)) DEFAULT CHARSET = latin1;

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, constraint_name, referenced_column_name
  FROM information_schema.key_column_usage
 WHERE referenced_table_schema = 'lab_a' AND referenced_table_name = 'country'
 ORDER BY table_name, ordinal_position;
SELECT table_name, column_name, column_type, character_set_name, collation_name
  FROM information_schema.columns
 WHERE table_schema = 'lab_a' AND table_name = 'city' AND column_name = 'country_code';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE country (code CHAR(2) PRIMARY KEY, name VARCHAR(30)) DEFAULT CHARSET = utf8mb4;
INSERT INTO country VALUES ('KR', 'Korea');
INSERT INTO city VALUES (1, 'KR');
SELECT c.id, n.name FROM city c JOIN country n ON n.code = c.country_code;
```

Actual error output:

```
ERROR 1215 (HY000): Cannot add foreign key constraint
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.01 sec)

+----+-------+
| id | name  |
+----+-------+
|  1 | Korea |
+----+-------+
1 row in set (0.00 sec)
```

## 6. Same character set, different collation
<a id="6-parent-has-another-collation"></a>

The parent script has no charset at all. price.sku was created as utf8mb4_unicode_ci, and item takes the database default, utf8mb4_0900_ai_ci. Both are utf8mb4, but the collations differ, and that is enough.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1215 · Same character set, different collation
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SET FOREIGN_KEY_CHECKS = 0;
CREATE TABLE price (id INT PRIMARY KEY, sku VARCHAR(20) COLLATE utf8mb4_unicode_ci,
  CONSTRAINT fk_price_item FOREIGN KEY (sku) REFERENCES item (sku));
SET FOREIGN_KEY_CHECKS = 1;

-- [2] Reproduce · run as lab_a · expect ERROR 1215
CREATE TABLE item (sku VARCHAR(20) PRIMARY KEY, name VARCHAR(30));

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, column_type, character_set_name, collation_name
  FROM information_schema.columns
 WHERE table_schema = 'lab_a' AND table_name = 'price' AND column_name = 'sku';
SELECT default_character_set_name, default_collation_name FROM information_schema.schemata WHERE schema_name = 'lab_a';

-- [4] Fix · run as lab_a
ALTER TABLE price DROP FOREIGN KEY fk_price_item, MODIFY sku VARCHAR(20) COLLATE utf8mb4_0900_ai_ci;

-- [5] After the fix · run as lab_a · expect no error
CREATE TABLE item (sku VARCHAR(20) PRIMARY KEY, name VARCHAR(30));
ALTER TABLE price ADD CONSTRAINT fk_price_item FOREIGN KEY (sku) REFERENCES item (sku);
SHOW CREATE TABLE price\G
```

Actual error output:

```
ERROR 1215 (HY000): Cannot add foreign key constraint
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

Query OK, 0 rows affected (0.04 sec)
Records: 0  Duplicates: 0  Warnings: 0

*************************** 1. row ***************************
       Table: price
Create Table: CREATE TABLE `price` (
  `id` int NOT NULL,
  `sku` varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `fk_price_item` (`sku`),
  CONSTRAINT `fk_price_item` FOREIGN KEY (`sku`) REFERENCES `item` (`sku`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci
1 row in set (0.00 sec)
```

## 7. The child references a column name the parent does not have
<a id="7-referenced-column-has-another-name"></a>

post refers to author (id), but the key of author is called author_id. The first attempt gave ERROR 1215 only. With checks off, the message was Missing column 'id' for constraint 'fk_post_author' in the referenced table 'author'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1215 · The child references a column name the parent does not have
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SET FOREIGN_KEY_CHECKS = 0;
CREATE TABLE post (id INT PRIMARY KEY, author_id INT,
  CONSTRAINT fk_post_author FOREIGN KEY (author_id) REFERENCES author (id));
SET FOREIGN_KEY_CHECKS = 1;

-- [2] Reproduce · run as lab_a · expect ERROR 1215
CREATE TABLE author (author_id INT PRIMARY KEY, name VARCHAR(30));
SET FOREIGN_KEY_CHECKS = 0;
CREATE TABLE author (author_id INT PRIMARY KEY, name VARCHAR(30));

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, constraint_name, referenced_column_name
  FROM information_schema.key_column_usage
 WHERE referenced_table_schema = 'lab_a' AND referenced_table_name = 'author'
 ORDER BY table_name, ordinal_position;

-- [4] Fix · run as lab_a
ALTER TABLE post DROP FOREIGN KEY fk_post_author;

-- [5] After the fix · run as lab_a · expect no error
CREATE TABLE author (author_id INT PRIMARY KEY, name VARCHAR(30));
ALTER TABLE post ADD CONSTRAINT fk_post_author FOREIGN KEY (author_id) REFERENCES author (author_id);
INSERT INTO author VALUES (1, 'Han');
INSERT INTO post VALUES (1, 1);
```

Actual error output:

```
ERROR 1215 (HY000): Cannot add foreign key constraint
Query OK, 0 rows affected (0.00 sec)

ERROR 3734 (HY000): Failed to add the foreign key constraint. Missing column 'id' for constraint 'fk_post_author' in the referenced table 'author'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

Query OK, 0 rows affected (0.04 sec)
Records: 0  Duplicates: 0  Warnings: 0

Query OK, 1 row affected (0.01 sec)

Query OK, 1 row affected (0.00 sec)
```

## 8. The parent is restored from a backup with CREATE TABLE … AS SELECT
<a id="8-parent-restored-with-create-as-select"></a>

branch was backed up with CREATE TABLE … AS SELECT, dropped, and restored the same way. That copies rows but not keys, and fk_sale_branch needs a key on branch.id.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1215 · The parent is restored from a backup with CREATE TABLE … AS SELECT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE branch (id INT PRIMARY KEY, city VARCHAR(20));
INSERT INTO branch VALUES (1, 'Seoul'), (2, 'Osaka');
CREATE TABLE sale (id INT PRIMARY KEY, branch_id INT,
  CONSTRAINT fk_sale_branch FOREIGN KEY (branch_id) REFERENCES branch (id));
INSERT INTO sale VALUES (1, 2);
CREATE TABLE branch_bak AS SELECT * FROM branch;
SET FOREIGN_KEY_CHECKS = 0;
DROP TABLE branch;
SET FOREIGN_KEY_CHECKS = 1;

-- [2] Reproduce · run as lab_a · expect ERROR 1215
CREATE TABLE branch AS SELECT * FROM branch_bak;

-- [3] Check the cause · run as lab_a
SELECT table_name, index_name, column_name FROM information_schema.statistics
 WHERE table_schema = 'lab_a' AND table_name IN ('sale', 'branch_bak');
SELECT table_name, column_name, constraint_name, referenced_column_name
  FROM information_schema.key_column_usage
 WHERE referenced_table_schema = 'lab_a' AND referenced_table_name = 'branch'
 ORDER BY table_name, ordinal_position;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE branch (PRIMARY KEY (id)) AS SELECT * FROM branch_bak;
SELECT s.id, b.city FROM sale s JOIN branch b ON b.id = s.branch_id;
```

Actual error output:

```
ERROR 1215 (HY000): Cannot add foreign key constraint
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+-------+
| id | city  |
+----+-------+
|  1 | Osaka |
+----+-------+
1 row in set (0.00 sec)
```

## 9. The composite primary key lists the columns in another order
<a id="9-composite-key-in-another-order"></a>

shipment references (order_id, line_no). The new parent has PRIMARY KEY (line_no, order_id): same columns, other order. With checks off, the same statement returned ERROR 6125, Missing unique key.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1215 · The composite primary key lists the columns in another order
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SET FOREIGN_KEY_CHECKS = 0;
CREATE TABLE shipment (id INT PRIMARY KEY, order_id INT, line_no INT,
  CONSTRAINT fk_ship_line FOREIGN KEY (order_id, line_no) REFERENCES order_line (order_id, line_no));
SET FOREIGN_KEY_CHECKS = 1;

-- [2] Reproduce · run as lab_a · expect ERROR 1215
CREATE TABLE order_line (line_no INT, order_id INT, item VARCHAR(20), PRIMARY KEY (line_no, order_id));
SET FOREIGN_KEY_CHECKS = 0;
CREATE TABLE order_line (line_no INT, order_id INT, item VARCHAR(20), PRIMARY KEY (line_no, order_id));

-- [3] Check the cause · run as lab_a
SELECT constraint_name, ordinal_position, column_name, referenced_column_name
  FROM information_schema.key_column_usage
 WHERE table_schema = 'lab_a' AND constraint_name = 'fk_ship_line' ORDER BY ordinal_position;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE order_line (line_no INT, order_id INT, item VARCHAR(20), PRIMARY KEY (order_id, line_no));
INSERT INTO order_line VALUES (1, 500, 'pen');
INSERT INTO shipment VALUES (1, 500, 1);
SELECT s.id, l.item FROM shipment s JOIN order_line l ON l.order_id = s.order_id AND l.line_no = s.line_no;
```

Actual error output:

```
ERROR 1215 (HY000): Cannot add foreign key constraint
Query OK, 0 rows affected (0.00 sec)

ERROR 6125 (HY000): Failed to add the foreign key constraint. Missing unique key for constraint 'fk_ship_line' in the referenced table 'order_line'
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

+----+------+
| id | item |
+----+------+
|  1 | pen  |
+----+------+
1 row in set (0.00 sec)
```

## 10. The new parent uses an id as primary key and the old key lost its UNIQUE
<a id="10-surrogate-id-replaced-the-natural-key"></a>

stock refers to goods (sku). In the redesigned goods, id is the primary key and sku is just a NOT NULL column.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1215 · The new parent uses an id as primary key and the old key lost its UNIQUE
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SET FOREIGN_KEY_CHECKS = 0;
CREATE TABLE stock (id INT PRIMARY KEY, sku VARCHAR(20), qty INT,
  CONSTRAINT fk_stock_sku FOREIGN KEY (sku) REFERENCES goods (sku));
SET FOREIGN_KEY_CHECKS = 1;

-- [2] Reproduce · run as lab_a · expect ERROR 1215
CREATE TABLE goods (id INT AUTO_INCREMENT PRIMARY KEY, sku VARCHAR(20) NOT NULL, name VARCHAR(30));

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, constraint_name, referenced_column_name
  FROM information_schema.key_column_usage
 WHERE referenced_table_schema = 'lab_a' AND referenced_table_name = 'goods'
 ORDER BY table_name, ordinal_position;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE goods (id INT AUTO_INCREMENT PRIMARY KEY, sku VARCHAR(20) NOT NULL, name VARCHAR(30), UNIQUE KEY uk_goods_sku (sku));
INSERT INTO goods (sku, name) VALUES ('A-100', 'Desk');
INSERT INTO stock VALUES (1, 'A-100', 5);
SELECT s.qty, g.name FROM stock s JOIN goods g ON g.sku = s.sku;
```

Actual error output:

```
ERROR 1215 (HY000): Cannot add foreign key constraint
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

+------+------+
| qty  | name |
+------+------+
|    5 | Desk |
+------+------+
1 row in set (0.01 sec)
```

## 11. A forgotten child table in another database
<a id="11-forgotten-child-in-another-database"></a>

lab_a has no tables at all, and CREATE TABLE coupon still fails. The child is old_test.coupon_use, left over from an old test, with an INT column pointing at lab_a.coupon.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1215 · A forgotten child table in another database
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE old_test;
SET FOREIGN_KEY_CHECKS = 0;
CREATE TABLE old_test.coupon_use (id INT PRIMARY KEY, coupon_id INT,
  CONSTRAINT fk_use_coupon FOREIGN KEY (coupon_id) REFERENCES lab_a.coupon (id));

-- [2] Reproduce · run as lab_a · expect ERROR 1215
SHOW TABLES;
CREATE TABLE coupon (id BIGINT PRIMARY KEY, title VARCHAR(30));

-- [3] Check the cause · run as root
SELECT table_schema, table_name, column_name, constraint_name
  FROM information_schema.key_column_usage
 WHERE referenced_table_schema = 'lab_a' AND referenced_table_name = 'coupon';
SELECT COUNT(*) AS rows_in_child FROM old_test.coupon_use;

-- [4] Fix · run as root
DROP TABLE old_test.coupon_use;

-- [5] After the fix · run as lab_a · expect no error
SHOW TABLES;
CREATE TABLE coupon (id BIGINT PRIMARY KEY, title VARCHAR(30));
```

Actual error output:

```
Empty set (0.00 sec)

ERROR 1215 (HY000): Cannot add foreign key constraint
```

After the fix:

```
Empty set (0.00 sec)

Query OK, 0 rows affected (0.01 sec)
```

## 12. ALTER TABLE hits a temporary table with the same name
<a id="12-alter-a-temporary-table"></a>

The foreign key was meant for the real payment table. In this session a temporary table named payment hides it, so the ALTER went to the temporary one.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1215 · ALTER TABLE hits a temporary table with the same name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE account (id INT PRIMARY KEY, name VARCHAR(30));
CREATE TABLE payment (id INT PRIMARY KEY, account_id INT);
INSERT INTO account VALUES (1, 'Main');
INSERT INTO payment VALUES (10, 1);

-- [2] Reproduce · run as lab_a · expect ERROR 1215
CREATE TEMPORARY TABLE payment (id INT PRIMARY KEY, account_id INT);
ALTER TABLE payment ADD CONSTRAINT fk_pay_account FOREIGN KEY (account_id) REFERENCES account (id);

-- [3] Check the cause · run as lab_a
CREATE TEMPORARY TABLE payment (id INT PRIMARY KEY, account_id INT);
SHOW CREATE TABLE payment\G
SELECT table_name, table_type FROM information_schema.tables WHERE table_schema = 'lab_a' ORDER BY table_name;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TEMPORARY TABLE payment (id INT PRIMARY KEY, account_id INT);
DROP TEMPORARY TABLE payment;
ALTER TABLE payment ADD CONSTRAINT fk_pay_account FOREIGN KEY (account_id) REFERENCES account (id);
SHOW CREATE TABLE payment\G
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1215 (HY000): Cannot add foreign key constraint
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.04 sec)
Records: 1  Duplicates: 0  Warnings: 0

*************************** 1. row ***************************
       Table: payment
Create Table: CREATE TABLE `payment` (
  `id` int NOT NULL,
  `account_id` int DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `fk_pay_account` (`account_id`),
  CONSTRAINT `fk_pay_account` FOREIGN KEY (`account_id`) REFERENCES `account` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci
1 row in set (0.00 sec)
```

## 13. A temporary copy of a tree table that references itself
<a id="13-temporary-tree-table"></a>

The CREATE statement of category was reused for a temporary table, including the foreign key to its own id. Referencing itself makes no difference; it is still a temporary table.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1215 · A temporary copy of a tree table that references itself
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE category (id INT PRIMARY KEY, parent_id INT, name VARCHAR(20),
  CONSTRAINT fk_category_parent FOREIGN KEY (parent_id) REFERENCES category (id));
INSERT INTO category VALUES (1, NULL, 'Office'), (2, 1, 'Desk');

-- [2] Reproduce · run as lab_a · expect ERROR 1215
CREATE TEMPORARY TABLE category_work (id INT PRIMARY KEY, parent_id INT, name VARCHAR(20),
  FOREIGN KEY (parent_id) REFERENCES category_work (id));

-- [3] Check the cause · run as lab_a
SELECT constraint_name, table_name, referenced_table_name FROM information_schema.referential_constraints
 WHERE constraint_schema = 'lab_a';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TEMPORARY TABLE category_work LIKE category;
INSERT INTO category_work SELECT * FROM category;
SHOW CREATE TABLE category_work\G
```

Actual error output:

```
ERROR 1215 (HY000): Cannot add foreign key constraint
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

*************************** 1. row ***************************
       Table: category_work
Create Table: CREATE TEMPORARY TABLE `category_work` (
  `id` int NOT NULL,
  `parent_id` int DEFAULT NULL,
  `name` varchar(20) DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `fk_category_parent` (`parent_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1215](https://errorfixlab.96ssg.com/en/mysql-1215/). Outputs are copied from the verification run, not written by hand.
