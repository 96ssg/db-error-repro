# MySQL ERROR 1364 (HY000): Field doesn't have a default value

An INSERT left out a NOT NULL column that has no default value.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-25

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1364/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1364/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1364/)

## Causes

1. [The INSERT leaves out a NOT NULL column](#1-insert-omits-not-null)
2. [A NOT NULL column was added later without a default](#2-new-not-null-column)
3. [MODIFY made the column longer and removed its DEFAULT](#3-modify-drops-default)
4. [The primary key id column has no AUTO_INCREMENT](#4-id-without-auto-increment)
5. [A dump import stopped before the ALTER TABLE lines (no key, no AUTO_INCREMENT)](#5-dump-import-stopped-early)
6. [The app stopped using a column, but the table still has it](#6-old-column-left-behind)
7. [created_at is NOT NULL without DEFAULT CURRENT_TIMESTAMP](#7-created-at-without-default)
8. [The same TIMESTAMP DDL filled itself in on an old server](#8-timestamp-implicit-default)
9. [It used to work on a server without strict mode](#9-worked-without-strict-mode)
10. [Strict mode is off in the session, but a stored procedure still fails](#10-procedure-keeps-strict-mode)
11. [INSERT ... ON DUPLICATE KEY UPDATE with only the columns to change](#11-upsert-existing-row)
12. [REPLACE INTO with only the columns to change](#12-replace-into-partial-row)
13. [ALTER TABLE ... MODIFY removed AUTO_INCREMENT](#13-modify-drops-auto-increment)
14. [INSERT ... SELECT into an archive table with an extra column](#14-insert-select-archive)
15. [The column is INVISIBLE, so SELECT * does not show it](#15-invisible-not-null-column)
16. [An UPDATE fires a trigger whose log-table INSERT misses a column](#16-trigger-insert-audit-table)
17. [A BEFORE INSERT trigger sets the value only for some rows](#17-trigger-fills-only-some-rows)
18. [A TEXT column is NOT NULL with no default](#18-text-column-no-default)
19. [A JSON column is NOT NULL and the INSERT leaves it out](#19-json-not-null)
20. [A POINT column added for a SPATIAL index](#20-spatial-point-column)
21. [A UUID primary key that nobody generates](#21-uuid-primary-key)
22. [ADD PRIMARY KEY turned a nullable column into NOT NULL](#22-primary-key-made-not-null)
23. [Composite primary key: the line number is left out](#23-composite-key-line-number)
24. [updated_at has ON UPDATE CURRENT_TIMESTAMP but no DEFAULT](#24-on-update-without-default)
25. [Writing DEFAULT for a column that has no default](#25-default-keyword)
26. [UPDATE ... SET column = DEFAULT on a column with no default](#26-update-set-default)
27. [A column that allows NULL, after ALTER COLUMN ... DROP DEFAULT](#27-nullable-drop-default)
28. [Adding an account with INSERT INTO mysql.user (Field 'ssl_cipher')](#28-insert-into-mysql-user)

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
Query OK, 1 row affected (0.00 sec)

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

## 3. MODIFY made the column longer and removed its DEFAULT
<a id="3-modify-drops-default"></a>

MODIFY replaces the whole column definition. This ALTER TABLE was only meant to widen status from 10 to 20 characters, but DEFAULT 'NEW' was not repeated, so it disappeared.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · MODIFY made the column longer and removed its DEFAULT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE tasks (id INT AUTO_INCREMENT PRIMARY KEY, title VARCHAR(30), status VARCHAR(10) NOT NULL DEFAULT 'NEW');
INSERT INTO tasks (title) VALUES ('Backup');
-- only meant to make the column longer
ALTER TABLE tasks MODIFY status VARCHAR(20) NOT NULL;

-- [2] Reproduce · run as lab_a · expect ERROR 1364
INSERT INTO tasks (title) VALUES ('Restore test');

-- [3] Check the cause · run as lab_a
SELECT * FROM tasks;
SHOW COLUMNS FROM tasks LIKE 'status';

-- [4] Fix · run as lab_a
ALTER TABLE tasks MODIFY status VARCHAR(20) NOT NULL DEFAULT 'NEW';

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO tasks (title) VALUES ('Restore test');
SELECT * FROM tasks;
```

Actual error output:

```
ERROR 1364 (HY000): Field 'status' doesn't have a default value
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+--------------+--------+
| id | title        | status |
+----+--------------+--------+
|  1 | Backup       | NEW    |
|  2 | Restore test | NEW    |
+----+--------------+--------+
2 rows in set (0.00 sec)
```

## 4. The primary key id column has no AUTO_INCREMENT
<a id="4-id-without-auto-increment"></a>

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
2 rows in set (0.00 sec)
```

## 5. A dump import stopped before the ALTER TABLE lines (no key, no AUTO_INCREMENT)
<a id="5-dump-import-stopped-early"></a>

Some dump files, phpMyAdmin exports among them, create plain tables first and add keys and AUTO_INCREMENT with ALTER TABLE at the end. If the import stops halfway, the rows are there but id cannot number itself. We wrote the first part of such a file by hand to reproduce it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · A dump import stopped before the ALTER TABLE lines (no key, no AUTO_INCREMENT)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
-- first part of a dump file: tables and rows only
CREATE TABLE posts (id INT NOT NULL, title VARCHAR(50) NOT NULL);
INSERT INTO posts (id, title) VALUES (1, 'Hello'), (2, 'Notice');
-- the import stopped here, before the ALTER TABLE lines at the end of the file

-- [2] Reproduce · run as lab_a · expect ERROR 1364
INSERT INTO posts (title) VALUES ('New post');

-- [3] Check the cause · run as lab_a
SHOW COLUMNS FROM posts;
SHOW INDEX FROM posts;

-- [4] Fix · run as lab_a
ALTER TABLE posts ADD PRIMARY KEY (id);
ALTER TABLE posts MODIFY id INT NOT NULL AUTO_INCREMENT;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO posts (title) VALUES ('New post');
SELECT * FROM posts;
```

Actual error output:

```
ERROR 1364 (HY000): Field 'id' doesn't have a default value
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+----------+
| id | title    |
+----+----------+
|  1 | Hello    |
|  2 | Notice   |
|  3 | New post |
+----+----------+
3 rows in set (0.00 sec)
```

## 6. The app stopped using a column, but the table still has it
<a id="6-old-column-left-behind"></a>

The new app version writes display_name and no longer mentions nickname. The old column is still in the table as NOT NULL without a default, so every new sign-up fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · The app stopped using a column, but the table still has it
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT AUTO_INCREMENT PRIMARY KEY, email VARCHAR(50) NOT NULL, nickname VARCHAR(30) NOT NULL);
INSERT INTO users (email, nickname) VALUES ('kim@x.com', 'Kim');
-- the new app version uses display_name instead of nickname
ALTER TABLE users ADD COLUMN display_name VARCHAR(30);
UPDATE users SET display_name = nickname;

-- [2] Reproduce · run as lab_a · expect ERROR 1364
INSERT INTO users (email, display_name) VALUES ('lee@x.com', 'Lee');

-- [3] Check the cause · run as lab_a
SELECT * FROM users;
SHOW COLUMNS FROM users;

-- [4] Fix · run as lab_a
ALTER TABLE users MODIFY nickname VARCHAR(30) NULL;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO users (email, display_name) VALUES ('lee@x.com', 'Lee');
SELECT * FROM users;
```

Actual error output:

```
ERROR 1364 (HY000): Field 'nickname' doesn't have a default value
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+-----------+----------+--------------+
| id | email     | nickname | display_name |
+----+-----------+----------+--------------+
|  1 | kim@x.com | Kim      | Kim          |
|  2 | lee@x.com | NULL     | Lee          |
+----+-----------+----------+--------------+
2 rows in set (0.00 sec)
```

## 7. created_at is NOT NULL without DEFAULT CURRENT_TIMESTAMP
<a id="7-created-at-without-default"></a>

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

## 8. The same TIMESTAMP DDL filled itself in on an old server
<a id="8-timestamp-implicit-default"></a>

With explicit_defaults_for_timestamp off, a TIMESTAMP NOT NULL column silently gets the current time as its default. With it on, as in MySQL 8.4, the same DDL creates a column with no default. We created one table each way.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · The same TIMESTAMP DDL filled itself in on an old server
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
-- old behaviour: TIMESTAMP columns get a default on their own
SET SESSION explicit_defaults_for_timestamp = OFF;
CREATE TABLE lab_a.log_old (id INT AUTO_INCREMENT PRIMARY KEY, msg VARCHAR(30), logged_at TIMESTAMP NOT NULL);
-- MySQL 8.4 default
SET SESSION explicit_defaults_for_timestamp = ON;
CREATE TABLE lab_a.log_new (id INT AUTO_INCREMENT PRIMARY KEY, msg VARCHAR(30), logged_at TIMESTAMP NOT NULL);

-- [2] Setup · run as lab_a
INSERT INTO log_old (msg) VALUES ('start');

-- [3] Reproduce · run as lab_a · expect ERROR 1364
INSERT INTO log_new (msg) VALUES ('start');

-- [4] Check the cause · run as lab_a
SELECT @@explicit_defaults_for_timestamp;
SELECT table_name, column_default, extra
FROM information_schema.columns
WHERE table_schema = DATABASE() AND column_name = 'logged_at'
ORDER BY table_name DESC;

-- [5] Fix · run as lab_a
ALTER TABLE log_new MODIFY logged_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP;

-- [6] After the fix · run as lab_a · expect no error
INSERT INTO log_new (msg) VALUES ('start');
SELECT id, msg, logged_at IS NOT NULL AS has_time FROM log_new;
```

Actual error output:

```
ERROR 1364 (HY000): Field 'logged_at' doesn't have a default value
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+-------+----------+
| id | msg   | has_time |
+----+-------+----------+
|  1 | start |        1 |
+----+-------+----------+
1 row in set (0.00 sec)
```

## 9. It used to work on a server without strict mode
<a id="9-worked-without-strict-mode"></a>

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
Query OK, 1 row affected (0.01 sec)

+----+------+-------+
| id | name | phone |
+----+------+-------+
|  1 | Kim  | NULL  |
|  2 | Lee  | NULL  |
+----+------+-------+
2 rows in set (0.00 sec)
```

## 10. Strict mode is off in the session, but a stored procedure still fails
<a id="10-procedure-keeps-strict-mode"></a>

MySQL saves the sql_mode in effect when a procedure is created and uses it every time the procedure runs. add_member was created in strict mode, so clearing sql_mode in the session before CALL changed nothing.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · Strict mode is off in the session, but a stored procedure still fails
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(30) NOT NULL, phone VARCHAR(20) NOT NULL);
CREATE PROCEDURE add_member(IN p_name VARCHAR(30))
  INSERT INTO members (name) VALUES (p_name);

-- [2] Reproduce · run as lab_a · expect ERROR 1364
SET SESSION sql_mode = '';
CALL add_member('Kim');

-- [3] Check the cause · run as lab_a
SET SESSION sql_mode = '';
SELECT @@SESSION.sql_mode = '' AS session_mode_empty;
SELECT routine_name, FIND_IN_SET('STRICT_TRANS_TABLES', sql_mode) > 0 AS created_in_strict
FROM information_schema.routines
WHERE routine_schema = DATABASE();

-- [4] Fix · run as lab_a
DROP PROCEDURE add_member;
CREATE PROCEDURE add_member(IN p_name VARCHAR(30), IN p_phone VARCHAR(20))
  INSERT INTO members (name, phone) VALUES (p_name, p_phone);

-- [5] After the fix · run as lab_a · expect no error
CALL add_member('Kim', '010-1111');
SELECT name, phone FROM members;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1364 (HY000): Field 'phone' doesn't have a default value
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+------+----------+
| name | phone    |
+------+----------+
| Kim  | 010-1111 |
+------+----------+
1 row in set (0.00 sec)
```

## 11. INSERT ... ON DUPLICATE KEY UPDATE with only the columns to change
<a id="11-upsert-existing-row"></a>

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
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+-------+----------+-----+
| sku   | name     | qty |
+-------+----------+-----+
| A-100 | Keyboard |   8 |
+-------+----------+-----+
1 row in set (0.00 sec)
```

## 12. REPLACE INTO with only the columns to change
<a id="12-replace-into-partial-row"></a>

REPLACE is not an UPDATE. It deletes the old row and inserts a new one, so the statement needs every NOT NULL column without a default. Here name is missing.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · REPLACE INTO with only the columns to change
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock (sku VARCHAR(10) PRIMARY KEY, name VARCHAR(50) NOT NULL, qty INT NOT NULL, memo VARCHAR(50));
INSERT INTO stock VALUES ('A-100', 'Keyboard', 5, 'shelf 3');

-- [2] Reproduce · run as lab_a · expect ERROR 1364
REPLACE INTO stock (sku, qty) VALUES ('A-100', 8);

-- [3] Check the cause · run as lab_a
START TRANSACTION;
-- what REPLACE does when name is given but memo is not
REPLACE INTO stock (sku, name, qty) VALUES ('A-100', 'Keyboard', 8);
SELECT * FROM stock;
ROLLBACK;
SELECT * FROM stock;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
UPDATE stock SET qty = 8 WHERE sku = 'A-100';
SELECT * FROM stock;
```

Actual error output:

```
ERROR 1364 (HY000): Field 'name' doesn't have a default value
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+-------+----------+-----+---------+
| sku   | name     | qty | memo    |
+-------+----------+-----+---------+
| A-100 | Keyboard |   8 | shelf 3 |
+-------+----------+-----+---------+
1 row in set (0.00 sec)
```

## 13. ALTER TABLE ... MODIFY removed AUTO_INCREMENT
<a id="13-modify-drops-auto-increment"></a>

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
Query OK, 1 row affected (0.00 sec)

+----+--------+
| id | amount |
+----+--------+
|  1 |    100 |
|  2 |    200 |
+----+--------+
2 rows in set (0.00 sec)
```

## 14. INSERT ... SELECT into an archive table with an extra column
<a id="14-insert-select-archive"></a>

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
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+--------+-------------+
| id | amount | archived_on |
+----+--------+-------------+
|  1 |    100 | 2026-12-25  |
|  2 |    200 | 2026-12-25  |
+----+--------+-------------+
2 rows in set (0.00 sec)
```

## 15. The column is INVISIBLE, so SELECT * does not show it
<a id="15-invisible-not-null-column"></a>

An INSERT without a column list only expects the visible columns. items looks like it has two columns, yet the error names tenant_id, which was added as NOT NULL INVISIBLE.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · The column is INVISIBLE, so SELECT * does not show it
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE items (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(20) NOT NULL);
INSERT INTO items VALUES (NULL, 'Pen');
ALTER TABLE items ADD COLUMN tenant_id INT NOT NULL INVISIBLE;
UPDATE items SET tenant_id = 7;

-- [2] Reproduce · run as lab_a · expect ERROR 1364
INSERT INTO items VALUES (NULL, 'Ink');

-- [3] Check the cause · run as lab_a
SELECT * FROM items;
SHOW COLUMNS FROM items;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO items (name, tenant_id) VALUES ('Ink', 7);
SELECT name, tenant_id FROM items;
```

Actual error output:

```
ERROR 1364 (HY000): Field 'tenant_id' doesn't have a default value
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+------+-----------+
| name | tenant_id |
+------+-----------+
| Pen  |         7 |
| Ink  |         7 |
+------+-----------+
2 rows in set (0.00 sec)
```

## 16. An UPDATE fires a trigger whose log-table INSERT misses a column
<a id="16-trigger-insert-audit-table"></a>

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
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+------------+-----------+-----------+-----------------+
| product_id | old_price | new_price | changed_by      |
+------------+-----------+-----------+-----------------+
|          1 |      1000 |      1200 | lab_a@127.0.0.1 |
+------------+-----------+-----------+-----------------+
1 row in set (0.00 sec)
```

## 17. A BEFORE INSERT trigger sets the value only for some rows
<a id="17-trigger-fills-only-some-rows"></a>

Kim (200) was saved without giving grade, because a trigger filled it in. Lee (10) failed. The trigger sets grade only when amount is 100 or more and does nothing otherwise.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · A BEFORE INSERT trigger sets the value only for some rows
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE TABLE lab_a.customers (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(20), amount INT, grade VARCHAR(10) NOT NULL);
DELIMITER $$
CREATE TRIGGER lab_a.customers_grade BEFORE INSERT ON lab_a.customers FOR EACH ROW
BEGIN
  IF NEW.amount >= 100 THEN
    SET NEW.grade = 'VIP';
  END IF;
END$$
DELIMITER ;

-- [2] Setup · run as lab_a
INSERT INTO customers (name, amount) VALUES ('Kim', 200);

-- [3] Reproduce · run as lab_a · expect ERROR 1364
INSERT INTO customers (name, amount) VALUES ('Lee', 10);

-- [4] Check the cause · run as lab_a
SELECT name, amount, grade FROM customers;
SELECT action_timing, event_manipulation, action_statement
FROM information_schema.triggers
WHERE trigger_schema = DATABASE() AND event_object_table = 'customers';

-- [5] Fix · run as lab_a
ALTER TABLE customers ALTER COLUMN grade SET DEFAULT 'BASIC';

-- [6] After the fix · run as lab_a · expect no error
INSERT INTO customers (name, amount) VALUES ('Lee', 10), ('Park', 300);
SELECT name, amount, grade FROM customers;
```

Actual error output:

```
ERROR 1364 (HY000): Field 'grade' doesn't have a default value
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+------+--------+-------+
| name | amount | grade |
+------+--------+-------+
| Kim  |    200 | VIP   |
| Lee  |     10 | BASIC |
| Park |    300 | VIP   |
+------+--------+-------+
3 rows in set (0.00 sec)
```

## 18. A TEXT column is NOT NULL with no default
<a id="18-text-column-no-default"></a>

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

## 19. A JSON column is NOT NULL and the INSERT leaves it out
<a id="19-json-not-null"></a>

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

## 20. A POINT column added for a SPATIAL index
<a id="20-spatial-point-column"></a>

A column in a SPATIAL index has to be NOT NULL, so map columns are often added that way. An INSERT written before the column existed then fails on location.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · A POINT column added for a SPATIAL index
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE shops (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(20) NOT NULL);
ALTER TABLE shops ADD COLUMN location POINT NOT NULL SRID 4326, ADD SPATIAL INDEX (location);

-- [2] Reproduce · run as lab_a · expect ERROR 1364
INSERT INTO shops (name) VALUES ('Seoul');

-- [3] Check the cause · run as lab_a
SHOW COLUMNS FROM shops;
SELECT index_name, column_name, index_type FROM information_schema.statistics
WHERE table_schema = DATABASE() AND table_name = 'shops';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO shops (name, location)
VALUES ('Seoul', ST_GeomFromText('POINT(37.5665 126.9780)', 4326));
SELECT name, ST_Latitude(location) AS lat, ST_Longitude(location) AS lng FROM shops;
```

Actual error output:

```
ERROR 1364 (HY000): Field 'location' doesn't have a default value
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+-------+---------+---------+
| name  | lat     | lng     |
+-------+---------+---------+
| Seoul | 37.5665 | 126.978 |
+-------+---------+---------+
1 row in set (0.00 sec)
```

## 21. A UUID primary key that nobody generates
<a id="21-uuid-primary-key"></a>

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

## 22. ADD PRIMARY KEY turned a nullable column into NOT NULL
<a id="22-primary-key-made-not-null"></a>

branch used to allow NULL, and INSERTs without it worked. After ADD PRIMARY KEY (branch, item), MySQL made both columns NOT NULL, so the same kind of INSERT now stops.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · ADD PRIMARY KEY turned a nullable column into NOT NULL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE prices (branch VARCHAR(5), item VARCHAR(10), price INT);
INSERT INTO prices (item, price) VALUES ('Pen', 900);
SHOW COLUMNS FROM prices;
UPDATE prices SET branch = 'HQ';
ALTER TABLE prices ADD PRIMARY KEY (branch, item);

-- [2] Reproduce · run as lab_a · expect ERROR 1364
INSERT INTO prices (item, price) VALUES ('Ink', 1500);

-- [3] Check the cause · run as lab_a
SHOW COLUMNS FROM prices;

-- [4] Fix · run as lab_a
ALTER TABLE prices ALTER COLUMN branch SET DEFAULT 'HQ';

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO prices (item, price) VALUES ('Ink', 1500);
SELECT * FROM prices;
```

Actual error output:

```
ERROR 1364 (HY000): Field 'branch' doesn't have a default value
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+--------+------+-------+
| branch | item | price |
+--------+------+-------+
| HQ     | Ink  |  1500 |
| HQ     | Pen  |   900 |
+--------+------+-------+
2 rows in set (0.00 sec)
```

## 23. Composite primary key: the line number is left out
<a id="23-composite-key-line-number"></a>

order_items has the key (order_id, line_no). Nothing numbers the lines automatically, so an INSERT with only the order and the item stops at line_no.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · Composite primary key: the line number is left out
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE order_items (order_id INT, line_no INT, item VARCHAR(20), PRIMARY KEY (order_id, line_no));
INSERT INTO order_items VALUES (501, 1, 'Pen');

-- [2] Reproduce · run as lab_a · expect ERROR 1364
INSERT INTO order_items (order_id, item) VALUES (501, 'Ink');

-- [3] Check the cause · run as lab_a
SHOW COLUMNS FROM order_items;
SELECT order_id, MAX(line_no) AS last_line FROM order_items WHERE order_id = 501 GROUP BY order_id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO order_items (order_id, line_no, item) VALUES (501, 2, 'Ink');
SELECT * FROM order_items;
```

Actual error output:

```
ERROR 1364 (HY000): Field 'line_no' doesn't have a default value
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----------+---------+------+
| order_id | line_no | item |
+----------+---------+------+
|      501 |       1 | Pen  |
|      501 |       2 | Ink  |
+----------+---------+------+
2 rows in set (0.00 sec)
```

## 24. updated_at has ON UPDATE CURRENT_TIMESTAMP but no DEFAULT
<a id="24-on-update-without-default"></a>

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
1 row in set (0.00 sec)
```

## 25. Writing DEFAULT for a column that has no default
<a id="25-default-keyword"></a>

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

## 26. UPDATE ... SET column = DEFAULT on a column with no default
<a id="26-update-set-default"></a>

1364 is not limited to INSERT. Here an UPDATE tries to reset status to its default, and the column has none.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · UPDATE ... SET column = DEFAULT on a column with no default
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE tickets (id INT AUTO_INCREMENT PRIMARY KEY, title VARCHAR(30), status VARCHAR(10) NOT NULL);
INSERT INTO tickets (title, status) VALUES ('Login fails', 'CLOSED');

-- [2] Reproduce · run as lab_a · expect ERROR 1364
UPDATE tickets SET status = DEFAULT WHERE id = 1;

-- [3] Check the cause · run as lab_a
SELECT * FROM tickets;
SHOW COLUMNS FROM tickets LIKE 'status';

-- [4] Fix · run as lab_a
ALTER TABLE tickets ALTER COLUMN status SET DEFAULT 'OPEN';

-- [5] After the fix · run as lab_a · expect no error
UPDATE tickets SET status = DEFAULT WHERE id = 1;
SELECT * FROM tickets;
```

Actual error output:

```
ERROR 1364 (HY000): Field 'status' doesn't have a default value
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+-------------+--------+
| id | title       | status |
+----+-------------+--------+
|  1 | Login fails | OPEN   |
+----+-------------+--------+
1 row in set (0.00 sec)
```

## 27. A column that allows NULL, after ALTER COLUMN ... DROP DEFAULT
<a id="27-nullable-drop-default"></a>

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
1 row in set (0.01 sec)
```

## 28. Adding an account with INSERT INTO mysql.user (Field 'ssl_cipher')
<a id="28-insert-into-mysql-user"></a>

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
Query OK, 0 rows affected (0.01 sec)

Query OK, 0 rows affected (0.00 sec)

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
