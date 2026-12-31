# MySQL ERROR 1305 (42000): FUNCTION lab_a.addtax does not exist

MySQL has no function, procedure or savepoint with the name shown in the message.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-31

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1305/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1305/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1305/)

## Causes

1. [Misspelled function name](#1-function-name-typo)
2. [NVL() from Oracle](#2-nvl-from-oracle)
3. [TO_CHAR() on a date](#3-to-char-from-oracle)
4. [GETDATE() and LEN() from SQL Server](#4-getdate-and-len-from-sql-server)
5. [STRING_AGG() or LISTAGG() to join rows into one string](#5-string-agg-from-postgresql)
6. [NEXTVAL() on a sequence](#6-nextval-sequence)
7. [Old spatial functions such as AsText() and GeomFromText()](#7-spatial-function-without-st)
8. [CALL of a procedure that lives in another database](#8-procedure-in-other-database)
9. [The database was copied, but its functions were not](#9-tables-copied-without-routines)
10. [CALL used on a function](#10-call-used-on-a-function)
11. [A procedure used in SELECT like a function](#11-procedure-used-in-select)
12. [Database and function name inside one pair of backticks](#12-one-pair-of-backticks)
13. [The procedure exists, but a function inside it was dropped](#13-procedure-calls-a-dropped-function)
14. [An INSERT fails because its trigger calls a missing function](#14-trigger-calls-a-missing-function)
15. [DROP PROCEDURE of a procedure that is not there](#15-drop-procedure-not-exists)
16. [GRANT EXECUTE ON PROCEDURE for something that is a function](#16-grant-execute-with-the-wrong-keyword)
17. [SAVEPOINT without START TRANSACTION](#17-savepoint-without-a-transaction)
18. [TRUNCATE or other DDL inside the transaction removed the savepoint](#18-savepoint-lost-after-ddl)
19. [Rolling back to an earlier savepoint removed the later one](#19-later-savepoint-removed-by-rollback)

## 1. Misspelled function name
<a id="1-function-name-typo"></a>

The function was created as add_tax, but the query called addtax. With the right name, add_tax(1000) returned 1100.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1305 · Misspelled function name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE FUNCTION lab_a.add_tax(p INT) RETURNS INT DETERMINISTIC
RETURN ROUND(p * 1.1);

-- [2] Reproduce · run as lab_a · expect ERROR 1305
SELECT addtax(1000) AS price;

-- [3] Check the cause · run as lab_a
SELECT ROUTINE_NAME, ROUTINE_TYPE FROM information_schema.ROUTINES WHERE ROUTINE_SCHEMA = DATABASE();

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT add_tax(1000) AS price;
```

Actual error output:

```
ERROR 1305 (42000): FUNCTION lab_a.addtax does not exist
```

After the fix:

```
+-------+
| price |
+-------+
|  1100 |
+-------+
1 row in set (0.00 sec)
```

## 2. NVL() from Oracle
<a id="2-nvl-from-oracle"></a>

MySQL has no NVL. The two-argument replacement is IFNULL(bonus, 0), which turned Lee's NULL bonus into 0.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1305 · NVL() from Oracle
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE emp (name VARCHAR(20), bonus INT);
INSERT INTO emp VALUES ('Kim', 100), ('Lee', NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1305
SELECT name, NVL(bonus, 0) AS bonus FROM emp;

-- [3] Check the cause · run as root
SELECT name FROM mysql.help_topic WHERE name IN ('NVL', 'IFNULL', 'COALESCE') ORDER BY name;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT name, IFNULL(bonus, 0) AS bonus FROM emp;
```

Actual error output:

```
ERROR 1305 (42000): FUNCTION lab_a.NVL does not exist
```

After the fix:

```
+------+-------+
| name | bonus |
+------+-------+
| Kim  |   100 |
| Lee  |     0 |
+------+-------+
2 rows in set (0.00 sec)
```

## 3. TO_CHAR() on a date
<a id="3-to-char-from-oracle"></a>

TO_CHAR is not a MySQL function. Use DATE_FORMAT, and change the pattern as well: YYYY-MM-DD becomes %Y-%m-%d. The query then returned 2026-12-31.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1305 · TO_CHAR() on a date
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, order_date DATETIME);
INSERT INTO orders VALUES (1, '2026-12-31 18:30:00');

-- [2] Reproduce · run as lab_a · expect ERROR 1305
SELECT id, TO_CHAR(order_date, 'YYYY-MM-DD') AS order_day FROM orders;

-- [3] Check the cause · run as root
SELECT name FROM mysql.help_topic WHERE name IN ('TO_CHAR', 'DATE_FORMAT', 'TO_DATE', 'STR_TO_DATE') ORDER BY name;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, DATE_FORMAT(order_date, '%Y-%m-%d') AS order_day FROM orders;
```

Actual error output:

```
ERROR 1305 (42000): FUNCTION lab_a.TO_CHAR does not exist
```

After the fix:

```
+----+------------+
| id | order_day  |
+----+------------+
|  1 | 2026-12-31 |
+----+------------+
1 row in set (0.00 sec)
```

## 4. GETDATE() and LEN() from SQL Server
<a id="4-getdate-and-len-from-sql-server"></a>

The query uses two SQL Server functions, but the message names only LEN. Fix that one alone and GETDATE is next.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1305 · GETDATE() and LEN() from SQL Server
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, name VARCHAR(20), joined DATETIME);
INSERT INTO members VALUES (1, '김민수', '2026-12-01 09:00:00');

-- [2] Reproduce · run as lab_a · expect ERROR 1305
SELECT name, LEN(name) AS name_len FROM members WHERE joined < GETDATE();

-- [3] Check the cause · run as root
SELECT name FROM mysql.help_topic WHERE name IN ('LEN', 'CHAR_LENGTH', 'LENGTH', 'GETDATE', 'NOW') ORDER BY name;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT name, CHAR_LENGTH(name) AS name_len, LENGTH(name) AS byte_len FROM members WHERE joined < NOW();
```

Actual error output:

```
ERROR 1305 (42000): FUNCTION lab_a.LEN does not exist
```

After the fix:

```
+-----------+----------+----------+
| name      | name_len | byte_len |
+-----------+----------+----------+
| 김민수    |        3 |        9 |
+-----------+----------+----------+
1 row in set (0.00 sec)
```

## 5. STRING_AGG() or LISTAGG() to join rows into one string
<a id="5-string-agg-from-postgresql"></a>

MySQL calls this GROUP_CONCAT. The separator is written after the keyword SEPARATOR instead of as a second argument, and ORDER BY goes inside the parentheses. Post 1 came back as mysql,sql.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1305 · STRING_AGG() or LISTAGG() to join rows into one string
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE tags (post_id INT, tag VARCHAR(20));
INSERT INTO tags VALUES (1, 'sql'), (1, 'mysql'), (2, 'java');

-- [2] Reproduce · run as lab_a · expect ERROR 1305
SELECT post_id, STRING_AGG(tag, ',') AS tags FROM tags GROUP BY post_id;

-- [3] Check the cause · run as root
SELECT name FROM mysql.help_topic WHERE name IN ('STRING_AGG', 'LISTAGG', 'GROUP_CONCAT') ORDER BY name;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT post_id, GROUP_CONCAT(tag ORDER BY tag SEPARATOR ',') AS tags FROM tags GROUP BY post_id;
```

Actual error output:

```
ERROR 1305 (42000): FUNCTION lab_a.STRING_AGG does not exist
```

After the fix:

```
+---------+-----------+
| post_id | tags      |
+---------+-----------+
|       1 | mysql,sql |
|       2 | java      |
+---------+-----------+
2 rows in set (0.00 sec)
```

## 6. NEXTVAL() on a sequence
<a id="6-nextval-sequence"></a>

The INSERT asks a sequence for the next number. In MySQL the column itself hands out numbers through AUTO_INCREMENT.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1305 · NEXTVAL() on a sequence
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, item VARCHAR(20));
INSERT INTO orders VALUES (100, 'pen');

-- [2] Reproduce · run as lab_a · expect ERROR 1305
INSERT INTO orders (id, item) VALUES (NEXTVAL('order_seq'), 'note');

-- [3] Check the cause · run as lab_a
SELECT column_name, column_key, extra FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'orders' ORDER BY ordinal_position;

-- [4] Fix · run as lab_a
ALTER TABLE orders MODIFY id INT NOT NULL AUTO_INCREMENT;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO orders (item) VALUES ('note');
SELECT LAST_INSERT_ID() AS new_id;
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1305 (42000): FUNCTION lab_a.NEXTVAL does not exist
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+--------+
| new_id |
+--------+
|    101 |
+--------+
1 row in set (0.00 sec)

+-----+------+
| id  | item |
+-----+------+
| 100 | pen  |
| 101 | note |
+-----+------+
2 rows in set (0.00 sec)
```

## 7. Old spatial functions such as AsText() and GeomFromText()
<a id="7-spatial-function-without-st"></a>

AsText is an old name that MySQL 8.4 no longer has. Adding the ST_ prefix is enough: ST_AsText(location) returned POINT(127 37).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1305 · Old spatial functions such as AsText() and GeomFromText()
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE shops (name VARCHAR(20), location POINT NOT NULL);
INSERT INTO shops VALUES ('Main', ST_GeomFromText('POINT(127 37)'));

-- [2] Reproduce · run as lab_a · expect ERROR 1305
SELECT name, AsText(location) AS loc FROM shops;

-- [3] Check the cause · run as root
SELECT name FROM mysql.help_topic WHERE name IN ('ASTEXT', 'ST_ASTEXT', 'GEOMFROMTEXT', 'ST_GEOMFROMTEXT') ORDER BY name;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT name, ST_AsText(location) AS loc FROM shops;
```

Actual error output:

```
ERROR 1305 (42000): FUNCTION lab_a.AsText does not exist
```

After the fix:

```
+------+---------------+
| name | loc           |
+------+---------------+
| Main | POINT(127 37) |
+------+---------------+
1 row in set (0.00 sec)
```

## 8. CALL of a procedure that lives in another database
<a id="8-procedure-in-other-database"></a>

close_day was created in shop, and lab_a has EXECUTE on it. Without a prefix, CALL close_day() searches only the current database.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1305 · CALL of a procedure that lives in another database
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE PROCEDURE shop.close_day() SELECT 'closed' AS result;
GRANT EXECUTE ON shop.* TO lab_a;

-- [2] Reproduce · run as lab_a · expect ERROR 1305
CALL close_day();

-- [3] Check the cause · run as lab_a
SELECT DATABASE();
SELECT ROUTINE_SCHEMA, ROUTINE_NAME, ROUTINE_TYPE FROM information_schema.ROUTINES WHERE ROUTINE_NAME = 'close_day';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CALL shop.close_day();
```

Actual error output:

```
ERROR 1305 (42000): PROCEDURE lab_a.close_day does not exist
```

After the fix:

```
+--------+
| result |
+--------+
| closed |
+--------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 9. The database was copied, but its functions were not
<a id="9-tables-copied-without-routines"></a>

shop_new was made by copying the table from shop. The data arrived, the function add_tax did not, so a query that works in shop fails in shop_new.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1305 · The database was copied, but its functions were not
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE DATABASE shop_new;
CREATE TABLE shop.items (id INT PRIMARY KEY, price INT);
INSERT INTO shop.items VALUES (1, 1000);
CREATE FUNCTION shop.add_tax(p INT) RETURNS INT DETERMINISTIC
RETURN ROUND(p * 1.1);
CREATE TABLE shop_new.items AS SELECT * FROM shop.items;

-- [2] Reproduce · run as root · expect ERROR 1305
USE shop_new;
SELECT id, add_tax(price) AS price FROM items;

-- [3] Check the cause · run as root
SELECT s.schema_name, COUNT(r.routine_name) AS routines FROM information_schema.schemata s LEFT JOIN information_schema.routines r ON r.routine_schema = s.schema_name WHERE s.schema_name IN ('shop', 'shop_new') GROUP BY s.schema_name ORDER BY s.schema_name;

-- [4] Fix · run as root
CREATE FUNCTION shop_new.add_tax(p INT) RETURNS INT DETERMINISTIC
RETURN ROUND(p * 1.1);

-- [5] After the fix · run as root · expect no error
USE shop_new;
SELECT id, add_tax(price) AS price FROM items;
```

Actual error output:

```
ERROR 1305 (42000): FUNCTION shop_new.add_tax does not exist
```

After the fix:

```
+----+-------+
| id | price |
+----+-------+
|  1 |  1100 |
+----+-------+
1 row in set (0.00 sec)
```

## 10. CALL used on a function
<a id="10-call-used-on-a-function"></a>

add_tax exists, but it is a function. CALL only looks for procedures, so the message says PROCEDURE lab_a.add_tax does not exist.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1305 · CALL used on a function
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE FUNCTION lab_a.add_tax(p INT) RETURNS INT DETERMINISTIC
RETURN ROUND(p * 1.1);

-- [2] Reproduce · run as lab_a · expect ERROR 1305
CALL add_tax(1000);

-- [3] Check the cause · run as lab_a
SELECT ROUTINE_NAME, ROUTINE_TYPE FROM information_schema.ROUTINES WHERE ROUTINE_SCHEMA = DATABASE();

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT add_tax(1000) AS price;
```

Actual error output:

```
ERROR 1305 (42000): PROCEDURE lab_a.add_tax does not exist
```

After the fix:

```
+-------+
| price |
+-------+
|  1100 |
+-------+
1 row in set (0.00 sec)
```

## 11. A procedure used in SELECT like a function
<a id="11-procedure-used-in-select"></a>

total_qty is a procedure with an OUT parameter, so SELECT total_qty() finds no function of that name.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1305 · A procedure used in SELECT like a function
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock (item VARCHAR(20), qty INT);
INSERT INTO stock VALUES ('pen', 3), ('note', 4);

-- [2] Setup · run as root
CREATE PROCEDURE lab_a.total_qty(OUT p_total INT) SELECT SUM(qty) INTO p_total FROM lab_a.stock;

-- [3] Reproduce · run as lab_a · expect ERROR 1305
SELECT total_qty();

-- [4] Check the cause · run as lab_a
SELECT ROUTINE_NAME, ROUTINE_TYPE FROM information_schema.ROUTINES WHERE ROUTINE_SCHEMA = DATABASE();
SELECT PARAMETER_MODE, PARAMETER_NAME, DATA_TYPE FROM information_schema.PARAMETERS WHERE SPECIFIC_SCHEMA = DATABASE() AND SPECIFIC_NAME = 'total_qty';

-- [5] Fix: run the corrected statement · run as lab_a · expect no error
CALL total_qty(@total);
SELECT @total;
```

Actual error output:

```
ERROR 1305 (42000): FUNCTION lab_a.total_qty does not exist
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+--------+
| @total |
+--------+
|      7 |
+--------+
1 row in set (0.00 sec)
```

## 12. Database and function name inside one pair of backticks
<a id="12-one-pair-of-backticks"></a>

With one pair of backticks around lab_a.add_tax, MySQL reads a single name that contains a dot. That is why the message shows the database twice: lab_a.lab_a.add_tax.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1305 · Database and function name inside one pair of backticks
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE FUNCTION lab_a.add_tax(p INT) RETURNS INT DETERMINISTIC
RETURN ROUND(p * 1.1);

-- [2] Reproduce · run as lab_a · expect ERROR 1305
SELECT `lab_a.add_tax`(1000) AS price;

-- [3] Check the cause · run as lab_a
SELECT ROUTINE_SCHEMA, ROUTINE_NAME FROM information_schema.ROUTINES WHERE ROUTINE_SCHEMA = 'lab_a';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT `lab_a`.`add_tax`(1000) AS price;
```

Actual error output:

```
ERROR 1305 (42000): FUNCTION lab_a.lab_a.add_tax does not exist
```

After the fix:

```
+-------+
| price |
+-------+
|  1100 |
+-------+
1 row in set (0.00 sec)
```

## 13. The procedure exists, but a function inside it was dropped
<a id="13-procedure-calls-a-dropped-function"></a>

The call was CALL show_price(1000), yet the message is about add_tax. MySQL did not object when the function was dropped. The procedure failed only when it ran.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1305 · The procedure exists, but a function inside it was dropped
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE FUNCTION lab_a.add_tax(p INT) RETURNS INT DETERMINISTIC
RETURN ROUND(p * 1.1);
CREATE PROCEDURE lab_a.show_price(p INT) SELECT lab_a.add_tax(p) AS price;
DROP FUNCTION lab_a.add_tax;

-- [2] Reproduce · run as lab_a · expect ERROR 1305
CALL show_price(1000);

-- [3] Check the cause · run as root
SELECT ROUTINE_NAME, ROUTINE_TYPE, ROUTINE_DEFINITION FROM information_schema.ROUTINES WHERE ROUTINE_SCHEMA = 'lab_a' AND ROUTINE_DEFINITION LIKE '%add_tax%';

-- [4] Fix · run as root
CREATE FUNCTION lab_a.add_tax(p INT) RETURNS INT DETERMINISTIC
RETURN ROUND(p * 1.1);

-- [5] After the fix · run as lab_a · expect no error
CALL show_price(1000);
```

Actual error output:

```
ERROR 1305 (42000): FUNCTION lab_a.add_tax does not exist
```

After the fix:

```
+-------+
| price |
+-------+
|  1100 |
+-------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 14. An INSERT fails because its trigger calls a missing function
<a id="14-trigger-calls-a-missing-function"></a>

The INSERT has no function in it at all. The BEFORE INSERT trigger on sales calls add_tax, which had been dropped, and the row was not saved.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1305 · An INSERT fails because its trigger calls a missing function
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE sales (id INT PRIMARY KEY, price INT, price_with_tax INT);

-- [2] Setup · run as root
CREATE FUNCTION lab_a.add_tax(p INT) RETURNS INT DETERMINISTIC
RETURN ROUND(p * 1.1);
CREATE TRIGGER lab_a.sales_bi BEFORE INSERT ON lab_a.sales FOR EACH ROW SET NEW.price_with_tax = lab_a.add_tax(NEW.price);
DROP FUNCTION lab_a.add_tax;

-- [3] Reproduce · run as lab_a · expect ERROR 1305
INSERT INTO sales (id, price) VALUES (1, 1000);

-- [4] Check the cause · run as lab_a
SELECT TRIGGER_NAME, EVENT_MANIPULATION, ACTION_STATEMENT FROM information_schema.TRIGGERS WHERE EVENT_OBJECT_SCHEMA = 'lab_a' AND EVENT_OBJECT_TABLE = 'sales';

-- [5] Fix · run as root
CREATE FUNCTION lab_a.add_tax(p INT) RETURNS INT DETERMINISTIC
RETURN ROUND(p * 1.1);

-- [6] After the fix · run as lab_a · expect no error
INSERT INTO sales (id, price) VALUES (1, 1000);
SELECT * FROM sales;
```

Actual error output:

```
ERROR 1305 (42000): FUNCTION lab_a.add_tax does not exist
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+-------+----------------+
| id | price | price_with_tax |
+----+-------+----------------+
|  1 |  1000 |           1100 |
+----+-------+----------------+
1 row in set (0.00 sec)
```

## 15. DROP PROCEDURE of a procedure that is not there
<a id="15-drop-procedure-not-exists"></a>

A deploy script that drops before it creates stops here on a new server.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1305 · DROP PROCEDURE of a procedure that is not there
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1305
DROP PROCEDURE close_day;

-- [2] Check the cause · run as lab_a
SHOW PROCEDURE STATUS WHERE Db = 'lab_a';

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
DROP PROCEDURE IF EXISTS close_day;
SHOW WARNINGS;
```

Actual error output:

```
ERROR 1305 (42000): PROCEDURE lab_a.close_day does not exist
```

After the fix:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

+-------+------+------------------------------------------+
| Level | Code | Message                                  |
+-------+------+------------------------------------------+
| Note  | 1305 | PROCEDURE lab_a.close_day does not exist |
+-------+------+------------------------------------------+
1 row in set (0.01 sec)
```

## 16. GRANT EXECUTE ON PROCEDURE for something that is a function
<a id="16-grant-execute-with-the-wrong-keyword"></a>

The GRANT has to name the right kind of routine. add_tax is a function, so ON PROCEDURE lab_a.add_tax does not find it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1305 · GRANT EXECUTE ON PROCEDURE for something that is a function
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE FUNCTION lab_a.add_tax(p INT) RETURNS INT DETERMINISTIC
RETURN ROUND(p * 1.1);

-- [2] Reproduce · run as root · expect ERROR 1305
GRANT EXECUTE ON PROCEDURE lab_a.add_tax TO lab_b;

-- [3] Check the cause · run as root
SELECT ROUTINE_SCHEMA, ROUTINE_NAME, ROUTINE_TYPE FROM information_schema.ROUTINES WHERE ROUTINE_NAME = 'add_tax';

-- [4] Fix: run the corrected statement · run as root · expect no error
GRANT EXECUTE ON FUNCTION lab_a.add_tax TO lab_b;
SHOW GRANTS FOR lab_b;
```

Actual error output:

```
ERROR 1305 (42000): PROCEDURE add_tax does not exist
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+------------------------------------------------------------+
| Grants for lab_b@%                                         |
+------------------------------------------------------------+
| GRANT USAGE ON *.* TO `lab_b`@`%`                          |
| GRANT ALL PRIVILEGES ON `lab_b`.* TO `lab_b`@`%`           |
| GRANT EXECUTE ON FUNCTION `lab_a`.`add_tax` TO `lab_b`@`%` |
+------------------------------------------------------------+
3 rows in set (0.00 sec)
```

## 17. SAVEPOINT without START TRANSACTION
<a id="17-savepoint-without-a-transaction"></a>

SAVEPOINT itself reported OK, which is misleading. With autocommit on and no open transaction, the savepoint is gone as soon as that statement ends. The UPDATE was then saved at once, and there was nothing to roll back to.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1305 · SAVEPOINT without START TRANSACTION
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock (id INT PRIMARY KEY, qty INT);
INSERT INTO stock VALUES (1, 10);

-- [2] Reproduce · run as lab_a · expect ERROR 1305
SAVEPOINT before_update;
UPDATE stock SET qty = 0 WHERE id = 1;
ROLLBACK TO SAVEPOINT before_update;

-- [3] Check the cause · run as lab_a
SELECT @@autocommit;
SELECT * FROM stock;

-- [4] Fix · run as lab_a
UPDATE stock SET qty = 10 WHERE id = 1;

-- [5] After the fix · run as lab_a · expect no error
START TRANSACTION;
SAVEPOINT before_update;
UPDATE stock SET qty = 0 WHERE id = 1;
ROLLBACK TO SAVEPOINT before_update;
COMMIT;
SELECT * FROM stock;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

ERROR 1305 (42000): SAVEPOINT before_update does not exist
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+----+------+
| id | qty  |
+----+------+
|  1 |   10 |
+----+------+
1 row in set (0.00 sec)
```

## 18. TRUNCATE or other DDL inside the transaction removed the savepoint
<a id="18-savepoint-lost-after-ddl"></a>

The transaction was opened correctly, but TRUNCATE TABLE stock_work sits between the savepoint and the rollback. TRUNCATE commits the open transaction, and the savepoint goes with it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1305 · TRUNCATE or other DDL inside the transaction removed the savepoint
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock (id INT PRIMARY KEY, qty INT);
CREATE TABLE stock_work (id INT, qty INT);
INSERT INTO stock VALUES (1, 10);

-- [2] Reproduce · run as lab_a · expect ERROR 1305
START TRANSACTION;
SAVEPOINT before_update;
UPDATE stock SET qty = 0 WHERE id = 1;
TRUNCATE TABLE stock_work;
ROLLBACK TO SAVEPOINT before_update;

-- [3] Check the cause · run as lab_a
SELECT * FROM stock;

-- [4] Fix · run as lab_a
UPDATE stock SET qty = 10 WHERE id = 1;

-- [5] After the fix · run as lab_a · expect no error
TRUNCATE TABLE stock_work;
START TRANSACTION;
SAVEPOINT before_update;
UPDATE stock SET qty = 0 WHERE id = 1;
ROLLBACK TO SAVEPOINT before_update;
COMMIT;
SELECT * FROM stock;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

Query OK, 0 rows affected (0.03 sec)

ERROR 1305 (42000): SAVEPOINT before_update does not exist
```

After the fix:

```
Query OK, 0 rows affected (0.03 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+----+------+
| id | qty  |
+----+------+
|  1 |   10 |
+----+------+
1 row in set (0.00 sec)
```

## 19. Rolling back to an earlier savepoint removed the later one
<a id="19-later-savepoint-removed-by-rollback"></a>

step2 was set after step1. ROLLBACK TO SAVEPOINT step1 undid everything after step1, including the savepoint step2.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1305 · Rolling back to an earlier savepoint removed the later one
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE steps (id INT PRIMARY KEY, status VARCHAR(10));
INSERT INTO steps VALUES (1, 'new'), (2, 'new');

-- [2] Reproduce · run as lab_a · expect ERROR 1305
START TRANSACTION;
SAVEPOINT step1;
UPDATE steps SET status = 'done' WHERE id = 1;
SAVEPOINT step2;
UPDATE steps SET status = 'done' WHERE id = 2;
ROLLBACK TO SAVEPOINT step1;
ROLLBACK TO SAVEPOINT step2;

-- [3] Check the cause · run as lab_a
SELECT * FROM steps;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
START TRANSACTION;
SAVEPOINT step1;
UPDATE steps SET status = 'done' WHERE id = 1;
SAVEPOINT step2;
UPDATE steps SET status = 'done' WHERE id = 2;
ROLLBACK TO SAVEPOINT step2;
COMMIT;
SELECT * FROM steps;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

Query OK, 0 rows affected (0.00 sec)

ERROR 1305 (42000): SAVEPOINT step2 does not exist
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+----+--------+
| id | status |
+----+--------+
|  1 | done   |
|  2 | new    |
+----+--------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1305](https://errorfixlab.96ssg.com/en/mysql-1305/). Outputs are copied from the verification run, not written by hand.
