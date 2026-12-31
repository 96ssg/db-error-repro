# MySQL ERROR 1054 (42S22): Unknown column

MySQL found no column with that name at that point of the query: the name is wrong, the table is not visible there, or a value was read as a name.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-31

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1054/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1054/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1054/)

## Causes

1. [The column name is misspelled](#1-column-typo)
2. [The column was added in development but not in production](#2-column-only-in-dev-database)
3. [A string value without quotes in WHERE](#3-unquoted-string)
4. [Using a SELECT alias in WHERE](#4-alias-in-where)
5. [Mixing comma joins with JOIN … ON](#5-comma-join-on)
6. [The table has an alias, but the query uses the table name](#6-table-alias-not-used)
7. [Filtering on ROW_NUMBER() with WHERE rn = 1](#7-window-function-alias-in-where)
8. [Reusing an alias inside the same SELECT list](#8-alias-in-same-select)
9. [A trigger still writes to the old column name](#9-trigger-uses-the-old-column-name)
10. [A stored procedure still uses a renamed column](#10-procedure-after-a-column-rename)
11. [UPDATE uses a column of a table it does not list](#11-update-without-the-joined-table)
12. [The derived table does not return that column](#12-column-missing-from-subquery)
13. [A subquery in FROM refers to the outer table without LATERAL](#13-derived-table-without-lateral)
14. [ON DUPLICATE KEY UPDATE uses new.col without AS new](#14-new-alias-missing-in-upsert)
15. [Double quotes around a value while ANSI_QUOTES is on](#15-double-quotes-with-ansi-quotes)
16. [Backticks used as quotes around a value](#16-backticks-around-a-value)
17. [Curly quotes copied from a document or chat](#17-curly-quotes-from-a-document)
18. [The column name contains a hyphen](#18-hyphen-in-column-name)
19. [ORDER BY after UNION uses a column that is not selected](#19-order-by-after-union)
20. [HAVING on a column that is not in the SELECT list](#20-having-on-an-unselected-column)
21. [JOIN … USING when the column names differ](#21-join-using-different-names)
22. [Reading a JSON key as column.key](#22-json-key-with-a-dot)
23. [A user variable without the @](#23-user-variable-without-at-sign)
24. [ALTER TABLE … ADD COLUMN … AFTER a column that does not exist](#24-add-column-after-a-missing-column)
25. [An invisible character in the column name](#25-invisible-character-in-column-name)
26. [The Password column of mysql.user (old password instructions)](#26-mysql-user-password-column)
27. [ROWNUM from an Oracle query](#27-rownum-from-oracle)

## 1. The column name is misspelled
<a id="1-column-typo"></a>

The table has user_name, but the query asks for username. The same message appears when an INSERT column list has a name the table does not have.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1054 · The column name is misspelled
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, user_name VARCHAR(50), email VARCHAR(100));
INSERT INTO users VALUES (1, 'Kim', 'kim@example.com');

-- [2] Reproduce · run as lab_a · expect ERROR 1054
SELECT id, username FROM users;

-- [3] Check the cause · run as lab_a
SHOW COLUMNS FROM users;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, user_name FROM users;
```

Actual error output:

```
ERROR 1054 (42S22): Unknown column 'username' in 'field list'
```

After the fix:

```
+----+-----------+
| id | user_name |
+----+-----------+
|  1 | Kim       |
+----+-----------+
1 row in set (0.00 sec)
```

## 2. The column was added in development but not in production
<a id="2-column-only-in-dev-database"></a>

The INSERT names phone. shop_dev.members has that column, shop_prod.members does not: the code was deployed before the ALTER TABLE was run there.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1054 · The column was added in development but not in production
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop_dev;
CREATE DATABASE shop_prod;
CREATE TABLE shop_dev.members (id INT PRIMARY KEY, name VARCHAR(50), phone VARCHAR(20));
CREATE TABLE shop_prod.members (id INT PRIMARY KEY, name VARCHAR(50));

-- [2] Reproduce · run as root · expect ERROR 1054
INSERT INTO shop_prod.members (id, name, phone) VALUES (1, 'Kim', '010-1234-5678');

-- [3] Check the cause · run as root
SELECT d.COLUMN_NAME, d.COLUMN_TYPE
FROM information_schema.COLUMNS d
LEFT JOIN information_schema.COLUMNS p
  ON p.TABLE_SCHEMA = 'shop_prod' AND p.TABLE_NAME = d.TABLE_NAME AND p.COLUMN_NAME = d.COLUMN_NAME
WHERE d.TABLE_SCHEMA = 'shop_dev' AND d.TABLE_NAME = 'members' AND p.COLUMN_NAME IS NULL;

-- [4] Fix · run as root
ALTER TABLE shop_prod.members ADD COLUMN phone VARCHAR(20);

-- [5] After the fix · run as root · expect no error
INSERT INTO shop_prod.members (id, name, phone) VALUES (1, 'Kim', '010-1234-5678');
```

Actual error output:

```
ERROR 1054 (42S22): Unknown column 'phone' in 'field list'
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
```

## 3. A string value without quotes in WHERE
<a id="3-unquoted-string"></a>

WHERE user_name = Kim has no quotes, so MySQL reads Kim as a column name. This often happens when SQL is built by concatenating a variable into the string.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1054 · A string value without quotes in WHERE
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, user_name VARCHAR(50));
INSERT INTO users VALUES (1, 'Kim'), (2, 'Lee');

-- [2] Reproduce · run as lab_a · expect ERROR 1054
SELECT id, user_name FROM users WHERE user_name = Kim;

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'users';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, user_name FROM users WHERE user_name = 'Kim';
```

Actual error output:

```
ERROR 1054 (42S22): Unknown column 'Kim' in 'where clause'
```

After the fix:

```
+----+-----------+
| id | user_name |
+----+-----------+
|  1 | Kim       |
+----+-----------+
1 row in set (0.00 sec)
```

## 4. Using a SELECT alias in WHERE
<a id="4-alias-in-where"></a>

total is an alias created in the SELECT list. WHERE is evaluated before the SELECT list, so the alias does not exist there yet.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1054 · Using a SELECT alias in WHERE
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE order_lines (id INT PRIMARY KEY, price DECIMAL(10,2), qty INT);
INSERT INTO order_lines VALUES (1, 30.00, 2), (2, 50.00, 3), (3, 10.00, 1);

-- [2] Reproduce · run as lab_a · expect ERROR 1054
SELECT id, price * qty AS total FROM order_lines WHERE total > 50;

-- [3] Check the cause · run as lab_a
SELECT id, price * qty AS total FROM order_lines;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, price * qty AS total FROM order_lines WHERE price * qty > 50;
```

Actual error output:

```
ERROR 1054 (42S22): Unknown column 'total' in 'where clause'
```

After the fix:

```
+----+--------+
| id | total  |
+----+--------+
|  1 |  60.00 |
|  2 | 150.00 |
+----+--------+
2 rows in set (0.00 sec)
```

## 5. Mixing comma joins with JOIN … ON
<a id="5-comma-join-on"></a>

In FROM customers c, orders o JOIN items i ON …, JOIN binds tighter than the comma. The ON clause belongs to orders o JOIN items i only, so c.id is not visible there.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1054 · Mixing comma joins with JOIN … ON
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, item_id INT);
CREATE TABLE items (id INT PRIMARY KEY, title VARCHAR(50));
INSERT INTO customers VALUES (1, 'Kim');
INSERT INTO items VALUES (10, 'pen');
INSERT INTO orders VALUES (100, 1, 10);

-- [2] Reproduce · run as lab_a · expect ERROR 1054
SELECT c.name, i.title
FROM customers c, orders o
JOIN items i ON i.id = o.item_id AND o.customer_id = c.id;

-- [3] Check the cause · run as lab_a
SELECT c.name, o.id AS order_id FROM customers c, orders o WHERE o.customer_id = c.id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT c.name, i.title
FROM customers c
JOIN orders o ON o.customer_id = c.id
JOIN items i ON i.id = o.item_id;
```

Actual error output:

```
ERROR 1054 (42S22): Unknown column 'c.id' in 'on clause'
```

After the fix:

```
+------+-------+
| name | title |
+------+-------+
| Kim  | pen   |
+------+-------+
1 row in set (0.00 sec)
```

## 6. The table has an alias, but the query uses the table name
<a id="6-table-alias-not-used"></a>

After FROM users u, the table is only known as u in this query. users.id no longer points to anything.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1054 · The table has an alias, but the query uses the table name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, user_name VARCHAR(50), email VARCHAR(100));
INSERT INTO users VALUES (1, 'Kim', 'kim@example.com'), (2, 'Lee', 'lee@example.com');

-- [2] Reproduce · run as lab_a · expect ERROR 1054
SELECT users.id, users.user_name FROM users u WHERE u.id = 1;

-- [3] Check the cause · run as lab_a
SELECT u.* FROM users u WHERE u.id = 1;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT u.id, u.user_name FROM users u WHERE u.id = 1;
```

Actual error output:

```
ERROR 1054 (42S22): Unknown column 'users.id' in 'field list'
```

After the fix:

```
+----+-----------+
| id | user_name |
+----+-----------+
|  1 | Kim       |
+----+-----------+
1 row in set (0.00 sec)
```

## 7. Filtering on ROW_NUMBER() with WHERE rn = 1
<a id="7-window-function-alias-in-where"></a>

rn is computed by a window function in the SELECT list, after WHERE has already run. For "latest or largest row per group" queries this is the usual stumbling block.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1054 · Filtering on ROW_NUMBER() with WHERE rn = 1
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer VARCHAR(20), amount INT);
INSERT INTO orders VALUES (1, 'Kim', 100), (2, 'Kim', 300), (3, 'Lee', 200);

-- [2] Reproduce · run as lab_a · expect ERROR 1054
SELECT id, customer, amount,
       ROW_NUMBER() OVER (PARTITION BY customer ORDER BY amount DESC) AS rn
FROM orders
WHERE rn = 1;

-- [3] Check the cause · run as lab_a
SELECT id, customer, amount,
       ROW_NUMBER() OVER (PARTITION BY customer ORDER BY amount DESC) AS rn
FROM orders;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, customer, amount
FROM (
  SELECT id, customer, amount,
         ROW_NUMBER() OVER (PARTITION BY customer ORDER BY amount DESC) AS rn
  FROM orders
) t
WHERE rn = 1;
```

Actual error output:

```
ERROR 1054 (42S22): Unknown column 'rn' in 'where clause'
```

After the fix:

```
+----+----------+--------+
| id | customer | amount |
+----+----------+--------+
|  2 | Kim      |    300 |
|  3 | Lee      |    200 |
+----+----------+--------+
2 rows in set (0.00 sec)
```

## 8. Reusing an alias inside the same SELECT list
<a id="8-alias-in-same-select"></a>

total * 0.1 AS tax refers to total, which is defined one item earlier in the same list. Aliases are not visible to the other expressions of that list, so the message says 'field list'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1054 · Reusing an alias inside the same SELECT list
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE order_lines (id INT PRIMARY KEY, price INT, qty INT);
INSERT INTO order_lines VALUES (1, 3000, 2), (2, 5000, 3);

-- [2] Reproduce · run as lab_a · expect ERROR 1054
SELECT id, price * qty AS total, total * 0.1 AS tax FROM order_lines;

-- [3] Check the cause · run as lab_a
SELECT id, price * qty AS total FROM order_lines;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, total, total * 0.1 AS tax
FROM (SELECT id, price * qty AS total FROM order_lines) t;
```

Actual error output:

```
ERROR 1054 (42S22): Unknown column 'total' in 'field list'
```

After the fix:

```
+----+-------+--------+
| id | total | tax    |
+----+-------+--------+
|  1 |  6000 |  600.0 |
|  2 | 15000 | 1500.0 |
+----+-------+--------+
2 rows in set (0.00 sec)
```

## 9. A trigger still writes to the old column name
<a id="9-trigger-uses-the-old-column-name"></a>

The UPDATE on products only touches price, yet the message complains about old_price. That name is in the trigger trg_price, which inserts into price_log; the column there was renamed to before_price.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1054 · A trigger still writes to the old column name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SET GLOBAL log_bin_trust_function_creators = 1;

-- [2] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, price INT);
CREATE TABLE price_log (product_id INT, old_price INT, new_price INT);
INSERT INTO products VALUES (1, 1000);
CREATE TRIGGER trg_price AFTER UPDATE ON products FOR EACH ROW
  INSERT INTO price_log (product_id, old_price, new_price) VALUES (NEW.id, OLD.price, NEW.price);
ALTER TABLE price_log RENAME COLUMN old_price TO before_price;

-- [3] Reproduce · run as lab_a · expect ERROR 1054
UPDATE products SET price = 1200 WHERE id = 1;

-- [4] Check the cause · run as lab_a
SELECT TRIGGER_NAME, EVENT_MANIPULATION, ACTION_STATEMENT
FROM information_schema.TRIGGERS
WHERE EVENT_OBJECT_SCHEMA = 'lab_a' AND EVENT_OBJECT_TABLE = 'products'\G
SHOW COLUMNS FROM price_log;

-- [5] Fix · run as lab_a
DROP TRIGGER trg_price;
CREATE TRIGGER trg_price AFTER UPDATE ON products FOR EACH ROW
  INSERT INTO price_log (product_id, before_price, new_price) VALUES (NEW.id, OLD.price, NEW.price);

-- [6] After the fix · run as lab_a · expect no error
UPDATE products SET price = 1200 WHERE id = 1;
SELECT * FROM price_log;
```

Actual error output:

```
ERROR 1054 (42S22): Unknown column 'old_price' in 'field list'
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+------------+--------------+-----------+
| product_id | before_price | new_price |
+------------+--------------+-----------+
|          1 |         1000 |      1200 |
+------------+--------------+-----------+
1 row in set (0.00 sec)
```

## 10. A stored procedure still uses a renamed column
<a id="10-procedure-after-a-column-rename"></a>

user_name was renamed to display_name. The ALTER TABLE gave no warning about the procedure find_user; it only fails when it is called.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1054 · A stored procedure still uses a renamed column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, user_name VARCHAR(50), email VARCHAR(100));
INSERT INTO users VALUES (1, 'Kim', 'kim@example.com'), (2, 'Lee', 'lee@example.com');
CREATE PROCEDURE find_user(p_id INT)
  SELECT id, user_name FROM users WHERE id = p_id;
ALTER TABLE users RENAME COLUMN user_name TO display_name;

-- [2] Reproduce · run as lab_a · expect ERROR 1054
CALL find_user(1);

-- [3] Check the cause · run as lab_a
SELECT ROUTINE_NAME, ROUTINE_DEFINITION FROM information_schema.ROUTINES
WHERE ROUTINE_SCHEMA = 'lab_a' AND ROUTINE_DEFINITION LIKE '%user_name%';

-- [4] Fix · run as lab_a
DROP PROCEDURE find_user;
CREATE PROCEDURE find_user(p_id INT)
  SELECT id, display_name FROM users WHERE id = p_id;

-- [5] After the fix · run as lab_a · expect no error
CALL find_user(1);
```

Actual error output:

```
ERROR 1054 (42S22): Unknown column 'user_name' in 'field list'
```

After the fix:

```
+----+--------------+
| id | display_name |
+----+--------------+
|  1 | Kim          |
+----+--------------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 11. UPDATE uses a column of a table it does not list
<a id="11-update-without-the-joined-table"></a>

UPDATE orders SET total = order_sums.amount WHERE id = order_sums.order_id never mentions order_sums as a table, so none of its columns can be used.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1054 · UPDATE uses a column of a table it does not list
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, total INT);
CREATE TABLE order_sums (order_id INT PRIMARY KEY, amount INT);
INSERT INTO orders VALUES (1, 0), (2, 0);
INSERT INTO order_sums VALUES (1, 6000), (2, 15000);

-- [2] Reproduce · run as lab_a · expect ERROR 1054
UPDATE orders SET total = order_sums.amount WHERE id = order_sums.order_id;

-- [3] Check the cause · run as lab_a
SELECT o.id, o.total, s.amount
FROM orders o JOIN order_sums s ON s.order_id = o.id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
UPDATE orders o
JOIN order_sums s ON s.order_id = o.id
SET o.total = s.amount;
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1054 (42S22): Unknown column 'order_sums.order_id' in 'where clause'
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Rows matched: 2  Changed: 2  Warnings: 0

+----+-------+
| id | total |
+----+-------+
|  1 |  6000 |
|  2 | 15000 |
+----+-------+
2 rows in set (0.00 sec)
```

## 12. The derived table does not return that column
<a id="12-column-missing-from-subquery"></a>

users has email, but the subquery t selects only id and user_name. The outer query can only see what the subquery returns.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1054 · The derived table does not return that column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, user_name VARCHAR(50), email VARCHAR(100));
INSERT INTO users VALUES (1, 'Kim', 'kim@example.com'), (2, 'Lee', 'lee@example.com');

-- [2] Reproduce · run as lab_a · expect ERROR 1054
SELECT t.user_name, t.email
FROM (SELECT id, user_name FROM users) t;

-- [3] Check the cause · run as lab_a
CREATE TEMPORARY TABLE t AS SELECT id, user_name FROM users;
SHOW COLUMNS FROM t;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT t.user_name, t.email
FROM (SELECT id, user_name, email FROM users) t;
```

Actual error output:

```
ERROR 1054 (42S22): Unknown column 't.email' in 'field list'
```

After the fix:

```
+-----------+-----------------+
| user_name | email           |
+-----------+-----------------+
| Kim       | kim@example.com |
| Lee       | lee@example.com |
+-----------+-----------------+
2 rows in set (0.00 sec)
```

## 13. A subquery in FROM refers to the outer table without LATERAL
<a id="13-derived-table-without-lateral"></a>

The subquery o should find the last order of each customer, so it uses c.id. A derived table in FROM cannot see the tables next to it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1054 · A subquery in FROM refers to the outer table without LATERAL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount INT);
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO orders VALUES (10, 1, 100), (11, 1, 300), (12, 2, 200);

-- [2] Reproduce · run as lab_a · expect ERROR 1054
SELECT c.name, o.id, o.amount
FROM customers c
JOIN (SELECT id, amount FROM orders
      WHERE customer_id = c.id
      ORDER BY id DESC LIMIT 1) o;

-- [3] Check the cause · run as lab_a
SELECT c.id, c.name, (SELECT MAX(o.id) FROM orders o WHERE o.customer_id = c.id) AS last_order_id
FROM customers c;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT c.name, o.id, o.amount
FROM customers c
JOIN LATERAL (SELECT id, amount FROM orders
      WHERE customer_id = c.id
      ORDER BY id DESC LIMIT 1) o ON TRUE;
```

Actual error output:

```
ERROR 1054 (42S22): Unknown column 'c.id' in 'where clause'
```

After the fix:

```
+------+----+--------+
| name | id | amount |
+------+----+--------+
| Kim  | 11 |    300 |
| Lee  | 12 |    200 |
+------+----+--------+
2 rows in set (0.00 sec)
```

## 14. ON DUPLICATE KEY UPDATE uses new.col without AS new
<a id="14-new-alias-missing-in-upsert"></a>

new is not a keyword here. It is a row alias that you have to define yourself after VALUES.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1054 · ON DUPLICATE KEY UPDATE uses new.col without AS new
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock (sku VARCHAR(10) PRIMARY KEY, qty INT);
INSERT INTO stock VALUES ('A-1', 5);

-- [2] Reproduce · run as lab_a · expect ERROR 1054
INSERT INTO stock (sku, qty) VALUES ('A-1', 3)
ON DUPLICATE KEY UPDATE qty = stock.qty + new.qty;

-- [3] Check the cause · run as lab_a
SELECT VERSION();
SELECT * FROM stock;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO stock (sku, qty) VALUES ('A-1', 3) AS new
ON DUPLICATE KEY UPDATE qty = stock.qty + new.qty;
SELECT * FROM stock;
```

Actual error output:

```
ERROR 1054 (42S22): Unknown column 'new.qty' in 'field list'
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)

+-----+------+
| sku | qty  |
+-----+------+
| A-1 |    8 |
+-----+------+
1 row in set (0.00 sec)
```

## 15. Double quotes around a value while ANSI_QUOTES is on
<a id="15-double-quotes-with-ansi-quotes"></a>

With ANSI_QUOTES in sql_mode, "Kim" is an identifier, like a name in backticks. The same query can work on one connection and fail on another.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1054 · Double quotes around a value while ANSI_QUOTES is on
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, user_name VARCHAR(50), email VARCHAR(100));
INSERT INTO users VALUES (1, 'Kim', 'kim@example.com'), (2, 'Lee', 'lee@example.com');

-- [2] Reproduce · run as lab_a · expect ERROR 1054
SET SESSION sql_mode = CONCAT(@@sql_mode, ',ANSI_QUOTES');
SELECT id, email FROM users WHERE user_name = "Kim";

-- [3] Check the cause · run as lab_a
SET SESSION sql_mode = CONCAT(@@sql_mode, ',ANSI_QUOTES');
SELECT FIND_IN_SET('ANSI_QUOTES', @@SESSION.sql_mode) > 0 AS session_ansi_quotes,
       FIND_IN_SET('ANSI_QUOTES', @@GLOBAL.sql_mode) > 0 AS global_ansi_quotes;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET SESSION sql_mode = CONCAT(@@sql_mode, ',ANSI_QUOTES');
SELECT id, email FROM users WHERE user_name = 'Kim';
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1054 (42S22): Unknown column 'Kim' in 'where clause'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+----+-----------------+
| id | email           |
+----+-----------------+
|  1 | kim@example.com |
+----+-----------------+
1 row in set (0.00 sec)
```

## 16. Backticks used as quotes around a value
<a id="16-backticks-around-a-value"></a>

Backticks are only for names. The text between them, Lee, is looked up as a column.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1054 · Backticks used as quotes around a value
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, user_name VARCHAR(50), email VARCHAR(100));
INSERT INTO users VALUES (1, 'Kim', 'kim@example.com'), (2, 'Lee', 'lee@example.com');

-- [2] Reproduce · run as lab_a · expect ERROR 1054
SELECT id, email FROM users WHERE user_name = `Lee`;

-- [3] Check the cause · run as lab_a
SELECT COUNT(*) FROM information_schema.COLUMNS
WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'users' AND COLUMN_NAME = 'Lee';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, email FROM users WHERE `user_name` = 'Lee';
```

Actual error output:

```
ERROR 1054 (42S22): Unknown column 'Lee' in 'where clause'
```

After the fix:

```
+----+-----------------+
| id | email           |
+----+-----------------+
|  2 | lee@example.com |
+----+-----------------+
1 row in set (0.00 sec)
```

## 17. Curly quotes copied from a document or chat
<a id="17-curly-quotes-from-a-document"></a>

The quotes are ‘ and ’, not the straight '. MySQL does not treat them as quotes; they become part of the name, and the message shows them: '‘Kim’'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1054 · Curly quotes copied from a document or chat
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, user_name VARCHAR(50), email VARCHAR(100));
INSERT INTO users VALUES (1, 'Kim', 'kim@example.com'), (2, 'Lee', 'lee@example.com');

-- [2] Reproduce · run as lab_a · expect ERROR 1054
SELECT id, email FROM users WHERE user_name = ‘Kim’;

-- [3] Check the cause · run as lab_a
SELECT HEX('‘') AS curly_quote, HEX('''') AS straight_quote;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, email FROM users WHERE user_name = 'Kim';
```

Actual error output:

```
ERROR 1054 (42S22): Unknown column '‘Kim’' in 'where clause'
```

After the fix:

```
+----+-----------------+
| id | email           |
+----+-----------------+
|  1 | kim@example.com |
+----+-----------------+
1 row in set (0.00 sec)
```

## 18. The column name contains a hyphen
<a id="18-hyphen-in-column-name"></a>

user-name without backticks means user minus name. That is why the message reports only half of it: Unknown column 'user'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1054 · The column name contains a hyphen
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE imports (id INT PRIMARY KEY, `user-name` VARCHAR(20));
INSERT INTO imports VALUES (1, 'Kim');

-- [2] Reproduce · run as lab_a · expect ERROR 1054
SELECT id, user-name FROM imports;

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'imports' ORDER BY ORDINAL_POSITION;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, `user-name` FROM imports;
```

Actual error output:

```
ERROR 1054 (42S22): Unknown column 'user' in 'field list'
```

After the fix:

```
+----+-----------+
| id | user-name |
+----+-----------+
|  1 | Kim       |
+----+-----------+
1 row in set (0.00 sec)
```

## 19. ORDER BY after UNION uses a column that is not selected
<a id="19-order-by-after-union"></a>

An ORDER BY at the end sorts the combined result, which only has id and item. The message ends with 'order clause'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1054 · ORDER BY after UNION uses a column that is not selected
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE sales_2025 (id INT PRIMARY KEY, item VARCHAR(20), sold_at DATE);
CREATE TABLE sales_2026 LIKE sales_2025;
INSERT INTO sales_2025 VALUES (1, 'pen', '2025-12-30');
INSERT INTO sales_2026 VALUES (2, 'desk', '2026-01-02');

-- [2] Reproduce · run as lab_a · expect ERROR 1054
SELECT id, item FROM sales_2025
UNION ALL
SELECT id, item FROM sales_2026
ORDER BY sold_at DESC;

-- [3] Check the cause · run as lab_a
SELECT TABLE_NAME, COLUMN_NAME FROM information_schema.COLUMNS
WHERE TABLE_SCHEMA = 'lab_a' AND COLUMN_NAME = 'sold_at' ORDER BY TABLE_NAME;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, item, sold_at FROM sales_2025
UNION ALL
SELECT id, item, sold_at FROM sales_2026
ORDER BY sold_at DESC;
```

Actual error output:

```
ERROR 1054 (42S22): Unknown column 'sold_at' in 'order clause'
```

After the fix:

```
+----+------+------------+
| id | item | sold_at    |
+----+------+------------+
|  2 | desk | 2026-01-02 |
|  1 | pen  | 2025-12-30 |
+----+------+------------+
2 rows in set (0.00 sec)
```

## 20. HAVING on a column that is not in the SELECT list
<a id="20-having-on-an-unselected-column"></a>

The table has price, but this query selects only id and name. Without grouping, HAVING filters the selected result, and price is not part of it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1054 · HAVING on a column that is not in the SELECT list
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, name VARCHAR(20), price INT);
INSERT INTO products VALUES (1, 'pen', 1000), (2, 'desk', 90000);

-- [2] Reproduce · run as lab_a · expect ERROR 1054
SELECT id, name FROM products HAVING price > 5000;

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'products' ORDER BY ORDINAL_POSITION;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, name FROM products WHERE price > 5000;
```

Actual error output:

```
ERROR 1054 (42S22): Unknown column 'price' in 'having clause'
```

After the fix:

```
+----+------+
| id | name |
+----+------+
|  2 | desk |
+----+------+
1 row in set (0.00 sec)
```

## 21. JOIN … USING when the column names differ
<a id="21-join-using-different-names"></a>

USING (customer_id) needs a column with that name in both tables. In customers the key is called id. The message says 'from clause'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1054 · JOIN … USING when the column names differ
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT);
INSERT INTO customers VALUES (1, 'Kim');
INSERT INTO orders VALUES (10, 1);

-- [2] Reproduce · run as lab_a · expect ERROR 1054
SELECT o.id, c.name FROM orders o JOIN customers c USING (customer_id);

-- [3] Check the cause · run as lab_a
SELECT TABLE_NAME, COLUMN_NAME FROM information_schema.COLUMNS
WHERE TABLE_SCHEMA = 'lab_a' AND COLUMN_NAME = 'customer_id';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT o.id, c.name FROM orders o JOIN customers c ON c.id = o.customer_id;
```

Actual error output:

```
ERROR 1054 (42S22): Unknown column 'customer_id' in 'from clause'
```

After the fix:

```
+----+------+
| id | name |
+----+------+
| 10 | Kim  |
+----+------+
1 row in set (0.00 sec)
```

## 22. Reading a JSON key as column.key
<a id="22-json-key-with-a-dot"></a>

In payload.user, MySQL takes payload as a table and user as its column. A JSON column is not opened with a dot.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1054 · Reading a JSON key as column.key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE events (id INT PRIMARY KEY, payload JSON);
INSERT INTO events VALUES (1, '{"user": "Kim", "type": "login"}');

-- [2] Reproduce · run as lab_a · expect ERROR 1054
SELECT id, payload.user FROM events;

-- [3] Check the cause · run as lab_a
SELECT id, JSON_KEYS(payload) AS json_keys FROM events;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, payload->>'$.user' AS user_name FROM events;
```

Actual error output:

```
ERROR 1054 (42S22): Unknown column 'payload.user' in 'field list'
```

After the fix:

```
+----+-----------+
| id | user_name |
+----+-----------+
|  1 | Kim       |
+----+-----------+
1 row in set (0.00 sec)
```

## 23. A user variable without the @
<a id="23-user-variable-without-at-sign"></a>

The variable was set as @min_amount, but the query says min_amount. Without @ it is a column name.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1054 · A user variable without the @
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT);
INSERT INTO orders VALUES (1, 100), (2, 300);

-- [2] Reproduce · run as lab_a · expect ERROR 1054
SET @min_amount = 200;
SELECT * FROM orders WHERE amount >= min_amount;

-- [3] Check the cause · run as lab_a
SET @min_amount = 200;
SELECT @min_amount;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET @min_amount = 200;
SELECT * FROM orders WHERE amount >= @min_amount;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1054 (42S22): Unknown column 'min_amount' in 'where clause'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+----+--------+
| id | amount |
+----+--------+
|  2 |    300 |
+----+--------+
1 row in set (0.00 sec)
```

## 24. ALTER TABLE … ADD COLUMN … AFTER a column that does not exist
<a id="24-add-column-after-a-missing-column"></a>

The new column phone is fine; the position is not. Here the message ends with the table name: Unknown column 'username' in 'users'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1054 · ALTER TABLE … ADD COLUMN … AFTER a column that does not exist
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, user_name VARCHAR(50), email VARCHAR(100));
INSERT INTO users VALUES (1, 'Kim', 'kim@example.com'), (2, 'Lee', 'lee@example.com');

-- [2] Reproduce · run as lab_a · expect ERROR 1054
ALTER TABLE users ADD COLUMN phone VARCHAR(20) AFTER username;

-- [3] Check the cause · run as lab_a
SHOW COLUMNS FROM users;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE users ADD COLUMN phone VARCHAR(20) AFTER user_name;
SHOW COLUMNS FROM users;
```

Actual error output:

```
ERROR 1054 (42S22): Unknown column 'username' in 'users'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0

+-----------+--------------+------+-----+---------+-------+
| Field     | Type         | Null | Key | Default | Extra |
+-----------+--------------+------+-----+---------+-------+
| id        | int          | NO   | PRI | NULL    |       |
| user_name | varchar(50)  | YES  |     | NULL    |       |
| phone     | varchar(20)  | YES  |     | NULL    |       |
| email     | varchar(100) | YES  |     | NULL    |       |
+-----------+--------------+------+-----+---------+-------+
4 rows in set (0.00 sec)
```

## 25. An invisible character in the column name
<a id="25-invisible-character-in-column-name"></a>

The column looks like id, but its name starts with a byte order mark (BOM). This can happen when a tool creates the table from the header line of a UTF-8 CSV file. Here the table was created with such a name directly.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1054 · An invisible character in the column name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE csv_import (`﻿id` INT, name VARCHAR(20));
INSERT INTO csv_import VALUES (1, 'Kim');

-- [2] Reproduce · run as lab_a · expect ERROR 1054
SELECT id, name FROM csv_import;

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, CHAR_LENGTH(COLUMN_NAME) AS chars, HEX(COLUMN_NAME) AS hex
FROM information_schema.COLUMNS
WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'csv_import' ORDER BY ORDINAL_POSITION;

-- [4] Fix · run as lab_a
ALTER TABLE csv_import RENAME COLUMN `﻿id` TO id;

-- [5] After the fix · run as lab_a · expect no error
SELECT id, name FROM csv_import;
```

Actual error output:

```
ERROR 1054 (42S22): Unknown column 'id' in 'field list'
```

After the fix:

```
+------+------+
| id   | name |
+------+------+
|    1 | Kim  |
+------+------+
1 row in set (0.00 sec)
```

## 26. The Password column of mysql.user (old password instructions)
<a id="26-mysql-user-password-column"></a>

Older guides read or update mysql.user.Password. That column does not exist in 8.4.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1054 · The Password column of mysql.user (old password instructions)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER 'app_user'@'%' IDENTIFIED BY 'Old_pw_2026!';

-- [2] Reproduce · run as root · expect ERROR 1054
SELECT User, Host, Password FROM mysql.user WHERE User = 'app_user';

-- [3] Check the cause · run as root
SELECT COLUMN_NAME FROM information_schema.COLUMNS
WHERE TABLE_SCHEMA = 'mysql' AND TABLE_NAME = 'user'
  AND (COLUMN_NAME LIKE '%password%' OR COLUMN_NAME IN ('plugin', 'authentication_string'));

-- [4] Fix · run as root
ALTER USER 'app_user'@'%' IDENTIFIED BY 'New_pw_2026!';

-- [5] After the fix · run as root · expect no error
SELECT User, Host, plugin, LENGTH(authentication_string) > 0 AS has_password
FROM mysql.user WHERE User = 'app_user';
```

Actual error output:

```
ERROR 1054 (42S22): Unknown column 'Password' in 'field list'
```

After the fix:

```
+----------+------+-----------------------+--------------+
| User     | Host | plugin                | has_password |
+----------+------+-----------------------+--------------+
| app_user | %    | caching_sha2_password |            1 |
+----------+------+-----------------------+--------------+
1 row in set (0.00 sec)
```

## 27. ROWNUM from an Oracle query
<a id="27-rownum-from-oracle"></a>

MySQL has no ROWNUM pseudocolumn, so it is looked up as a normal column of notices.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1054 · ROWNUM from an Oracle query
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE notices (id INT PRIMARY KEY, title VARCHAR(20));
INSERT INTO notices VALUES (1, 'first'), (2, 'second'), (3, 'third');

-- [2] Reproduce · run as lab_a · expect ERROR 1054
SELECT id, title FROM notices WHERE ROWNUM <= 2;

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'notices' ORDER BY ORDINAL_POSITION;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, title FROM notices ORDER BY id LIMIT 2;
```

Actual error output:

```
ERROR 1054 (42S22): Unknown column 'ROWNUM' in 'where clause'
```

After the fix:

```
+----+--------+
| id | title  |
+----+--------+
|  1 | first  |
|  2 | second |
+----+--------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1054](https://errorfixlab.96ssg.com/en/mysql-1054/). Outputs are copied from the verification run, not written by hand.
