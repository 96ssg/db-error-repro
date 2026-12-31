# MySQL ERROR 1630 (42000): FUNCTION does not exist. Check the 'Function Name Parsing and Resolution' section

MySQL has the function, but the way its name is written made MySQL look for a stored function in your database.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-31

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1630/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1630/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1630/)

## Causes

1. [A space between SUM and the parenthesis](#1-space-before-parenthesis)
2. [A formatter put the parenthesis on the next line](#2-line-break-before-parenthesis)
3. [AVG (…) works, so the space looks harmless](#3-avg-works-but-max-fails)
4. [NOW () in an INSERT](#4-now-in-an-insert)
5. [SUBSTRING (…) or TRIM (…) on text](#5-substring-and-trim)
6. [GROUP_CONCAT (…) or JSON_ARRAYAGG (…)](#6-group-concat-and-json-arrayagg)
7. [Backticks around the function name](#7-function-name-in-backticks)
8. [A database name in front of the function](#8-database-name-before-the-function)
9. [The procedure was created, but CALL fails](#9-procedure-created-but-call-fails)
10. [IGNORE_SPACE is on, but the procedure still fails](#10-procedure-keeps-its-old-sql-mode)
11. [A trigger contains NOW ()](#11-trigger-stops-every-insert)
12. [Code that builds the SQL adds the space](#12-dynamic-sql-adds-the-space)
13. [CREATE VIEW stops with 1630](#13-create-view-fails)
14. [You cannot edit the SQL right now](#14-ignore-space-mode)
15. [The query worked until sql_mode was changed](#15-ansi-mode-was-replaced)

## 1. A space between SUM and the parenthesis
<a id="1-space-before-parenthesis"></a>

SUM (amount) failed with FUNCTION lab_a.SUM does not exist. Without the space, the same table returned a total of 3900, next to COUNT(*) 3 and MAX(amount) 2500.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1630 · A space between SUM and the parenthesis
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT);
INSERT INTO orders VALUES (1, 1000), (2, 2500), (3, 400);

-- [2] Reproduce · run as lab_a · expect ERROR 1630
SELECT SUM (amount) AS total FROM orders;

-- [3] Check the cause · run as lab_a
SELECT FIND_IN_SET('IGNORE_SPACE', @@sql_mode) AS ignore_space;
SELECT COUNT(*) AS my_sum_functions FROM information_schema.routines WHERE routine_schema = DATABASE() AND routine_name = 'SUM';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT COUNT(*) AS cnt, SUM(amount) AS total, MAX(amount) AS max_amount FROM orders;
```

Actual error output:

```
ERROR 1630 (42000): FUNCTION lab_a.SUM does not exist. Check the 'Function Name Parsing and Resolution' section in the Reference Manual
```

After the fix:

```
+-----+-------+------------+
| cnt | total | max_amount |
+-----+-------+------------+
|   3 |  3900 |       2500 |
+-----+-------+------------+
1 row in set (0.00 sec)
```

## 2. A formatter put the parenthesis on the next line
<a id="2-line-break-before-parenthesis"></a>

A line break counts as a space. SUM at the end of one line and (amount) on the next gave the same 1630. Keep SUM( together and break the line after the parenthesis: that version returned 1400 for Kim and 2500 for Lee.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1630 · A formatter put the parenthesis on the next line
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer VARCHAR(20), amount INT, ordered DATETIME);
INSERT INTO orders VALUES (1, 'Kim', 1000, '2026-12-01 09:00:00'), (2, 'Lee', 2500, '2026-12-02 10:30:00'), (3, 'Kim', 400, '2026-12-03 15:20:00');

-- [2] Reproduce · run as lab_a · expect ERROR 1630
SELECT customer,
       SUM
       (amount) AS total
FROM orders
GROUP BY customer;

-- [3] Check the cause · run as lab_a
SELECT customer,
       ROUND
       (AVG(amount)) AS average
FROM orders
GROUP BY customer;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT customer,
       SUM(
         amount
       ) AS total
FROM orders
GROUP BY customer;
```

Actual error output:

```
ERROR 1630 (42000): FUNCTION lab_a.SUM does not exist. Check the 'Function Name Parsing and Resolution' section in the Reference Manual
```

After the fix:

```
+----------+-------+
| customer | total |
+----------+-------+
| Kim      |  1400 |
| Lee      |  2500 |
+----------+-------+
2 rows in set (0.00 sec)
```

## 3. AVG (…) works, so the space looks harmless
<a id="3-avg-works-but-max-fails"></a>

AVG (amount) returned 1300.0000 with the space. MAX (amount) on the same table then failed with 1630. The rule does not cover every function, so one that works proves nothing about the next.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1630 · AVG (…) works, so the space looks harmless
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer VARCHAR(20), amount INT, ordered DATETIME);
INSERT INTO orders VALUES (1, 'Kim', 1000, '2026-12-01 09:00:00'), (2, 'Lee', 2500, '2026-12-02 10:30:00'), (3, 'Kim', 400, '2026-12-03 15:20:00');

-- [2] Reproduce · run as lab_a · expect ERROR 1630
SELECT AVG (amount) AS average FROM orders;
SELECT MAX (amount) AS highest FROM orders;

-- [3] Check the cause · run as lab_a
SELECT AVG (amount) AS average, UPPER ('kim') AS upper_name, IFNULL (NULL, 0) AS no_null, CONCAT ('a', 'b') AS joined FROM orders;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT AVG(amount) AS average, MAX(amount) AS highest FROM orders;
```

Actual error output:

```
+-----------+
| average   |
+-----------+
| 1300.0000 |
+-----------+
1 row in set (0.00 sec)

ERROR 1630 (42000): FUNCTION lab_a.MAX does not exist. Check the 'Function Name Parsing and Resolution' section in the Reference Manual
```

After the fix:

```
+-----------+---------+
| average   | highest |
+-----------+---------+
| 1300.0000 |    2500 |
+-----------+---------+
1 row in set (0.00 sec)
```

## 4. NOW () in an INSERT
<a id="4-now-in-an-insert"></a>

VALUES (4, 'Park', 700, NOW ()) failed with FUNCTION lab_a.NOW does not exist and the row was not saved. NOW() inserted it. CURDATE (), CURTIME () and SYSDATE () failed the same way when we tried them separately.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1630 · NOW () in an INSERT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer VARCHAR(20), amount INT, ordered DATETIME);
INSERT INTO orders VALUES (1, 'Kim', 1000, '2026-12-01 09:00:00'), (2, 'Lee', 2500, '2026-12-02 10:30:00'), (3, 'Kim', 400, '2026-12-03 15:20:00');

-- [2] Reproduce · run as lab_a · expect ERROR 1630
INSERT INTO orders VALUES (4, 'Park', 700, NOW ());

-- [3] Check the cause · run as lab_a
SELECT COUNT(*) AS order_count FROM orders;
SELECT CURRENT_TIMESTAMP () IS NOT NULL AS current_timestamp_works;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO orders VALUES (4, 'Park', 700, NOW());
SELECT id, customer, ordered IS NOT NULL AS has_time FROM orders WHERE id = 4;
```

Actual error output:

```
ERROR 1630 (42000): FUNCTION lab_a.NOW does not exist. Check the 'Function Name Parsing and Resolution' section in the Reference Manual
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+----------+----------+
| id | customer | has_time |
+----+----------+----------+
|  4 | Park     |        1 |
+----+----------+----------+
1 row in set (0.00 sec)
```

## 5. SUBSTRING (…) or TRIM (…) on text
<a id="5-substring-and-trim"></a>

Text functions are split too. SUBSTRING (TRIM (code), 1, 2) failed and the message named only SUBSTRING, although TRIM had the same space. With both closed up, the query returned KR and JP.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1630 · SUBSTRING (…) or TRIM (…) on text
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, code VARCHAR(20));
INSERT INTO products VALUES (1, 'KR-1001'), (2, ' JP-2002');

-- [2] Reproduce · run as lab_a · expect ERROR 1630
SELECT id, SUBSTRING (TRIM (code), 1, 2) AS country FROM products;

-- [3] Check the cause · run as lab_a
SELECT id, LEFT (code, 2) AS first_two, CHAR_LENGTH (code) AS code_length FROM products;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, SUBSTRING(TRIM(code), 1, 2) AS country FROM products;
```

Actual error output:

```
ERROR 1630 (42000): FUNCTION lab_a.SUBSTRING does not exist. Check the 'Function Name Parsing and Resolution' section in the Reference Manual
```

After the fix:

```
+----+---------+
| id | country |
+----+---------+
|  1 | KR      |
|  2 | JP      |
+----+---------+
2 rows in set (0.00 sec)
```

## 6. GROUP_CONCAT (…) or JSON_ARRAYAGG (…)
<a id="6-group-concat-and-json-arrayagg"></a>

GROUP_CONCAT (id) failed with 1630. Written as GROUP_CONCAT(, it returned 1/3 for Kim, and JSON_ARRAYAGG(id) returned [1, 3]. With a space, JSON_ARRAYAGG also gives 1630.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1630 · GROUP_CONCAT (…) or JSON_ARRAYAGG (…)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer VARCHAR(20), amount INT, ordered DATETIME);
INSERT INTO orders VALUES (1, 'Kim', 1000, '2026-12-01 09:00:00'), (2, 'Lee', 2500, '2026-12-02 10:30:00'), (3, 'Kim', 400, '2026-12-03 15:20:00');

-- [2] Reproduce · run as lab_a · expect ERROR 1630
SELECT customer, GROUP_CONCAT (id) AS ids FROM orders GROUP BY customer;

-- [3] Check the cause · run as lab_a
SELECT customer, COUNT(*) AS order_count FROM orders GROUP BY customer;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT customer, GROUP_CONCAT(id ORDER BY id SEPARATOR '/') AS ids, JSON_ARRAYAGG(id) AS ids_json FROM orders GROUP BY customer;
```

Actual error output:

```
ERROR 1630 (42000): FUNCTION lab_a.GROUP_CONCAT does not exist. Check the 'Function Name Parsing and Resolution' section in the Reference Manual
```

After the fix:

```
+----------+------+----------+
| customer | ids  | ids_json |
+----------+------+----------+
| Kim      | 1/3  | [1, 3]   |
| Lee      | 2    | [2]      |
+----------+------+----------+
2 rows in set (0.00 sec)
```

## 7. Backticks around the function name
<a id="7-function-name-in-backticks"></a>

Here there is no space at all. A query builder quoted every identifier and wrote SUM in backticks, exactly like the column names. A quoted name is an ordinary identifier, so MySQL looked for a stored function. Quoting only the columns fixed it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1630 · Backticks around the function name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer VARCHAR(20), amount INT, ordered DATETIME);
INSERT INTO orders VALUES (1, 'Kim', 1000, '2026-12-01 09:00:00'), (2, 'Lee', 2500, '2026-12-02 10:30:00'), (3, 'Kim', 400, '2026-12-03 15:20:00');

-- [2] Reproduce · run as lab_a · expect ERROR 1630
SELECT `customer`, `SUM`(`amount`) AS `total` FROM `orders` GROUP BY `customer`;

-- [3] Check the cause · run as lab_a
SELECT COUNT(*) AS my_sum_functions FROM information_schema.routines WHERE routine_schema = DATABASE() AND routine_name = 'SUM';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT `customer`, SUM(`amount`) AS `total` FROM `orders` GROUP BY `customer`;
```

Actual error output:

```
ERROR 1630 (42000): FUNCTION lab_a.SUM does not exist. Check the 'Function Name Parsing and Resolution' section in the Reference Manual
```

After the fix:

```
+----------+-------+
| customer | total |
+----------+-------+
| Kim      |  1400 |
| Lee      |  2500 |
+----------+-------+
2 rows in set (0.00 sec)
```

## 8. A database name in front of the function
<a id="8-database-name-before-the-function"></a>

lab_a.COUNT(id) asks for a stored function in lab_a. Built-ins belong to no database, so the prefix has to go. It can stay on the table: SELECT COUNT(id) FROM lab_a.orders returned 3.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1630 · A database name in front of the function
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer VARCHAR(20), amount INT, ordered DATETIME);
INSERT INTO orders VALUES (1, 'Kim', 1000, '2026-12-01 09:00:00'), (2, 'Lee', 2500, '2026-12-02 10:30:00'), (3, 'Kim', 400, '2026-12-03 15:20:00');

-- [2] Reproduce · run as lab_a · expect ERROR 1630
SELECT lab_a.COUNT(id) AS order_count FROM lab_a.orders;

-- [3] Check the cause · run as lab_a
SELECT routine_schema, routine_name FROM information_schema.routines WHERE routine_name = 'COUNT';
SELECT COUNT(*) AS functions_named_count FROM information_schema.routines WHERE routine_name = 'COUNT';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT COUNT(id) AS order_count FROM lab_a.orders;
```

Actual error output:

```
ERROR 1630 (42000): FUNCTION lab_a.COUNT does not exist. Check the 'Function Name Parsing and Resolution' section in the Reference Manual
```

After the fix:

```
+-------------+
| order_count |
+-------------+
|           3 |
+-------------+
1 row in set (0.00 sec)
```

## 9. The procedure was created, but CALL fails
<a id="9-procedure-created-but-call-fails"></a>

CREATE PROCEDURE does not check this. The procedure with SUM (amount) in its body was created without an error, and the 1630 only appeared at CALL daily_total(). After recreating it without the space, the call returned both customers.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1630 · The procedure was created, but CALL fails
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer VARCHAR(20), amount INT, ordered DATETIME);
INSERT INTO orders VALUES (1, 'Kim', 1000, '2026-12-01 09:00:00'), (2, 'Lee', 2500, '2026-12-02 10:30:00'), (3, 'Kim', 400, '2026-12-03 15:20:00');

-- [2] Setup · run as lab_a
DELIMITER //
CREATE PROCEDURE daily_total()
BEGIN
  SELECT customer, SUM (amount) AS total FROM orders GROUP BY customer;
END//
DELIMITER ;

-- [3] Reproduce · run as lab_a · expect ERROR 1630
CALL daily_total();

-- [4] Check the cause · run as lab_a
SELECT routine_name, REGEXP_SUBSTR(routine_definition, '(SUM|MAX|MIN|COUNT|NOW|TRIM|SUBSTRING)[[:space:]]+[(][^)]*[)]') AS found FROM information_schema.routines WHERE routine_schema = DATABASE();

-- [5] Fix · run as lab_a
DROP PROCEDURE daily_total;
DELIMITER //
CREATE PROCEDURE daily_total()
BEGIN
  SELECT customer, SUM(amount) AS total FROM orders GROUP BY customer;
END//
DELIMITER ;

-- [6] After the fix · run as lab_a · expect no error
CALL daily_total();
```

Actual error output:

```
ERROR 1630 (42000): FUNCTION lab_a.SUM does not exist. Check the 'Function Name Parsing and Resolution' section in the Reference Manual
```

After the fix:

```
+----------+-------+
| customer | total |
+----------+-------+
| Kim      |  1400 |
| Lee      |  2500 |
+----------+-------+
2 rows in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 10. IGNORE_SPACE is on, but the procedure still fails
<a id="10-procedure-keeps-its-old-sql-mode"></a>

After IGNORE_SPACE was switched on, a plain SUM (amount) returned 3900 while CALL daily_total() failed. A procedure runs with the sql_mode saved when it was created, not with yours. Recreating it with IGNORE_SPACE on made it work, even from a session where session_ignore_space was 0.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1630 · IGNORE_SPACE is on, but the procedure still fails
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer VARCHAR(20), amount INT, ordered DATETIME);
INSERT INTO orders VALUES (1, 'Kim', 1000, '2026-12-01 09:00:00'), (2, 'Lee', 2500, '2026-12-02 10:30:00'), (3, 'Kim', 400, '2026-12-03 15:20:00');

-- [2] Setup · run as lab_a
DELIMITER //
CREATE PROCEDURE daily_total()
BEGIN
  SELECT customer, SUM (amount) AS total FROM orders GROUP BY customer;
END//
DELIMITER ;

-- [3] Reproduce · run as lab_a · expect ERROR 1630
SET SESSION sql_mode = CONCAT(@@sql_mode, ',IGNORE_SPACE');
SELECT SUM (amount) AS total FROM orders;
CALL daily_total();

-- [4] Check the cause · run as lab_a
SELECT routine_name, FIND_IN_SET('IGNORE_SPACE', sql_mode) AS saved_ignore_space, sql_mode FROM information_schema.routines WHERE routine_schema = DATABASE();

-- [5] Fix · run as lab_a
SET SESSION sql_mode = CONCAT(@@sql_mode, ',IGNORE_SPACE');
DROP PROCEDURE daily_total;
DELIMITER //
CREATE PROCEDURE daily_total()
BEGIN
  SELECT customer, SUM (amount) AS total FROM orders GROUP BY customer;
END//
DELIMITER ;

-- [6] After the fix · run as lab_a · expect no error
SELECT FIND_IN_SET('IGNORE_SPACE', @@sql_mode) AS session_ignore_space;
CALL daily_total();
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

+-------+
| total |
+-------+
|  3900 |
+-------+
1 row in set (0.00 sec)

ERROR 1630 (42000): FUNCTION lab_a.SUM does not exist. Check the 'Function Name Parsing and Resolution' section in the Reference Manual
```

After the fix:

```
+----------------------+
| session_ignore_space |
+----------------------+
|                    0 |
+----------------------+
1 row in set (0.00 sec)

+----------+-------+
| customer | total |
+----------+-------+
| Kim      |  1400 |
| Lee      |  2500 |
+----------+-------+
2 rows in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 11. A trigger contains NOW ()
<a id="11-trigger-stops-every-insert"></a>

The INSERT contains no function at all, yet it failed with FUNCTION lab_a.NOW does not exist. The AFTER INSERT trigger writes a log row using NOW (). Creating the trigger raised no error, and from then on inserts into orders failed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1630 · A trigger contains NOW ()
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer VARCHAR(20), amount INT, ordered DATETIME);
INSERT INTO orders VALUES (1, 'Kim', 1000, '2026-12-01 09:00:00'), (2, 'Lee', 2500, '2026-12-02 10:30:00'), (3, 'Kim', 400, '2026-12-03 15:20:00');
CREATE TABLE order_log (order_id INT, logged DATETIME);

-- [2] Setup · run as root
CREATE TRIGGER lab_a.orders_ai AFTER INSERT ON lab_a.orders FOR EACH ROW INSERT INTO lab_a.order_log VALUES (NEW.id, NOW ());

-- [3] Reproduce · run as lab_a · expect ERROR 1630
INSERT INTO orders VALUES (4, 'Park', 700, '2026-12-04 11:00:00');

-- [4] Check the cause · run as lab_a
SELECT trigger_name, event_manipulation, event_object_table, action_statement FROM information_schema.triggers WHERE trigger_schema = DATABASE();
SELECT COUNT(*) AS order_count FROM orders;

-- [5] Fix · run as root
DROP TRIGGER lab_a.orders_ai;
CREATE TRIGGER lab_a.orders_ai AFTER INSERT ON lab_a.orders FOR EACH ROW INSERT INTO lab_a.order_log VALUES (NEW.id, NOW());

-- [6] After the fix · run as lab_a · expect no error
INSERT INTO orders VALUES (4, 'Park', 700, '2026-12-04 11:00:00');
SELECT order_id, logged IS NOT NULL AS has_time FROM order_log;
```

Actual error output:

```
ERROR 1630 (42000): FUNCTION lab_a.NOW does not exist. Check the 'Function Name Parsing and Resolution' section in the Reference Manual
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----------+----------+
| order_id | has_time |
+----------+----------+
|        4 |        1 |
+----------+----------+
1 row in set (0.00 sec)
```

## 12. Code that builds the SQL adds the space
<a id="12-dynamic-sql-adds-the-space"></a>

CONCAT('SELECT ', @fn, ' (', @col, ')') has a space before the parenthesis. PREPARE failed with 1630, and EXECUTE then reported 1243 because no statement had been prepared. With '(' instead of ' (' the result was 2500.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1630 · Code that builds the SQL adds the space
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer VARCHAR(20), amount INT, ordered DATETIME);
INSERT INTO orders VALUES (1, 'Kim', 1000, '2026-12-01 09:00:00'), (2, 'Lee', 2500, '2026-12-02 10:30:00'), (3, 'Kim', 400, '2026-12-03 15:20:00');

-- [2] Reproduce · run as lab_a · expect ERROR 1630
SET @fn = 'MAX', @col = 'amount';
SET @q = CONCAT('SELECT ', @fn, ' (', @col, ') AS result FROM orders');
PREPARE st FROM @q;
EXECUTE st;

-- [3] Check the cause · run as lab_a
SET @fn = 'MAX', @col = 'amount';
SET @q = CONCAT('SELECT ', @fn, ' (', @col, ') AS result FROM orders');
SELECT @q AS built_sql;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET @fn = 'MAX', @col = 'amount';
SET @q = CONCAT('SELECT ', @fn, '(', @col, ') AS result FROM orders');
PREPARE st FROM @q;
EXECUTE st;
DEALLOCATE PREPARE st;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

ERROR 1630 (42000): FUNCTION lab_a.MAX does not exist. Check the 'Function Name Parsing and Resolution' section in the Reference Manual
ERROR 1243 (HY000): Unknown prepared statement handler (st) given to EXECUTE
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
Statement prepared

+--------+
| result |
+--------+
|   2500 |
+--------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 13. CREATE VIEW stops with 1630
<a id="13-create-view-fails"></a>

A view is checked when it is created, unlike a procedure. SUM (amount) stopped the CREATE VIEW statement; without the space the view was created and returned both customers.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1630 · CREATE VIEW stops with 1630
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer VARCHAR(20), amount INT, ordered DATETIME);
INSERT INTO orders VALUES (1, 'Kim', 1000, '2026-12-01 09:00:00'), (2, 'Lee', 2500, '2026-12-02 10:30:00'), (3, 'Kim', 400, '2026-12-03 15:20:00');

-- [2] Reproduce · run as lab_a · expect ERROR 1630
CREATE VIEW customer_totals AS
SELECT customer, SUM (amount) AS total FROM orders GROUP BY customer;

-- [3] Check the cause · run as lab_a
SELECT COUNT(*) AS views_created FROM information_schema.views WHERE table_schema = DATABASE();

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE VIEW customer_totals AS
SELECT customer, SUM(amount) AS total FROM orders GROUP BY customer;
SELECT * FROM customer_totals;
```

Actual error output:

```
ERROR 1630 (42000): FUNCTION lab_a.SUM does not exist. Check the 'Function Name Parsing and Resolution' section in the Reference Manual
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+----------+-------+
| customer | total |
+----------+-------+
| Kim      |  1400 |
| Lee      |  2500 |
+----------+-------+
2 rows in set (0.00 sec)
```

## 14. You cannot edit the SQL right now
<a id="14-ignore-space-mode"></a>

The rule is controlled by the IGNORE_SPACE flag in sql_mode. With the flag added for the session, MAX (amount) and MIN (amount) returned 2500 and 400 with their spaces untouched.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1630 · You cannot edit the SQL right now
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT);
INSERT INTO orders VALUES (1, 1000), (2, 2500), (3, 400);

-- [2] Reproduce · run as lab_a · expect ERROR 1630
SELECT MAX (amount) AS max_amount, MIN (amount) AS min_amount FROM orders;

-- [3] Check the cause · run as lab_a
SELECT @@sql_mode;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET SESSION sql_mode = CONCAT(@@sql_mode, ',IGNORE_SPACE');
SELECT MAX (amount) AS max_amount, MIN (amount) AS min_amount FROM orders;
```

Actual error output:

```
ERROR 1630 (42000): FUNCTION lab_a.MAX does not exist. Check the 'Function Name Parsing and Resolution' section in the Reference Manual
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+------------+------------+
| max_amount | min_amount |
+------------+------------+
|       2500 |        400 |
+------------+------------+
1 row in set (0.00 sec)
```

## 15. The query worked until sql_mode was changed
<a id="15-ansi-mode-was-replaced"></a>

ANSI mode includes IGNORE_SPACE. The first SUM (amount) returned 3900. After sql_mode was set to another list, the identical query failed. Assigning sql_mode replaces the whole list; it does not add to it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1630 · The query worked until sql_mode was changed
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer VARCHAR(20), amount INT, ordered DATETIME);
INSERT INTO orders VALUES (1, 'Kim', 1000, '2026-12-01 09:00:00'), (2, 'Lee', 2500, '2026-12-02 10:30:00'), (3, 'Kim', 400, '2026-12-03 15:20:00');

-- [2] Reproduce · run as lab_a · expect ERROR 1630
SET SESSION sql_mode = 'ANSI';
SELECT SUM (amount) AS total FROM orders;
SET SESSION sql_mode = 'STRICT_TRANS_TABLES,NO_ENGINE_SUBSTITUTION';
SELECT SUM (amount) AS total FROM orders;

-- [3] Check the cause · run as lab_a
SET SESSION sql_mode = 'ANSI';
SELECT @@sql_mode AS with_ansi;
SET SESSION sql_mode = 'STRICT_TRANS_TABLES,NO_ENGINE_SUBSTITUTION';
SELECT @@sql_mode AS after_replacing;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET SESSION sql_mode = 'STRICT_TRANS_TABLES,NO_ENGINE_SUBSTITUTION';
SELECT SUM(amount) AS total FROM orders;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

+-------+
| total |
+-------+
|  3900 |
+-------+
1 row in set (0.00 sec)

Query OK, 0 rows affected, 1 warning (0.01 sec)

ERROR 1630 (42000): FUNCTION lab_a.SUM does not exist. Check the 'Function Name Parsing and Resolution' section in the Reference Manual
```

After the fix:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

+-------+
| total |
+-------+
|  3900 |
+-------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1630](https://errorfixlab.96ssg.com/en/mysql-1630/). Outputs are copied from the verification run, not written by hand.
