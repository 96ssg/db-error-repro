# MySQL ERROR 1366 (HY000): Incorrect integer, decimal or string value for column

The value cannot be converted to the column type (or character set), and MySQL 8.4 in strict mode rejects it.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-14

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1366/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1366/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1366/)

## Causes

1. [Empty string '' inserted into an INT column](#1-empty-string-to-int)
2. [Number with thousands separators such as '1,200.50' into DECIMAL](#2-formatted-number-string)
3. [INSERT … SELECT from a text staging table with non-numeric values](#3-staging-text-column)
4. [Emoji (4-byte character) into a utf8mb3 column](#4-emoji-utf8mb3)
5. [Empty values written as the text 'NULL' in a CSV](#5-null-text-from-csv)

## 1. Empty string '' inserted into an INT column
<a id="1-empty-string-to-int"></a>

Web forms often send an empty field as ''. An empty string is not a number, so stock rejects it. The session sql_mode includes STRICT_TRANS_TABLES, so the statement fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1366 · Empty string '' inserted into an INT column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-14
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

## 2. Number with thousands separators such as '1,200.50' into DECIMAL
<a id="2-formatted-number-string"></a>

Values copied from Excel or a screen often keep the comma. DECIMAL does not accept 1,200.50, so the message says Incorrect decimal value.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1366 · Number with thousands separators such as '1,200.50' into DECIMAL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-14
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

## 3. INSERT … SELECT from a text staging table with non-numeric values
<a id="3-staging-text-column"></a>

Data loaded from CSV into VARCHAR columns may contain values like N/A. Copying it into an INT column stops at the first bad row (at row 2), and no rows are inserted.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1366 · INSERT … SELECT from a text staging table with non-numeric values
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-14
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
Query OK, 3 rows affected (0.00 sec)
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

## 4. Emoji (4-byte character) into a utf8mb3 column
<a id="4-emoji-utf8mb3"></a>

Incorrect string value: '\xF0\x9F\x91\x8D' shows the bytes of 👍. Emoji need 4 bytes in UTF-8, but utf8mb3 stores at most 3 bytes per character. The column body is utf8mb3.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1366 · Emoji (4-byte character) into a utf8mb3 column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-14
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

Query OK, 1 row affected (0.01 sec)

+----+------------+
| id | body       |
+----+------------+
|  1 | Great 👍     |
+----+------------+
1 row in set (0.00 sec)
```

## 5. Empty values written as the text 'NULL' in a CSV
<a id="5-null-text-from-csv"></a>

The export tool wrote empty values as the word NULL. In a text column it looks like a real NULL, but it is the 4-character string 'NULL', so the INT column rejects it (at row 2).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1366 · Empty values written as the text 'NULL' in a CSV
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-14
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

---
Source: [ErrorFixLab — 1366](https://errorfixlab.96ssg.com/en/mysql-1366/). Outputs are copied from the verification run, not written by hand.
