# MySQL ERROR 1582 (42000): Incorrect parameter count in the call to native function

A built-in function got more or fewer arguments than it accepts.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2027-01-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1582/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1582/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1582/)

## Causes

1. [DATEDIFF with a unit, as in SQL Server](#1-datediff-three-args)
2. [ISNULL(value, 0) used to replace NULL](#2-isnull-with-a-default-value)
3. [DATE_FORMAT without a format string](#3-date-format-without-format)
4. [STR_TO_DATE without a format string](#4-str-to-date-without-format)
5. [LPAD without the character to pad with](#5-lpad-without-a-pad-string)
6. [LTRIM(value, '0') to remove leading zeros](#6-ltrim-with-characters-to-remove)
7. [INSTR asked for the second occurrence](#7-instr-with-an-occurrence)
8. [IFNULL with a second fallback](#8-ifnull-three-args)
9. [CEIL with a number of decimals](#9-ceil-with-decimal-places)
10. [SUBSTRING_INDEX without the count](#10-substring-index-without-a-count)
11. [A closing parenthesis is one place too early](#11-closing-parenthesis-in-the-wrong-place)
12. [The quotes swallowed the comma](#12-comma-inside-the-quotes)
13. [JSON_SET ends with a path and no value](#13-json-set-path-without-a-value)
14. [JSON_OBJECT got an odd number of arguments](#14-json-object-key-without-a-value)
15. [JSON_UNQUOTE given a path](#15-json-unquote-with-a-path)
16. [CONVERT_TZ with only the target zone](#16-convert-tz-without-the-source-zone)
17. [SHA2 without the hash length](#17-sha2-without-a-length)
18. [GREATEST built from a list with one column](#18-greatest-with-one-column)
19. [The call is inside CREATE PROCEDURE](#19-inside-a-stored-procedure)
20. [Your own function has the name of a built-in one](#20-own-function-with-a-built-in-name)

## 1. DATEDIFF with a unit, as in SQL Server
<a id="1-datediff-three-args"></a>

SQL Server writes DATEDIFF(day, start, end). MySQL takes two dates, and the later one goes first.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1582 · DATEDIFF with a unit, as in SQL Server
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, ordered_at DATETIME, shipped_at DATETIME, memo VARCHAR(50));
INSERT INTO orders VALUES (1, '2026-11-02 09:30:00', '2026-11-05 14:00:00', NULL), (2, '2026-11-20 18:10:00', NULL, 'leave at desk');

-- [2] Reproduce · run as lab_a · expect ERROR 1582
SELECT id, DATEDIFF(day, ordered_at, shipped_at) AS days FROM orders;

-- [3] Check the cause · run as lab_a
HELP 'DATEDIFF';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id,
       DATEDIFF(shipped_at, ordered_at) AS days,
       TIMESTAMPDIFF(HOUR, ordered_at, shipped_at) AS hours
FROM orders;
```

Actual error output:

```
ERROR 1582 (42000): Incorrect parameter count in the call to native function 'DATEDIFF'
```

After the fix:

```
+----+------+-------+
| id | days | hours |
+----+------+-------+
|  1 |    3 |    76 |
|  2 | NULL |  NULL |
+----+------+-------+
2 rows in set (0.00 sec)
```

## 2. ISNULL(value, 0) used to replace NULL
<a id="2-isnull-with-a-default-value"></a>

In MySQL ISNULL is only a test. It takes one value and returns 1 or 0.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1582 · ISNULL(value, 0) used to replace NULL
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE carts (id INT PRIMARY KEY, amount INT, coupon INT);
INSERT INTO carts VALUES (1, 12000, 2000), (2, 8000, NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1582
SELECT id, amount - ISNULL(coupon, 0) AS to_pay FROM carts;

-- [3] Check the cause · run as lab_a
HELP 'ISNULL';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, ISNULL(coupon) AS is_null, amount - IFNULL(coupon, 0) AS to_pay FROM carts;
```

Actual error output:

```
ERROR 1582 (42000): Incorrect parameter count in the call to native function 'ISNULL'
```

After the fix:

```
+----+---------+--------+
| id | is_null | to_pay |
+----+---------+--------+
|  1 |       0 |  10000 |
|  2 |       1 |   8000 |
+----+---------+--------+
2 rows in set (0.00 sec)
```

## 3. DATE_FORMAT without a format string
<a id="3-date-format-without-format"></a>

DATE_FORMAT has no default format. We gave it '%Y-%m-%d %H:%i'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1582 · DATE_FORMAT without a format string
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, ordered_at DATETIME, shipped_at DATETIME, memo VARCHAR(50));
INSERT INTO orders VALUES (1, '2026-11-02 09:30:00', '2026-11-05 14:00:00', NULL), (2, '2026-11-20 18:10:00', NULL, 'leave at desk');

-- [2] Reproduce · run as lab_a · expect ERROR 1582
SELECT id, DATE_FORMAT(ordered_at) AS ordered FROM orders;

-- [3] Check the cause · run as lab_a
SHOW COLUMNS FROM orders LIKE 'ordered_at';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, DATE_FORMAT(ordered_at, '%Y-%m-%d %H:%i') AS ordered, DATE(ordered_at) AS only_date FROM orders;
```

Actual error output:

```
ERROR 1582 (42000): Incorrect parameter count in the call to native function 'DATE_FORMAT'
```

After the fix:

```
+----+------------------+------------+
| id | ordered          | only_date  |
+----+------------------+------------+
|  1 | 2026-11-02 09:30 | 2026-11-02 |
|  2 | 2026-11-20 18:10 | 2026-11-20 |
+----+------------------+------------+
2 rows in set (0.00 sec)
```

## 4. STR_TO_DATE without a format string
<a id="4-str-to-date-without-format"></a>

The bank file has dates like 20261130. MySQL does not guess the layout, so you have to describe it: '%Y%m%d'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1582 · STR_TO_DATE without a format string
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE bank_file (id INT PRIMARY KEY, paid VARCHAR(8));
INSERT INTO bank_file VALUES (1, '20261130'), (2, '20261201');

-- [2] Reproduce · run as lab_a · expect ERROR 1582
SELECT id, STR_TO_DATE(paid) AS paid_on FROM bank_file;

-- [3] Check the cause · run as lab_a
SELECT MIN(CHAR_LENGTH(paid)) AS shortest, MAX(CHAR_LENGTH(paid)) AS longest, MIN(paid) AS sample FROM bank_file;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, STR_TO_DATE(paid, '%Y%m%d') AS paid_on, STR_TO_DATE(paid, '%Y-%m-%d') AS wrong_format FROM bank_file;
```

Actual error output:

```
ERROR 1582 (42000): Incorrect parameter count in the call to native function 'STR_TO_DATE'
```

After the fix:

```
+----+------------+--------------+
| id | paid_on    | wrong_format |
+----+------------+--------------+
|  1 | 2026-11-30 | NULL         |
|  2 | 2026-12-01 | NULL         |
+----+------------+--------------+
2 rows in set, 2 warnings (0.00 sec)
```

## 5. LPAD without the character to pad with
<a id="5-lpad-without-a-pad-string"></a>

Oracle and PostgreSQL pad with spaces when the third argument is missing. MySQL requires it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1582 · LPAD without the character to pad with
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE codes (id INT PRIMARY KEY, code VARCHAR(10));
INSERT INTO codes VALUES (1, 'A7'), (2, 'B123');

-- [2] Reproduce · run as lab_a · expect ERROR 1582
SELECT CONCAT('[', LPAD(code, 6), ']') AS fixed_width FROM codes;

-- [3] Check the cause · run as lab_a
HELP 'LPAD';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT CONCAT('[', LPAD(code, 6, ' '), ']') AS fixed_width, LPAD(id, 6, '0') AS zero_filled FROM codes;
```

Actual error output:

```
ERROR 1582 (42000): Incorrect parameter count in the call to native function 'LPAD'
```

After the fix:

```
+-------------+-------------+
| fixed_width | zero_filled |
+-------------+-------------+
| [    A7]    | 000001      |
| [  B123]    | 000002      |
+-------------+-------------+
2 rows in set (0.00 sec)
```

## 6. LTRIM(value, '0') to remove leading zeros
<a id="6-ltrim-with-characters-to-remove"></a>

Oracle's LTRIM accepts the characters to remove. MySQL's removes spaces and nothing else.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1582 · LTRIM(value, '0') to remove leading zeros
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE parts (part_no VARCHAR(10) PRIMARY KEY);
INSERT INTO parts VALUES ('000120'), ('007');

-- [2] Reproduce · run as lab_a · expect ERROR 1582
SELECT part_no, LTRIM(part_no, '0') AS short_no FROM parts;

-- [3] Check the cause · run as lab_a
HELP 'LTRIM';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT part_no, TRIM(LEADING '0' FROM part_no) AS short_no FROM parts;
```

Actual error output:

```
ERROR 1582 (42000): Incorrect parameter count in the call to native function 'LTRIM'
```

After the fix:

```
+---------+----------+
| part_no | short_no |
+---------+----------+
| 000120  | 120      |
| 007     | 7        |
+---------+----------+
2 rows in set (0.00 sec)
```

## 7. INSTR asked for the second occurrence
<a id="7-instr-with-an-occurrence"></a>

INSTR(sku, '-', 1, 2) is Oracle's way to find the second hyphen. MySQL's INSTR finds only the first.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1582 · INSTR asked for the second occurrence
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE skus (sku VARCHAR(20) PRIMARY KEY);
INSERT INTO skus VALUES ('TS-RED-XL'), ('CAP-BLUE-M');

-- [2] Reproduce · run as lab_a · expect ERROR 1582
SELECT sku, INSTR(sku, '-', 1, 2) AS second_hyphen FROM skus;

-- [3] Check the cause · run as lab_a
HELP 'INSTR';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT sku,
       REGEXP_INSTR(sku, '-', 1, 2) AS second_hyphen,
       SUBSTRING_INDEX(sku, '-', -1) AS size
FROM skus;
```

Actual error output:

```
ERROR 1582 (42000): Incorrect parameter count in the call to native function 'INSTR'
```

After the fix:

```
+------------+---------------+------+
| sku        | second_hyphen | size |
+------------+---------------+------+
| CAP-BLUE-M |             9 | M    |
| TS-RED-XL  |             7 | XL   |
+------------+---------------+------+
2 rows in set (0.00 sec)
```

## 8. IFNULL with a second fallback
<a id="8-ifnull-three-args"></a>

IFNULL has room for one fallback. For ship date, then memo, then a dash, use COALESCE.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1582 · IFNULL with a second fallback
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, ordered_at DATETIME, shipped_at DATETIME, memo VARCHAR(50));
INSERT INTO orders VALUES (1, '2026-11-02 09:30:00', '2026-11-05 14:00:00', NULL), (2, '2026-11-20 18:10:00', NULL, 'leave at desk');

-- [2] Reproduce · run as lab_a · expect ERROR 1582
SELECT id, IFNULL(shipped_at, memo, '-') AS status FROM orders;

-- [3] Check the cause · run as lab_a
HELP 'IFNULL';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, COALESCE(shipped_at, memo, '-') AS status FROM orders;
```

Actual error output:

```
ERROR 1582 (42000): Incorrect parameter count in the call to native function 'IFNULL'
```

After the fix:

```
+----+---------------------+
| id | status              |
+----+---------------------+
|  1 | 2026-11-05 14:00:00 |
|  2 | leave at desk       |
+----+---------------------+
2 rows in set (0.00 sec)
```

## 9. CEIL with a number of decimals
<a id="9-ceil-with-decimal-places"></a>

ROUND accepts decimals, so CEIL(fee, 2) looks natural. CEIL only goes up to the next integer.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1582 · CEIL with a number of decimals
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE fees (id INT PRIMARY KEY, fee DECIMAL(10,4));
INSERT INTO fees VALUES (1, 12.3410), (2, 5.1000);

-- [2] Reproduce · run as lab_a · expect ERROR 1582
SELECT id, CEIL(fee, 2) AS rounded_up FROM fees;

-- [3] Check the cause · run as lab_a
HELP 'CEILING';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, CEIL(fee * 100) / 100 AS rounded_up, ROUND(fee, 2) AS rounded FROM fees;
```

Actual error output:

```
ERROR 1582 (42000): Incorrect parameter count in the call to native function 'CEIL'
```

After the fix:

```
+----+------------+---------+
| id | rounded_up | rounded |
+----+------------+---------+
|  1 |    12.3500 |   12.34 |
|  2 |     5.1000 |    5.10 |
+----+------------+---------+
2 rows in set (0.00 sec)
```

## 10. SUBSTRING_INDEX without the count
<a id="10-substring-index-without-a-count"></a>

It works like a split only if you say which part. 1 takes everything before the first @, and -1 everything after the last one.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1582 · SUBSTRING_INDEX without the count
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, email VARCHAR(50));
INSERT INTO users VALUES (1, 'kim@example.com'), (2, 'lee@shop.example');

-- [2] Reproduce · run as lab_a · expect ERROR 1582
SELECT SUBSTRING_INDEX(email, '@') AS user_name FROM users;

-- [3] Check the cause · run as lab_a
HELP 'SUBSTRING_INDEX';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT SUBSTRING_INDEX(email, '@', 1) AS user_name, SUBSTRING_INDEX(email, '@', -1) AS domain FROM users;
```

Actual error output:

```
ERROR 1582 (42000): Incorrect parameter count in the call to native function 'SUBSTRING_INDEX'
```

After the fix:

```
+-----------+--------------+
| user_name | domain       |
+-----------+--------------+
| kim       | example.com  |
| lee       | shop.example |
+-----------+--------------+
2 rows in set (0.00 sec)
```

## 11. A closing parenthesis is one place too early
<a id="11-closing-parenthesis-in-the-wrong-place"></a>

The 1 was meant for ROUND. Because ROUND(AVG(score)) was closed first, IFNULL received three arguments and MySQL blamed IFNULL.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1582 · A closing parenthesis is one place too early
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE reviews (item_id INT, score INT);
INSERT INTO reviews VALUES (1, 5), (1, 4), (1, 4), (2, NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1582
SELECT item_id, IFNULL(ROUND(AVG(score)), 1, 0) AS avg_score
FROM reviews GROUP BY item_id;

-- [3] Check the cause · run as lab_a
SELECT item_id, ROUND(AVG(score)) AS inner_part FROM reviews GROUP BY item_id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT item_id, IFNULL(ROUND(AVG(score), 1), 0) AS avg_score
FROM reviews GROUP BY item_id;
```

Actual error output:

```
ERROR 1582 (42000): Incorrect parameter count in the call to native function 'IFNULL'
```

After the fix:

```
+---------+-----------+
| item_id | avg_score |
+---------+-----------+
|       1 |       4.3 |
|       2 |       0.0 |
+---------+-----------+
2 rows in set (0.00 sec)
```

## 12. The quotes swallowed the comma
<a id="12-comma-inside-the-quotes"></a>

FIND_IN_SET('mysql, tags') has one argument, a string with a comma in it. The quote should have closed after mysql.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1582 · The quotes swallowed the comma
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE posts (id INT PRIMARY KEY, tags VARCHAR(50));
INSERT INTO posts VALUES (1, 'mysql,json'), (2, 'mysqldump,backup');

-- [2] Reproduce · run as lab_a · expect ERROR 1582
SELECT id FROM posts WHERE FIND_IN_SET('mysql, tags');

-- [3] Check the cause · run as lab_a
SELECT 'mysql, tags' AS argument_1, CHAR_LENGTH('mysql, tags') AS chars;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, tags FROM posts WHERE FIND_IN_SET('mysql', tags);
```

Actual error output:

```
ERROR 1582 (42000): Incorrect parameter count in the call to native function 'FIND_IN_SET'
```

After the fix:

```
+----+------------+
| id | tags       |
+----+------------+
|  1 | mysql,json |
+----+------------+
1 row in set (0.00 sec)
```

## 13. JSON_SET ends with a path and no value
<a id="13-json-set-path-without-a-value"></a>

After the document, arguments come in pairs: path, value. '$.theme' was left without a partner.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1582 · JSON_SET ends with a path and no value
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE settings (user_id INT PRIMARY KEY, prefs JSON);
INSERT INTO settings VALUES (1, '{"theme": "dark", "lang": "ko"}');

-- [2] Reproduce · run as lab_a · expect ERROR 1582
UPDATE settings SET prefs = JSON_SET(prefs, '$.lang', 'en', '$.theme') WHERE user_id = 1;

-- [3] Check the cause · run as lab_a
SELECT prefs, JSON_KEYS(prefs) AS setting_names FROM settings WHERE user_id = 1;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
UPDATE settings SET prefs = JSON_SET(prefs, '$.lang', 'en', '$.theme', 'light') WHERE user_id = 1;
SELECT prefs FROM settings;
```

Actual error output:

```
ERROR 1582 (42000): Incorrect parameter count in the call to native function 'JSON_SET'
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----------------------------------+
| prefs                            |
+----------------------------------+
| {"lang": "en", "theme": "light"} |
+----------------------------------+
1 row in set (0.00 sec)
```

## 14. JSON_OBJECT got an odd number of arguments
<a id="14-json-object-key-without-a-value"></a>

Three arguments cannot form key and value pairs. The keys had been left out for two of the columns.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1582 · JSON_OBJECT got an odd number of arguments
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, name VARCHAR(20), price INT);
INSERT INTO products VALUES (1, 'pen', 1200), (2, 'ink', 3500);

-- [2] Reproduce · run as lab_a · expect ERROR 1582
SELECT JSON_OBJECT(name, price, 'id') AS doc FROM products;

-- [3] Check the cause · run as lab_a
HELP 'JSON_OBJECT';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT JSON_OBJECT('id', id, 'name', name, 'price', price) AS doc FROM products;
```

Actual error output:

```
ERROR 1582 (42000): Incorrect parameter count in the call to native function 'JSON_OBJECT'
```

After the fix:

```
+-----------------------------------------+
| doc                                     |
+-----------------------------------------+
| {"id": 1, "name": "pen", "price": 1200} |
| {"id": 2, "name": "ink", "price": 3500} |
+-----------------------------------------+
2 rows in set (0.00 sec)
```

## 15. JSON_UNQUOTE given a path
<a id="15-json-unquote-with-a-path"></a>

JSON_UNQUOTE only removes quotes. Finding the value is the job of JSON_EXTRACT, so the two are nested.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1582 · JSON_UNQUOTE given a path
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE events (id INT PRIMARY KEY, payload JSON);
INSERT INTO events VALUES (1, '{"user": {"name": "Kim"}}');

-- [2] Reproduce · run as lab_a · expect ERROR 1582
SELECT JSON_UNQUOTE(payload, '$.user.name') AS user_name FROM events;

-- [3] Check the cause · run as lab_a
SELECT JSON_EXTRACT(payload, '$.user.name') AS still_quoted FROM events;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT JSON_UNQUOTE(JSON_EXTRACT(payload, '$.user.name')) AS user_name, payload->>'$.user.name' AS short_form FROM events;
```

Actual error output:

```
ERROR 1582 (42000): Incorrect parameter count in the call to native function 'JSON_UNQUOTE'
```

After the fix:

```
+-----------+------------+
| user_name | short_form |
+-----------+------------+
| Kim       | Kim        |
+-----------+------------+
1 row in set (0.00 sec)
```

## 16. CONVERT_TZ with only the target zone
<a id="16-convert-tz-without-the-source-zone"></a>

A DATETIME column does not store its time zone, so you have to say what it was.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1582 · CONVERT_TZ with only the target zone
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE logins (id INT PRIMARY KEY, utc_at DATETIME);
INSERT INTO logins VALUES (1, '2026-12-31 16:30:00');

-- [2] Reproduce · run as lab_a · expect ERROR 1582
SELECT id, CONVERT_TZ(utc_at, '+09:00') AS seoul FROM logins;

-- [3] Check the cause · run as lab_a
HELP 'CONVERT_TZ';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, utc_at, CONVERT_TZ(utc_at, '+00:00', '+09:00') AS seoul FROM logins;
```

Actual error output:

```
ERROR 1582 (42000): Incorrect parameter count in the call to native function 'CONVERT_TZ'
```

After the fix:

```
+----+---------------------+---------------------+
| id | utc_at              | seoul               |
+----+---------------------+---------------------+
|  1 | 2026-12-31 16:30:00 | 2027-01-01 01:30:00 |
+----+---------------------+---------------------+
1 row in set (0.00 sec)
```

## 17. SHA2 without the hash length
<a id="17-sha2-without-a-length"></a>

MD5(text) and SHA1(text) take one argument; SHA2 also needs the number of bits.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1582 · SHA2 without the hash length
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE files (id INT PRIMARY KEY, body VARCHAR(50));
INSERT INTO files VALUES (1, 'hello');

-- [2] Reproduce · run as lab_a · expect ERROR 1582
SELECT id, SHA2(body) AS hash FROM files;

-- [3] Check the cause · run as lab_a
HELP 'SHA2';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, SHA2(body, 256) AS hash, LENGTH(SHA2(body, 512)) AS sha512_chars FROM files;
```

Actual error output:

```
ERROR 1582 (42000): Incorrect parameter count in the call to native function 'SHA2'
```

After the fix:

```
+----+------------------------------------------------------------------+--------------+
| id | hash                                                             | sha512_chars |
+----+------------------------------------------------------------------+--------------+
|  1 | 2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824 |          128 |
+----+------------------------------------------------------------------+--------------+
1 row in set (0.00 sec)
```

## 18. GREATEST built from a list with one column
<a id="18-greatest-with-one-column"></a>

A program listed the price columns and wrapped them in GREATEST(...). With a single store column left, the call had one argument, and GREATEST needs two.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1582 · GREATEST built from a list with one column
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE prices (item VARCHAR(10) PRIMARY KEY, store_a INT);
INSERT INTO prices VALUES ('pen', 1200), ('ink', 3500);

-- [2] Reproduce · run as lab_a · expect ERROR 1582
SELECT item, GREATEST(store_a) AS top_price FROM prices;

-- [3] Check the cause · run as lab_a
SELECT COUNT(*) AS price_columns FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'prices' AND column_name LIKE 'store%';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT item, store_a AS top_price FROM prices;
```

Actual error output:

```
ERROR 1582 (42000): Incorrect parameter count in the call to native function 'GREATEST'
```

After the fix:

```
+------+-----------+
| item | top_price |
+------+-----------+
| ink  |      3500 |
| pen  |      1200 |
+------+-----------+
2 rows in set (0.00 sec)
```

## 19. The call is inside CREATE PROCEDURE
<a id="19-inside-a-stored-procedure"></a>

MySQL counts the arguments when the procedure is created, not when it is called. The CREATE failed, and so there was nothing to CALL.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1582 · The call is inside CREATE PROCEDURE
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE tokens (id INT AUTO_INCREMENT PRIMARY KEY, token CHAR(64));

-- [2] Reproduce · run as lab_a · expect ERROR 1582
DELIMITER //
CREATE PROCEDURE add_token(IN raw_value VARCHAR(50))
BEGIN
  DECLARE hashed CHAR(64);
  SET hashed = SHA2(raw_value);
  INSERT INTO tokens (token) VALUES (hashed);
END//
DELIMITER ;

-- [3] Check the cause · run as lab_a
SELECT COUNT(*) AS created FROM information_schema.routines
WHERE routine_schema = DATABASE() AND routine_name = 'add_token';

-- [4] Fix · run as lab_a
DELIMITER //
CREATE PROCEDURE add_token(IN raw_value VARCHAR(50))
BEGIN
  DECLARE hashed CHAR(64);
  SET hashed = SHA2(raw_value, 256);
  INSERT INTO tokens (token) VALUES (hashed);
END//
DELIMITER ;

-- [5] After the fix · run as lab_a · expect no error
CALL add_token('abc');
SELECT id, LEFT(token, 16) AS token_start FROM tokens;
```

Actual error output:

```
ERROR 1582 (42000): Incorrect parameter count in the call to native function 'SHA2'
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+------------------+
| id | token_start      |
+----+------------------+
|  1 | ba7816bf8f01cfea |
+----+------------------+
1 row in set (0.00 sec)
```

## 20. Your own function has the name of a built-in one
<a id="20-own-function-with-a-built-in-name"></a>

Someone had created isnull(a, b) in the database. MySQL allowed it with only a note (code 1585), but isnull(coupon, 0) still means the built-in function.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1582 · Your own function has the name of a built-in one
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
-- Someone ported ISNULL from SQL Server
CREATE FUNCTION lab_a.isnull(a INT, b INT) RETURNS INT DETERMINISTIC RETURN IF(a IS NULL, b, a);
SHOW WARNINGS;

-- [2] Setup · run as lab_a
CREATE TABLE carts (id INT PRIMARY KEY, coupon INT);
INSERT INTO carts VALUES (1, 2000), (2, NULL);

-- [3] Reproduce · run as lab_a · expect ERROR 1582
SELECT id, isnull(coupon, 0) AS coupon FROM carts;

-- [4] Check the cause · run as lab_a
SELECT routine_schema, routine_name, routine_type FROM information_schema.routines
WHERE routine_schema = DATABASE();

-- [5] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, lab_a.isnull(coupon, 0) AS own_function, IFNULL(coupon, 0) AS built_in FROM carts;
```

Actual error output:

```
ERROR 1582 (42000): Incorrect parameter count in the call to native function 'isnull'
```

After the fix:

```
+----+--------------+----------+
| id | own_function | built_in |
+----+--------------+----------+
|  1 |         2000 |     2000 |
|  2 |            0 |        0 |
+----+--------------+----------+
2 rows in set, 1 warning (0.00 sec)
```

---
Source: [ErrorFixLab — 1582](https://errorfixlab.96ssg.com/en/mysql-1582/). Outputs are copied from the verification run, not written by hand.
