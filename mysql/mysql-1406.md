# MySQL ERROR 1406 (22001): Data too long for column

A string is longer than the column length, and strict mode rejects it instead of cutting it.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-31

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1406/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1406/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1406/)

## Causes

1. [The value is longer than VARCHAR(n)](#1-value-longer-than-varchar)
2. [An UPDATE with CONCAT makes the value longer](#2-update-concat-grows)
3. [INSERT ... SELECT into a shorter column](#3-insert-select-narrower-column)
4. [Content larger than a TEXT column (65,535 bytes)](#4-text-over-64kb)
5. [A stored procedure variable shorter than the column it reads](#5-procedure-variable-too-short)
6. [NOW() into a CHAR(8) date column (YYYYMMDD)](#6-char8-date-now)
7. [UUID() into CHAR(32) (36 characters with dashes)](#7-uuid-into-char32)
8. [A SHA-256 hash in a column sized for SHA-1](#8-sha2-hash-column)
9. [VARBINARY(n) counts bytes, not characters](#9-varbinary-counts-bytes)
10. [A number wider than BIT(n)](#10-bit-column-overflow)
11. [A value extracted from JSON is longer than the target column](#11-json-value-into-varchar)
12. [Storing a GROUP_CONCAT result in a short column](#12-group-concat-into-column)
13. [ON DUPLICATE KEY UPDATE appends to a history column](#13-on-duplicate-update-concat)
14. [A generated column is shorter than its expression result](#14-generated-column-too-short)
15. [An audit table written by a trigger has a short column](#15-trigger-audit-too-short)
16. [A procedure IN parameter is too short](#16-procedure-parameter-too-short)
17. [A function's RETURNS type is shorter than the value it returns](#17-function-return-too-short)

## 1. The value is longer than VARCHAR(n)
<a id="1-value-longer-than-varchar"></a>

phone is VARCHAR(11), sized for digits only. A number with dashes, 010-1234-5678, is 13 characters, so the INSERT fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1406 · The value is longer than VARCHAR(n)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, phone VARCHAR(11));

-- [2] Reproduce · run as lab_a · expect ERROR 1406
INSERT INTO members VALUES (1, '010-1234-5678');

-- [3] Check the cause · run as lab_a
SELECT CHAR_LENGTH('010-1234-5678') AS len, CHARACTER_MAXIMUM_LENGTH AS max_len FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'members' AND column_name = 'phone';

-- [4] Fix · run as lab_a
ALTER TABLE members MODIFY phone VARCHAR(20);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO members VALUES (1, '010-1234-5678');
SELECT * FROM members;
```

Actual error output:

```
ERROR 1406 (22001): Data too long for column 'phone' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+---------------+
| id | phone         |
+----+---------------+
|  1 | 010-1234-5678 |
+----+---------------+
1 row in set (0.00 sec)
```

## 2. An UPDATE with CONCAT makes the value longer
<a id="2-update-concat-grows"></a>

memo is VARCHAR(20). Appending ' [checked]' makes row 2 27 characters long, so the UPDATE fails at row 2. Row 1 (19 characters) is not updated either.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1406 · An UPDATE with CONCAT makes the value longer
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, memo VARCHAR(20));
INSERT INTO orders VALUES (1, 'gift wrap'), (2, 'leave at the door');

-- [2] Reproduce · run as lab_a · expect ERROR 1406
UPDATE orders SET memo = CONCAT(memo, ' [checked]');

-- [3] Check the cause · run as lab_a
SELECT id, memo, CHAR_LENGTH(CONCAT(memo, ' [checked]')) AS new_len FROM orders ORDER BY id;

-- [4] Fix · run as lab_a
ALTER TABLE orders MODIFY memo VARCHAR(100);

-- [5] After the fix · run as lab_a · expect no error
UPDATE orders SET memo = CONCAT(memo, ' [checked]');
SELECT * FROM orders ORDER BY id;
```

Actual error output:

```
ERROR 1406 (22001): Data too long for column 'memo' at row 2
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Rows matched: 2  Changed: 2  Warnings: 0

+----+-----------------------------+
| id | memo                        |
+----+-----------------------------+
|  1 | gift wrap [checked]         |
|  2 | leave at the door [checked] |
+----+-----------------------------+
2 rows in set (0.00 sec)
```

## 3. INSERT ... SELECT into a shorter column
<a id="3-insert-select-narrower-column"></a>

products.name is VARCHAR(100) but label_print.label is VARCHAR(20). One product name is 47 characters, so the copy fails at row 2.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1406 · INSERT ... SELECT into a shorter column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, name VARCHAR(100));
INSERT INTO products VALUES (1, 'USB cable'), (2, 'Wireless ergonomic keyboard with numeric keypad');
CREATE TABLE label_print (id INT PRIMARY KEY, label VARCHAR(20));

-- [2] Reproduce · run as lab_a · expect ERROR 1406
INSERT INTO label_print (id, label) SELECT id, name FROM products;

-- [3] Check the cause · run as lab_a
SELECT id, CHAR_LENGTH(name) AS len FROM products WHERE CHAR_LENGTH(name) > 20;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO label_print (id, label) SELECT id, LEFT(name, 20) FROM products;
SELECT * FROM label_print ORDER BY id;
```

Actual error output:

```
ERROR 1406 (22001): Data too long for column 'label' at row 2
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+----------------------+
| id | label                |
+----+----------------------+
|  1 | USB cable            |
|  2 | Wireless ergonomic k |
+----+----------------------+
2 rows in set (0.00 sec)
```

## 4. Content larger than a TEXT column (65,535 bytes)
<a id="4-text-over-64kb"></a>

TEXT looks unlimited, but it holds at most 65,535 bytes. Saving a 70,000-byte log or article body fails with Data too long for column 'body' at row 1.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1406 · Content larger than a TEXT column (65,535 bytes)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE posts (id INT PRIMARY KEY, title VARCHAR(100), body TEXT);

-- [2] Reproduce · run as lab_a · expect ERROR 1406
INSERT INTO posts VALUES (1, 'Long log', REPEAT('a', 70000));

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, DATA_TYPE, CHARACTER_OCTET_LENGTH FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'posts' AND COLUMN_NAME = 'body';
SELECT LENGTH(REPEAT('a', 70000)) AS new_bytes;

-- [4] Fix · run as lab_a
ALTER TABLE posts MODIFY body MEDIUMTEXT;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO posts VALUES (1, 'Long log', REPEAT('a', 70000));
SELECT id, title, LENGTH(body) AS body_bytes FROM posts;
```

Actual error output:

```
ERROR 1406 (22001): Data too long for column 'body' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+----------+------------+
| id | title    | body_bytes |
+----+----------+------------+
|  1 | Long log |      70000 |
+----+----------+------------+
1 row in set (0.00 sec)
```

## 5. A stored procedure variable shorter than the column it reads
<a id="5-procedure-variable-too-short"></a>

The message says column 'v_name', but there is no such column: it is a variable declared in the procedure as VARCHAR(20). CALL get_customer_name(1) (Kim) works, and only customer 2, whose name is 34 characters, fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1406 · A stored procedure variable shorter than the column it reads
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(100));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'International Trading Company Ltd.');
DELIMITER //
CREATE PROCEDURE get_customer_name(IN p_id INT)
BEGIN
  DECLARE v_name VARCHAR(20);
  SELECT name INTO v_name FROM customers WHERE id = p_id;
  SELECT p_id AS id, v_name AS name;
END //
DELIMITER ;

-- [2] Reproduce · run as lab_a · expect ERROR 1406
CALL get_customer_name(1);
CALL get_customer_name(2);

-- [3] Check the cause · run as lab_a
SELECT id, name, CHAR_LENGTH(name) AS len FROM customers ORDER BY id;
SHOW CREATE PROCEDURE get_customer_name\G

-- [4] Fix · run as lab_a
DROP PROCEDURE get_customer_name;
DELIMITER //
CREATE PROCEDURE get_customer_name(IN p_id INT)
BEGIN
  DECLARE v_name VARCHAR(100);
  SELECT name INTO v_name FROM customers WHERE id = p_id;
  SELECT p_id AS id, v_name AS name;
END //
DELIMITER ;

-- [5] After the fix · run as lab_a · expect no error
CALL get_customer_name(2);
```

Actual error output:

```
+------+------+
| id   | name |
+------+------+
|    1 | Kim  |
+------+------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

ERROR 1406 (22001): Data too long for column 'v_name' at row 1
```

After the fix:

```
+------+------------------------------------+
| id   | name                               |
+------+------------------------------------+
|    2 | International Trading Company Ltd. |
+------+------------------------------------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 6. NOW() into a CHAR(8) date column (YYYYMMDD)
<a id="6-char8-date-now"></a>

sale_date CHAR(8) is a common ERP layout, but the INSERT passes NOW() directly. NOW() becomes a 19-character string like 2026-12-31 04:32:32, which does not fit in 8 characters.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1406 · NOW() into a CHAR(8) date column (YYYYMMDD)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE sales (id INT PRIMARY KEY, sale_date CHAR(8), amount INT);

-- [2] Reproduce · run as lab_a · expect ERROR 1406
INSERT INTO sales VALUES (1, NOW(), 15000);

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE, CHARACTER_MAXIMUM_LENGTH, CHARACTER_OCTET_LENGTH FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'sales' AND COLUMN_NAME = 'sale_date';
SELECT NOW() AS now_value, CHAR_LENGTH(NOW()) AS len, DATE_FORMAT(NOW(), '%Y%m%d') AS yyyymmdd;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO sales VALUES (1, DATE_FORMAT(NOW(), '%Y%m%d'), 15000);
SELECT id, CHAR_LENGTH(sale_date) AS len, amount FROM sales;
```

Actual error output:

```
ERROR 1406 (22001): Data too long for column 'sale_date' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+------+--------+
| id | len  | amount |
+----+------+--------+
|  1 |    8 |  15000 |
+----+------+--------+
1 row in set (0.00 sec)
```

## 7. UUID() into CHAR(32) (36 characters with dashes)
<a id="7-uuid-into-char32"></a>

The column was sized as if a UUID were 32 hex digits. UUID() returns 36 characters including four dashes, so the INSERT fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1406 · UUID() into CHAR(32) (36 characters with dashes)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE sessions (id CHAR(32) PRIMARY KEY, user_id INT);

-- [2] Reproduce · run as lab_a · expect ERROR 1406
INSERT INTO sessions VALUES (UUID(), 1);

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE, CHARACTER_MAXIMUM_LENGTH, CHARACTER_OCTET_LENGTH FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'sessions' AND COLUMN_NAME = 'id';
SELECT CHAR_LENGTH(UUID()) AS uuid_len, CHAR_LENGTH(REPLACE(UUID(), '-', '')) AS no_dash_len;

-- [4] Fix · run as lab_a
ALTER TABLE sessions MODIFY id CHAR(36);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO sessions VALUES (UUID(), 1);
SELECT CHAR_LENGTH(id) AS id_len, user_id FROM sessions;
```

Actual error output:

```
ERROR 1406 (22001): Data too long for column 'id' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+--------+---------+
| id_len | user_id |
+--------+---------+
|     36 |       1 |
+--------+---------+
1 row in set (0.00 sec)
```

## 8. A SHA-256 hash in a column sized for SHA-1
<a id="8-sha2-hash-column"></a>

pw_hash VARCHAR(40) fits SHA-1 (40 hex characters). SHA2(..., 256) returns 64, so it is rejected.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1406 · A SHA-256 hash in a column sized for SHA-1
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, login VARCHAR(30), pw_hash VARCHAR(40));

-- [2] Reproduce · run as lab_a · expect ERROR 1406
INSERT INTO users VALUES (1, 'kim', SHA2('Secret#2026', 256));

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE, CHARACTER_MAXIMUM_LENGTH, CHARACTER_OCTET_LENGTH FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'users' AND COLUMN_NAME = 'pw_hash';
SELECT CHAR_LENGTH(SHA1('Secret#2026')) AS sha1_len, CHAR_LENGTH(SHA2('Secret#2026', 256)) AS sha256_len;

-- [4] Fix · run as lab_a
ALTER TABLE users MODIFY pw_hash CHAR(64);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO users VALUES (1, 'kim', SHA2('Secret#2026', 256));
SELECT id, login, CHAR_LENGTH(pw_hash) AS hash_len FROM users;
```

Actual error output:

```
ERROR 1406 (22001): Data too long for column 'pw_hash' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+-------+----------+
| id | login | hash_len |
+----+-------+----------+
|  1 | kim   |       64 |
+----+-------+----------+
1 row in set (0.00 sec)
```

## 9. VARBINARY(n) counts bytes, not characters
<a id="9-varbinary-counts-bytes"></a>

sale (4 bytes) fits in VARBINARY(10), but the Korean 겨울세일 is 4 characters and 12 bytes in UTF-8, so it fails. Unlike VARCHAR, binary types are limited by bytes.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1406 · VARBINARY(n) counts bytes, not characters
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE tags (id INT PRIMARY KEY, name VARBINARY(10));
INSERT INTO tags VALUES (1, 'sale');

-- [2] Reproduce · run as lab_a · expect ERROR 1406
INSERT INTO tags VALUES (2, '겨울세일');

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE, CHARACTER_MAXIMUM_LENGTH, CHARACTER_OCTET_LENGTH FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'tags' AND COLUMN_NAME = 'name';
SELECT CHAR_LENGTH('겨울세일') AS chars, LENGTH('겨울세일') AS bytes;

-- [4] Fix · run as lab_a
ALTER TABLE tags MODIFY name VARCHAR(10);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO tags VALUES (2, '겨울세일');
SELECT id, name, CHAR_LENGTH(name) AS chars FROM tags ORDER BY id;
```

Actual error output:

```
ERROR 1406 (22001): Data too long for column 'name' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+--------------+-------+
| id | name         | chars |
+----+--------------+-------+
|  1 | sale         |     4 |
|  2 | 겨울세일     |     4 |
+----+--------------+-------+
2 rows in set (0.00 sec)
```

## 10. A number wider than BIT(n)
<a id="10-bit-column-overflow"></a>

flags BIT(2) holds 0 to 3. 3 (11) fits, but 4 (100) needs three bits, and MySQL reports Data too long even though it is not a string.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1406 · A number wider than BIT(n)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE devices (id INT PRIMARY KEY, flags BIT(2));
INSERT INTO devices VALUES (1, 3);

-- [2] Reproduce · run as lab_a · expect ERROR 1406
INSERT INTO devices VALUES (2, 4);

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE, NUMERIC_PRECISION FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'devices' AND COLUMN_NAME = 'flags';
SELECT BIN(3) AS three, BIN(4) AS four;

-- [4] Fix · run as lab_a
ALTER TABLE devices MODIFY flags BIT(8);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO devices VALUES (2, 4);
SELECT id, BIN(flags) AS flags FROM devices ORDER BY id;
```

Actual error output:

```
ERROR 1406 (22001): Data too long for column 'flags' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+-------+
| id | flags |
+----+-------+
|  1 | 11    |
|  2 | 100   |
+----+-------+
2 rows in set (0.00 sec)
```

## 11. A value extracted from JSON is longer than the target column
<a id="11-json-value-into-varchar"></a>

payload->>'$.city' from an API log is copied into city VARCHAR(20). Row 2, Gwangmyeong-si, Gyeonggi-do, is 27 characters, so the whole copy fails at row 2. The JSON column has no length limit, so the problem only appears when you extract.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1406 · A value extracted from JSON is longer than the target column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE api_log (id INT PRIMARY KEY, payload JSON);
INSERT INTO api_log VALUES (1, '{"order_no": "A-1001", "city": "Seoul"}'), (2, '{"order_no": "A-1002", "city": "Gwangmyeong-si, Gyeonggi-do"}');
CREATE TABLE deliveries (id INT PRIMARY KEY, city VARCHAR(20));

-- [2] Reproduce · run as lab_a · expect ERROR 1406
INSERT INTO deliveries SELECT id, payload->>'$.city' FROM api_log;

-- [3] Check the cause · run as lab_a
SELECT id, payload->>'$.city' AS city, CHAR_LENGTH(payload->>'$.city') AS len FROM api_log ORDER BY id;

-- [4] Fix · run as lab_a
ALTER TABLE deliveries MODIFY city VARCHAR(50);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO deliveries SELECT id, payload->>'$.city' FROM api_log;
SELECT * FROM deliveries ORDER BY id;
```

Actual error output:

```
ERROR 1406 (22001): Data too long for column 'city' at row 2
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+-----------------------------+
| id | city                        |
+----+-----------------------------+
|  1 | Seoul                       |
|  2 | Gwangmyeong-si, Gyeonggi-do |
+----+-----------------------------+
2 rows in set (0.00 sec)
```

## 12. Storing a GROUP_CONCAT result in a short column
<a id="12-group-concat-into-column"></a>

The SKUs of each order are joined with GROUP_CONCAT and stored in skus VARCHAR(20). Three SKUs make 26 characters, so it fails. The value grows with the number of items.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1406 · Storing a GROUP_CONCAT result in a short column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE order_items (order_id INT, sku VARCHAR(20));
INSERT INTO order_items VALUES (1, 'SKU-1001'), (1, 'SKU-1002'), (1, 'SKU-1003');
CREATE TABLE order_summary (order_id INT PRIMARY KEY, skus VARCHAR(20));

-- [2] Reproduce · run as lab_a · expect ERROR 1406
INSERT INTO order_summary SELECT order_id, GROUP_CONCAT(sku ORDER BY sku) FROM order_items GROUP BY order_id;

-- [3] Check the cause · run as lab_a
SELECT order_id, GROUP_CONCAT(sku ORDER BY sku) AS skus, CHAR_LENGTH(GROUP_CONCAT(sku ORDER BY sku)) AS len FROM order_items GROUP BY order_id;

-- [4] Fix · run as lab_a
ALTER TABLE order_summary MODIFY skus VARCHAR(255);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO order_summary SELECT order_id, GROUP_CONCAT(sku ORDER BY sku) FROM order_items GROUP BY order_id;
SELECT * FROM order_summary;
```

Actual error output:

```
ERROR 1406 (22001): Data too long for column 'skus' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
Records: 1  Duplicates: 0  Warnings: 0

+----------+----------------------------+
| order_id | skus                       |
+----------+----------------------------+
|        1 | SKU-1001,SKU-1002,SKU-1003 |
+----------+----------------------------+
1 row in set (0.00 sec)
```

## 13. ON DUPLICATE KEY UPDATE appends to a history column
<a id="13-on-duplicate-update-concat"></a>

This upsert appends to history when the same SKU arrives again. The inserted value in:5 is short, but the UPDATE side produces in:10,out:3,in:5 (16 characters), which exceeds VARCHAR(12).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1406 · ON DUPLICATE KEY UPDATE appends to a history column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock (sku VARCHAR(20) PRIMARY KEY, history VARCHAR(12));
INSERT INTO stock VALUES ('SKU-1001', 'in:10,out:3');

-- [2] Reproduce · run as lab_a · expect ERROR 1406
INSERT INTO stock VALUES ('SKU-1001', 'in:5') AS new ON DUPLICATE KEY UPDATE history = CONCAT(stock.history, ',', new.history);

-- [3] Check the cause · run as lab_a
SELECT sku, history, CHAR_LENGTH(CONCAT(history, ',in:5')) AS new_len FROM stock;

-- [4] Fix · run as lab_a
ALTER TABLE stock MODIFY history VARCHAR(500);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO stock VALUES ('SKU-1001', 'in:5') AS new ON DUPLICATE KEY UPDATE history = CONCAT(stock.history, ',', new.history);
SELECT * FROM stock;
```

Actual error output:

```
ERROR 1406 (22001): Data too long for column 'history' at row 1
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)

+----------+------------------+
| sku      | history          |
+----------+------------------+
| SKU-1001 | in:10,out:3,in:5 |
+----------+------------------+
1 row in set (0.00 sec)
```

## 14. A generated column is shorter than its expression result
<a id="14-generated-column-too-short"></a>

The INSERT does not set full_name, yet it fails on full_name. That generated column is CONCAT(first_name, ' ', last_name) declared as VARCHAR(15), so Christopher Johnson (19 characters) does not fit. Mina Park did.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1406 · A generated column is shorter than its expression result
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE staff (id INT PRIMARY KEY, first_name VARCHAR(30), last_name VARCHAR(30), full_name VARCHAR(15) AS (CONCAT(first_name, ' ', last_name)));
INSERT INTO staff (id, first_name, last_name) VALUES (1, 'Mina', 'Park');

-- [2] Reproduce · run as lab_a · expect ERROR 1406
INSERT INTO staff (id, first_name, last_name) VALUES (2, 'Christopher', 'Johnson');

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE, GENERATION_EXPRESSION FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'staff' AND COLUMN_NAME = 'full_name';
SELECT CHAR_LENGTH(CONCAT('Christopher', ' ', 'Johnson')) AS new_len;

-- [4] Fix · run as lab_a
ALTER TABLE staff MODIFY full_name VARCHAR(61) AS (CONCAT(first_name, ' ', last_name));

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO staff (id, first_name, last_name) VALUES (2, 'Christopher', 'Johnson');
SELECT * FROM staff ORDER BY id;
```

Actual error output:

```
ERROR 1406 (22001): Data too long for column 'full_name' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+-------------+-----------+---------------------+
| id | first_name  | last_name | full_name           |
+----+-------------+-----------+---------------------+
|  1 | Mina        | Park      | Mina Park           |
|  2 | Christopher | Johnson   | Christopher Johnson |
+----+-------------+-----------+---------------------+
2 rows in set (0.00 sec)
```

## 15. An audit table written by a trigger has a short column
<a id="15-trigger-audit-too-short"></a>

The statement is an UPDATE on accounts, but the message names change_note. Trigger accounts_au writes the old and new email into accounts_audit.change_note VARCHAR(30), and that text is 42 characters. When the trigger fails, the UPDATE is undone too, so the email is still kim@example.com.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1406 · An audit table written by a trigger has a short column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SET GLOBAL log_bin_trust_function_creators = ON;

-- [2] Setup · run as lab_a
CREATE TABLE accounts (id INT PRIMARY KEY, email VARCHAR(100));
CREATE TABLE accounts_audit (id INT AUTO_INCREMENT PRIMARY KEY, account_id INT, change_note VARCHAR(30));
INSERT INTO accounts VALUES (1, 'kim@example.com');
CREATE TRIGGER accounts_au AFTER UPDATE ON accounts FOR EACH ROW
  INSERT INTO accounts_audit (account_id, change_note) VALUES (NEW.id, CONCAT(OLD.email, ' -> ', NEW.email));

-- [3] Reproduce · run as lab_a · expect ERROR 1406
UPDATE accounts SET email = 'kim.minsu@example.co.kr' WHERE id = 1;
SELECT * FROM accounts;

-- [4] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE, CHARACTER_MAXIMUM_LENGTH, CHARACTER_OCTET_LENGTH FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'accounts_audit' AND COLUMN_NAME = 'change_note';
SELECT CHAR_LENGTH(CONCAT('kim@example.com', ' -> ', 'kim.minsu@example.co.kr')) AS note_len;
SELECT TRIGGER_NAME, EVENT_OBJECT_TABLE, ACTION_STATEMENT FROM information_schema.TRIGGERS WHERE TRIGGER_SCHEMA = 'lab_a';

-- [5] Fix · run as lab_a
ALTER TABLE accounts_audit MODIFY change_note VARCHAR(210);

-- [6] After the fix · run as lab_a · expect no error
UPDATE accounts SET email = 'kim.minsu@example.co.kr' WHERE id = 1;
SELECT * FROM accounts;
SELECT * FROM accounts_audit;
```

Actual error output:

```
ERROR 1406 (22001): Data too long for column 'change_note' at row 1
+----+-----------------+
| id | email           |
+----+-----------------+
|  1 | kim@example.com |
+----+-----------------+
1 row in set (0.00 sec)
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+-------------------------+
| id | email                   |
+----+-------------------------+
|  1 | kim.minsu@example.co.kr |
+----+-------------------------+
1 row in set (0.00 sec)

+----+------------+--------------------------------------------+
| id | account_id | change_note                                |
+----+------------+--------------------------------------------+
|  1 |          1 | kim@example.com -> kim.minsu@example.co.kr |
+----+------------+--------------------------------------------+
1 row in set (0.00 sec)
```

## 16. A procedure IN parameter is too short
<a id="16-procedure-parameter-too-short"></a>

customers.name is VARCHAR(100), but p_name in add_customer is VARCHAR(10). Kim works; the CALL with the 16-character Hanbit Logistics fails on column 'p_name'. It fails while binding the argument, before the INSERT runs.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1406 · A procedure IN parameter is too short
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(100));
DELIMITER //
CREATE PROCEDURE add_customer(IN p_id INT, IN p_name VARCHAR(10))
BEGIN
  INSERT INTO customers VALUES (p_id, p_name);
END //
DELIMITER ;

-- [2] Reproduce · run as lab_a · expect ERROR 1406
CALL add_customer(1, 'Kim');
CALL add_customer(2, 'Hanbit Logistics');
SELECT * FROM customers;

-- [3] Check the cause · run as lab_a
SELECT PARAMETER_NAME, DTD_IDENTIFIER FROM information_schema.PARAMETERS WHERE SPECIFIC_SCHEMA = 'lab_a' AND SPECIFIC_NAME = 'add_customer' ORDER BY ORDINAL_POSITION;

-- [4] Fix · run as lab_a
DROP PROCEDURE add_customer;
DELIMITER //
CREATE PROCEDURE add_customer(IN p_id INT, IN p_name VARCHAR(100))
BEGIN
  INSERT INTO customers VALUES (p_id, p_name);
END //
DELIMITER ;

-- [5] After the fix · run as lab_a · expect no error
CALL add_customer(2, 'Hanbit Logistics');
SELECT * FROM customers ORDER BY id;
```

Actual error output:

```
Query OK, 1 row affected (0.00 sec)

ERROR 1406 (22001): Data too long for column 'p_name' at row 1
+----+------+
| id | name |
+----+------+
|  1 | Kim  |
+----+------+
1 row in set (0.00 sec)
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+------------------+
| id | name             |
+----+------------------+
|  1 | Kim              |
|  2 | Hanbit Logistics |
+----+------------------+
2 rows in set (0.00 sec)
```

## 17. A function's RETURNS type is shorter than the value it returns
<a id="17-function-return-too-short"></a>

grade_label is declared RETURNS VARCHAR(5). A score of 70 returns Good, but 95 tries to return Excellent (9 characters) and fails. The column in the message is not the function name but the SELECT alias label.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1406 · A function's RETURNS type is shorter than the value it returns
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SET GLOBAL log_bin_trust_function_creators = ON;

-- [2] Setup · run as lab_a
DELIMITER //
CREATE FUNCTION grade_label(p_score INT) RETURNS VARCHAR(5) DETERMINISTIC
BEGIN
  RETURN IF(p_score >= 90, 'Excellent', 'Good');
END //
DELIMITER ;

-- [3] Reproduce · run as lab_a · expect ERROR 1406
SELECT grade_label(70) AS label;
SELECT grade_label(95) AS label;

-- [4] Check the cause · run as lab_a
SELECT ROUTINE_NAME, DTD_IDENTIFIER FROM information_schema.ROUTINES WHERE ROUTINE_SCHEMA = 'lab_a' AND ROUTINE_NAME = 'grade_label';
SELECT CHAR_LENGTH('Excellent') AS len;

-- [5] Fix · run as lab_a
DROP FUNCTION grade_label;
DELIMITER //
CREATE FUNCTION grade_label(p_score INT) RETURNS VARCHAR(20) DETERMINISTIC
BEGIN
  RETURN IF(p_score >= 90, 'Excellent', 'Good');
END //
DELIMITER ;

-- [6] After the fix · run as lab_a · expect no error
SELECT grade_label(95) AS label;
```

Actual error output:

```
+-------+
| label |
+-------+
| Good  |
+-------+
1 row in set (0.00 sec)

ERROR 1406 (22001): Data too long for column 'label' at row 1
```

After the fix:

```
+-----------+
| label     |
+-----------+
| Excellent |
+-----------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1406](https://errorfixlab.96ssg.com/en/mysql-1406/). Outputs are copied from the verification run, not written by hand.
