# MySQL ERROR 1264 (22003): Out of range value for column

A number exceeded the range of the column (or parameter or function return) type, so strict mode rejected the statement.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-31

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1264/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1264/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1264/)

## Causes

1. [TINYINT column receives a value above 127](#1-tinyint-too-small)
2. [DECIMAL(5,2) receives 1250.00](#2-decimal-precision-too-small)
3. [Phone number stored in an INT column](#3-phone-number-in-int)
4. [Negative value into an INT UNSIGNED column](#4-negative-into-unsigned)
5. [Treating TINYINT(1) as "one digit"](#5-tinyint1-is-not-boolean)
6. [Expecting INT(20) to hold 20 digits](#6-int-display-width)
7. [Millisecond timestamp into an INT column](#7-epoch-milliseconds-in-int)
8. [Year-month (202612) stored in SMALLINT](#8-smallint-yyyymm)
9. [Year 1900 into a YEAR column](#9-year-before-1901)
10. [View counter +1 hits the TINYINT limit (127)](#10-counter-increment-overflow)
11. [ALTER to a smaller type while a large value remains](#11-alter-to-smaller-type)
12. [INSERT ... SELECT from BIGINT into INT](#12-insert-select-from-bigint)
13. [SUM result into an INT summary column](#13-sum-into-int-column)
14. [Generated column (qty * unit_price) overflows INT](#14-generated-column-overflow)
15. [Trigger writes to a log column that is too small](#15-trigger-log-table-overflow)
16. [Procedure parameter declared TINYINT](#16-procedure-parameter-tinyint)
17. [Function result larger than RETURNS SMALLINT](#17-function-return-smallint)

## 1. TINYINT column receives a value above 127
<a id="1-tinyint-too-small"></a>

products.stock was TINYINT. Inserting a stock of 300 failed with Out of range value for column 'stock' at row 1.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1264 · TINYINT column receives a value above 127
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, name VARCHAR(50), stock TINYINT);
INSERT INTO products VALUES (1, 'Pen', 100);

-- [2] Reproduce · run as lab_a · expect ERROR 1264
INSERT INTO products VALUES (2, 'Paper', 300);

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'products' AND COLUMN_NAME = 'stock';

-- [4] Fix · run as lab_a
ALTER TABLE products MODIFY stock INT;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO products VALUES (2, 'Paper', 300);
SELECT * FROM products;
```

Actual error output:

```
ERROR 1264 (22003): Out of range value for column 'stock' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+-------+-------+
| id | name  | stock |
+----+-------+-------+
|  1 | Pen   |   100 |
|  2 | Paper |   300 |
+----+-------+-------+
2 rows in set (0.00 sec)
```

## 2. DECIMAL(5,2) receives 1250.00
<a id="2-decimal-precision-too-small"></a>

DECIMAL(5,2) means 5 digits in total, 2 after the decimal point, so the maximum is 999.99. 999.99 went in, but 1250.00 raised 1264 on the price column.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1264 · DECIMAL(5,2) receives 1250.00
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE prices (item_id INT PRIMARY KEY, price DECIMAL(5,2));
INSERT INTO prices VALUES (1, 999.99);

-- [2] Reproduce · run as lab_a · expect ERROR 1264
INSERT INTO prices VALUES (2, 1250.00);

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'prices' AND COLUMN_NAME = 'price';
SELECT NUMERIC_PRECISION, NUMERIC_SCALE FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'prices' AND COLUMN_NAME = 'price';

-- [4] Fix · run as lab_a
ALTER TABLE prices MODIFY price DECIMAL(10,2);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO prices VALUES (2, 1250.00);
SELECT * FROM prices;
```

Actual error output:

```
ERROR 1264 (22003): Out of range value for column 'price' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+---------+---------+
| item_id | price   |
+---------+---------+
|       1 |  999.99 |
|       2 | 1250.00 |
+---------+---------+
2 rows in set (0.00 sec)
```

## 3. Phone number stored in an INT column
<a id="3-phone-number-in-int"></a>

customers.phone was INT. Inserting 821012345678 raised 1264.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1264 · Phone number stored in an INT column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50), phone INT);

-- [2] Reproduce · run as lab_a · expect ERROR 1264
INSERT INTO customers VALUES (1, 'Kim', 821012345678);

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'customers' AND COLUMN_NAME = 'phone';
SELECT 821012345678 > 2147483647 AS over_int_max;

-- [4] Fix · run as lab_a
ALTER TABLE customers MODIFY phone VARCHAR(20);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO customers VALUES (1, 'Kim', '821012345678');
SELECT * FROM customers;
```

Actual error output:

```
ERROR 1264 (22003): Out of range value for column 'phone' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+------+--------------+
| id | name | phone        |
+----+------+--------------+
|  1 | Kim  | 821012345678 |
+----+------+--------------+
1 row in set (0.00 sec)
```

## 4. Negative value into an INT UNSIGNED column
<a id="4-negative-into-unsigned"></a>

stock_moves.qty was INT UNSIGNED. Inserting -5 for a stock decrease failed with Out of range value for column 'qty'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1264 · Negative value into an INT UNSIGNED column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock_moves (id INT PRIMARY KEY, qty INT UNSIGNED);

-- [2] Reproduce · run as lab_a · expect ERROR 1264
INSERT INTO stock_moves VALUES (1, -5);

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'stock_moves' AND COLUMN_NAME = 'qty';

-- [4] Fix · run as lab_a
ALTER TABLE stock_moves MODIFY qty INT;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO stock_moves VALUES (1, -5);
SELECT * FROM stock_moves;
```

Actual error output:

```
ERROR 1264 (22003): Out of range value for column 'qty' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+------+
| id | qty  |
+----+------+
|  1 |   -5 |
+----+------+
1 row in set (0.00 sec)
```

## 5. Treating TINYINT(1) as "one digit"
<a id="5-tinyint1-is-not-boolean"></a>

users.login_count was created as TINYINT(1). 9 went in, but 150 raised 1264. The (1) is only a display width; the range is still TINYINT's -128 to 127.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1264 · Treating TINYINT(1) as "one digit"
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, name VARCHAR(50), login_count TINYINT(1));
INSERT INTO users VALUES (1, 'Kim', 9);

-- [2] Reproduce · run as lab_a · expect ERROR 1264
INSERT INTO users VALUES (2, 'Lee', 150);

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'users' AND COLUMN_NAME = 'login_count';
SELECT DATA_TYPE, NUMERIC_PRECISION FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'users' AND COLUMN_NAME = 'login_count';

-- [4] Fix · run as lab_a
ALTER TABLE users MODIFY login_count INT;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO users VALUES (2, 'Lee', 150);
SELECT * FROM users;
```

Actual error output:

```
ERROR 1264 (22003): Out of range value for column 'login_count' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+------+-------------+
| id | name | login_count |
+----+------+-------------+
|  1 | Kim  |           9 |
|  2 | Lee  |         150 |
+----+------+-------------+
2 rows in set (0.00 sec)
```

## 6. Expecting INT(20) to hold 20 digits
<a id="6-int-display-width"></a>

orders.order_no was declared INT(20). A date-plus-sequence order number 20261231001 (11 digits) raised 1264.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1264 · Expecting INT(20) to hold 20 digits
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (order_no INT(20) PRIMARY KEY, amount DECIMAL(10,2));

-- [2] Reproduce · run as lab_a · expect ERROR 1264
INSERT INTO orders VALUES (20261231001, 15000);

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'orders' AND COLUMN_NAME = 'order_no';
SELECT 20261231001 > 2147483647 AS over_int_max;

-- [4] Fix · run as lab_a
ALTER TABLE orders MODIFY order_no BIGINT;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO orders VALUES (20261231001, 15000);
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1264 (22003): Out of range value for column 'order_no' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+-------------+----------+
| order_no    | amount   |
+-------------+----------+
| 20261231001 | 15000.00 |
+-------------+----------+
1 row in set (0.00 sec)
```

## 7. Millisecond timestamp into an INT column
<a id="7-epoch-milliseconds-in-int"></a>

events.created_ts was INT UNSIGNED. The seconds value 1767139200 went in, but the milliseconds value 1767139200123 (13 digits) raised 1264. This is the shape of JavaScript Date.now() or Java System.currentTimeMillis().

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1264 · Millisecond timestamp into an INT column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE events (id INT PRIMARY KEY, created_ts INT UNSIGNED);
INSERT INTO events VALUES (1, 1767139200);

-- [2] Reproduce · run as lab_a · expect ERROR 1264
INSERT INTO events VALUES (2, 1767139200123);

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'events' AND COLUMN_NAME = 'created_ts';
SELECT FROM_UNIXTIME(1767139200, '%Y-%m-%d') AS seconds_value, CHAR_LENGTH('1767139200123') AS digits;

-- [4] Fix · run as lab_a
ALTER TABLE events MODIFY created_ts BIGINT UNSIGNED;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO events VALUES (2, 1767139200123);
SELECT * FROM events;
```

Actual error output:

```
ERROR 1264 (22003): Out of range value for column 'created_ts' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+---------------+
| id | created_ts    |
+----+---------------+
|  1 |    1767139200 |
|  2 | 1767139200123 |
+----+---------------+
2 rows in set (0.00 sec)
```

## 8. Year-month (202612) stored in SMALLINT
<a id="8-smallint-yyyymm"></a>

monthly_sales.ym was SMALLINT. Inserting 202612 raised 1264; SMALLINT stops at 32767.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1264 · Year-month (202612) stored in SMALLINT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE monthly_sales (ym SMALLINT PRIMARY KEY, total DECIMAL(12,2));

-- [2] Reproduce · run as lab_a · expect ERROR 1264
INSERT INTO monthly_sales VALUES (202612, 5000000);

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'monthly_sales' AND COLUMN_NAME = 'ym';

-- [4] Fix · run as lab_a
ALTER TABLE monthly_sales MODIFY ym INT;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO monthly_sales VALUES (202612, 5000000);
SELECT * FROM monthly_sales;
```

Actual error output:

```
ERROR 1264 (22003): Out of range value for column 'ym' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+--------+------------+
| ym     | total      |
+--------+------------+
| 202612 | 5000000.00 |
+--------+------------+
1 row in set (0.00 sec)
```

## 9. Year 1900 into a YEAR column
<a id="9-year-before-1901"></a>

members.birth_year was a YEAR column. 1985 went in, but 1900 raised 1264. YEAR accepts only 1901 to 2155 (plus 0000).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1264 · Year 1900 into a YEAR column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, name VARCHAR(50), birth_year YEAR);
INSERT INTO members VALUES (1, 'Kim', 1985);

-- [2] Reproduce · run as lab_a · expect ERROR 1264
INSERT INTO members VALUES (2, 'Park', 1900);

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'members' AND COLUMN_NAME = 'birth_year';

-- [4] Fix · run as lab_a
ALTER TABLE members MODIFY birth_year SMALLINT;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO members VALUES (2, 'Park', 1900);
SELECT * FROM members;
```

Actual error output:

```
ERROR 1264 (22003): Out of range value for column 'birth_year' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+------+------------+
| id | name | birth_year |
+----+------+------------+
|  1 | Kim  |       1985 |
|  2 | Park |       1900 |
+----+------+------------+
2 rows in set (0.00 sec)
```

## 10. View counter +1 hits the TINYINT limit (127)
<a id="10-counter-increment-overflow"></a>

posts.views was TINYINT holding 127. UPDATE posts SET views = views + 1 failed with 1264 and the row still showed 127. It happens on UPDATE, not just INSERT.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1264 · View counter +1 hits the TINYINT limit (127)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE posts (id INT PRIMARY KEY, title VARCHAR(50), views TINYINT);
INSERT INTO posts VALUES (1, 'Notice', 127);

-- [2] Reproduce · run as lab_a · expect ERROR 1264
UPDATE posts SET views = views + 1 WHERE id = 1;
SELECT * FROM posts;

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'posts' AND COLUMN_NAME = 'views';
SELECT id, views, views + 1 AS next_value FROM posts;

-- [4] Fix · run as lab_a
ALTER TABLE posts MODIFY views INT UNSIGNED;

-- [5] After the fix · run as lab_a · expect no error
UPDATE posts SET views = views + 1 WHERE id = 1;
SELECT * FROM posts;
```

Actual error output:

```
ERROR 1264 (22003): Out of range value for column 'views' at row 1
+----+--------+-------+
| id | title  | views |
+----+--------+-------+
|  1 | Notice |   127 |
+----+--------+-------+
1 row in set (0.00 sec)
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+--------+-------+
| id | title  | views |
+----+--------+-------+
|  1 | Notice |   128 |
+----+--------+-------+
1 row in set (0.00 sec)
```

## 11. ALTER to a smaller type while a large value remains
<a id="11-alter-to-smaller-type"></a>

Shrinking items.qty from INT to SMALLINT failed with Out of range value for column 'qty' at row 3. Here row 3 means the third row ALTER was copying.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1264 · ALTER to a smaller type while a large value remains
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE items (id INT PRIMARY KEY, qty INT);
INSERT INTO items VALUES (1, 10), (2, 25), (3, 40000);

-- [2] Reproduce · run as lab_a · expect ERROR 1264
ALTER TABLE items MODIFY qty SMALLINT;

-- [3] Check the cause · run as lab_a
SELECT id, qty FROM items WHERE qty NOT BETWEEN -32768 AND 32767;

-- [4] Fix · run as lab_a
UPDATE items SET qty = 4000 WHERE id = 3;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE items MODIFY qty SMALLINT;
SELECT * FROM items;
```

Actual error output:

```
ERROR 1264 (22003): Out of range value for column 'qty' at row 3
```

After the fix:

```
Query OK, 3 rows affected (0.03 sec)
Records: 3  Duplicates: 0  Warnings: 0

+----+------+
| id | qty  |
+----+------+
|  1 |   10 |
|  2 |   25 |
|  3 | 4000 |
+----+------+
3 rows in set (0.01 sec)
```

## 12. INSERT ... SELECT from BIGINT into INT
<a id="12-insert-select-from-bigint"></a>

Copying order_lines.line_id (BIGINT) into an archive table failed at row 2. The first row was rolled back too, so COUNT(*) is 0.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1264 · INSERT ... SELECT from BIGINT into INT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE order_lines (line_id BIGINT PRIMARY KEY, qty INT);
INSERT INTO order_lines VALUES (1, 3), (2147483648, 5);
CREATE TABLE order_lines_archive (line_id INT PRIMARY KEY, qty INT);

-- [2] Reproduce · run as lab_a · expect ERROR 1264
INSERT INTO order_lines_archive SELECT line_id, qty FROM order_lines;
SELECT COUNT(*) FROM order_lines_archive;

-- [3] Check the cause · run as lab_a
SELECT TABLE_NAME, COLUMN_NAME, COLUMN_TYPE FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND COLUMN_NAME = 'line_id' ORDER BY TABLE_NAME;
SELECT MAX(line_id) FROM order_lines;

-- [4] Fix · run as lab_a
ALTER TABLE order_lines_archive MODIFY line_id BIGINT;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO order_lines_archive SELECT line_id, qty FROM order_lines;
SELECT * FROM order_lines_archive;
```

Actual error output:

```
ERROR 1264 (22003): Out of range value for column 'line_id' at row 2
+----------+
| COUNT(*) |
+----------+
|        0 |
+----------+
1 row in set (0.00 sec)
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+------------+------+
| line_id    | qty  |
+------------+------+
|          1 |    3 |
| 2147483648 |    5 |
+------------+------+
2 rows in set (0.00 sec)
```

## 13. SUM result into an INT summary column
<a id="13-sum-into-int-column"></a>

Each sales.amount fits in INT (1.5 billion and 0.9 billion), but inserting their sum into sales_summary.total (INT) raised 1264. Rows that fit one by one can overflow once added up.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1264 · SUM result into an INT summary column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE sales (id INT PRIMARY KEY, amount INT);
INSERT INTO sales VALUES (1, 1500000000), (2, 900000000);
CREATE TABLE sales_summary (sales_day DATE PRIMARY KEY, total INT);

-- [2] Reproduce · run as lab_a · expect ERROR 1264
INSERT INTO sales_summary SELECT '2026-12-31', SUM(amount) FROM sales;

-- [3] Check the cause · run as lab_a
SELECT SUM(amount) AS total FROM sales;
SELECT COLUMN_NAME, COLUMN_TYPE FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'sales_summary' AND COLUMN_NAME = 'total';

-- [4] Fix · run as lab_a
ALTER TABLE sales_summary MODIFY total BIGINT;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO sales_summary SELECT '2026-12-31', SUM(amount) FROM sales;
SELECT * FROM sales_summary;
```

Actual error output:

```
ERROR 1264 (22003): Out of range value for column 'total' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)
Records: 1  Duplicates: 0  Warnings: 0

+------------+------------+
| sales_day  | total      |
+------------+------------+
| 2026-12-31 | 2400000000 |
+------------+------------+
1 row in set (0.00 sec)
```

## 14. Generated column (qty * unit_price) overflows INT
<a id="14-generated-column-overflow"></a>

invoice_lines.line_total was INT AS (qty * unit_price) STORED. Inserting 3000 × 1200000 raised 1264 on line_total, a column the INSERT never mentioned.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1264 · Generated column (qty * unit_price) overflows INT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE invoice_lines (id INT PRIMARY KEY, qty INT, unit_price INT, line_total INT AS (qty * unit_price) STORED);
INSERT INTO invoice_lines (id, qty, unit_price) VALUES (1, 10, 5000);

-- [2] Reproduce · run as lab_a · expect ERROR 1264
INSERT INTO invoice_lines (id, qty, unit_price) VALUES (2, 3000, 1200000);

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE, GENERATION_EXPRESSION FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'invoice_lines' AND COLUMN_NAME = 'line_total';
SELECT 3000 * 1200000 AS line_total;

-- [4] Fix · run as lab_a
ALTER TABLE invoice_lines MODIFY line_total BIGINT AS (qty * unit_price) STORED;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO invoice_lines (id, qty, unit_price) VALUES (2, 3000, 1200000);
SELECT * FROM invoice_lines;
```

Actual error output:

```
ERROR 1264 (22003): Out of range value for column 'line_total' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+------+------------+------------+
| id | qty  | unit_price | line_total |
+----+------+------------+------------+
|  1 |   10 |       5000 |      50000 |
|  2 | 3000 |    1200000 | 3600000000 |
+----+------+------------+------------+
2 rows in set (0.00 sec)
```

## 15. Trigger writes to a log column that is too small
<a id="15-trigger-log-table-overflow"></a>

The UPDATE was on stock, but the message names diff, which stock does not have. The AFTER UPDATE trigger tried to put the difference 49900 into stock_log.diff (SMALLINT); the original UPDATE was cancelled too, so qty stayed 100.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1264 · Trigger writes to a log column that is too small
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SET GLOBAL log_bin_trust_function_creators = ON;

-- [2] Setup · run as lab_a
CREATE TABLE stock (item_id INT PRIMARY KEY, qty INT);
CREATE TABLE stock_log (id INT AUTO_INCREMENT PRIMARY KEY, item_id INT, diff SMALLINT);
INSERT INTO stock VALUES (1, 100);
CREATE TRIGGER stock_au AFTER UPDATE ON stock FOR EACH ROW
  INSERT INTO stock_log (item_id, diff) VALUES (NEW.item_id, NEW.qty - OLD.qty);

-- [3] Reproduce · run as lab_a · expect ERROR 1264
UPDATE stock SET qty = 50000 WHERE item_id = 1;
SELECT * FROM stock;

-- [4] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'stock_log' AND COLUMN_NAME = 'diff';
SELECT 50000 - 100 AS diff;
SELECT TRIGGER_NAME, ACTION_STATEMENT FROM information_schema.TRIGGERS WHERE TRIGGER_SCHEMA = 'lab_a';

-- [5] Fix · run as lab_a
ALTER TABLE stock_log MODIFY diff INT;

-- [6] After the fix · run as lab_a · expect no error
UPDATE stock SET qty = 50000 WHERE item_id = 1;
SELECT * FROM stock;
SELECT * FROM stock_log;
```

Actual error output:

```
ERROR 1264 (22003): Out of range value for column 'diff' at row 1
+---------+------+
| item_id | qty  |
+---------+------+
|       1 |  100 |
+---------+------+
1 row in set (0.00 sec)
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+---------+-------+
| item_id | qty   |
+---------+-------+
|       1 | 50000 |
+---------+-------+
1 row in set (0.00 sec)

+----+---------+-------+
| id | item_id | diff  |
+----+---------+-------+
|  1 |       1 | 49900 |
+----+---------+-------+
1 row in set (0.00 sec)
```

## 16. Procedure parameter declared TINYINT
<a id="16-procedure-parameter-tinyint"></a>

coupons.discount_pct is INT, yet add_coupon(2, 5000) raised 1264. p_amount in the message is a procedure parameter, not a table column. The first CALL (10) succeeded.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1264 · Procedure parameter declared TINYINT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE coupons (id INT PRIMARY KEY, discount_pct INT);
DELIMITER //
CREATE PROCEDURE add_coupon(IN p_id INT, IN p_amount TINYINT)
BEGIN
  INSERT INTO coupons VALUES (p_id, p_amount);
END //
DELIMITER ;

-- [2] Reproduce · run as lab_a · expect ERROR 1264
CALL add_coupon(1, 10);
CALL add_coupon(2, 5000);
SELECT * FROM coupons;

-- [3] Check the cause · run as lab_a
SELECT PARAMETER_NAME, DTD_IDENTIFIER FROM information_schema.PARAMETERS WHERE SPECIFIC_SCHEMA = 'lab_a' AND SPECIFIC_NAME = 'add_coupon' ORDER BY ORDINAL_POSITION;

-- [4] Fix · run as lab_a
DROP PROCEDURE add_coupon;
DELIMITER //
CREATE PROCEDURE add_coupon(IN p_id INT, IN p_amount INT)
BEGIN
  INSERT INTO coupons VALUES (p_id, p_amount);
END //
DELIMITER ;

-- [5] After the fix · run as lab_a · expect no error
CALL add_coupon(2, 5000);
SELECT * FROM coupons ORDER BY id;
```

Actual error output:

```
Query OK, 1 row affected (0.00 sec)

ERROR 1264 (22003): Out of range value for column 'p_amount' at row 1
+----+--------------+
| id | discount_pct |
+----+--------------+
|  1 |           10 |
+----+--------------+
1 row in set (0.00 sec)
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+--------------+
| id | discount_pct |
+----+--------------+
|  1 |           10 |
|  2 |         5000 |
+----+--------------+
2 rows in set (0.00 sec)
```

## 17. Function result larger than RETURNS SMALLINT
<a id="17-function-return-smallint"></a>

hours_between was declared RETURNS SMALLINT. 30 days (720 hours) worked, but 2020-01-01 to 2026-12-31 raised 1264. hours in the message is the SELECT alias.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1264 · Function result larger than RETURNS SMALLINT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SET GLOBAL log_bin_trust_function_creators = ON;

-- [2] Setup · run as lab_a
DELIMITER //
CREATE FUNCTION hours_between(p_from DATE, p_to DATE) RETURNS SMALLINT DETERMINISTIC
BEGIN
  RETURN DATEDIFF(p_to, p_from) * 24;
END //
DELIMITER ;

-- [3] Reproduce · run as lab_a · expect ERROR 1264
SELECT hours_between('2026-12-01', '2026-12-31') AS hours;
SELECT hours_between('2020-01-01', '2026-12-31') AS hours;

-- [4] Check the cause · run as lab_a
SELECT ROUTINE_NAME, DTD_IDENTIFIER FROM information_schema.ROUTINES WHERE ROUTINE_SCHEMA = 'lab_a' AND ROUTINE_NAME = 'hours_between';
SELECT DATEDIFF('2026-12-31', '2020-01-01') * 24 AS hours;

-- [5] Fix · run as lab_a
DROP FUNCTION hours_between;
DELIMITER //
CREATE FUNCTION hours_between(p_from DATE, p_to DATE) RETURNS INT DETERMINISTIC
BEGIN
  RETURN DATEDIFF(p_to, p_from) * 24;
END //
DELIMITER ;

-- [6] After the fix · run as lab_a · expect no error
SELECT hours_between('2020-01-01', '2026-12-31') AS hours;
```

Actual error output:

```
+-------+
| hours |
+-------+
|   720 |
+-------+
1 row in set (0.00 sec)

ERROR 1264 (22003): Out of range value for column 'hours' at row 1
```

After the fix:

```
+-------+
| hours |
+-------+
| 61344 |
+-------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1264](https://errorfixlab.96ssg.com/en/mysql-1264/). Outputs are copied from the verification run, not written by hand.
