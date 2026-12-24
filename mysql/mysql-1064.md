# MySQL ERROR 1064 (42000): You have an error in your SQL syntax

MySQL could not parse the statement; the text after near '…' is where parsing stopped.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-24

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1064/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1064/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1064/)

## Causes

1. [A reserved word such as rank used as a column name](#1-reserved-word-column)
2. [A comma left before FROM](#2-trailing-comma)
3. [An apostrophe inside a string value (D'Angelo)](#3-apostrophe-in-value)
4. [IN () with an empty list built by the application](#4-empty-in-list)
5. [ALTER TABLE ... ADD COLUMN IF NOT EXISTS (MariaDB syntax)](#5-add-column-if-not-exists)
6. [CREATE PROCEDURE without DELIMITER (semicolons inside BEGIN ... END)](#6-procedure-without-delimiter)
7. [GRANT ... IDENTIFIED BY on MySQL 8 (the 5.7 way to create a user)](#7-grant-identified-by)
8. [Table name wrapped in single quotes ('order')](#8-quoted-table-name)
9. [UPDATE ... SET ... FROM (PostgreSQL / SQL Server syntax)](#9-update-from-join)
10. [A calculation in LIMIT or OFFSET (pagination)](#10-limit-expression)
11. [SQL Server syntax (TOP) in MySQL](#11-other-dbms-syntax)
12. [FULL OUTER JOIN, which MySQL does not have](#12-full-outer-join)
13. [SHOW MASTER STATUS on MySQL 8.4 (removed command)](#13-show-master-status-84)

## 1. A reserved word such as rank used as a column name
<a id="1-reserved-word-column"></a>

RANK became a reserved word in MySQL 8.0 (window functions), so rank INT in CREATE TABLE fails, even though the same DDL worked on MySQL 5.7. information_schema.keywords shows RESERVED = 1. Check any suspicious name the same way.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · A reserved word such as rank used as a column name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1064
CREATE TABLE scores (id INT PRIMARY KEY, rank INT, score INT);

-- [2] Check · run as lab_a
SELECT word, reserved FROM information_schema.keywords WHERE word = 'RANK';

-- [3] After the fix · run as lab_a · expect no error
CREATE TABLE scores (id INT PRIMARY KEY, `rank` INT, score INT);
SHOW COLUMNS FROM scores;
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'rank INT, score INT)' at line 1
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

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
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, name VARCHAR(50), email VARCHAR(100));
INSERT INTO users VALUES (1, 'Kim', 'kim@example.com');

-- [2] Reproduce · run as lab_a · expect ERROR 1064
SELECT id,
       name,
       email,
FROM users;

-- [3] Check · run as lab_a
SHOW COLUMNS FROM users;

-- [4] After the fix · run as lab_a · expect no error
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

## 3. An apostrophe inside a string value (D'Angelo)
<a id="3-apostrophe-in-value"></a>

'D'Angelo' ends at the second quote, so MySQL sees the string D followed by a stray Angelo. The message starts right there: near 'Angelo')'. The query works for most names and fails only for some, which is typical when SQL is built by joining strings.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · An apostrophe inside a string value (D'Angelo)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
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

## 4. IN () with an empty list built by the application
<a id="4-empty-in-list"></a>

The code first collected the ids of cancelled orders and then pasted them into IN (...). There were none, so the server received IN (), which MySQL does not accept. The message shows only near ')', so print the final SQL to see it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · IN () with an empty list built by the application
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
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

## 5. ALTER TABLE ... ADD COLUMN IF NOT EXISTS (MariaDB syntax)
<a id="5-add-column-if-not-exists"></a>

ADD COLUMN IF NOT EXISTS works in MariaDB, but MySQL 8.4 rejects it at near 'IF NOT EXISTS phone VARCHAR(20)'. MySQL has IF NOT EXISTS for CREATE TABLE, not for adding a column.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · ALTER TABLE ... ADD COLUMN IF NOT EXISTS (MariaDB syntax)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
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

## 6. CREATE PROCEDURE without DELIMITER (semicolons inside BEGIN ... END)
<a id="6-procedure-without-delimiter"></a>

The mysql client sends everything up to a ; as one statement. So only CREATE PROCEDURE ... BEGIN UPDATE ... WHERE id = p_id; reached the server and failed with near '' at line 3 (the statement just ends). The leftover pieces ran on their own: the SELECT got Unknown column 'p_id' (1054) and the final END got another 1064.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · CREATE PROCEDURE without DELIMITER (semicolons inside BEGIN ... END)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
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

## 7. GRANT ... IDENTIFIED BY on MySQL 8 (the 5.7 way to create a user)
<a id="7-grant-identified-by"></a>

Following old 5.7 docs, GRANT ALL PRIVILEGES ON shop.* TO 'app_user'@'%' IDENTIFIED BY '...' fails with 1064 near IDENTIFIED BY. Since MySQL 8.0, GRANT no longer creates users and does not accept IDENTIFIED BY.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · GRANT ... IDENTIFIED BY on MySQL 8 (the 5.7 way to create a user)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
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

## 8. Table name wrapped in single quotes ('order')
<a id="8-quoted-table-name"></a>

To use the reserved word order as a table name, the query wrapped it in single quotes, INSERT INTO 'order' ..., and failed near 'order' (id, amount) .... In MySQL, single quotes make a string value, which cannot stand where a table name goes.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · Table name wrapped in single quotes ('order')
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE `order` (id INT PRIMARY KEY, amount INT);

-- [2] Reproduce · run as lab_a · expect ERROR 1064
INSERT INTO 'order' (id, amount) VALUES (1, 5000);

-- [3] Check · run as lab_a
SHOW TABLES;

-- [4] After the fix · run as lab_a · expect no error
INSERT INTO `order` (id, amount) VALUES (1, 5000);
SELECT * FROM `order`;
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near ''order' (id, amount) VALUES (1, 5000)' at line 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+--------+
| id | amount |
+----+--------+
|  1 |   5000 |
+----+--------+
1 row in set (0.00 sec)
```

## 9. UPDATE ... SET ... FROM (PostgreSQL / SQL Server syntax)
<a id="9-update-from-join"></a>

Updating a table from another table with UPDATE ... SET ... FROM works in PostgreSQL and SQL Server. MySQL stops at near 'FROM new_prices n ...'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · UPDATE ... SET ... FROM (PostgreSQL / SQL Server syntax)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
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
Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+-------+
| id | price |
+----+-------+
|  1 |  1100 |
|  2 |  2000 |
+----+-------+
2 rows in set (0.00 sec)
```

## 10. A calculation in LIMIT or OFFSET (pagination)
<a id="10-limit-expression"></a>

OFFSET (2 - 1) * 2 fails at near '(2 - 1) * 2'. In MySQL, LIMIT and OFFSET take plain numbers or placeholders (or variables inside a stored procedure), not expressions.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · A calculation in LIMIT or OFFSET (pagination)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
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

## 11. SQL Server syntax (TOP) in MySQL
<a id="11-other-dbms-syntax"></a>

SELECT TOP 2 is SQL Server syntax. MySQL reads TOP as a column name and then fails at 2 name, …. SELECT VERSION() confirms you are on MySQL (8.4.13 here). Syntax copied from examples for other databases fails the same way.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · SQL Server syntax (TOP) in MySQL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, name VARCHAR(50), price INT);
INSERT INTO products VALUES (1, 'pen', 1000), (2, 'book', 15000), (3, 'bag', 30000);

-- [2] Reproduce · run as lab_a · expect ERROR 1064
SELECT TOP 2 name, price FROM products ORDER BY price DESC;

-- [3] Check · run as lab_a
SELECT VERSION();

-- [4] After the fix · run as lab_a · expect no error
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

## 12. FULL OUTER JOIN, which MySQL does not have
<a id="12-full-outer-join"></a>

MySQL has LEFT and RIGHT joins but no FULL OUTER JOIN, so the message starts at near 'FULL OUTER JOIN real_qty r ...'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · FULL OUTER JOIN, which MySQL does not have
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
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

## 13. SHOW MASTER STATUS on MySQL 8.4 (removed command)
<a id="13-show-master-status-84"></a>

Backup and replication scripts that worked on 8.0 fail on 8.4 with near 'MASTER STATUS'. The command was removed and the new name is SHOW BINARY LOG STATUS.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · SHOW MASTER STATUS on MySQL 8.4 (removed command)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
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
| binlog.000100 |    55362 |              |                  |                   |
+---------------+----------+--------------+------------------+-------------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1064](https://errorfixlab.96ssg.com/en/mysql-1064/). Outputs are copied from the verification run, not written by hand.
