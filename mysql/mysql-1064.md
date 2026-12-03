# MySQL ERROR 1064 (42000): You have an error in your SQL syntax

MySQL could not parse the statement; the text after near '…' is where parsing stopped.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1064/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1064/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1064/)

## Causes

1. [A reserved word such as rank used as a column name](#1-reserved-word-column)
2. [A comma left before FROM](#2-trailing-comma)
3. [GRANT ... IDENTIFIED BY on MySQL 8 (the 5.7 way to create a user)](#3-grant-identified-by)
4. [CREATE PROCEDURE without DELIMITER (semicolons inside BEGIN ... END)](#4-procedure-without-delimiter)
5. [Table name wrapped in single quotes ('order')](#5-quoted-table-name)
6. [SQL Server syntax (TOP) in MySQL](#6-other-dbms-syntax)

## 1. A reserved word such as rank used as a column name
<a id="1-reserved-word-column"></a>

RANK became a reserved word in MySQL 8.0 (window functions), so rank INT in CREATE TABLE fails, even though the same DDL worked on MySQL 5.7. information_schema.keywords shows RESERVED = 1. Check any suspicious name the same way.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · A reserved word such as rank used as a column name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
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
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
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

## 3. GRANT ... IDENTIFIED BY on MySQL 8 (the 5.7 way to create a user)
<a id="3-grant-identified-by"></a>

Following old 5.7 docs, GRANT ALL PRIVILEGES ON shop.* TO 'app_user'@'%' IDENTIFIED BY '...' fails with 1064 near IDENTIFIED BY. Since MySQL 8.0, GRANT no longer creates users and does not accept IDENTIFIED BY.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · GRANT ... IDENTIFIED BY on MySQL 8 (the 5.7 way to create a user)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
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
2 rows in set (0.01 sec)
```

## 4. CREATE PROCEDURE without DELIMITER (semicolons inside BEGIN ... END)
<a id="4-procedure-without-delimiter"></a>

The mysql client sends everything up to a ; as one statement. So only CREATE PROCEDURE ... BEGIN UPDATE ... WHERE id = p_id; reached the server and failed with near '' at line 3 (the statement just ends). The leftover pieces ran on their own: the SELECT got Unknown column 'p_id' (1054) and the final END got another 1064.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · CREATE PROCEDURE without DELIMITER (semicolons inside BEGIN ... END)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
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

## 5. Table name wrapped in single quotes ('order')
<a id="5-quoted-table-name"></a>

To use the reserved word order as a table name, the query wrapped it in single quotes, INSERT INTO 'order' ..., and failed near 'order' (id, amount) .... In MySQL, single quotes make a string value, which cannot stand where a table name goes.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · Table name wrapped in single quotes ('order')
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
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

## 6. SQL Server syntax (TOP) in MySQL
<a id="6-other-dbms-syntax"></a>

SELECT TOP 2 is SQL Server syntax. MySQL reads TOP as a column name and then fails at 2 name, …. SELECT VERSION() confirms you are on MySQL (8.4.13 here). Syntax copied from examples for other databases fails the same way.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1064 · SQL Server syntax (TOP) in MySQL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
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

---
Source: [ErrorFixLab — 1064](https://errorfixlab.96ssg.com/en/mysql-1064/). Outputs are copied from the verification run, not written by hand.
