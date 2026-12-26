# MySQL ERROR 1064 (42000): You have an error in your SQL syntax

MySQL could not parse the statement; the text after near '…' is where parsing stopped.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-26

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1064/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1064/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1064/)

## Causes

1. [A reserved word such as rank used as a column name](#1-reserved-word-column)
2. [A comma left before FROM](#2-trailing-comma)
3. [Missing comma between two column definitions](#3-missing-comma-between-columns)
4. [An apostrophe inside a string value (D'Angelo)](#4-apostrophe-in-value)
5. [INSERT ... VALUES with a WHERE clause](#5-insert-with-where)
6. [Hyphen in a database or table name (my-shop)](#6-hyphen-in-name)
7. [IN () with an empty list built by the application](#7-empty-in-list)
8. [ALTER TABLE ... ADD COLUMN IF NOT EXISTS (MariaDB syntax)](#8-add-column-if-not-exists)
9. [CREATE INDEX IF NOT EXISTS (not in MySQL 8.4)](#9-create-index-if-not-exists)
10. [Dropping two columns with one DROP COLUMN](#10-drop-two-columns-one-drop)
11. [COMMENT ON COLUMN (Oracle/PostgreSQL syntax)](#11-comment-on-column)
12. [CREATE PROCEDURE without DELIMITER (semicolons inside BEGIN ... END)](#12-procedure-without-delimiter)
13. [IF ... THEN run outside a stored procedure](#13-if-outside-procedure)
14. [GRANT ... IDENTIFIED BY on MySQL 8 (the 5.7 way to create a user)](#14-grant-identified-by)
15. [TYPE=InnoDB from an old tutorial or dump](#15-type-innodb-old-syntax)
16. [SET PASSWORD ... = PASSWORD('...') on MySQL 8](#16-password-function-removed)
17. [Table name wrapped in single quotes ('order')](#17-quoted-table-name)
18. [Table name in double quotes ("orders")](#18-double-quoted-table-name)
19. [UPDATE ... SET ... FROM (PostgreSQL / SQL Server syntax)](#19-update-from-join)
20. [PostgreSQL upsert ON CONFLICT ... DO UPDATE](#20-on-conflict-upsert)
21. [INSERT ... RETURNING id](#21-insert-returning)
22. [DELETE FROM ... JOIN without naming the table to delete from](#22-delete-join-without-target)
23. [A calculation in LIMIT or OFFSET (pagination)](#23-limit-expression)
24. [DEFAULT UUID() without parentheses](#24-default-uuid-without-parentheses)
25. [Table name passed as a ? placeholder](#25-table-name-placeholder)
26. [SQL Server syntax (TOP) in MySQL](#26-other-dbms-syntax)
27. [ILIKE for case-insensitive search (PostgreSQL)](#27-ilike-operator)
28. [CAST(... AS INT)](#28-cast-as-int)
29. [CAST(... AS VARCHAR(10))](#29-cast-as-varchar)
30. [FULL OUTER JOIN, which MySQL does not have](#30-full-outer-join)
31. [SHOW MASTER STATUS on MySQL 8.4 (removed command)](#31-show-master-status-84)
32. [Comment written as --text without a space](#32-dash-comment-without-space)
33. [Invisible non-breaking space copied from a web page or chat](#33-non-breaking-space)

## 1. A reserved word such as rank used as a column name
<a id="1-reserved-word-column"></a>

RANK became a reserved word in MySQL 8.0 (window functions), so rank INT in CREATE TABLE fails, even though the same DDL worked on MySQL 5.7. information_schema.keywords shows RESERVED = 1. Check any suspicious name the same way.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · A reserved word such as rank used as a column name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1064
CREATE TABLE scores (id INT PRIMARY KEY, rank INT, score INT);

-- [2] Check the cause · run as lab_a
SELECT word, reserved FROM information_schema.keywords WHERE word = 'RANK';

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE scores (id INT PRIMARY KEY, `rank` INT, score INT);
SHOW COLUMNS FROM scores;
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'rank INT, score INT)' at line 1
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

+-------+------+------+-----+---------+-------+
| Field | Type | Null | Key | Default | Extra |
+-------+------+------+-----+---------+-------+
| id    | int  | NO   | PRI | NULL    |       |
| rank  | int  | YES  |     | NULL    |       |
| score | int  | YES  |     | NULL    |       |
+-------+------+------+-----+---------+-------+
3 rows in set (0.00 sec)
```

## 2. A comma left before FROM
<a id="2-trailing-comma"></a>

After removing a column from the SELECT list, a comma stays after email. MySQL then expects another column and finds FROM, so the message says near 'FROM users' at line 4. The mistake is at the end of line 3.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · A comma left before FROM
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, name VARCHAR(50), email VARCHAR(100));
INSERT INTO users VALUES (1, 'Kim', 'kim@example.com');

-- [2] Reproduce · run as lab_a · expect ERROR 1064
SELECT id,
       name,
       email,
FROM users;

-- [3] Check the cause · run as lab_a
SHOW COLUMNS FROM users;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id,
       name,
       email
FROM users;
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'FROM users' at line 4
```

After the fix:

```
+----+------+-----------------+
| id | name | email           |
+----+------+-----------------+
|  1 | Kim  | kim@example.com |
+----+------+-----------------+
1 row in set (0.00 sec)
```

## 3. Missing comma between two column definitions
<a id="3-missing-comma-between-columns"></a>

There is no comma after name VARCHAR(50) NOT NULL, so MySQL still expects more options for name and meets email instead. The message says near 'email VARCHAR(100), and at line 4, although line 4 is fine. The comma belongs at the end of line 3.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · Missing comma between two column definitions
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1064
CREATE TABLE members (
  id INT PRIMARY KEY,
  name VARCHAR(50) NOT NULL
  email VARCHAR(100),
  joined_on DATE
);

-- [2] Check the cause · run as lab_a
SHOW TABLES LIKE 'members';
SELECT word, reserved FROM information_schema.keywords WHERE word IN ('NAME', 'EMAIL');

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE members (
  id INT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  email VARCHAR(100),
  joined_on DATE
);
SHOW COLUMNS FROM members;
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'email VARCHAR(100),
  joined_on DATE
)' at line 4
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

+-----------+--------------+------+-----+---------+-------+
| Field     | Type         | Null | Key | Default | Extra |
+-----------+--------------+------+-----+---------+-------+
| id        | int          | NO   | PRI | NULL    |       |
| name      | varchar(50)  | NO   |     | NULL    |       |
| email     | varchar(100) | YES  |     | NULL    |       |
| joined_on | date         | YES  |     | NULL    |       |
+-----------+--------------+------+-----+---------+-------+
4 rows in set (0.01 sec)
```

## 4. An apostrophe inside a string value (D'Angelo)
<a id="4-apostrophe-in-value"></a>

'D'Angelo' ends at the second quote, so MySQL sees the string D followed by a stray Angelo. The message starts right there: near 'Angelo')'. The query works for most names and fails only for some, which is typical when SQL is built by joining strings.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · An apostrophe inside a string value (D'Angelo)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE contacts (id INT PRIMARY KEY, last_name VARCHAR(50));

-- [2] Reproduce · run as lab_a · expect ERROR 1064
INSERT INTO contacts (id, last_name) VALUES (1, 'D'Angelo');

-- [3] Check the cause · run as lab_a
SELECT QUOTE("D'Angelo") AS escaped_value;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO contacts (id, last_name) VALUES (1, 'D''Angelo');
PREPARE ins FROM 'INSERT INTO contacts (id, last_name) VALUES (?, ?)';
SET @id = 2, @name = "O'Neil";
EXECUTE ins USING @id, @name;
SELECT id, last_name FROM contacts ORDER BY id;
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'Angelo')' at line 1
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

Query OK, 0 rows affected (0.00 sec)
Statement prepared

Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

+----+-----------+
| id | last_name |
+----+-----------+
|  1 | D'Angelo  |
|  2 | O'Neil    |
+----+-----------+
2 rows in set (0.00 sec)
```

## 5. INSERT ... VALUES with a WHERE clause
<a id="5-insert-with-where"></a>

The goal was to fill in the phone number of customer 7, but the statement is INSERT ... VALUES (...) WHERE id = 7. INSERT adds a new row, so VALUES cannot be followed by a condition, and parsing stops at WHERE id = 7.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · INSERT ... VALUES with a WHERE clause
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50), phone VARCHAR(20));
INSERT INTO customers VALUES (7, 'Kim', NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1064
INSERT INTO customers (phone) VALUES ('010-1234-5678') WHERE id = 7;

-- [3] Check the cause · run as lab_a
SELECT id, name, phone FROM customers WHERE id = 7;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
UPDATE customers SET phone = '010-1234-5678' WHERE id = 7;
SELECT id, name, phone FROM customers WHERE id = 7;
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'WHERE id = 7' at line 1
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+------+---------------+
| id | name | phone         |
+----+------+---------------+
|  7 | Kim  | 010-1234-5678 |
+----+------+---------------+
1 row in set (0.00 sec)
```

## 6. Hyphen in a database or table name (my-shop)
<a id="6-hyphen-in-name"></a>

Without quotes, my-shop is read as my minus shop. The name ends at my, and the message starts exactly at the hyphen: near '-shop'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · Hyphen in a database or table name (my-shop)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as root · expect ERROR 1064
CREATE DATABASE my-shop;

-- [2] Check the cause · run as root
SELECT schema_name FROM information_schema.schemata WHERE schema_name LIKE 'my%shop';

-- [3] Fix: run the corrected statement · run as root · expect no error
CREATE DATABASE `my-shop`;
CREATE TABLE `my-shop`.items (id INT PRIMARY KEY);
SHOW TABLES FROM `my-shop`;
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near '-shop' at line 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

Query OK, 0 rows affected (0.01 sec)

+-------------------+
| Tables_in_my-shop |
+-------------------+
| items             |
+-------------------+
1 row in set (0.00 sec)
```

## 7. IN () with an empty list built by the application
<a id="7-empty-in-list"></a>

The code first collected the ids of cancelled orders and then pasted them into IN (...). There were none, so the server received IN (), which MySQL does not accept. The message shows only near ')', so print the final SQL to see it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · IN () with an empty list built by the application
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, status VARCHAR(10));
INSERT INTO orders VALUES (1, 'NEW'), (2, 'PAID');

-- [2] Reproduce · run as lab_a · expect ERROR 1064
SELECT id, status FROM orders WHERE id IN ();

-- [3] Check the cause · run as lab_a
SELECT COUNT(*) AS cancelled_orders, GROUP_CONCAT(id) AS id_list FROM orders WHERE status = 'CANCELLED';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, status FROM orders WHERE id IN (NULL);
SELECT id, status FROM orders WHERE id IN (1, 2);
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near ')' at line 1
```

After the fix:

```
Empty set (0.00 sec)

+----+--------+
| id | status |
+----+--------+
|  1 | NEW    |
|  2 | PAID   |
+----+--------+
2 rows in set (0.00 sec)
```

## 8. ALTER TABLE ... ADD COLUMN IF NOT EXISTS (MariaDB syntax)
<a id="8-add-column-if-not-exists"></a>

ADD COLUMN IF NOT EXISTS works in MariaDB, but MySQL 8.4 rejects it at near 'IF NOT EXISTS phone VARCHAR(20)'. MySQL has IF NOT EXISTS for CREATE TABLE, not for adding a column.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · ALTER TABLE ... ADD COLUMN IF NOT EXISTS (MariaDB syntax)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50));
INSERT INTO customers VALUES (1, 'Kim');

-- [2] Reproduce · run as lab_a · expect ERROR 1064
ALTER TABLE customers ADD COLUMN IF NOT EXISTS phone VARCHAR(20);

-- [3] Check the cause · run as lab_a
SELECT VERSION() AS version, COUNT(*) AS phone_columns FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'customers' AND column_name = 'phone';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET @ddl = IF((SELECT COUNT(*) FROM information_schema.columns WHERE table_schema = DATABASE() AND table_name = 'customers' AND column_name = 'phone') = 0, 'ALTER TABLE customers ADD COLUMN phone VARCHAR(20)', 'DO 0');
PREPARE s FROM @ddl;
EXECUTE s;
DEALLOCATE PREPARE s;
SHOW COLUMNS FROM customers;
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'IF NOT EXISTS phone VARCHAR(20)' at line 1
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
Statement prepared

Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0

Query OK, 0 rows affected (0.00 sec)

+-------+-------------+------+-----+---------+-------+
| Field | Type        | Null | Key | Default | Extra |
+-------+-------------+------+-----+---------+-------+
| id    | int         | NO   | PRI | NULL    |       |
| name  | varchar(50) | YES  |     | NULL    |       |
| phone | varchar(20) | YES  |     | NULL    |       |
+-------+-------------+------+-----+---------+-------+
3 rows in set (0.00 sec)
```

## 9. CREATE INDEX IF NOT EXISTS (not in MySQL 8.4)
<a id="9-create-index-if-not-exists"></a>

The message quotes IF NOT EXISTS ix_users_name ON users (name), so parsing stopped right after CREATE INDEX. MySQL 8.4 has no IF NOT EXISTS for indexes. Migration scripts written for PostgreSQL or MariaDB often include it so they can run twice.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · CREATE INDEX IF NOT EXISTS (not in MySQL 8.4)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(50), email VARCHAR(100), memo VARCHAR(100));
INSERT INTO users (name, email) VALUES ('Kim', 'kim@example.com');

-- [2] Reproduce · run as lab_a · expect ERROR 1064
CREATE INDEX IF NOT EXISTS ix_users_name ON users (name);

-- [3] Check the cause · run as lab_a
SELECT index_name, column_name FROM information_schema.statistics
WHERE table_schema = DATABASE() AND table_name = 'users';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE INDEX ix_users_name ON users (name);
SELECT index_name, column_name FROM information_schema.statistics
WHERE table_schema = DATABASE() AND table_name = 'users';
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'IF NOT EXISTS ix_users_name ON users (name)' at line 1
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)
Records: 0  Duplicates: 0  Warnings: 0

+---------------+-------------+
| INDEX_NAME    | COLUMN_NAME |
+---------------+-------------+
| ix_users_name | name        |
| PRIMARY       | id          |
+---------------+-------------+
2 rows in set (0.00 sec)
```

## 10. Dropping two columns with one DROP COLUMN
<a id="10-drop-two-columns-one-drop"></a>

ALTER TABLE users DROP COLUMN email, memo fails with near 'memo'. After the comma MySQL expects a new action such as DROP COLUMN or ADD, not a bare column name. Nothing was dropped: email is still there.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · Dropping two columns with one DROP COLUMN
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(50), email VARCHAR(100), memo VARCHAR(100));
INSERT INTO users (name, email) VALUES ('Kim', 'kim@example.com');

-- [2] Reproduce · run as lab_a · expect ERROR 1064
ALTER TABLE users DROP COLUMN email, memo;

-- [3] Check the cause · run as lab_a
SHOW COLUMNS FROM users;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE users DROP COLUMN email, DROP COLUMN memo;
SHOW COLUMNS FROM users;
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'memo' at line 1
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0

+-------+-------------+------+-----+---------+----------------+
| Field | Type        | Null | Key | Default | Extra          |
+-------+-------------+------+-----+---------+----------------+
| id    | int         | NO   | PRI | NULL    | auto_increment |
| name  | varchar(50) | YES  |     | NULL    |                |
+-------+-------------+------+-----+---------+----------------+
2 rows in set (0.00 sec)
```

## 11. COMMENT ON COLUMN (Oracle/PostgreSQL syntax)
<a id="11-comment-on-column"></a>

COMMENT ON COLUMN users.name IS 'customer name' is how Oracle and PostgreSQL add column comments. MySQL does not know this statement, so the message quotes it from the first word.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · COMMENT ON COLUMN (Oracle/PostgreSQL syntax)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(50), email VARCHAR(100), memo VARCHAR(100));
INSERT INTO users (name, email) VALUES ('Kim', 'kim@example.com');

-- [2] Reproduce · run as lab_a · expect ERROR 1064
COMMENT ON COLUMN users.name IS 'customer name';

-- [3] Check the cause · run as lab_a
SELECT column_name, column_type, column_comment FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'users' AND column_name = 'name';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE users MODIFY name VARCHAR(50) COMMENT 'customer name';
SELECT column_name, column_type, column_comment FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'users' AND column_name = 'name';
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'COMMENT ON COLUMN users.name IS 'customer name'' at line 1
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0

+-------------+-------------+----------------+
| COLUMN_NAME | COLUMN_TYPE | COLUMN_COMMENT |
+-------------+-------------+----------------+
| name        | varchar(50) | customer name  |
+-------------+-------------+----------------+
1 row in set (0.01 sec)
```

## 12. CREATE PROCEDURE without DELIMITER (semicolons inside BEGIN ... END)
<a id="12-procedure-without-delimiter"></a>

The mysql client sends everything up to a ; as one statement. So only CREATE PROCEDURE ... BEGIN UPDATE ... WHERE id = p_id; reached the server and failed with near '' at line 3 (the statement just ends). The leftover pieces ran on their own: the SELECT got Unknown column 'p_id' (1054) and the final END got another 1064.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · CREATE PROCEDURE without DELIMITER (semicolons inside BEGIN ... END)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, status VARCHAR(20));
INSERT INTO orders VALUES (1, 'NEW'), (2, 'PAID');

-- [2] Reproduce · run as lab_a · expect ERROR 1064
CREATE PROCEDURE close_order(IN p_id INT)
BEGIN
  UPDATE orders SET status = 'CLOSED' WHERE id = p_id;
  SELECT id, status FROM orders WHERE id = p_id;
END;

-- [3] Fix · run as lab_a
DELIMITER //
CREATE PROCEDURE close_order(IN p_id INT)
BEGIN
  UPDATE orders SET status = 'CLOSED' WHERE id = p_id;
  SELECT id, status FROM orders WHERE id = p_id;
END //
DELIMITER ;

-- [4] After the fix · run as lab_a · expect no error
CALL close_order(1);
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near '' at line 3
ERROR 1054 (42S22): Unknown column 'p_id' in 'where clause'
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'END' at line 1
```

After the fix:

```
+----+--------+
| id | status |
+----+--------+
|  1 | CLOSED |
+----+--------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 13. IF ... THEN run outside a stored procedure
<a id="13-if-outside-procedure"></a>

IF ... THEN ... END IF is only allowed inside a stored program (procedure, function, trigger, event). Run directly, it fails at the very first word, near 'IF NOT EXISTS (SELECT 1 .... There are two 1064 errors because the mysql client splits at ;, and the leftover END IF is sent as its own statement.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · IF ... THEN run outside a stored procedure
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE settings (name VARCHAR(30) PRIMARY KEY, val VARCHAR(50));

-- [2] Reproduce · run as lab_a · expect ERROR 1064
IF NOT EXISTS (SELECT 1 FROM settings WHERE name = 'theme') THEN
  INSERT INTO settings VALUES ('theme', 'dark');
END IF;

-- [3] Check the cause · run as lab_a
SELECT COUNT(*) AS theme_rows FROM settings WHERE name = 'theme';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO settings (name, val)
SELECT 'theme', 'dark'
WHERE NOT EXISTS (SELECT 1 FROM settings WHERE name = 'theme');
SELECT * FROM settings;
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'IF NOT EXISTS (SELECT 1 FROM settings WHERE name = 'theme') THEN
  INSERT INTO s' at line 1
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'END IF' at line 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)
Records: 1  Duplicates: 0  Warnings: 0

+-------+------+
| name  | val  |
+-------+------+
| theme | dark |
+-------+------+
1 row in set (0.00 sec)
```

## 14. GRANT ... IDENTIFIED BY on MySQL 8 (the 5.7 way to create a user)
<a id="14-grant-identified-by"></a>

Following old 5.7 docs, GRANT ALL PRIVILEGES ON shop.* TO 'app_user'@'%' IDENTIFIED BY '...' fails with 1064 near IDENTIFIED BY. Since MySQL 8.0, GRANT no longer creates users and does not accept IDENTIFIED BY.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · GRANT ... IDENTIFIED BY on MySQL 8 (the 5.7 way to create a user)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;

-- [2] Reproduce · run as root · expect ERROR 1064
GRANT ALL PRIVILEGES ON shop.* TO 'app_user'@'%' IDENTIFIED BY 'App#2026pw';

-- [3] Check the cause · run as root
SELECT VERSION() AS version;
SELECT user, host FROM mysql.user WHERE user = 'app_user';

-- [4] Fix · run as root
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App#2026pw';

-- [5] After the fix · run as root · expect no error
GRANT ALL PRIVILEGES ON shop.* TO 'app_user'@'%';
SHOW GRANTS FOR 'app_user'@'%';
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'IDENTIFIED BY 'App#2026pw'' at line 1
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+----------------------------------------------------+
| Grants for app_user@%                              |
+----------------------------------------------------+
| GRANT USAGE ON *.* TO `app_user`@`%`               |
| GRANT ALL PRIVILEGES ON `shop`.* TO `app_user`@`%` |
+----------------------------------------------------+
2 rows in set (0.00 sec)
```

## 15. TYPE=InnoDB from an old tutorial or dump
<a id="15-type-innodb-old-syntax"></a>

The error is at TYPE=InnoDB. Very old MySQL used TYPE= for the storage engine; current MySQL only accepts ENGINE=. The engine itself is fine.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · TYPE=InnoDB from an old tutorial or dump
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1064
CREATE TABLE logs (id INT PRIMARY KEY, msg VARCHAR(100)) TYPE=InnoDB;

-- [2] Check the cause · run as lab_a
SELECT engine, support FROM information_schema.engines WHERE engine = 'InnoDB';

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE logs (id INT PRIMARY KEY, msg VARCHAR(100)) ENGINE=InnoDB;
SELECT table_name, engine FROM information_schema.tables WHERE table_schema = DATABASE();
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'TYPE=InnoDB' at line 1
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

+------------+--------+
| TABLE_NAME | ENGINE |
+------------+--------+
| logs       | InnoDB |
+------------+--------+
1 row in set (0.00 sec)
```

## 16. SET PASSWORD ... = PASSWORD('...') on MySQL 8
<a id="16-password-function-removed"></a>

The PASSWORD() function was removed in MySQL 8.0, so the old way of changing a password stops at near 'PASSWORD('New#2026pw')'. Many "reset the root password" guides were written for 5.7 and still use it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · SET PASSWORD ... = PASSWORD('...') on MySQL 8
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER 'app_user'@'%' IDENTIFIED BY 'Old#2025pw';

-- [2] Reproduce · run as root · expect ERROR 1064
SET PASSWORD FOR 'app_user'@'%' = PASSWORD('New#2026pw');

-- [3] Check the cause · run as root
SELECT VERSION();
SELECT user, host, plugin FROM mysql.user WHERE user = 'app_user';

-- [4] Fix: run the corrected statement · run as root · expect no error
ALTER USER 'app_user'@'%' IDENTIFIED BY 'New#2026pw';
SHOW WARNINGS;
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'PASSWORD('New#2026pw')' at line 1
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

Empty set (0.00 sec)
```

## 17. Table name wrapped in single quotes ('order')
<a id="17-quoted-table-name"></a>

To use the reserved word order as a table name, the query wrapped it in single quotes, INSERT INTO 'order' ..., and failed near 'order' (id, amount) .... In MySQL, single quotes make a string value, which cannot stand where a table name goes.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · Table name wrapped in single quotes ('order')
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE `order` (id INT PRIMARY KEY, amount INT);

-- [2] Reproduce · run as lab_a · expect ERROR 1064
INSERT INTO 'order' (id, amount) VALUES (1, 5000);

-- [3] Check the cause · run as lab_a
SHOW TABLES;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO `order` (id, amount) VALUES (1, 5000);
SELECT * FROM `order`;
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near ''order' (id, amount) VALUES (1, 5000)' at line 1
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+--------+
| id | amount |
+----+--------+
|  1 |   5000 |
+----+--------+
1 row in set (0.00 sec)
```

## 18. Table name in double quotes ("orders")
<a id="18-double-quoted-table-name"></a>

CREATE TABLE "orders" is how you quote a name in Oracle and PostgreSQL. In MySQL, double quotes make a string, so the statement fails at "orders".

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · Table name in double quotes ("orders")
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1064
CREATE TABLE "orders" (id INT PRIMARY KEY, amount INT);

-- [2] Check the cause · run as lab_a
SELECT @@sql_mode;

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE `orders` (id INT PRIMARY KEY, amount INT);
SHOW TABLES;
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near '"orders" (id INT PRIMARY KEY, amount INT)' at line 1
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

+-----------------+
| Tables_in_lab_a |
+-----------------+
| orders          |
+-----------------+
1 row in set (0.00 sec)
```

## 19. UPDATE ... SET ... FROM (PostgreSQL / SQL Server syntax)
<a id="19-update-from-join"></a>

Updating a table from another table with UPDATE ... SET ... FROM works in PostgreSQL and SQL Server. MySQL stops at near 'FROM new_prices n ...'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · UPDATE ... SET ... FROM (PostgreSQL / SQL Server syntax)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, price INT);
CREATE TABLE new_prices (product_id INT PRIMARY KEY, price INT);
INSERT INTO products VALUES (1, 1000), (2, 2000);
INSERT INTO new_prices VALUES (1, 1100);

-- [2] Reproduce · run as lab_a · expect ERROR 1064
UPDATE products SET price = n.price FROM new_prices n WHERE n.product_id = products.id;

-- [3] Check the cause · run as lab_a
SELECT p.id, p.price AS old_price, n.price AS new_price FROM products p JOIN new_prices n ON n.product_id = p.id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
UPDATE products p JOIN new_prices n ON n.product_id = p.id SET p.price = n.price;
SELECT id, price FROM products ORDER BY id;
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'FROM new_prices n WHERE n.product_id = products.id' at line 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+-------+
| id | price |
+----+-------+
|  1 |  1100 |
|  2 |  2000 |
+----+-------+
2 rows in set (0.00 sec)
```

## 20. PostgreSQL upsert ON CONFLICT ... DO UPDATE
<a id="20-on-conflict-upsert"></a>

ON CONFLICT (id) DO UPDATE SET name = EXCLUDED.name is PostgreSQL syntax. The message points at CONFLICT on line 2; MySQL got as far as ON and stopped.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · PostgreSQL upsert ON CONFLICT ... DO UPDATE
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(50), email VARCHAR(100), memo VARCHAR(100));
INSERT INTO users (name, email) VALUES ('Kim', 'kim@example.com');

-- [2] Reproduce · run as lab_a · expect ERROR 1064
INSERT INTO users (id, name) VALUES (1, 'Kim Minsu')
ON CONFLICT (id) DO UPDATE SET name = EXCLUDED.name;

-- [3] Check the cause · run as lab_a
SELECT index_name, column_name, non_unique FROM information_schema.statistics
WHERE table_schema = DATABASE() AND table_name = 'users';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO users (id, name) VALUES (1, 'Kim Minsu') AS new
ON DUPLICATE KEY UPDATE name = new.name;
SELECT id, name FROM users;
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'CONFLICT (id) DO UPDATE SET name = EXCLUDED.name' at line 2
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)

+----+-----------+
| id | name      |
+----+-----------+
|  1 | Kim Minsu |
+----+-----------+
1 row in set (0.00 sec)
```

## 21. INSERT ... RETURNING id
<a id="21-insert-returning"></a>

RETURNING id works in PostgreSQL, Oracle and MariaDB, but MySQL 8.4 INSERT does not accept it. The rest of the INSERT is fine; the message points only at RETURNING id.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · INSERT ... RETURNING id
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(50), email VARCHAR(100), memo VARCHAR(100));
INSERT INTO users (name, email) VALUES ('Kim', 'kim@example.com');

-- [2] Reproduce · run as lab_a · expect ERROR 1064
INSERT INTO users (name) VALUES ('Lee') RETURNING id;

-- [3] Check the cause · run as lab_a
SELECT word, reserved FROM information_schema.keywords WHERE word IN ('RETURNING', 'RETURNS');

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO users (name) VALUES ('Lee');
SELECT LAST_INSERT_ID();
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'RETURNING id' at line 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+------------------+
| LAST_INSERT_ID() |
+------------------+
|                2 |
+------------------+
1 row in set (0.00 sec)
```

## 22. DELETE FROM ... JOIN without naming the table to delete from
<a id="22-delete-join-without-target"></a>

With a JOIN, MySQL has to know which table loses rows. DELETE FROM carts c JOIN customers u ... does not say so and stops at near 'JOIN customers u ON ....

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · DELETE FROM ... JOIN without naming the table to delete from
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, status VARCHAR(10));
CREATE TABLE carts (id INT PRIMARY KEY, customer_id INT);
INSERT INTO customers VALUES (1, 'ACTIVE'), (2, 'CLOSED');
INSERT INTO carts VALUES (10, 1), (11, 2), (12, 2);

-- [2] Reproduce · run as lab_a · expect ERROR 1064
DELETE FROM carts c JOIN customers u ON u.id = c.customer_id WHERE u.status = 'CLOSED';

-- [3] Check the cause · run as lab_a
SELECT c.* FROM carts c JOIN customers u ON u.id = c.customer_id WHERE u.status = 'CLOSED';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
DELETE c FROM carts c JOIN customers u ON u.id = c.customer_id WHERE u.status = 'CLOSED';
SELECT * FROM carts;
SELECT * FROM customers;
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'JOIN customers u ON u.id = c.customer_id WHERE u.status = 'CLOSED'' at line 1
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)

+----+-------------+
| id | customer_id |
+----+-------------+
| 10 |           1 |
+----+-------------+
1 row in set (0.00 sec)

+----+--------+
| id | status |
+----+--------+
|  1 | ACTIVE |
|  2 | CLOSED |
+----+--------+
2 rows in set (0.00 sec)
```

## 23. A calculation in LIMIT or OFFSET (pagination)
<a id="23-limit-expression"></a>

OFFSET (2 - 1) * 2 fails at near '(2 - 1) * 2'. In MySQL, LIMIT and OFFSET take plain numbers or placeholders (or variables inside a stored procedure), not expressions.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · A calculation in LIMIT or OFFSET (pagination)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE posts (id INT PRIMARY KEY, title VARCHAR(50));
INSERT INTO posts VALUES (1, 'One'), (2, 'Two'), (3, 'Three'), (4, 'Four'), (5, 'Five');

-- [2] Reproduce · run as lab_a · expect ERROR 1064
SELECT id, title FROM posts ORDER BY id LIMIT 2 OFFSET (2 - 1) * 2;

-- [3] Check the cause · run as lab_a
SELECT (2 - 1) * 2 AS offset_value;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET @page = 2, @size = 2;
SET @off = (@page - 1) * @size;
PREPARE pg FROM 'SELECT id, title FROM posts ORDER BY id LIMIT ? OFFSET ?';
EXECUTE pg USING @size, @off;
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near '(2 - 1) * 2' at line 1
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
Statement prepared

+----+-------+
| id | title |
+----+-------+
|  3 | Three |
|  4 | Four  |
+----+-------+
2 rows in set (0.00 sec)
```

## 24. DEFAULT UUID() without parentheses
<a id="24-default-uuid-without-parentheses"></a>

A function used as a column default must be wrapped in parentheses. DEFAULT UUID() stops at near 'UUID(), owner VARCHAR(30))'. CURRENT_TIMESTAMP is the exception people are used to, which is why this looks like it should work.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · DEFAULT UUID() without parentheses
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1064
CREATE TABLE api_keys (id CHAR(36) PRIMARY KEY DEFAULT UUID(), owner VARCHAR(30));

-- [2] Check the cause · run as lab_a
SELECT VERSION(), LENGTH(UUID()) AS uuid_length;

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE api_keys (id CHAR(36) PRIMARY KEY DEFAULT (UUID()), owner VARCHAR(30));
INSERT INTO api_keys (owner) VALUES ('Kim');
SELECT LENGTH(id) AS id_length, owner FROM api_keys;
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'UUID(), owner VARCHAR(30))' at line 1
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

Query OK, 1 row affected (0.00 sec)

+-----------+-------+
| id_length | owner |
+-----------+-------+
|        36 | Kim   |
+-----------+-------+
1 row in set (0.00 sec)
```

## 25. Table name passed as a ? placeholder
<a id="25-table-name-placeholder"></a>

A ? stands for a value, never for a table or column name. In FROM ? WHERE id > ? parsing stops at the first question mark, so the message reads near '? WHERE id > ?'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · Table name passed as a ? placeholder
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE sales_2026 (id INT PRIMARY KEY, amount INT);
INSERT INTO sales_2026 VALUES (1, 300), (2, 500);

-- [2] Reproduce · run as lab_a · expect ERROR 1064
PREPARE q FROM 'SELECT SUM(amount) AS total FROM ? WHERE id > ?';

-- [3] Check the cause · run as lab_a
PREPARE q FROM 'SELECT SUM(amount) AS total FROM sales_2026 WHERE id > ?';
SET @min_id = 0;
EXECUTE q USING @min_id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET @wanted = 'sales_2026';
SELECT CONCAT('SELECT SUM(amount) AS total FROM `', table_name, '` WHERE id > ?') INTO @stmt
FROM information_schema.tables WHERE table_schema = DATABASE() AND table_name = @wanted;
PREPARE q FROM @stmt;
SET @min_id = 0;
EXECUTE q USING @min_id;
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near '? WHERE id > ?' at line 1
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.01 sec)

Query OK, 0 rows affected (0.00 sec)
Statement prepared

Query OK, 0 rows affected (0.00 sec)

+-------+
| total |
+-------+
|   800 |
+-------+
1 row in set (0.00 sec)
```

## 26. SQL Server syntax (TOP) in MySQL
<a id="26-other-dbms-syntax"></a>

SELECT TOP 2 is SQL Server syntax. MySQL reads TOP as a column name and then fails at 2 name, …. SELECT VERSION() confirms you are on MySQL (8.4.13 here). Syntax copied from examples for other databases fails the same way.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · SQL Server syntax (TOP) in MySQL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, name VARCHAR(50), price INT);
INSERT INTO products VALUES (1, 'pen', 1000), (2, 'book', 15000), (3, 'bag', 30000);

-- [2] Reproduce · run as lab_a · expect ERROR 1064
SELECT TOP 2 name, price FROM products ORDER BY price DESC;

-- [3] Check the cause · run as lab_a
SELECT VERSION();

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT name, price FROM products ORDER BY price DESC LIMIT 2;
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near '2 name, price FROM products ORDER BY price DESC' at line 1
```

After the fix:

```
+------+-------+
| name | price |
+------+-------+
| bag  | 30000 |
| book | 15000 |
+------+-------+
2 rows in set (0.00 sec)
```

## 27. ILIKE for case-insensitive search (PostgreSQL)
<a id="27-ilike-operator"></a>

ILIKE is PostgreSQL's case-insensitive LIKE. MySQL has no such operator, so the error is at ILIKE 'kim%'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · ILIKE for case-insensitive search (PostgreSQL)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(50), email VARCHAR(100), memo VARCHAR(100));
INSERT INTO users (name, email) VALUES ('Kim', 'kim@example.com');

-- [2] Reproduce · run as lab_a · expect ERROR 1064
SELECT id, name FROM users WHERE name ILIKE 'kim%';

-- [3] Check the cause · run as lab_a
SELECT COLLATION(name) AS name_collation, 'Kim' LIKE 'kim%' AS like_ignores_case FROM users;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, name FROM users WHERE name LIKE 'kim%';
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'ILIKE 'kim%'' at line 1
```

After the fix:

```
+----+------+
| id | name |
+----+------+
|  1 | Kim  |
+----+------+
1 row in set (0.00 sec)
```

## 28. CAST(... AS INT)
<a id="28-cast-as-int"></a>

CAST(order_no AS INT) fails with near 'INT) AS no …'. You can declare an int column in MySQL, but INT is not a CAST target type. The same happens with INTEGER.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · CAST(... AS INT)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, order_no VARCHAR(10));
INSERT INTO orders VALUES (1, '0012'), (2, '0007');

-- [2] Reproduce · run as lab_a · expect ERROR 1064
SELECT id, CAST(order_no AS INT) AS no FROM orders ORDER BY no;

-- [3] Check the cause · run as lab_a
SELECT column_name, column_type FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'orders' ORDER BY ordinal_position;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, CAST(order_no AS SIGNED) AS no FROM orders ORDER BY no;
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'INT) AS no FROM orders ORDER BY no' at line 1
```

After the fix:

```
+----+------+
| id | no   |
+----+------+
|  2 |    7 |
|  1 |   12 |
+----+------+
2 rows in set (0.00 sec)
```

## 29. CAST(... AS VARCHAR(10))
<a id="29-cast-as-varchar"></a>

CAST(id AS VARCHAR(10)) fails at VARCHAR(10))). Columns can be varchar, but CAST in MySQL does not accept VARCHAR as a target. This is common in SQL copied from SQL Server.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · CAST(... AS VARCHAR(10))
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, order_no VARCHAR(10));
INSERT INTO orders VALUES (1, '0012'), (2, '0007');

-- [2] Reproduce · run as lab_a · expect ERROR 1064
SELECT CONCAT('ORD-', CAST(id AS VARCHAR(10))) AS label FROM orders;

-- [3] Check the cause · run as lab_a
SELECT column_name, column_type FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'orders' ORDER BY ordinal_position;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT CONCAT('ORD-', CAST(id AS CHAR(10))) AS label FROM orders;
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'VARCHAR(10))) AS label FROM orders' at line 1
```

After the fix:

```
+-------+
| label |
+-------+
| ORD-1 |
| ORD-2 |
+-------+
2 rows in set (0.00 sec)
```

## 30. FULL OUTER JOIN, which MySQL does not have
<a id="30-full-outer-join"></a>

MySQL has LEFT and RIGHT joins but no FULL OUTER JOIN, so the message starts at near 'FULL OUTER JOIN real_qty r ...'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · FULL OUTER JOIN, which MySQL does not have
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE plan_qty (item VARCHAR(10) PRIMARY KEY, qty INT);
CREATE TABLE real_qty (item VARCHAR(10) PRIMARY KEY, qty INT);
INSERT INTO plan_qty VALUES ('A', 10), ('B', 20);
INSERT INTO real_qty VALUES ('B', 18), ('C', 5);

-- [2] Reproduce · run as lab_a · expect ERROR 1064
SELECT p.item, p.qty AS plan_qty, r.item, r.qty AS real_qty
FROM plan_qty p FULL OUTER JOIN real_qty r ON r.item = p.item;

-- [3] Check the cause · run as lab_a
SELECT word, reserved FROM information_schema.keywords WHERE word IN ('FULL', 'LEFT', 'OUTER', 'RIGHT') ORDER BY word;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT p.item, p.qty AS plan_qty, r.qty AS real_qty
FROM plan_qty p LEFT JOIN real_qty r ON r.item = p.item
UNION ALL
SELECT r.item, NULL, r.qty
FROM real_qty r LEFT JOIN plan_qty p ON p.item = r.item
WHERE p.item IS NULL
ORDER BY item;
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'FULL OUTER JOIN real_qty r ON r.item = p.item' at line 2
```

After the fix:

```
+------+----------+----------+
| item | plan_qty | real_qty |
+------+----------+----------+
| A    |       10 |     NULL |
| B    |       20 |       18 |
| C    |     NULL |        5 |
+------+----------+----------+
3 rows in set (0.00 sec)
```

## 31. SHOW MASTER STATUS on MySQL 8.4 (removed command)
<a id="31-show-master-status-84"></a>

Backup and replication scripts that worked on 8.0 fail on 8.4 with near 'MASTER STATUS'. The command was removed and the new name is SHOW BINARY LOG STATUS.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · SHOW MASTER STATUS on MySQL 8.4 (removed command)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;

-- [2] Reproduce · run as root · expect ERROR 1064
SHOW MASTER STATUS;

-- [3] Check the cause · run as root
SELECT VERSION() AS version, @@log_bin AS log_bin;

-- [4] Fix: run the corrected statement · run as root · expect no error
SHOW BINARY LOG STATUS;
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'MASTER STATUS' at line 1
```

After the fix:

```
+---------------+----------+--------------+------------------+-------------------+
| File          | Position | Binlog_Do_DB | Binlog_Ignore_DB | Executed_Gtid_Set |
+---------------+----------+--------------+------------------+-------------------+
| binlog.000116 |    84682 |              |                  |                   |
+---------------+----------+--------------+------------------+-------------------+
1 row in set (0.00 sec)
```

## 32. Comment written as --text without a space
<a id="32-dash-comment-without-space"></a>

In MySQL, -- starts a comment only when a space (or another whitespace character) follows it. --remove last year is therefore sent as SQL, and the message starts at near '--remove last year. The DELETE below it did not run.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · Comment written as --text without a space
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE logs (id INT PRIMARY KEY, created_on DATE);
INSERT INTO logs VALUES (1, '2025-01-10'), (2, '2026-12-01');

-- [2] Reproduce · run as lab_a · expect ERROR 1064
--remove last year
DELETE FROM logs WHERE created_on < '2026-01-01';

-- [3] Check the cause · run as lab_a
SELECT * FROM logs;
SELECT 5--2 AS no_space;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
-- remove last year
DELETE FROM logs WHERE created_on < '2026-01-01';
SELECT * FROM logs;
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near '--remove last year
DELETE FROM logs WHERE created_on < '2026-01-01'' at line 1
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

+----+------------+
| id | created_on |
+----+------------+
|  2 | 2026-12-01 |
+----+------------+
1 row in set (0.00 sec)
```

## 33. Invisible non-breaking space copied from a web page or chat
<a id="33-non-breaking-space"></a>

The statement looks perfect and the message quotes all of it, near 'SELECT id, name FROM users'. The gap after SELECT is not a normal space but a non-breaking space (U+00A0), so MySQL sees one unknown word, SELECT id, glued together.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · Invisible non-breaking space copied from a web page or chat
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, name VARCHAR(50));
INSERT INTO users VALUES (1, 'Kim');

-- [2] Reproduce · run as lab_a · expect ERROR 1064
SELECT id, name FROM users;

-- [3] Check the cause · run as lab_a
SELECT HEX('SELECT id') AS pasted, HEX('SELECT id') AS typed;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, name FROM users;
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'SELECT id, name FROM users' at line 1
```

After the fix:

```
+----+------+
| id | name |
+----+------+
|  1 | Kim  |
+----+------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1064](https://errorfixlab.96ssg.com/en/mysql-1064/). Outputs are copied from the verification run, not written by hand.
