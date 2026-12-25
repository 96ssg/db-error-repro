# MySQL ERROR 1364 (HY000): Field doesn't have a default value

An INSERT left out a NOT NULL column that has no default value.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-25

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1364/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1364/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1364/)

## Causes

1. [The INSERT leaves out a NOT NULL column](#1-insert-omits-not-null)
2. [A NOT NULL column was added later without a default](#2-new-not-null-column)
3. [The primary key id column has no AUTO_INCREMENT](#3-id-without-auto-increment)
4. [created_at is NOT NULL without DEFAULT CURRENT_TIMESTAMP](#4-created-at-without-default)
5. [It used to work on a server without strict mode](#5-worked-without-strict-mode)
6. [INSERT ... ON DUPLICATE KEY UPDATE with only the columns to change](#6-upsert-existing-row)
7. [ALTER TABLE ... MODIFY removed AUTO_INCREMENT](#7-modify-drops-auto-increment)
8. [INSERT ... SELECT into an archive table with an extra column](#8-insert-select-archive)
9. [An UPDATE fires a trigger whose log-table INSERT misses a column](#9-trigger-insert-audit-table)
10. [A TEXT column is NOT NULL with no default](#10-text-column-no-default)
11. [A JSON column is NOT NULL and the INSERT leaves it out](#11-json-not-null)
12. [A UUID primary key that nobody generates](#12-uuid-primary-key)
13. [updated_at has ON UPDATE CURRENT_TIMESTAMP but no DEFAULT](#13-on-update-without-default)
14. [Writing DEFAULT for a column that has no default](#14-default-keyword)
15. [A column that allows NULL, after ALTER COLUMN ... DROP DEFAULT](#15-nullable-drop-default)
16. [Adding an account with INSERT INTO mysql.user (Field 'ssl_cipher')](#16-insert-into-mysql-user)

## 1. The INSERT leaves out a NOT NULL column
<a id="1-insert-omits-not-null"></a>

users.name is NOT NULL, but INSERT INTO users (email) VALUES ('a@x.com') gives only email. The error names the missing column: 'name'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · The INSERT leaves out a NOT NULL column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT AUTO_INCREMENT PRIMARY KEY, email VARCHAR(100) NOT NULL, name VARCHAR(50) NOT NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1364
INSERT INTO users (email) VALUES ('a@x.com');

-- [3] Check the cause · run as lab_a
SELECT column_name, is_nullable, column_default FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'users' ORDER BY ordinal_position;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO users (email, name) VALUES ('a@x.com', 'Kim');
SELECT id, email, name FROM users;
```

Actual error output:

```
ERROR 1364 (HY000): Field 'name' doesn't have a default value
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+---------+------+
| id | email   | name |
+----+---------+------+
|  1 | a@x.com | Kim  |
+----+---------+------+
1 row in set (0.00 sec)
```

## 2. A NOT NULL column was added later without a default
<a id="2-new-not-null-column"></a>

ALTER TABLE orders ADD COLUMN status VARCHAR(10) NOT NULL succeeded on a table with data, but the old INSERT INSERT INTO orders (amount) VALUES (200) does not know about status and now fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · A NOT NULL column was added later without a default
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT AUTO_INCREMENT PRIMARY KEY, amount INT NOT NULL);
INSERT INTO orders (amount) VALUES (100);
ALTER TABLE orders ADD COLUMN status VARCHAR(10) NOT NULL;

-- [2] Reproduce · run as lab_a · expect ERROR 1364
INSERT INTO orders (amount) VALUES (200);

-- [3] Check the cause · run as lab_a
SHOW COLUMNS FROM orders;
SELECT id, amount, status, status = '' AS status_is_empty FROM orders;

-- [4] Fix · run as lab_a
ALTER TABLE orders ALTER COLUMN status SET DEFAULT 'NEW';

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO orders (amount) VALUES (200);
SELECT id, amount, status FROM orders ORDER BY id;
```

Actual error output:

```
ERROR 1364 (HY000): Field 'status' doesn't have a default value
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+--------+--------+
| id | amount | status |
+----+--------+--------+
|  1 |    100 |        |
|  2 |    200 | NEW    |
+----+--------+--------+
2 rows in set (0.00 sec)
```

## 3. The primary key id column has no AUTO_INCREMENT
<a id="3-id-without-auto-increment"></a>

The INSERT left out id and only gave name, and MySQL said Field 'id' doesn't have a default value. The table was created with just id INT NOT NULL PRIMARY KEY, so there was no automatic numbering. This is common for tables migrated from another database or created from a dump.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · The primary key id column has no AUTO_INCREMENT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT NOT NULL PRIMARY KEY, name VARCHAR(30));
INSERT INTO members VALUES (1, 'Kim');

-- [2] Reproduce · run as lab_a · expect ERROR 1364
INSERT INTO members (name) VALUES ('Lee');

-- [3] Check the cause · run as lab_a
SELECT column_name, column_default, is_nullable, extra
FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'members' AND column_name = 'id';

-- [4] Fix · run as lab_a
ALTER TABLE members MODIFY id INT NOT NULL AUTO_INCREMENT;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO members (name) VALUES ('Lee');
SELECT * FROM members ORDER BY id;
```

Actual error output:

```
ERROR 1364 (HY000): Field 'id' doesn't have a default value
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
2 rows in set (0.01 sec)
```

## 4. created_at is NOT NULL without DEFAULT CURRENT_TIMESTAMP
<a id="4-created-at-without-default"></a>

The timestamp column created_at DATETIME NOT NULL had no default. An INSERT that only passed amount, with no time from the application, failed with 1364.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · created_at is NOT NULL without DEFAULT CURRENT_TIMESTAMP
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT AUTO_INCREMENT PRIMARY KEY, amount INT, created_at DATETIME NOT NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1364
INSERT INTO orders (amount) VALUES (100);

-- [3] Check the cause · run as lab_a
SHOW COLUMNS FROM orders;

-- [4] Fix · run as lab_a
ALTER TABLE orders MODIFY created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO orders (amount) VALUES (100);
SELECT id, amount, created_at IS NOT NULL AS has_time FROM orders;
```

Actual error output:

```
ERROR 1364 (HY000): Field 'created_at' doesn't have a default value
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+--------+----------+
| id | amount | has_time |
+----+--------+----------+
|  1 |    100 |        1 |
+----+--------+----------+
1 row in set (0.00 sec)
```

## 5. It used to work on a server without strict mode
<a id="5-worked-without-strict-mode"></a>

The same kind of INSERT, without phone, succeeded in a session with sql_mode = ''. MySQL only left a warning, 1364 Field 'phone' doesn't have a default value, and stored an empty string. In a session with the 8.4 default mode it becomes an error. This is what you see after moving an old application to a new server.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · It used to work on a server without strict mode
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(30) NOT NULL, phone VARCHAR(20) NOT NULL);
SET SESSION sql_mode = '';
INSERT INTO members (name) VALUES ('Kim');
SHOW WARNINGS;

-- [2] Reproduce · run as lab_a · expect ERROR 1364
INSERT INTO members (name) VALUES ('Lee');

-- [3] Check the cause · run as lab_a
SELECT FIND_IN_SET('STRICT_TRANS_TABLES', @@SESSION.sql_mode) > 0 AS strict_on;
SELECT id, name, phone, phone = '' AS phone_is_empty FROM members;

-- [4] Fix · run as lab_a
ALTER TABLE members MODIFY phone VARCHAR(20) NULL;
UPDATE members SET phone = NULL WHERE phone = '';

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO members (name) VALUES ('Lee');
SELECT id, name, phone FROM members ORDER BY id;
```

Actual error output:

```
ERROR 1364 (HY000): Field 'phone' doesn't have a default value
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+------+-------+
| id | name | phone |
+----+------+-------+
|  1 | Kim  | NULL  |
|  2 | Lee  | NULL  |
+----+------+-------+
2 rows in set (0.00 sec)
```

## 6. INSERT ... ON DUPLICATE KEY UPDATE with only the columns to change
<a id="6-upsert-existing-row"></a>

A-100 is already in stock, and only qty should change. The statement still fails on name. MySQL checks the INSERT part first, before it finds out that the key exists, so every NOT NULL column without a default has to be there.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · INSERT ... ON DUPLICATE KEY UPDATE with only the columns to change
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock (sku VARCHAR(10) PRIMARY KEY, name VARCHAR(50) NOT NULL, qty INT NOT NULL);
INSERT INTO stock VALUES ('A-100', 'Keyboard', 5);

-- [2] Reproduce · run as lab_a · expect ERROR 1364
INSERT INTO stock (sku, qty) VALUES ('A-100', 8)
ON DUPLICATE KEY UPDATE qty = VALUES(qty);

-- [3] Check the cause · run as lab_a
SELECT sku, name, qty FROM stock WHERE sku = 'A-100';
SHOW COLUMNS FROM stock;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
UPDATE stock SET qty = 8 WHERE sku = 'A-100';
SELECT sku, name, qty FROM stock;
```

Actual error output:

```
ERROR 1364 (HY000): Field 'name' doesn't have a default value
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+-------+----------+-----+
| sku   | name     | qty |
+-------+----------+-----+
| A-100 | Keyboard |   8 |
+-------+----------+-----+
1 row in set (0.00 sec)
```

## 7. ALTER TABLE ... MODIFY removed AUTO_INCREMENT
<a id="7-modify-drops-auto-increment"></a>

The table was created with id INT NOT NULL AUTO_INCREMENT. Someone widened the column with MODIFY id BIGINT NOT NULL, and the next INSERT failed on 'id'. MODIFY replaces the whole column definition, so an attribute you do not repeat is gone.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · ALTER TABLE ... MODIFY removed AUTO_INCREMENT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT NOT NULL AUTO_INCREMENT PRIMARY KEY, amount INT);
INSERT INTO orders (amount) VALUES (100);
ALTER TABLE orders MODIFY id BIGINT NOT NULL;

-- [2] Reproduce · run as lab_a · expect ERROR 1364
INSERT INTO orders (amount) VALUES (200);

-- [3] Check the cause · run as lab_a
SHOW CREATE TABLE orders;

-- [4] Fix · run as lab_a
ALTER TABLE orders MODIFY id BIGINT NOT NULL AUTO_INCREMENT;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO orders (amount) VALUES (200);
SELECT id, amount FROM orders ORDER BY id;
```

Actual error output:

```
ERROR 1364 (HY000): Field 'id' doesn't have a default value
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+--------+
| id | amount |
+----+--------+
|  1 |    100 |
|  2 |    200 |
+----+--------+
2 rows in set (0.00 sec)
```

## 8. INSERT ... SELECT into an archive table with an extra column
<a id="8-insert-select-archive"></a>

orders_archive has the columns of orders plus archived_on DATE NOT NULL. The copy statement lists only id and amount, so no row has a value for archived_on and nothing is copied.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · INSERT ... SELECT into an archive table with an extra column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT NOT NULL);
CREATE TABLE orders_archive (id INT PRIMARY KEY, amount INT NOT NULL, archived_on DATE NOT NULL);
INSERT INTO orders VALUES (1, 100), (2, 200);

-- [2] Reproduce · run as lab_a · expect ERROR 1364
INSERT INTO orders_archive (id, amount)
SELECT id, amount FROM orders;

-- [3] Check the cause · run as lab_a
SELECT a.column_name, a.is_nullable, a.column_default
FROM information_schema.columns a
LEFT JOIN information_schema.columns o
  ON o.table_schema = a.table_schema AND o.table_name = 'orders' AND o.column_name = a.column_name
WHERE a.table_schema = DATABASE() AND a.table_name = 'orders_archive' AND o.column_name IS NULL;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO orders_archive (id, amount, archived_on)
SELECT id, amount, '2026-12-25' FROM orders;
SELECT id, amount, archived_on FROM orders_archive ORDER BY id;
```

Actual error output:

```
ERROR 1364 (HY000): Field 'archived_on' doesn't have a default value
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+--------+-------------+
| id | amount | archived_on |
+----+--------+-------------+
|  1 |    100 | 2026-12-25  |
|  2 |    200 | 2026-12-25  |
+----+--------+-------------+
2 rows in set (0.00 sec)
```

## 9. An UPDATE fires a trigger whose log-table INSERT misses a column
<a id="9-trigger-insert-audit-table"></a>

Only the price in products was updated, yet MySQL said Field 'changed_by' doesn't have a default value, and products has no changed_by column. The trigger that logs price changes inserted into price_log without the NOT NULL changed_by column.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · An UPDATE fires a trigger whose log-table INSERT misses a column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE TABLE lab_a.products (id INT PRIMARY KEY, price INT);
CREATE TABLE lab_a.price_log (id INT AUTO_INCREMENT PRIMARY KEY, product_id INT NOT NULL, old_price INT, new_price INT, changed_by VARCHAR(50) NOT NULL);
INSERT INTO lab_a.products VALUES (1, 1000);
CREATE TRIGGER lab_a.trg_price_log AFTER UPDATE ON lab_a.products FOR EACH ROW
  INSERT INTO lab_a.price_log (product_id, old_price, new_price) VALUES (OLD.id, OLD.price, NEW.price);

-- [2] Reproduce · run as lab_a · expect ERROR 1364
UPDATE products SET price = 1200 WHERE id = 1;

-- [3] Check the cause · run as lab_a
SELECT trigger_name, event_object_table, action_statement
FROM information_schema.triggers WHERE trigger_schema = DATABASE();

-- [4] Fix · run as root
DROP TRIGGER lab_a.trg_price_log;
CREATE TRIGGER lab_a.trg_price_log AFTER UPDATE ON lab_a.products FOR EACH ROW
  INSERT INTO lab_a.price_log (product_id, old_price, new_price, changed_by)
  VALUES (OLD.id, OLD.price, NEW.price, USER());

-- [5] After the fix · run as lab_a · expect no error
UPDATE products SET price = 1200 WHERE id = 1;
SELECT product_id, old_price, new_price, changed_by FROM price_log;
```

Actual error output:

```
ERROR 1364 (HY000): Field 'changed_by' doesn't have a default value
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+------------+-----------+-----------+-----------------+
| product_id | old_price | new_price | changed_by      |
+------------+-----------+-----------+-----------------+
|          1 |      1000 |      1200 | lab_a@127.0.0.1 |
+------------+-----------+-----------+-----------------+
1 row in set (0.00 sec)
```

## 10. A TEXT column is NOT NULL with no default
<a id="10-text-column-no-default"></a>

posts.body is TEXT NOT NULL. The INSERT gives only title, so body has no value and the error names 'body'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · A TEXT column is NOT NULL with no default
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE posts (id INT AUTO_INCREMENT PRIMARY KEY, title VARCHAR(100) NOT NULL, body TEXT NOT NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1364
INSERT INTO posts (title) VALUES ('hello');

-- [3] Check the cause · run as lab_a
SHOW COLUMNS FROM posts;

-- [4] Fix · run as lab_a
ALTER TABLE posts MODIFY body TEXT NOT NULL DEFAULT ('');

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO posts (title) VALUES ('hello');
SELECT id, title, body = '' AS body_empty FROM posts;
```

Actual error output:

```
ERROR 1364 (HY000): Field 'body' doesn't have a default value
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+-------+------------+
| id | title | body_empty |
+----+-------+------------+
|  1 | hello |          1 |
+----+-------+------------+
1 row in set (0.00 sec)
```

## 11. A JSON column is NOT NULL and the INSERT leaves it out
<a id="11-json-not-null"></a>

settings.options is JSON NOT NULL. A new user row was inserted with only user_id, and the error names 'options'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · A JSON column is NOT NULL and the INSERT leaves it out
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE settings (user_id INT PRIMARY KEY, options JSON NOT NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1364
INSERT INTO settings (user_id) VALUES (1);

-- [3] Check the cause · run as lab_a
SHOW COLUMNS FROM settings;

-- [4] Fix · run as lab_a
ALTER TABLE settings MODIFY options JSON NOT NULL DEFAULT (JSON_OBJECT());

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO settings (user_id) VALUES (1);
SELECT user_id, options FROM settings;
```

Actual error output:

```
ERROR 1364 (HY000): Field 'options' doesn't have a default value
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+---------+---------+
| user_id | options |
+---------+---------+
|       1 | {}      |
+---------+---------+
1 row in set (0.00 sec)
```

## 12. A UUID primary key that nobody generates
<a id="12-uuid-primary-key"></a>

sessions.id is CHAR(36), meant to hold a UUID. The application did not send one, and AUTO_INCREMENT is not an option for a character column, so MySQL has nothing to put in 'id'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · A UUID primary key that nobody generates
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE sessions (id CHAR(36) NOT NULL PRIMARY KEY, user_name VARCHAR(30) NOT NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1364
INSERT INTO sessions (user_name) VALUES ('Kim');

-- [3] Check the cause · run as lab_a
SHOW COLUMNS FROM sessions;

-- [4] Fix · run as lab_a
ALTER TABLE sessions MODIFY id CHAR(36) NOT NULL DEFAULT (UUID());

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO sessions (user_name) VALUES ('Kim'), ('Lee');
SELECT user_name, CHAR_LENGTH(id) AS id_length, COUNT(*) OVER () AS total_rows FROM sessions ORDER BY user_name;
SELECT COUNT(DISTINCT id) AS different_ids FROM sessions;
```

Actual error output:

```
ERROR 1364 (HY000): Field 'id' doesn't have a default value
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+-----------+-----------+------------+
| user_name | id_length | total_rows |
+-----------+-----------+------------+
| Kim       |        36 |          2 |
| Lee       |        36 |          2 |
+-----------+-----------+------------+
2 rows in set (0.00 sec)

+---------------+
| different_ids |
+---------------+
|             2 |
+---------------+
1 row in set (0.00 sec)
```

## 13. updated_at has ON UPDATE CURRENT_TIMESTAMP but no DEFAULT
<a id="13-on-update-without-default"></a>

updated_at TIMESTAMP NOT NULL ON UPDATE CURRENT_TIMESTAMP looks automatic, but ON UPDATE only works when a row is updated. For the first INSERT the column still has no value.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · updated_at has ON UPDATE CURRENT_TIMESTAMP but no DEFAULT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE notes (id INT AUTO_INCREMENT PRIMARY KEY, body VARCHAR(100), updated_at TIMESTAMP NOT NULL ON UPDATE CURRENT_TIMESTAMP);

-- [2] Reproduce · run as lab_a · expect ERROR 1364
INSERT INTO notes (body) VALUES ('first');

-- [3] Check the cause · run as lab_a
SHOW COLUMNS FROM notes LIKE 'updated_at';

-- [4] Fix · run as lab_a
ALTER TABLE notes MODIFY updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO notes (body) VALUES ('first');
SELECT id, body, updated_at IS NOT NULL AS has_time FROM notes;
SHOW COLUMNS FROM notes LIKE 'updated_at';
```

Actual error output:

```
ERROR 1364 (HY000): Field 'updated_at' doesn't have a default value
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+-------+----------+
| id | body  | has_time |
+----+-------+----------+
|  1 | first |        1 |
+----+-------+----------+
1 row in set (0.00 sec)

+------------+-----------+------+-----+-------------------+-----------------------------------------------+
| Field      | Type      | Null | Key | Default           | Extra                                         |
+------------+-----------+------+-----+-------------------+-----------------------------------------------+
| updated_at | timestamp | NO   |     | CURRENT_TIMESTAMP | DEFAULT_GENERATED on update CURRENT_TIMESTAMP |
+------------+-----------+------+-----+-------------------+-----------------------------------------------+
1 row in set (0.01 sec)
```

## 14. Writing DEFAULT for a column that has no default
<a id="14-default-keyword"></a>

In VALUES (DEFAULT, 'XMAS', DEFAULT) the first DEFAULT is fine because id is AUTO_INCREMENT. The last one is for rate, which has no default to use.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · Writing DEFAULT for a column that has no default
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE coupons (id INT AUTO_INCREMENT PRIMARY KEY, code VARCHAR(20) NOT NULL, rate INT NOT NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1364
INSERT INTO coupons VALUES (DEFAULT, 'XMAS', DEFAULT);

-- [3] Check the cause · run as lab_a
SHOW COLUMNS FROM coupons;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO coupons VALUES (DEFAULT, 'XMAS', 10);
SELECT id, code, rate FROM coupons;
```

Actual error output:

```
ERROR 1364 (HY000): Field 'rate' doesn't have a default value
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+------+------+
| id | code | rate |
+----+------+------+
|  1 | XMAS |   10 |
+----+------+------+
1 row in set (0.00 sec)
```

## 15. A column that allows NULL, after ALTER COLUMN ... DROP DEFAULT
<a id="15-nullable-drop-default"></a>

tickets.grade allows NULL, so you would expect NULL when it is left out. But its default was removed with ALTER COLUMN grade DROP DEFAULT. That removes even the implicit DEFAULT NULL, and an INSERT without grade fails with 1364.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · A column that allows NULL, after ALTER COLUMN ... DROP DEFAULT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE tickets (id INT AUTO_INCREMENT PRIMARY KEY, title VARCHAR(50) NOT NULL, grade VARCHAR(10) DEFAULT 'NORMAL');
ALTER TABLE tickets ALTER COLUMN grade DROP DEFAULT;

-- [2] Reproduce · run as lab_a · expect ERROR 1364
INSERT INTO tickets (title) VALUES ('Login fails');

-- [3] Check the cause · run as lab_a
SELECT column_name, is_nullable, column_default
FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'tickets' AND column_name = 'grade';
SHOW CREATE TABLE tickets;

-- [4] Fix · run as lab_a
ALTER TABLE tickets ALTER COLUMN grade SET DEFAULT NULL;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO tickets (title) VALUES ('Login fails');
SELECT id, title, grade FROM tickets;
SHOW CREATE TABLE tickets;
```

Actual error output:

```
ERROR 1364 (HY000): Field 'grade' doesn't have a default value
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+-------------+-------+
| id | title       | grade |
+----+-------------+-------+
|  1 | Login fails | NULL  |
+----+-------------+-------+
1 row in set (0.00 sec)

+---------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| Table   | Create Table                                                                                                                                                                                                                              |
+---------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| tickets | CREATE TABLE `tickets` (
  `id` int NOT NULL AUTO_INCREMENT,
  `title` varchar(50) NOT NULL,
  `grade` varchar(10) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=2 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
+---------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
1 row in set (0.00 sec)
```

## 16. Adding an account with INSERT INTO mysql.user (Field 'ssl_cipher')
<a id="16-insert-into-mysql-user"></a>

Old tutorials create accounts by inserting into mysql.user. On MySQL 8.4 that stops with Field 'ssl_cipher' doesn't have a default value.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · Adding an account with INSERT INTO mysql.user (Field 'ssl_cipher')
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;

-- [2] Reproduce · run as root · expect ERROR 1364
INSERT INTO mysql.user (Host, User) VALUES ('%', 'app_user');

-- [3] Check the cause · run as root
SELECT column_name, column_type, is_nullable, column_default
FROM information_schema.columns
WHERE table_schema = 'mysql' AND table_name = 'user' AND is_nullable = 'NO' AND column_default IS NULL;

-- [4] Fix: run the corrected statement · run as root · expect no error
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App#Pass2026';
GRANT SELECT, INSERT ON shop.* TO 'app_user'@'%';
SHOW GRANTS FOR 'app_user'@'%';
```

Actual error output:

```
ERROR 1364 (HY000): Field 'ssl_cipher' doesn't have a default value
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.01 sec)

+----------------------------------------------------+
| Grants for app_user@%                              |
+----------------------------------------------------+
| GRANT USAGE ON *.* TO `app_user`@`%`               |
| GRANT SELECT, INSERT ON `shop`.* TO `app_user`@`%` |
+----------------------------------------------------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1364](https://errorfixlab.96ssg.com/en/mysql-1364/). Outputs are copied from the verification run, not written by hand.
