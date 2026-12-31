# MySQL ERROR 1366 (HY000): Incorrect integer, decimal or string value for column

The value cannot be converted to the column type (or character set), and MySQL 8.4 in strict mode rejects it.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-31

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1366/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1366/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1366/)

## Causes

1. [Empty string '' inserted into an INT column](#1-empty-string-to-int)
2. [Emoji (4-byte character) into a utf8mb3 column](#2-emoji-utf8mb3)
3. [Number with thousands separators such as '1,200.50' into DECIMAL](#3-formatted-number-string)
4. [Empty string '' sent for an AUTO_INCREMENT id](#4-empty-id-for-auto-increment)
5. [The text 'true' inserted into a TINYINT(1) column](#5-true-as-text-into-tinyint)
6. [INSERT … SELECT from a text staging table with non-numeric values](#6-staging-text-column)
7. [Empty values written as the text 'NULL' in a CSV](#7-null-text-from-csv)
8. [INSERT without a column list, values in the wrong order](#8-insert-without-column-list)
9. [ALTER TABLE from VARCHAR to INT while a row is blank](#9-alter-varchar-column-to-int)
10. [JSON null extracted with ->> into an INT column](#10-json-null-becomes-text)
11. [Table is utf8mb4 but the connection is utf8mb3](#11-connection-is-utf8mb3)
12. [Only ALTER TABLE … DEFAULT CHARACTER SET was run](#12-only-the-table-default-was-changed)
13. [Korean text into a latin1 column](#13-latin1-column)
14. [EUC-KR bytes from an old file copied into a utf8mb4 column](#14-euc-kr-bytes-from-an-old-file)
15. [㈱ or 髙 into a Japanese sjis column](#15-sjis-column-rejects-vendor-characters)
16. [Procedure parameter still utf8mb3 after the table moved to utf8mb4](#16-procedure-parameter-stays-utf8mb3)
17. [AES_ENCRYPT output stored in a VARCHAR column](#17-encrypted-value-in-varchar)

## 1. Empty string '' inserted into an INT column
<a id="1-empty-string-to-int"></a>

Web forms often send an empty field as ''. An empty string is not a number, so stock rejects it. The session sql_mode includes STRICT_TRANS_TABLES, so the statement fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1366 · Empty string '' inserted into an INT column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, name VARCHAR(50), stock INT);

-- [2] Reproduce · run as lab_a · expect ERROR 1366
INSERT INTO products (id, name, stock) VALUES (1, 'Pen', '');

-- [3] Check the cause · run as lab_a
SELECT @@SESSION.sql_mode;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO products (id, name, stock) VALUES (1, 'Pen', NULL);
SELECT id, name, stock FROM products;
```

Actual error output:

```
ERROR 1366 (HY000): Incorrect integer value: '' for column 'stock' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+------+-------+
| id | name | stock |
+----+------+-------+
|  1 | Pen  |  NULL |
+----+------+-------+
1 row in set (0.00 sec)
```

## 2. Emoji (4-byte character) into a utf8mb3 column
<a id="2-emoji-utf8mb3"></a>

Incorrect string value: '\xF0\x9F\x91\x8D' shows the bytes of 👍. Emoji need 4 bytes in UTF-8, but utf8mb3 stores at most 3 bytes per character. The column body is utf8mb3.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1366 · Emoji (4-byte character) into a utf8mb3 column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE reviews (id INT PRIMARY KEY, body VARCHAR(100)) CHARACTER SET utf8mb3;

-- [2] Reproduce · run as lab_a · expect ERROR 1366
SET NAMES utf8mb4;
INSERT INTO reviews VALUES (1, 'Great 👍');

-- [3] Check the cause · run as lab_a
SELECT column_name, character_set_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'reviews';

-- [4] Fix · run as lab_a
ALTER TABLE reviews CONVERT TO CHARACTER SET utf8mb4;

-- [5] After the fix · run as lab_a · expect no error
SET NAMES utf8mb4;
INSERT INTO reviews VALUES (1, 'Great 👍');
SELECT id, body FROM reviews;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1366 (HY000): Incorrect string value: '\xF0\x9F\x91\x8D' for column 'body' at row 1
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

+----+------------+
| id | body       |
+----+------------+
|  1 | Great 👍     |
+----+------------+
1 row in set (0.00 sec)
```

## 3. Number with thousands separators such as '1,200.50' into DECIMAL
<a id="3-formatted-number-string"></a>

Values copied from Excel or a screen often keep the comma. DECIMAL does not accept 1,200.50, so the message says Incorrect decimal value.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1366 · Number with thousands separators such as '1,200.50' into DECIMAL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE payments (id INT PRIMARY KEY, amount DECIMAL(10,2));

-- [2] Reproduce · run as lab_a · expect ERROR 1366
INSERT INTO payments (id, amount) VALUES (1, '1,200.50');

-- [3] Check the cause · run as lab_a
SELECT REPLACE('1,200.50', ',', '') AS cleaned;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO payments (id, amount) VALUES (1, REPLACE('1,200.50', ',', ''));
SELECT id, amount FROM payments;
```

Actual error output:

```
ERROR 1366 (HY000): Incorrect decimal value: '1,200.50' for column 'amount' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+---------+
| id | amount  |
+----+---------+
|  1 | 1200.50 |
+----+---------+
1 row in set (0.00 sec)
```

## 4. Empty string '' sent for an AUTO_INCREMENT id
<a id="4-empty-id-for-auto-increment"></a>

The INSERT for a new row sends id as ''. That does not mean "generate a number"; it is text that cannot become an INT, so the row is rejected at column 'id'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1366 · Empty string '' sent for an AUTO_INCREMENT id
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE notices (id INT AUTO_INCREMENT PRIMARY KEY, title VARCHAR(50));

-- [2] Reproduce · run as lab_a · expect ERROR 1366
INSERT INTO notices (id, title) VALUES ('', 'Server check');

-- [3] Check the cause · run as lab_a
SELECT column_name, column_type, extra FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'notices' ORDER BY ordinal_position;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO notices (title) VALUES ('Server check');
INSERT INTO notices (id, title) VALUES (NULL, 'Holiday');
SELECT id, title FROM notices ORDER BY id;
```

Actual error output:

```
ERROR 1366 (HY000): Incorrect integer value: '' for column 'id' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.01 sec)

+----+--------------+
| id | title        |
+----+--------------+
|  1 | Server check |
|  2 | Holiday      |
+----+--------------+
2 rows in set (0.00 sec)
```

## 5. The text 'true' inserted into a TINYINT(1) column
<a id="5-true-as-text-into-tinyint"></a>

A CSV or form value 'true' was inserted with its quotes. A boolean column in MySQL is really TINYINT(1) and takes numbers. In a separate run, 'Y' failed with the same 1366.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1366 · The text 'true' inserted into a TINYINT(1) column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, name VARCHAR(20), is_active TINYINT(1));

-- [2] Reproduce · run as lab_a · expect ERROR 1366
INSERT INTO members (id, name, is_active) VALUES (1, 'Kim', 'true');

-- [3] Check the cause · run as lab_a
SELECT column_name, column_type FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'members' ORDER BY ordinal_position;
SELECT TRUE, FALSE;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO members (id, name, is_active) VALUES (1, 'Kim', TRUE);
SELECT id, name, is_active FROM members;
```

Actual error output:

```
ERROR 1366 (HY000): Incorrect integer value: 'true' for column 'is_active' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+------+-----------+
| id | name | is_active |
+----+------+-----------+
|  1 | Kim  |         1 |
+----+------+-----------+
1 row in set (0.00 sec)
```

## 6. INSERT … SELECT from a text staging table with non-numeric values
<a id="6-staging-text-column"></a>

Data loaded from CSV into VARCHAR columns may contain values like N/A. Copying it into an INT column stops at the first bad row (at row 2), and no rows are inserted.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1366 · INSERT … SELECT from a text staging table with non-numeric values
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE staging_orders (order_no VARCHAR(20), qty VARCHAR(20));
INSERT INTO staging_orders VALUES ('A-1', '3'), ('A-2', 'N/A'), ('A-3', '5');
CREATE TABLE orders (order_no VARCHAR(20) PRIMARY KEY, qty INT);

-- [2] Reproduce · run as lab_a · expect ERROR 1366
INSERT INTO orders (order_no, qty) SELECT order_no, qty FROM staging_orders;

-- [3] Check the cause · run as lab_a
SELECT order_no, qty FROM staging_orders WHERE qty NOT REGEXP '^[0-9]+$';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO orders (order_no, qty)
SELECT order_no, CASE WHEN qty REGEXP '^[0-9]+$' THEN qty END FROM staging_orders;
SELECT order_no, qty FROM orders ORDER BY order_no;
```

Actual error output:

```
ERROR 1366 (HY000): Incorrect integer value: 'N/A' for column 'qty' at row 2
```

After the fix:

```
Query OK, 3 rows affected (0.01 sec)
Records: 3  Duplicates: 0  Warnings: 0

+----------+------+
| order_no | qty  |
+----------+------+
| A-1      |    3 |
| A-2      | NULL |
| A-3      |    5 |
+----------+------+
3 rows in set (0.00 sec)
```

## 7. Empty values written as the text 'NULL' in a CSV
<a id="7-null-text-from-csv"></a>

The export tool wrote empty values as the word NULL. In a text column it looks like a real NULL, but it is the 4-character string 'NULL', so the INT column rejects it (at row 2).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1366 · Empty values written as the text 'NULL' in a CSV
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock (item VARCHAR(10) PRIMARY KEY, qty INT);
CREATE TABLE stock_upload (item VARCHAR(10), qty VARCHAR(20));
INSERT INTO stock_upload VALUES ('A100', '12'), ('B200', 'NULL'), ('C300', '7');

-- [2] Reproduce · run as lab_a · expect ERROR 1366
INSERT INTO stock SELECT item, qty FROM stock_upload;

-- [3] Check the cause · run as lab_a
SELECT item, qty, qty IS NULL AS is_real_null FROM stock_upload WHERE qty NOT REGEXP '^[0-9]+$';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO stock SELECT item, NULLIF(qty, 'NULL') FROM stock_upload;
SELECT * FROM stock ORDER BY item;
```

Actual error output:

```
ERROR 1366 (HY000): Incorrect integer value: 'NULL' for column 'qty' at row 2
```

After the fix:

```
Query OK, 3 rows affected (0.00 sec)
Records: 3  Duplicates: 0  Warnings: 0

+------+------+
| item | qty  |
+------+------+
| A100 |   12 |
| B200 | NULL |
| C300 |    7 |
+------+------+
3 rows in set (0.00 sec)
```

## 8. INSERT without a column list, values in the wrong order
<a id="8-insert-without-column-list"></a>

VALUES (1, 'Bolt', 5) was written as id, item, quantity, but in the table qty comes before item. The item name Bolt was headed for qty and got rejected.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1366 · INSERT without a column list, values in the wrong order
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE order_items (id INT PRIMARY KEY, qty INT, item VARCHAR(20));

-- [2] Reproduce · run as lab_a · expect ERROR 1366
INSERT INTO order_items VALUES (1, 'Bolt', 5);

-- [3] Check the cause · run as lab_a
SELECT column_name, ordinal_position, column_type FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'order_items' ORDER BY ordinal_position;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO order_items (id, item, qty) VALUES (1, 'Bolt', 5);
SELECT id, qty, item FROM order_items;
```

Actual error output:

```
ERROR 1366 (HY000): Incorrect integer value: 'Bolt' for column 'qty' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+------+------+
| id | qty  | item |
+----+------+------+
|  1 |    5 | Bolt |
+----+------+------+
1 row in set (0.00 sec)
```

## 9. ALTER TABLE from VARCHAR to INT while a row is blank
<a id="9-alter-varchar-column-to-int"></a>

This 1366 comes from ALTER TABLE customers MODIFY points INT, not from an INSERT. One existing '' cannot become an INT. row 3 in the message counts processed rows; it is not the id. The actual customer is 103.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1366 · ALTER TABLE from VARCHAR to INT while a row is blank
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, points VARCHAR(10));
INSERT INTO customers VALUES (101, '120'), (102, '35'), (103, ''), (104, '80');

-- [2] Reproduce · run as lab_a · expect ERROR 1366
ALTER TABLE customers MODIFY points INT;

-- [3] Check the cause · run as lab_a
SELECT id, points, LENGTH(points) AS len FROM customers WHERE points NOT REGEXP '^-?[0-9]+$';

-- [4] Fix · run as lab_a
UPDATE customers SET points = NULL WHERE points = '';

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE customers MODIFY points INT;
SELECT id, points FROM customers ORDER BY id;
```

Actual error output:

```
ERROR 1366 (HY000): Incorrect integer value: '' for column 'points' at row 3
```

After the fix:

```
Query OK, 4 rows affected (0.04 sec)
Records: 4  Duplicates: 0  Warnings: 0

+-----+--------+
| id  | points |
+-----+--------+
| 101 |    120 |
| 102 |     35 |
| 103 |   NULL |
| 104 |     80 |
+-----+--------+
4 rows in set (0.00 sec)
```

## 10. JSON null extracted with ->> into an INT column
<a id="10-json-null-becomes-text"></a>

For {"qty": null}, doc->>'$.qty' returns the text null, not an SQL NULL. That is why the rejected value is lowercase 'null'. For 'NULL' coming from a CSV, see cause 7.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1366 · JSON null extracted with ->> into an INT column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE api_log (id INT PRIMARY KEY, doc JSON);
INSERT INTO api_log VALUES (1, '{"qty": 3}'), (2, '{"qty": null}'), (3, '{}');
CREATE TABLE stock_in (id INT PRIMARY KEY, qty INT);

-- [2] Reproduce · run as lab_a · expect ERROR 1366
INSERT INTO stock_in (id, qty) SELECT id, doc->>'$.qty' FROM api_log;

-- [3] Check the cause · run as lab_a
SELECT id, doc->>'$.qty' AS qty, doc->>'$.qty' IS NULL AS is_real_null, JSON_TYPE(doc->'$.qty') AS json_type FROM api_log;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO stock_in (id, qty) SELECT id, JSON_VALUE(doc, '$.qty' RETURNING SIGNED) FROM api_log;
SELECT id, qty FROM stock_in ORDER BY id;
```

Actual error output:

```
ERROR 1366 (HY000): Incorrect integer value: 'null' for column 'qty' at row 2
```

After the fix:

```
Query OK, 3 rows affected (0.01 sec)
Records: 3  Duplicates: 0  Warnings: 0

+----+------+
| id | qty  |
+----+------+
|  1 |    3 |
|  2 | NULL |
|  3 | NULL |
+----+------+
3 rows in set (0.00 sec)
```

## 11. Table is utf8mb4 but the connection is utf8mb3
<a id="11-connection-is-utf8mb3"></a>

Emoji are still rejected although the column is already utf8mb4. This session connected with SET NAMES utf8mb3, so a 4-byte character could not be sent even though the column can hold it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1366 · Table is utf8mb4 but the connection is utf8mb3
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE comments (id INT PRIMARY KEY, body VARCHAR(100)) CHARACTER SET utf8mb4;

-- [2] Reproduce · run as lab_a · expect ERROR 1366
SET NAMES utf8mb3;
INSERT INTO comments VALUES (1, 'Thanks 👍');

-- [3] Check the cause · run as lab_a
SET NAMES utf8mb3;
SELECT @@character_set_client, @@character_set_connection;
SELECT column_name, character_set_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'comments' ORDER BY ordinal_position;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET NAMES utf8mb4;
INSERT INTO comments VALUES (1, 'Thanks 👍');
SELECT id, body, HEX(body) FROM comments;
```

Actual error output:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

ERROR 1366 (HY000): Incorrect string value: '\xF0\x9F\x91\x8D' for column 'body' at row 1
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

+----+-------------+------------------------+
| id | body        | HEX(body)              |
+----+-------------+------------------------+
|  1 | Thanks 👍     | 5468616E6B7320F09F918D |
+----+-------------+------------------------+
1 row in set (0.00 sec)
```

## 12. Only ALTER TABLE … DEFAULT CHARACTER SET was run
<a id="12-only-the-table-default-was-changed"></a>

ALTER TABLE posts DEFAULT CHARACTER SET utf8mb4 changes only the default for columns added later. The existing body stayed utf8mb3 and rejected the emoji.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1366 · Only ALTER TABLE … DEFAULT CHARACTER SET was run
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE posts (id INT PRIMARY KEY, body VARCHAR(100)) CHARACTER SET utf8mb3;
ALTER TABLE posts DEFAULT CHARACTER SET utf8mb4;

-- [2] Reproduce · run as lab_a · expect ERROR 1366
INSERT INTO posts VALUES (1, 'New 🎉');

-- [3] Check the cause · run as lab_a
SELECT table_name, table_collation FROM information_schema.tables WHERE table_schema = 'lab_a' AND table_name = 'posts';
SELECT column_name, character_set_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'posts' ORDER BY ordinal_position;

-- [4] Fix · run as lab_a
ALTER TABLE posts CONVERT TO CHARACTER SET utf8mb4;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO posts VALUES (1, 'New 🎉');
SELECT id, body FROM posts;
```

Actual error output:

```
ERROR 1366 (HY000): Incorrect string value: '\xF0\x9F\x8E\x89' for column 'body' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+----------+
| id | body     |
+----+----------+
|  1 | New 🎉     |
+----+----------+
1 row in set (0.00 sec)
```

## 13. Korean text into a latin1 column
<a id="13-latin1-column"></a>

Here ordinary text is rejected, not an emoji. \xEA\xB9\x80 is the UTF-8 encoding of the Korean letter 김. latin1 covers Western European characters, so Café Bleu is stored fine but 김철수 cannot be.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1366 · Korean text into a latin1 column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE clients (id INT PRIMARY KEY, name VARCHAR(30)) CHARACTER SET latin1;
INSERT INTO clients VALUES (1, 'Café Bleu');

-- [2] Reproduce · run as lab_a · expect ERROR 1366
INSERT INTO clients VALUES (2, '김철수');

-- [3] Check the cause · run as lab_a
SELECT column_name, character_set_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'clients' ORDER BY ordinal_position;
SELECT CONVERT('김철수' USING latin1) AS as_latin1;

-- [4] Fix · run as lab_a
ALTER TABLE clients CONVERT TO CHARACTER SET utf8mb4;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO clients VALUES (2, '김철수');
SELECT id, name FROM clients ORDER BY id;
```

Actual error output:

```
ERROR 1366 (HY000): Incorrect string value: '\xEA\xB9\x80\xEC\xB2\xA0...' for column 'name' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+------------+
| id | name       |
+----+------------+
|  1 | Café Bleu  |
|  2 | 김철수     |
+----+------------+
2 rows in set (0.00 sec)
```

## 14. EUC-KR bytes from an old file copied into a utf8mb4 column
<a id="14-euc-kr-bytes-from-an-old-file"></a>

\xB1\xE8\xC3\xB6\xBC\xF6 is not UTF-8; it is the name 김철수 encoded in EUC-KR. Bytes copied as they are from a legacy file are not valid utf8mb4 text. Row 1 is plain ASCII, identical in both encodings, so the failure is at row 2.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1366 · EUC-KR bytes from an old file copied into a utf8mb4 column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE upload_raw (line_no INT PRIMARY KEY, raw_name VARBINARY(60));
INSERT INTO upload_raw VALUES (1, X'4C6565'), (2, X'B1E8C3B6BCF6');
CREATE TABLE employees (id INT PRIMARY KEY, name VARCHAR(30)) CHARACTER SET utf8mb4;

-- [2] Reproduce · run as lab_a · expect ERROR 1366
INSERT INTO employees SELECT line_no, raw_name FROM upload_raw;

-- [3] Check the cause · run as lab_a
SELECT line_no, HEX(raw_name) AS bytes, CONVERT(raw_name USING euckr) AS as_euckr FROM upload_raw;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO employees SELECT line_no, CONVERT(raw_name USING euckr) FROM upload_raw;
SELECT id, name, HEX(name) FROM employees ORDER BY id;
```

Actual error output:

```
ERROR 1366 (HY000): Incorrect string value: '\xB1\xE8\xC3\xB6\xBC\xF6' for column 'name' at row 2
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+-----------+--------------------+
| id | name      | HEX(name)          |
+----+-----------+--------------------+
|  1 | Lee       | 4C6565             |
|  2 | 김철수    | EAB980ECB2A0EC8898 |
+----+-----------+--------------------+
2 rows in set (0.00 sec)
```

## 15. ㈱ or 髙 into a Japanese sjis column
<a id="15-sjis-column-rejects-vendor-characters"></a>

The company name ㈱髙橋 is rejected although the column uses the Japanese charset sjis and already holds 山田商店. MySQL's sjis does not contain ㈱ and 髙; cp932 does.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1366 · ㈱ or 髙 into a Japanese sjis column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE suppliers (id INT PRIMARY KEY, name VARCHAR(30)) CHARACTER SET sjis;
INSERT INTO suppliers VALUES (1, '山田商店');

-- [2] Reproduce · run as lab_a · expect ERROR 1366
INSERT INTO suppliers VALUES (2, '㈱髙橋');

-- [3] Check the cause · run as lab_a
SELECT column_name, character_set_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'suppliers' ORDER BY ordinal_position;
SELECT CONVERT('㈱髙橋' USING sjis) AS as_sjis, CONVERT('㈱髙橋' USING cp932) AS as_cp932;

-- [4] Fix · run as lab_a
ALTER TABLE suppliers CONVERT TO CHARACTER SET cp932;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO suppliers VALUES (2, '㈱髙橋');
SELECT id, name FROM suppliers ORDER BY id;
```

Actual error output:

```
ERROR 1366 (HY000): Incorrect string value: '\xE3\x88\xB1\xE9\xAB\x99...' for column 'name' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+--------------+
| id | name         |
+----+--------------+
|  1 | 山田商店     |
|  2 | ㈱髙橋       |
+----+--------------+
2 rows in set (0.00 sec)
```

## 16. Procedure parameter still utf8mb3 after the table moved to utf8mb4
<a id="16-procedure-parameter-stays-utf8mb3"></a>

The column named in the error is p_body, a procedure parameter rather than a table column. add_post was created while the database was utf8mb3, and its parameter stayed utf8mb3 after the database and table were changed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1366 · Procedure parameter still utf8mb3 after the table moved to utf8mb4
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE blog CHARACTER SET utf8mb3;
USE blog;
CREATE TABLE blog.posts (id INT PRIMARY KEY, body VARCHAR(100));
CREATE PROCEDURE blog.add_post(IN p_id INT, IN p_body VARCHAR(100))
  INSERT INTO blog.posts VALUES (p_id, p_body);
ALTER DATABASE blog CHARACTER SET utf8mb4;
ALTER TABLE blog.posts CONVERT TO CHARACTER SET utf8mb4;
GRANT SELECT, EXECUTE ON blog.* TO lab_a;

-- [2] Reproduce · run as lab_a · expect ERROR 1366
CALL blog.add_post(1, 'Hello 😀');

-- [3] Check the cause · run as root
SELECT parameter_name, character_set_name FROM information_schema.parameters WHERE specific_schema = 'blog' AND specific_name = 'add_post';
SELECT column_name, character_set_name FROM information_schema.columns WHERE table_schema = 'blog' AND table_name = 'posts' ORDER BY ordinal_position;

-- [4] Fix · run as root
DROP PROCEDURE blog.add_post;
CREATE PROCEDURE blog.add_post(IN p_id INT, IN p_body VARCHAR(100) CHARACTER SET utf8mb4)
  INSERT INTO blog.posts VALUES (p_id, p_body);

-- [5] After the fix · run as lab_a · expect no error
CALL blog.add_post(1, 'Hello 😀');
SELECT id, body FROM blog.posts;
```

Actual error output:

```
ERROR 1366 (HY000): Incorrect string value: '\xF0\x9F\x98\x80' for column 'p_body' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+------------+
| id | body       |
+----+------------+
|  1 | Hello 😀     |
+----+------------+
1 row in set (0.00 sec)
```

## 17. AES_ENCRYPT output stored in a VARCHAR column
<a id="17-encrypted-value-in-varchar"></a>

AES_ENCRYPT returns bytes, not text. Some of them are not valid utf8mb4, so VARCHAR rejects the value. In separate runs, the output of UUID_TO_BIN, COMPRESS and UNHEX(SHA2(…)) failed with the same 1366 in character columns.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1366 · AES_ENCRYPT output stored in a VARCHAR column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE cards (id INT PRIMARY KEY, card_no VARCHAR(100)) CHARACTER SET utf8mb4;

-- [2] Reproduce · run as lab_a · expect ERROR 1366
INSERT INTO cards VALUES (1, AES_ENCRYPT('4111-1111', 'lab-key'));

-- [3] Check the cause · run as lab_a
SELECT CHARSET(AES_ENCRYPT('4111-1111', 'lab-key')) AS cs, HEX(AES_ENCRYPT('4111-1111', 'lab-key')) AS bytes;
SELECT column_name, data_type FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'cards' ORDER BY ordinal_position;

-- [4] Fix · run as lab_a
ALTER TABLE cards MODIFY card_no VARBINARY(255);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO cards VALUES (1, AES_ENCRYPT('4111-1111', 'lab-key'));
SELECT id, CAST(AES_DECRYPT(card_no, 'lab-key') AS CHAR) AS card_no FROM cards;
```

Actual error output:

```
ERROR 1366 (HY000): Incorrect string value: '\xB6b\x9By w...' for column 'card_no' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+-----------+
| id | card_no   |
+----+-----------+
|  1 | 4111-1111 |
+----+-----------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1366](https://errorfixlab.96ssg.com/en/mysql-1366/). Outputs are copied from the verification run, not written by hand.
