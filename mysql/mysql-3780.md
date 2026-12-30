# MySQL ERROR 3780 (HY000): Referencing column and referenced column in foreign key constraint are incompatible

The two columns joined by the foreign key differ in type, signedness, character set or collation.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-3780/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-3780/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-3780/)

## Causes

1. [INT child column referencing a BIGINT primary key](#1-int-vs-bigint)
2. [Signed INT referencing an INT UNSIGNED primary key](#2-unsigned-mismatch)
3. [latin1 parent table, utf8mb4 child table](#3-charset-mismatch)
4. [Both sides are utf8mb4, but the collations differ](#4-old-table-keeps-general-ci)
5. [Changing a referenced INT id to BIGINT](#5-widening-an-id-that-is-referenced)
6. [CONVERT TO CHARACTER SET on one of two linked tables](#6-converting-one-table-to-utf8mb4)
7. [The parent id was declared as SERIAL](#7-serial-is-bigint-unsigned)
8. [parent_id is smaller than id in the same table](#8-tree-table-parent-id)
9. [Numeric ids kept in a VARCHAR column](#9-number-stored-as-varchar)
10. [UUID stored as BINARY(16) on one side and CHAR(36) on the other](#10-uuid-as-text-and-as-binary)
11. [One column of a composite key differs](#11-one-column-of-a-composite-key)
12. [Composite foreign key written in a different column order](#12-composite-columns-paired-wrong)
13. [The collation is set on the column, not on the table](#13-only-the-column-has-another-collation)
14. [CREATE TABLE ... AS SELECT changed the type](#14-table-made-by-create-table-as-select)

## 1. INT child column referencing a BIGINT primary key
<a id="1-int-vs-bigint"></a>

customers.id is BIGINT AUTO_INCREMENT, but orders.customer_id was created as INT, so fk_orders_customer could not be added.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3780 · INT child column referencing a BIGINT primary key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id BIGINT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT);

-- [2] Reproduce · run as lab_a · expect ERROR 3780
ALTER TABLE orders ADD CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id);

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, column_type FROM information_schema.columns WHERE table_schema = 'lab_a' AND ((table_name = 'customers' AND column_name = 'id') OR (table_name = 'orders' AND column_name = 'customer_id'));

-- [4] Fix · run as lab_a
ALTER TABLE orders MODIFY customer_id BIGINT;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE orders ADD CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id);
```

Actual error output:

```
ERROR 3780 (HY000): Referencing column 'customer_id' and referenced column 'id' in foreign key constraint 'fk_orders_customer' are incompatible.
```

After the fix:

```
Query OK, 0 rows affected (0.04 sec)
Records: 0  Duplicates: 0  Warnings: 0
```

## 2. Signed INT referencing an INT UNSIGNED primary key
<a id="2-unsigned-mismatch"></a>

categories.id is INT UNSIGNED, while the new products.category_id was written as plain INT. Both take 4 bytes, but a signed column is not accepted against an unsigned one.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3780 · Signed INT referencing an INT UNSIGNED primary key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE categories (id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY, name VARCHAR(50));

-- [2] Reproduce · run as lab_a · expect ERROR 3780
CREATE TABLE products (id INT PRIMARY KEY, category_id INT, FOREIGN KEY (category_id) REFERENCES categories (id));

-- [3] Check the cause · run as lab_a
SELECT column_name, column_type FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'categories' AND column_name = 'id';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE products (id INT PRIMARY KEY, category_id INT UNSIGNED, FOREIGN KEY (category_id) REFERENCES categories (id));
```

Actual error output:

```
ERROR 3780 (HY000): Referencing column 'category_id' and referenced column 'id' in foreign key constraint 'products_ibfk_1' are incompatible.
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)
```

## 3. latin1 parent table, utf8mb4 child table
<a id="3-charset-mismatch"></a>

depts was created with DEFAULT CHARSET = latin1, as in an old database. emps took the database default utf8mb4. Both columns are VARCHAR(10), yet the key is rejected.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3780 · latin1 parent table, utf8mb4 child table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE depts (code VARCHAR(10) PRIMARY KEY, name VARCHAR(50)) DEFAULT CHARSET = latin1;

-- [2] Reproduce · run as lab_a · expect ERROR 3780
CREATE TABLE emps (id INT PRIMARY KEY, dept_code VARCHAR(10), FOREIGN KEY (dept_code) REFERENCES depts (code));

-- [3] Check the cause · run as lab_a
SELECT table_name, character_set_name, collation_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'depts' AND column_name = 'code';
SELECT @@character_set_database, @@collation_database;

-- [4] Fix · run as lab_a
ALTER TABLE depts CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;

-- [5] After the fix · run as lab_a · expect no error
CREATE TABLE emps (id INT PRIMARY KEY, dept_code VARCHAR(10), FOREIGN KEY (dept_code) REFERENCES depts (code));
```

Actual error output:

```
ERROR 3780 (HY000): Referencing column 'dept_code' and referenced column 'code' in foreign key constraint 'emps_ibfk_1' are incompatible.
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)
```

## 4. Both sides are utf8mb4, but the collations differ
<a id="4-old-table-keeps-general-ci"></a>

countries still has utf8mb4_general_ci, which was the default collation for utf8mb4 in MySQL 5.7. offices was created on 8.4 and got utf8mb4_0900_ai_ci. The character set is the same, so this one is easy to overlook.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3780 · Both sides are utf8mb4, but the collations differ
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE countries (code CHAR(2) PRIMARY KEY, name VARCHAR(50)) DEFAULT CHARSET = utf8mb4 COLLATE = utf8mb4_general_ci;
INSERT INTO countries VALUES ('KR', 'Korea'), ('JP', 'Japan');

-- [2] Reproduce · run as lab_a · expect ERROR 3780
CREATE TABLE offices (id INT PRIMARY KEY, country_code CHAR(2),
  FOREIGN KEY (country_code) REFERENCES countries (code));

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, character_set_name, collation_name FROM information_schema.columns
 WHERE table_schema = 'lab_a' AND table_name = 'countries' AND column_name = 'code';
SELECT @@collation_database;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE offices (id INT PRIMARY KEY, country_code CHAR(2) COLLATE utf8mb4_general_ci,
  FOREIGN KEY (country_code) REFERENCES countries (code));
```

Actual error output:

```
ERROR 3780 (HY000): Referencing column 'country_code' and referenced column 'code' in foreign key constraint 'offices_ibfk_1' are incompatible.
```

After the fix:

```
Query OK, 0 rows affected (0.03 sec)
```

## 5. Changing a referenced INT id to BIGINT
<a id="5-widening-an-id-that-is-referenced"></a>

members.id was running out of room, so it was changed to BIGINT. logins.member_id still references it as INT, and the ALTER failed. foreign_key_checks = 0 was already set and did not help.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3780 · Changing a referenced INT id to BIGINT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE logins (id INT AUTO_INCREMENT PRIMARY KEY, member_id INT NOT NULL,
  CONSTRAINT fk_logins_member FOREIGN KEY (member_id) REFERENCES members (id));
INSERT INTO members (name) VALUES ('kim'), ('lee');
INSERT INTO logins (member_id) VALUES (1), (2), (2);

-- [2] Reproduce · run as lab_a · expect ERROR 3780
SET foreign_key_checks = 0;
ALTER TABLE members MODIFY id BIGINT NOT NULL AUTO_INCREMENT;

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, constraint_name FROM information_schema.key_column_usage
 WHERE referenced_table_schema = 'lab_a' AND referenced_table_name = 'members' AND referenced_column_name = 'id';

-- [4] Fix · run as lab_a
ALTER TABLE logins DROP FOREIGN KEY fk_logins_member;
ALTER TABLE logins MODIFY member_id BIGINT NOT NULL;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE members MODIFY id BIGINT NOT NULL AUTO_INCREMENT;
ALTER TABLE logins ADD CONSTRAINT fk_logins_member FOREIGN KEY (member_id) REFERENCES members (id);
SELECT table_name, column_name, column_type FROM information_schema.columns
 WHERE table_schema = 'lab_a' AND (table_name, column_name) IN (('members', 'id'), ('logins', 'member_id'));
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 3780 (HY000): Referencing column 'member_id' and referenced column 'id' in foreign key constraint 'fk_logins_member' are incompatible.
```

After the fix:

```
Query OK, 2 rows affected (0.03 sec)
Records: 2  Duplicates: 0  Warnings: 0

Query OK, 3 rows affected (0.04 sec)
Records: 3  Duplicates: 0  Warnings: 0

+------------+-------------+-------------+
| TABLE_NAME | COLUMN_NAME | COLUMN_TYPE |
+------------+-------------+-------------+
| logins     | member_id   | bigint      |
| members    | id          | bigint      |
+------------+-------------+-------------+
2 rows in set (0.00 sec)
```

## 6. CONVERT TO CHARACTER SET on one of two linked tables
<a id="6-converting-one-table-to-utf8mb4"></a>

brands and items were both utf8mb3 with a working foreign key. Converting only items to utf8mb4 would leave the pair different, so MySQL refused.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3780 · CONVERT TO CHARACTER SET on one of two linked tables
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE brands (code VARCHAR(10) PRIMARY KEY, name VARCHAR(30)) DEFAULT CHARSET = utf8mb3;
CREATE TABLE items (id INT PRIMARY KEY, brand_code VARCHAR(10),
  CONSTRAINT fk_items_brand FOREIGN KEY (brand_code) REFERENCES brands (code)) DEFAULT CHARSET = utf8mb3;
INSERT INTO brands VALUES ('ACME', 'Acme');
INSERT INTO items VALUES (1, 'ACME');

-- [2] Reproduce · run as lab_a · expect ERROR 3780
ALTER TABLE items CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;

-- [3] Check the cause · run as lab_a
SELECT k.table_name, k.column_name, c.character_set_name, k.referenced_table_name, p.character_set_name AS parent_charset
  FROM information_schema.key_column_usage k
  JOIN information_schema.columns c ON c.table_schema = k.table_schema AND c.table_name = k.table_name AND c.column_name = k.column_name
  JOIN information_schema.columns p ON p.table_schema = k.referenced_table_schema AND p.table_name = k.referenced_table_name AND p.column_name = k.referenced_column_name
 WHERE k.table_schema = 'lab_a' AND k.constraint_name = 'fk_items_brand';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET foreign_key_checks = 0;
ALTER TABLE brands CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
ALTER TABLE items CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
SET foreign_key_checks = 1;
SHOW CREATE TABLE items\G
```

Actual error output:

```
ERROR 3780 (HY000): Referencing column 'brand_code' and referenced column 'code' in foreign key constraint 'fk_items_brand' are incompatible.
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.04 sec)
Records: 1  Duplicates: 0  Warnings: 0

Query OK, 1 row affected (0.04 sec)
Records: 1  Duplicates: 0  Warnings: 0

Query OK, 0 rows affected (0.00 sec)

*************************** 1. row ***************************
       Table: items
Create Table: CREATE TABLE `items` (
  `id` int NOT NULL,
  `brand_code` varchar(10) DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `fk_items_brand` (`brand_code`),
  CONSTRAINT `fk_items_brand` FOREIGN KEY (`brand_code`) REFERENCES `brands` (`code`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci
1 row in set (0.00 sec)
```

## 7. The parent id was declared as SERIAL
<a id="7-serial-is-bigint-unsigned"></a>

SERIAL is shorthand for a BIGINT UNSIGNED auto-increment column. comments.post_id was declared BIGINT NOT NULL, which looks right until you see the real type.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3780 · The parent id was declared as SERIAL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE posts (id SERIAL PRIMARY KEY, title VARCHAR(50));

-- [2] Reproduce · run as lab_a · expect ERROR 3780
CREATE TABLE comments (id SERIAL PRIMARY KEY, post_id BIGINT NOT NULL,
  FOREIGN KEY (post_id) REFERENCES posts (id));

-- [3] Check the cause · run as lab_a
SHOW COLUMNS FROM posts;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE comments (id SERIAL PRIMARY KEY, post_id BIGINT UNSIGNED NOT NULL,
  FOREIGN KEY (post_id) REFERENCES posts (id));
```

Actual error output:

```
ERROR 3780 (HY000): Referencing column 'post_id' and referenced column 'id' in foreign key constraint 'comments_ibfk_1' are incompatible.
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)
```

## 8. parent_id is smaller than id in the same table
<a id="8-tree-table-parent-id"></a>

menus references itself. id is BIGINT and parent_id was left as INT, so the table does not match its own key.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3780 · parent_id is smaller than id in the same table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE menus (id BIGINT AUTO_INCREMENT PRIMARY KEY, parent_id INT NULL, title VARCHAR(20));
INSERT INTO menus (parent_id, title) VALUES (NULL, 'Home'), (1, 'Orders'), (1, 'Stock');

-- [2] Reproduce · run as lab_a · expect ERROR 3780
ALTER TABLE menus ADD CONSTRAINT fk_menus_parent FOREIGN KEY (parent_id) REFERENCES menus (id);

-- [3] Check the cause · run as lab_a
SHOW COLUMNS FROM menus WHERE Field IN ('id', 'parent_id');

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE menus MODIFY parent_id BIGINT NULL,
  ADD CONSTRAINT fk_menus_parent FOREIGN KEY (parent_id) REFERENCES menus (id);
SELECT c.id, c.title, p.title AS parent FROM menus c LEFT JOIN menus p ON p.id = c.parent_id ORDER BY c.id;
```

Actual error output:

```
ERROR 3780 (HY000): Referencing column 'parent_id' and referenced column 'id' in foreign key constraint 'fk_menus_parent' are incompatible.
```

After the fix:

```
Query OK, 3 rows affected (0.04 sec)
Records: 3  Duplicates: 0  Warnings: 0

+----+--------+--------+
| id | title  | parent |
+----+--------+--------+
|  1 | Home   | NULL   |
|  2 | Orders | Home   |
|  3 | Stock  | Home   |
+----+--------+--------+
3 rows in set (0.00 sec)
```

## 9. Numeric ids kept in a VARCHAR column
<a id="9-number-stored-as-varchar"></a>

invoices.vendor_id holds values such as '1' and '2', but as VARCHAR(10). A foreign key does not convert text to a number, although a JOIN would.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3780 · Numeric ids kept in a VARCHAR column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE vendors (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE invoices (invoice_no INT PRIMARY KEY, vendor_id VARCHAR(10));
INSERT INTO vendors VALUES (1, 'Hana'), (2, 'Daol');
INSERT INTO invoices VALUES (9001, '1'), (9002, '2'), (9003, '');

-- [2] Reproduce · run as lab_a · expect ERROR 3780
ALTER TABLE invoices ADD CONSTRAINT fk_invoices_vendor FOREIGN KEY (vendor_id) REFERENCES vendors (id);

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, column_type FROM information_schema.columns
 WHERE table_schema = 'lab_a' AND (table_name, column_name) IN (('vendors', 'id'), ('invoices', 'vendor_id'))
 ORDER BY table_name;
SELECT invoice_no, vendor_id FROM invoices WHERE vendor_id NOT REGEXP '^[0-9]+$';

-- [4] Fix · run as lab_a
UPDATE invoices SET vendor_id = NULL WHERE vendor_id = '';
ALTER TABLE invoices MODIFY vendor_id INT NULL;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE invoices ADD CONSTRAINT fk_invoices_vendor FOREIGN KEY (vendor_id) REFERENCES vendors (id);
SELECT * FROM invoices;
```

Actual error output:

```
ERROR 3780 (HY000): Referencing column 'vendor_id' and referenced column 'id' in foreign key constraint 'fk_invoices_vendor' are incompatible.
```

After the fix:

```
Query OK, 3 rows affected (0.04 sec)
Records: 3  Duplicates: 0  Warnings: 0

+------------+-----------+
| invoice_no | vendor_id |
+------------+-----------+
|       9003 |      NULL |
|       9001 |         1 |
|       9002 |         2 |
+------------+-----------+
3 rows in set (0.00 sec)
```

## 10. UUID stored as BINARY(16) on one side and CHAR(36) on the other
<a id="10-uuid-as-text-and-as-binary"></a>

users.id stores the UUID in 16 bytes, while sessions.user_id stores the 36-character text. The same UUID is in both tables, but not in the same form.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3780 · UUID stored as BINARY(16) on one side and CHAR(36) on the other
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id BINARY(16) PRIMARY KEY, email VARCHAR(50));
CREATE TABLE sessions (id INT PRIMARY KEY, user_id CHAR(36) NOT NULL);
INSERT INTO users VALUES (UUID_TO_BIN('6ccd780c-baba-1026-9564-5b8c656024db'), 'kim@example.com');
INSERT INTO sessions VALUES (1, '6ccd780c-baba-1026-9564-5b8c656024db');

-- [2] Reproduce · run as lab_a · expect ERROR 3780
ALTER TABLE sessions ADD CONSTRAINT fk_sessions_user FOREIGN KEY (user_id) REFERENCES users (id);

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, column_type, character_set_name FROM information_schema.columns
 WHERE table_schema = 'lab_a' AND (table_name, column_name) IN (('users', 'id'), ('sessions', 'user_id'))
 ORDER BY table_name;

-- [4] Fix · run as lab_a
ALTER TABLE sessions ADD COLUMN user_bin BINARY(16) NULL;
UPDATE sessions SET user_bin = UUID_TO_BIN(user_id);
ALTER TABLE sessions DROP COLUMN user_id, CHANGE user_bin user_id BINARY(16) NOT NULL;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE sessions ADD CONSTRAINT fk_sessions_user FOREIGN KEY (user_id) REFERENCES users (id);
SELECT s.id, BIN_TO_UUID(s.user_id) AS user_id, u.email FROM sessions s JOIN users u ON u.id = s.user_id;
```

Actual error output:

```
ERROR 3780 (HY000): Referencing column 'user_id' and referenced column 'id' in foreign key constraint 'fk_sessions_user' are incompatible.
```

After the fix:

```
Query OK, 1 row affected (0.04 sec)
Records: 1  Duplicates: 0  Warnings: 0

+----+--------------------------------------+-----------------+
| id | user_id                              | email           |
+----+--------------------------------------+-----------------+
|  1 | 6ccd780c-baba-1026-9564-5b8c656024db | kim@example.com |
+----+--------------------------------------+-----------------+
1 row in set (0.00 sec)
```

## 11. One column of a composite key differs
<a id="11-one-column-of-a-composite-key"></a>

The key is (warehouse, item_no). warehouse matches, but stock_moves.item_no is SMALLINT and the parent is INT. The message names only item_no, so you can go straight to that column.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3780 · One column of a composite key differs
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock (warehouse CHAR(3), item_no INT, qty INT, PRIMARY KEY (warehouse, item_no));

-- [2] Reproduce · run as lab_a · expect ERROR 3780
CREATE TABLE stock_moves (id INT PRIMARY KEY, warehouse CHAR(3), item_no SMALLINT, qty INT,
  CONSTRAINT fk_moves_stock FOREIGN KEY (warehouse, item_no) REFERENCES stock (warehouse, item_no));

-- [3] Check the cause · run as lab_a
SELECT ordinal_position, column_name, column_type, collation_name FROM information_schema.columns
 WHERE table_schema = 'lab_a' AND table_name = 'stock' AND column_key = 'PRI' ORDER BY ordinal_position;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE stock_moves (id INT PRIMARY KEY, warehouse CHAR(3), item_no INT, qty INT,
  CONSTRAINT fk_moves_stock FOREIGN KEY (warehouse, item_no) REFERENCES stock (warehouse, item_no));
```

Actual error output:

```
ERROR 3780 (HY000): Referencing column 'item_no' and referenced column 'item_no' in foreign key constraint 'fk_moves_stock' are incompatible.
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)
```

## 12. Composite foreign key written in a different column order
<a id="12-composite-columns-paired-wrong"></a>

Look at the pair in the message: class_code against school_year. Those two were never meant to be linked. MySQL pairs the columns by position in the two lists, and the child list was reversed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3780 · Composite foreign key written in a different column order
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE classes (school_year INT, class_code VARCHAR(5), teacher VARCHAR(20), PRIMARY KEY (school_year, class_code));

-- [2] Reproduce · run as lab_a · expect ERROR 3780
CREATE TABLE students (id INT PRIMARY KEY, school_year INT, class_code VARCHAR(5),
  CONSTRAINT fk_students_class FOREIGN KEY (class_code, school_year) REFERENCES classes (school_year, class_code));

-- [3] Check the cause · run as lab_a
SHOW KEYS FROM classes WHERE Key_name = 'PRIMARY';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE students (id INT PRIMARY KEY, school_year INT, class_code VARCHAR(5),
  CONSTRAINT fk_students_class FOREIGN KEY (school_year, class_code) REFERENCES classes (school_year, class_code));
```

Actual error output:

```
ERROR 3780 (HY000): Referencing column 'class_code' and referenced column 'school_year' in foreign key constraint 'fk_students_class' are incompatible.
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)
```

## 13. The collation is set on the column, not on the table
<a id="13-only-the-column-has-another-collation"></a>

coupons.code is utf8mb4_bin so that aB12 and AB12 stay two different coupons. The table default is still utf8mb4_0900_ai_ci, so comparing only the tables shows no difference.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3780 · The collation is set on the column, not on the table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE coupons (code VARCHAR(12) COLLATE utf8mb4_bin PRIMARY KEY, discount INT);
CREATE TABLE coupon_uses (id INT PRIMARY KEY, coupon_code VARCHAR(12));
INSERT INTO coupons VALUES ('aB12', 10), ('AB12', 20);
INSERT INTO coupon_uses VALUES (1, 'aB12');

-- [2] Reproduce · run as lab_a · expect ERROR 3780
ALTER TABLE coupon_uses ADD CONSTRAINT fk_uses_coupon FOREIGN KEY (coupon_code) REFERENCES coupons (code);

-- [3] Check the cause · run as lab_a
SELECT table_name, table_collation FROM information_schema.tables
 WHERE table_schema = 'lab_a' ORDER BY table_name;
SELECT table_name, column_name, collation_name FROM information_schema.columns
 WHERE table_schema = 'lab_a' AND column_name IN ('code', 'coupon_code') ORDER BY table_name;

-- [4] Fix · run as lab_a
ALTER TABLE coupon_uses MODIFY coupon_code VARCHAR(12) COLLATE utf8mb4_bin;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE coupon_uses ADD CONSTRAINT fk_uses_coupon FOREIGN KEY (coupon_code) REFERENCES coupons (code);
```

Actual error output:

```
ERROR 3780 (HY000): Referencing column 'coupon_code' and referenced column 'code' in foreign key constraint 'fk_uses_coupon' are incompatible.
```

After the fix:

```
Query OK, 1 row affected (0.05 sec)
Records: 1  Duplicates: 0  Warnings: 0
```

## 14. CREATE TABLE ... AS SELECT changed the type
<a id="14-table-made-by-create-table-as-select"></a>

store_totals.store_id comes from IFNULL(store_id, 0). The source column is INT, but the result of the expression became BIGINT in the new table.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3780 · CREATE TABLE ... AS SELECT changed the type
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stores (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE sales (id INT PRIMARY KEY, store_id INT, amount INT);
INSERT INTO stores VALUES (1, 'Seoul'), (2, 'Busan');
INSERT INTO sales VALUES (1, 1, 100), (2, 1, 50), (3, 2, 70);
CREATE TABLE store_totals AS
  SELECT IFNULL(store_id, 0) AS store_id, SUM(amount) AS total FROM sales GROUP BY IFNULL(store_id, 0);

-- [2] Reproduce · run as lab_a · expect ERROR 3780
ALTER TABLE store_totals ADD CONSTRAINT fk_totals_store FOREIGN KEY (store_id) REFERENCES stores (id);

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, column_type FROM information_schema.columns
 WHERE table_schema = 'lab_a' AND column_name IN ('store_id') OR (table_schema = 'lab_a' AND table_name = 'stores' AND column_name = 'id')
 ORDER BY table_name;

-- [4] Fix · run as lab_a
ALTER TABLE store_totals MODIFY store_id INT NOT NULL;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE store_totals ADD CONSTRAINT fk_totals_store FOREIGN KEY (store_id) REFERENCES stores (id);
```

Actual error output:

```
ERROR 3780 (HY000): Referencing column 'store_id' and referenced column 'id' in foreign key constraint 'fk_totals_store' are incompatible.
```

After the fix:

```
Query OK, 2 rows affected (0.04 sec)
Records: 2  Duplicates: 0  Warnings: 0
```

---
Source: [ErrorFixLab — 3780](https://errorfixlab.96ssg.com/en/mysql-3780/). Outputs are copied from the verification run, not written by hand.
