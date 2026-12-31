# MySQL ERROR 1146 (42S02): Table doesn't exist

MySQL looked for the table in the database shown in the message and did not find a table with exactly that name.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-31

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1146/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1146/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1146/)

## Causes

1. [The table name is misspelled or the table was never created](#1-typo-or-missing)
2. [Table name case differs (Linux, lower_case_table_names = 0)](#2-case-sensitive-linux)
3. [The table is in a different database from the connection's default](#3-wrong-database)
4. [Database and table are wrapped in one pair of backticks](#4-backticks-around-database-and-table)
5. [Only the first table in the JOIN has its database name](#5-joined-table-without-database-name)
6. [The migration that creates the table has not run on this database](#6-migration-not-run)
7. [An earlier CREATE TABLE in the same script failed](#7-create-table-failed-earlier)
8. [WITH RECURSIVE is written as plain WITH](#8-recursive-keyword-missing)
9. [A CTE is used again in the next statement](#9-cte-used-in-the-next-statement)
10. [A CTE refers to another CTE defined after it](#10-cte-defined-after-it-is-used)
11. [A subquery in FROM is reused as if it were a table](#11-derived-table-reused-in-subquery)
12. [A trigger writes to a log table that was dropped](#12-trigger-missing-log-table)
13. [A stored procedure still uses the name from before RENAME TABLE](#13-procedure-uses-the-old-table-name)
14. [The procedure lives in a different database from its tables](#14-procedure-created-in-another-database)
15. [A procedure parameter is used as the table name](#15-procedure-parameter-as-table-name)
16. [The table for the new month has not been created](#16-monthly-table-not-created-yet)
17. [A temporary table created in another connection (CREATE TEMPORARY TABLE)](#17-temporary-table-other-session)
18. [A batch drops and recreates the table, and you queried in between](#18-table-dropped-and-reloaded-by-a-batch)
19. [The table prefix does not match (wp_ and others)](#19-table-prefix-differs)
20. [The table name has an invisible space in it](#20-space-in-front-of-the-table-name)
21. [An old tool reads mysql.proc, which MySQL 8.0 removed](#21-mysql-proc-removed-in-8)
22. [An Oracle dictionary view is used in MySQL](#22-oracle-user-tables)

## 1. The table name is misspelled or the table was never created
<a id="1-typo-or-missing"></a>

The real table is customers, but the query says customer.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1146 · The table name is misspelled or the table was never created
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');

-- [2] Reproduce · run as lab_a · expect ERROR 1146
SELECT COUNT(*) FROM customer;

-- [3] Check the cause · run as lab_a
SHOW TABLES LIKE 'customer%';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT COUNT(*) FROM customers;
```

Actual error output:

```
ERROR 1146 (42S02): Table 'lab_a.customer' doesn't exist
```

After the fix:

```
+----------+
| COUNT(*) |
+----------+
|        2 |
+----------+
1 row in set (0.00 sec)
```

## 2. Table name case differs (Linux, lower_case_table_names = 0)
<a id="2-case-sensitive-linux"></a>

The table was created as Orders and the query uses orders. This often shows up after moving an app from Windows or macOS, where the defaults (1 and 2) ignore case, to a Linux server.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1146 · Table name case differs (Linux, lower_case_table_names = 0)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE Orders (id INT PRIMARY KEY, amount DECIMAL(10,2));
INSERT INTO Orders VALUES (1, 100.00);

-- [2] Reproduce · run as lab_a · expect ERROR 1146
SELECT * FROM orders;

-- [3] Check the cause · run as lab_a
SELECT @@lower_case_table_names;
SHOW TABLES;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT * FROM Orders;
```

Actual error output:

```
ERROR 1146 (42S02): Table 'lab_a.orders' doesn't exist
```

After the fix:

```
+----+--------+
| id | amount |
+----+--------+
|  1 | 100.00 |
+----+--------+
1 row in set (0.00 sec)
```

## 3. The table is in a different database from the connection's default
<a id="3-wrong-database"></a>

The table is shop.products, but the connection's default database is lab_a. A bare products is looked up only in lab_a.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1146 · The table is in a different database from the connection's default
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.products (id INT PRIMARY KEY, name VARCHAR(50));
INSERT INTO shop.products VALUES (1, 'Pen');
GRANT SELECT ON shop.* TO lab_a;

-- [2] Reproduce · run as lab_a · expect ERROR 1146
SELECT * FROM products;

-- [3] Check the cause · run as lab_a
SELECT DATABASE();
SELECT table_schema, table_name FROM information_schema.tables WHERE table_name = 'products';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT * FROM shop.products;
```

Actual error output:

```
ERROR 1146 (42S02): Table 'lab_a.products' doesn't exist
```

After the fix:

```
+----+------+
| id | name |
+----+------+
|  1 | Pen  |
+----+------+
1 row in set (0.00 sec)
```

## 4. Database and table are wrapped in one pair of backticks
<a id="4-backticks-around-database-and-table"></a>

shop.products inside one pair of backticks is a single name that happens to contain a dot. MySQL looked for a table called shop.products inside lab_a, which is why the message has two dots: 'lab_a.shop.products'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1146 · Database and table are wrapped in one pair of backticks
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.products (id INT PRIMARY KEY, name VARCHAR(50));
INSERT INTO shop.products VALUES (1, 'Pen');
GRANT SELECT ON shop.* TO lab_a;

-- [2] Reproduce · run as lab_a · expect ERROR 1146
SELECT * FROM `shop.products`;

-- [3] Check the cause · run as lab_a
SELECT table_schema, table_name
FROM information_schema.tables
WHERE CONCAT(table_schema, '.', table_name) = 'shop.products';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT * FROM `shop`.`products`;
```

Actual error output:

```
ERROR 1146 (42S02): Table 'lab_a.shop.products' doesn't exist
```

After the fix:

```
+----+------+
| id | name |
+----+------+
|  1 | Pen  |
+----+------+
1 row in set (0.00 sec)
```

## 5. Only the first table in the JOIN has its database name
<a id="5-joined-table-without-database-name"></a>

FROM shop.orders does not carry over to the next table. JOIN customers is still looked up in the default database lab_a.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1146 · Only the first table in the JOIN has its database name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, customer_id INT, amount INT);
CREATE TABLE shop.customers (id INT PRIMARY KEY, name VARCHAR(20));
INSERT INTO shop.customers VALUES (7, 'Kim');
INSERT INTO shop.orders VALUES (1, 7, 5000);
GRANT SELECT ON shop.* TO lab_a;

-- [2] Reproduce · run as lab_a · expect ERROR 1146
SELECT o.id, c.name, o.amount
FROM shop.orders o
JOIN customers c ON c.id = o.customer_id;

-- [3] Check the cause · run as lab_a
SELECT DATABASE();
SELECT table_schema, table_name FROM information_schema.tables
WHERE table_name IN ('orders', 'customers');

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT o.id, c.name, o.amount
FROM shop.orders o
JOIN shop.customers c ON c.id = o.customer_id;
```

Actual error output:

```
ERROR 1146 (42S02): Table 'lab_a.customers' doesn't exist
```

After the fix:

```
+----+------+--------+
| id | name | amount |
+----+------+--------+
|  1 | Kim  |   5000 |
+----+------+--------+
1 row in set (0.00 sec)
```

## 6. The migration that creates the table has not run on this database
<a id="6-migration-not-run"></a>

The application code already reads sessions, but this database was never updated. This is the usual reason for Base table or view not found: 1146 right after a deploy or on a fresh machine. We built the migrations table by hand here instead of running a framework.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1146 · The migration that creates the table has not run on this database
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE migrations (id INT PRIMARY KEY AUTO_INCREMENT, migration VARCHAR(100), batch INT);
CREATE TABLE users (id INT PRIMARY KEY, email VARCHAR(100));
INSERT INTO migrations (migration, batch) VALUES ('2026_12_01_000000_create_users_table', 1);

-- [2] Reproduce · run as lab_a · expect ERROR 1146
SELECT * FROM sessions WHERE id = 'k3x9' LIMIT 1;

-- [3] Check the cause · run as lab_a
SHOW TABLES;
SELECT migration, batch FROM migrations;

-- [4] Fix · run as lab_a
CREATE TABLE sessions (
  id VARCHAR(255) PRIMARY KEY,
  user_id BIGINT UNSIGNED NULL,
  payload LONGTEXT NOT NULL,
  last_activity INT NOT NULL
);
INSERT INTO migrations (migration, batch) VALUES ('2026_12_20_000000_create_sessions_table', 2);

-- [5] After the fix · run as lab_a · expect no error
SELECT * FROM sessions WHERE id = 'k3x9' LIMIT 1;
```

Actual error output:

```
ERROR 1146 (42S02): Table 'lab_a.sessions' doesn't exist
```

After the fix:

```
Empty set (0.00 sec)
```

## 7. An earlier CREATE TABLE in the same script failed
<a id="7-create-table-failed-earlier"></a>

Two errors came out. The first, 1101, is the real one: a JSON column cannot have a plain default value. The table was not created, so the INSERT failed with 1146. When a script keeps going after errors, scroll up to the first one.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1146 · An earlier CREATE TABLE in the same script failed
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1146
CREATE TABLE events (
  id INT PRIMARY KEY,
  payload JSON DEFAULT '{}'
);
INSERT INTO events (id) VALUES (1);

-- [2] Check the cause · run as lab_a
SHOW TABLES LIKE 'events';
SELECT VERSION();

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE events (
  id INT PRIMARY KEY,
  payload JSON DEFAULT ('{}')
);
INSERT INTO events (id) VALUES (1);
SELECT * FROM events;
```

Actual error output:

```
ERROR 1101 (42000): BLOB, TEXT, GEOMETRY or JSON column 'payload' can't have a default value
ERROR 1146 (42S02): Table 'lab_a.events' doesn't exist
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

Query OK, 1 row affected (0.00 sec)

+----+---------+
| id | payload |
+----+---------+
|  1 | {}      |
+----+---------+
1 row in set (0.00 sec)
```

## 8. WITH RECURSIVE is written as plain WITH
<a id="8-recursive-keyword-missing"></a>

nums refers to itself. Without the word RECURSIVE a CTE cannot see its own name, so MySQL searched for a real table nums. SQL Server and Oracle run such queries without this keyword, so ported queries often lack it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1146 · WITH RECURSIVE is written as plain WITH
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1146
WITH nums AS (
  SELECT 1 AS n
  UNION ALL
  SELECT n + 1 FROM nums WHERE n < 5
)
SELECT n FROM nums;

-- [2] Check the cause · run as lab_a
SELECT table_schema, table_name FROM information_schema.tables WHERE table_name = 'nums';
SELECT VERSION();

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
WITH RECURSIVE nums AS (
  SELECT 1 AS n
  UNION ALL
  SELECT n + 1 FROM nums WHERE n < 5
)
SELECT n FROM nums;
```

Actual error output:

```
ERROR 1146 (42S02): Table 'lab_a.nums' doesn't exist
```

After the fix:

```
+------+
| n    |
+------+
|    1 |
|    2 |
|    3 |
|    4 |
|    5 |
+------+
5 rows in set (0.00 sec)
```

## 9. A CTE is used again in the next statement
<a id="9-cte-used-in-the-next-statement"></a>

The first SELECT worked and returned 2. The second failed because a CTE exists only for the statement it belongs to.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1146 · A CTE is used again in the next statement
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, dept VARCHAR(10), amount INT);
INSERT INTO orders VALUES (1, 'Sales', 300), (2, 'IT', 200), (3, 'Sales', 100);

-- [2] Reproduce · run as lab_a · expect ERROR 1146
WITH big AS (SELECT * FROM orders WHERE amount >= 200)
SELECT COUNT(*) FROM big;
SELECT SUM(amount) FROM big;

-- [3] Check the cause · run as lab_a
SHOW TABLES;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
WITH big AS (SELECT * FROM orders WHERE amount >= 200)
SELECT COUNT(*), SUM(amount) FROM big;
```

Actual error output:

```
+----------+
| COUNT(*) |
+----------+
|        2 |
+----------+
1 row in set (0.00 sec)

ERROR 1146 (42S02): Table 'lab_a.big' doesn't exist
```

After the fix:

```
+----------+-------------+
| COUNT(*) | SUM(amount) |
+----------+-------------+
|        2 |         500 |
+----------+-------------+
1 row in set (0.00 sec)
```

## 10. A CTE refers to another CTE defined after it
<a id="10-cte-defined-after-it-is-used"></a>

top_dept reads dept_total, but dept_total comes later in the WITH list. A CTE can see only the ones written before it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1146 · A CTE refers to another CTE defined after it
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, dept VARCHAR(10), amount INT);
INSERT INTO orders VALUES (1, 'Sales', 300), (2, 'IT', 200), (3, 'Sales', 100);

-- [2] Reproduce · run as lab_a · expect ERROR 1146
WITH top_dept AS (SELECT dept FROM dept_total WHERE total >= 300),
     dept_total AS (SELECT dept, SUM(amount) AS total FROM orders GROUP BY dept)
SELECT * FROM top_dept;

-- [3] Check the cause · run as lab_a
SHOW TABLES;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
WITH dept_total AS (SELECT dept, SUM(amount) AS total FROM orders GROUP BY dept),
     top_dept AS (SELECT dept FROM dept_total WHERE total >= 300)
SELECT * FROM top_dept;
```

Actual error output:

```
ERROR 1146 (42S02): Table 'lab_a.dept_total' doesn't exist
```

After the fix:

```
+-------+
| dept  |
+-------+
| Sales |
+-------+
1 row in set (0.00 sec)
```

## 11. A subquery in FROM is reused as if it were a table
<a id="11-derived-table-reused-in-subquery"></a>

t is the alias of a derived table. You can use its columns (t.avg_score), but FROM t inside another subquery looks for a real table.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1146 · A subquery in FROM is reused as if it were a table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE scores (student VARCHAR(10), subject VARCHAR(10), score INT);
INSERT INTO scores VALUES ('Kim', 'math', 90), ('Kim', 'eng', 70), ('Lee', 'math', 60), ('Lee', 'eng', 80);

-- [2] Reproduce · run as lab_a · expect ERROR 1146
SELECT t.student, t.avg_score
FROM (SELECT student, AVG(score) AS avg_score FROM scores GROUP BY student) AS t
WHERE t.avg_score = (SELECT MAX(avg_score) FROM t);

-- [3] Check the cause · run as lab_a
SHOW TABLES;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
WITH t AS (SELECT student, AVG(score) AS avg_score FROM scores GROUP BY student)
SELECT t.student, t.avg_score
FROM t
WHERE t.avg_score = (SELECT MAX(avg_score) FROM t);
```

Actual error output:

```
ERROR 1146 (42S02): Table 'lab_a.t' doesn't exist
```

After the fix:

```
+---------+-----------+
| student | avg_score |
+---------+-----------+
| Kim     |   80.0000 |
+---------+-----------+
1 row in set (0.00 sec)
```

## 12. A trigger writes to a log table that was dropped
<a id="12-trigger-missing-log-table"></a>

The INSERT was into orders, but the message names order_log. An AFTER INSERT trigger on orders writes to it, and that table had been dropped. When the trigger fails, the original INSERT fails with it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1146 · A trigger writes to a log table that was dropped
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT);
CREATE TABLE order_log (order_id INT, logged_at DATETIME);

-- [2] Setup · run as root
CREATE TRIGGER lab_a.trg_orders_ai AFTER INSERT ON lab_a.orders
FOR EACH ROW INSERT INTO order_log VALUES (NEW.id, NOW());

-- [3] Setup · run as lab_a
DROP TABLE order_log;

-- [4] Reproduce · run as lab_a · expect ERROR 1146
INSERT INTO orders VALUES (1, 5000);

-- [5] Check the cause · run as lab_a
SELECT trigger_name, event_manipulation, action_statement
FROM information_schema.triggers
WHERE event_object_table = 'orders';

-- [6] Fix · run as lab_a
CREATE TABLE order_log (order_id INT, logged_at DATETIME);

-- [7] After the fix · run as lab_a · expect no error
INSERT INTO orders VALUES (1, 5000);
SELECT order_id FROM order_log;
```

Actual error output:

```
ERROR 1146 (42S02): Table 'lab_a.order_log' doesn't exist
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----------+
| order_id |
+----------+
|        1 |
+----------+
1 row in set (0.00 sec)
```

## 13. A stored procedure still uses the name from before RENAME TABLE
<a id="13-procedure-uses-the-old-table-name"></a>

members was renamed to users. RENAME TABLE does not rewrite procedures, so count_members kept the old name and failed only when it was called.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1146 · A stored procedure still uses the name from before RENAME TABLE
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, name VARCHAR(20));
INSERT INTO members VALUES (1, 'Kim'), (2, 'Lee');
CREATE PROCEDURE count_members() SELECT COUNT(*) FROM members;
RENAME TABLE members TO users;

-- [2] Reproduce · run as lab_a · expect ERROR 1146
CALL count_members();

-- [3] Check the cause · run as lab_a
SELECT ROUTINE_NAME, ROUTINE_DEFINITION
FROM information_schema.ROUTINES
WHERE ROUTINE_SCHEMA = DATABASE() AND ROUTINE_DEFINITION LIKE '%members%';
SHOW TABLES;

-- [4] Fix · run as lab_a
DROP PROCEDURE count_members;
CREATE PROCEDURE count_members() SELECT COUNT(*) FROM users;

-- [5] After the fix · run as lab_a · expect no error
CALL count_members();
```

Actual error output:

```
ERROR 1146 (42S02): Table 'lab_a.members' doesn't exist
```

After the fix:

```
+----------+
| COUNT(*) |
+----------+
|        2 |
+----------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 14. The procedure lives in a different database from its tables
<a id="14-procedure-created-in-another-database"></a>

After USE shop, the plain SELECT returned 500, but the procedure with the same SELECT failed on lab_a.orders. A procedure resolves bare table names in the database it was created in, not in the caller's.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1146 · The procedure lives in a different database from its tables
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 300), (2, 200);
GRANT ALL ON shop.* TO lab_a;

-- [2] Setup · run as lab_a
CREATE PROCEDURE order_total() SELECT SUM(amount) FROM orders;

-- [3] Reproduce · run as lab_a · expect ERROR 1146
USE shop;
SELECT SUM(amount) FROM orders;
CALL lab_a.order_total();

-- [4] Check the cause · run as lab_a
SELECT ROUTINE_SCHEMA, ROUTINE_NAME, ROUTINE_DEFINITION
FROM information_schema.ROUTINES
WHERE ROUTINE_NAME = 'order_total';

-- [5] Fix · run as lab_a
DROP PROCEDURE lab_a.order_total;
USE shop;
CREATE PROCEDURE order_total() SELECT SUM(amount) FROM orders;

-- [6] After the fix · run as lab_a · expect no error
USE shop;
CALL order_total();
```

Actual error output:

```
+-------------+
| SUM(amount) |
+-------------+
|         500 |
+-------------+
1 row in set (0.00 sec)

ERROR 1146 (42S02): Table 'lab_a.orders' doesn't exist
```

After the fix:

```
+-------------+
| SUM(amount) |
+-------------+
|         500 |
+-------------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 15. A procedure parameter is used as the table name
<a id="15-procedure-parameter-as-table-name"></a>

The call passed users, yet the message says p_table. MySQL does not substitute a parameter in FROM; it takes the word literally.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1146 · A procedure parameter is used as the table name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY);
INSERT INTO users VALUES (1), (2), (3);
CREATE PROCEDURE count_rows(IN p_table VARCHAR(64)) SELECT COUNT(*) FROM p_table;

-- [2] Reproduce · run as lab_a · expect ERROR 1146
CALL count_rows('users');

-- [3] Check the cause · run as lab_a
SELECT ROUTINE_DEFINITION FROM information_schema.ROUTINES
WHERE ROUTINE_SCHEMA = DATABASE() AND ROUTINE_NAME = 'count_rows';
SELECT PARAMETER_NAME, DATA_TYPE FROM information_schema.PARAMETERS
WHERE SPECIFIC_SCHEMA = DATABASE() AND SPECIFIC_NAME = 'count_rows';

-- [4] Fix · run as lab_a
DROP PROCEDURE count_rows;
DELIMITER //
CREATE PROCEDURE count_rows(IN p_table VARCHAR(64))
BEGIN
  SET @q = CONCAT('SELECT COUNT(*) FROM `', REPLACE(p_table, '`', '``'), '`');
  PREPARE st FROM @q;
  EXECUTE st;
  DEALLOCATE PREPARE st;
END//
DELIMITER ;

-- [5] After the fix · run as lab_a · expect no error
CALL count_rows('users');
```

Actual error output:

```
ERROR 1146 (42S02): Table 'lab_a.p_table' doesn't exist
```

After the fix:

```
+----------+
| COUNT(*) |
+----------+
|        3 |
+----------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 16. The table for the new month has not been created
<a id="16-monthly-table-not-created-yet"></a>

The code builds the table name from the date. Three seconds into January 2027 it asked for access_log_202701, which nobody had created. We fixed the time in a variable to reproduce it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1146 · The table for the new month has not been created
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE access_log_202612 (id INT PRIMARY KEY AUTO_INCREMENT, path VARCHAR(100), logged_at DATETIME);
INSERT INTO access_log_202612 (path, logged_at) VALUES ('/home', '2026-12-31 23:59:58');

-- [2] Reproduce · run as lab_a · expect ERROR 1146
SET @at = '2027-01-01 00:00:03';
SET @q = CONCAT('INSERT INTO access_log_', DATE_FORMAT(@at, '%Y%m'), ' (path, logged_at) VALUES (''/home'', ''', @at, ''')');
PREPARE st FROM @q;

-- [3] Check the cause · run as lab_a
SELECT @@session.time_zone;
SHOW TABLES LIKE 'access\_log\_%';

-- [4] Fix · run as lab_a
CREATE TABLE IF NOT EXISTS access_log_202701 LIKE access_log_202612;

-- [5] After the fix · run as lab_a · expect no error
SET @at = '2027-01-01 00:00:03';
SET @q = CONCAT('INSERT INTO access_log_', DATE_FORMAT(@at, '%Y%m'), ' (path, logged_at) VALUES (''/home'', ''', @at, ''')');
PREPARE st FROM @q;
EXECUTE st;
SELECT * FROM access_log_202701;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

ERROR 1146 (42S02): Table 'lab_a.access_log_202701' doesn't exist
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
Statement prepared

Query OK, 1 row affected (0.00 sec)

+----+-------+---------------------+
| id | path  | logged_at           |
+----+-------+---------------------+
|  1 | /home | 2027-01-01 00:00:03 |
+----+-------+---------------------+
1 row in set (0.00 sec)
```

## 17. A temporary table created in another connection (CREATE TEMPORARY TABLE)
<a id="17-temporary-table-other-session"></a>

One connection created tmp_report and could query it, but the next connection got 1146. A temporary table is visible only to the connection that created it and disappears when that connection ends. A connection pool can hand your second statement to a different connection.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1146 · A temporary table created in another connection (CREATE TEMPORARY TABLE)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TEMPORARY TABLE tmp_report (dept VARCHAR(20), total INT);
INSERT INTO tmp_report VALUES ('Sales', 300), ('IT', 200);
SELECT * FROM tmp_report;
SELECT CONNECTION_ID() AS conn_id;

-- [2] Reproduce · run as lab_a · expect ERROR 1146
SELECT * FROM tmp_report;

-- [3] Check the cause · run as lab_a
SELECT CONNECTION_ID() AS conn_id;
SELECT table_name FROM information_schema.tables WHERE table_schema = DATABASE();

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TEMPORARY TABLE tmp_report (dept VARCHAR(20), total INT);
INSERT INTO tmp_report VALUES ('Sales', 300), ('IT', 200);
SELECT * FROM tmp_report;
```

Actual error output:

```
ERROR 1146 (42S02): Table 'lab_a.tmp_report' doesn't exist
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+-------+-------+
| dept  | total |
+-------+-------+
| Sales |   300 |
| IT    |   200 |
+-------+-------+
2 rows in set (0.00 sec)
```

## 18. A batch drops and recreates the table, and you queried in between
<a id="18-table-dropped-and-reloaded-by-a-batch"></a>

Session A dropped price_list to reload it. Session B got 1146, and a moment later the same SELECT returned 1200. That is why the error comes and goes and the table looks fine when you check.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1146 · A batch drops and recreates the table, and you queried in between
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE price_list (sku VARCHAR(10) PRIMARY KEY, price INT);
INSERT INTO price_list VALUES ('A-1', 1000);

-- [2] Reproduce · expect ERROR 1146 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
DROP TABLE price_list;
-- Session B · run as lab_a
SELECT price FROM price_list WHERE sku = 'A-1';
-- Session A · run as lab_a
CREATE TABLE price_list (sku VARCHAR(10) PRIMARY KEY, price INT);
INSERT INTO price_list VALUES ('A-1', 1200);
-- Session B · run as lab_a
SELECT price FROM price_list WHERE sku = 'A-1';

-- [3] Check the cause · run as lab_a
SELECT table_name, create_time > NOW() - INTERVAL 10 MINUTE AS created_recently
FROM information_schema.tables
WHERE table_schema = DATABASE() AND table_name = 'price_list';

-- [4] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · Fix · run as lab_a
CREATE TABLE price_list_new LIKE price_list;
INSERT INTO price_list_new VALUES ('A-1', 1300);
-- Session B · run as lab_a
SELECT price FROM price_list WHERE sku = 'A-1';
-- Session A · Fix · run as lab_a
RENAME TABLE price_list TO price_list_old, price_list_new TO price_list;
-- Session B · run as lab_a
SELECT price FROM price_list WHERE sku = 'A-1';
-- Session A · run as lab_a
DROP TABLE price_list_old;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.01 sec)
[B] ERROR 1146 (42S02): Table 'lab_a.price_list' doesn't exist
[A] Query OK, 0 rows affected (0.02 sec)

Query OK, 1 row affected (0.00 sec)
[B] +-------+
| price |
+-------+
|  1200 |
+-------+
1 row in set (0.00 sec)
```

After the fix:

```
[A] Query OK, 0 rows affected (0.02 sec)

Query OK, 1 row affected (0.00 sec)
[B] +-------+
| price |
+-------+
|  1200 |
+-------+
1 row in set (0.00 sec)
[A] Query OK, 0 rows affected (0.02 sec)
[B] +-------+
| price |
+-------+
|  1300 |
+-------+
1 row in set (0.00 sec)
[A] Query OK, 0 rows affected (0.02 sec)
```

## 19. The table prefix does not match (wp_ and others)
<a id="19-table-prefix-differs"></a>

The query asks for wp_options, but this installation uses the prefix wp7x_. It typically happens after a database is imported from another site. We made two tables with that prefix; no WordPress was installed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1146 · The table prefix does not match (wp_ and others)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE wp7x_options (option_id INT PRIMARY KEY, option_name VARCHAR(191), option_value LONGTEXT);
CREATE TABLE wp7x_posts (ID INT PRIMARY KEY, post_title TEXT);
INSERT INTO wp7x_options VALUES (1, 'siteurl', 'https://blog.example');

-- [2] Reproduce · run as lab_a · expect ERROR 1146
SELECT option_value FROM wp_options WHERE option_name = 'siteurl';

-- [3] Check the cause · run as lab_a
SHOW TABLES LIKE '%options';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT option_value FROM wp7x_options WHERE option_name = 'siteurl';
```

Actual error output:

```
ERROR 1146 (42S02): Table 'lab_a.wp_options' doesn't exist
```

After the fix:

```
+----------------------+
| option_value         |
+----------------------+
| https://blog.example |
+----------------------+
1 row in set (0.00 sec)
```

## 20. The table name has an invisible space in it
<a id="20-space-in-front-of-the-table-name"></a>

SHOW TABLES seems to show coupons, but the name starts with a space. MySQL accepts that when the name is in backticks.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1146 · The table name has an invisible space in it
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE ` coupons` (id INT PRIMARY KEY, code VARCHAR(20));
INSERT INTO ` coupons` VALUES (1, 'NEWYEAR');

-- [2] Reproduce · run as lab_a · expect ERROR 1146
SELECT * FROM coupons;

-- [3] Check the cause · run as lab_a
SELECT CONCAT('[', table_name, ']') AS name, CHAR_LENGTH(table_name) AS len, HEX(table_name) AS hex
FROM information_schema.tables
WHERE table_schema = DATABASE() AND table_name LIKE '%coupons%';

-- [4] Fix · run as lab_a
RENAME TABLE ` coupons` TO coupons;

-- [5] After the fix · run as lab_a · expect no error
SELECT * FROM coupons;
```

Actual error output:

```
ERROR 1146 (42S02): Table 'lab_a.coupons' doesn't exist
```

After the fix:

```
+----+---------+
| id | code    |
+----+---------+
|  1 | NEWYEAR |
+----+---------+
1 row in set (0.00 sec)
```

## 21. An old tool reads mysql.proc, which MySQL 8.0 removed
<a id="21-mysql-proc-removed-in-8"></a>

Old scripts and clients list procedures from mysql.proc. The table no longer exists since 8.0, so even root gets 1146.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1146 · An old tool reads mysql.proc, which MySQL 8.0 removed
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE PROCEDURE hello() SELECT 'hi';

-- [2] Reproduce · run as root · expect ERROR 1146
SELECT name FROM mysql.proc WHERE db = 'lab_a';

-- [3] Check the cause · run as root
SELECT VERSION();
SHOW TABLES FROM mysql LIKE 'proc%';

-- [4] Fix: run the corrected statement · run as root · expect no error
SELECT ROUTINE_NAME, ROUTINE_TYPE FROM information_schema.ROUTINES
WHERE ROUTINE_SCHEMA = 'lab_a';
```

Actual error output:

```
ERROR 1146 (42S02): Table 'mysql.proc' doesn't exist
```

After the fix:

```
+--------------+--------------+
| ROUTINE_NAME | ROUTINE_TYPE |
+--------------+--------------+
| hello        | PROCEDURE    |
+--------------+--------------+
1 row in set (0.00 sec)
```

## 22. An Oracle dictionary view is used in MySQL
<a id="22-oracle-user-tables"></a>

user_tables is an Oracle view. MySQL treats it as an ordinary table name and searches your database.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1146 · An Oracle dictionary view is used in MySQL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE emp (empno INT PRIMARY KEY, ename VARCHAR(20));
CREATE TABLE dept (deptno INT PRIMARY KEY, dname VARCHAR(20));

-- [2] Reproduce · run as lab_a · expect ERROR 1146
SELECT table_name FROM user_tables;

-- [3] Check the cause · run as lab_a
SELECT VERSION(), DATABASE();
SELECT table_schema, table_name FROM information_schema.tables WHERE table_name = 'user_tables';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT table_name FROM information_schema.tables
WHERE table_schema = DATABASE();
```

Actual error output:

```
ERROR 1146 (42S02): Table 'lab_a.user_tables' doesn't exist
```

After the fix:

```
+------------+
| TABLE_NAME |
+------------+
| dept       |
| emp        |
+------------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1146](https://errorfixlab.96ssg.com/en/mysql-1146/). Outputs are copied from the verification run, not written by hand.
