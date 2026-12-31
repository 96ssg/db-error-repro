# MySQL ERROR 1265 (01000): Data truncated for column

The value does not fit the column type (outside an ENUM or SET list, or a number followed by other text), and strict mode turns the truncation into an error.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-31

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1265/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1265/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1265/)

## Causes

1. [Inserting a value that is not in the ENUM list](#1-enum-value-not-in-list)
2. [ALTER TABLE removes an ENUM value that rows still use](#2-alter-enum-remove-used-value)
3. [Number with unit text (like '5 EA') into an INT column](#3-number-with-unit-text)
4. [ALTER shrinking a VARCHAR while longer values exist](#4-alter-varchar-shrink)
5. [Empty string '' sent to an ENUM column](#5-empty-string-into-enum)
6. [Thousands separator: '1,250' into an INT column](#6-thousands-separator-into-int)
7. [Blank CSV field '' into a DOUBLE column](#7-empty-string-into-double)
8. [Invisible \r from a Windows CSV file](#8-carriage-return-at-end-of-line)
9. [Converting a VARCHAR column to ENUM with a stray value in it](#9-varchar-column-to-enum)
10. [Renaming an ENUM value in a single ALTER](#10-rename-an-enum-value)
11. [ALTER to NOT NULL plus a new type while NULLs exist](#11-not-null-together-with-a-type-change)
12. [Number 0 into ENUM('0', '1')](#12-number-zero-into-enum-0-1)
13. ['2026-12-31' into an INT column that stores YYYYMMDD](#13-dashed-date-into-int)
14. [JSON value taken with -> keeps its double quotes](#14-json-value-keeps-its-quotes)
15. [Space after the comma in a SET value: 'READ, WRITE'](#15-set-column-with-space-after-comma)
16. [Several ids in one value: '3,5,8' into an INT column](#16-list-of-ids-into-int)
17. [Text passed to an INT procedure parameter](#17-procedure-parameter-is-int)
18. [A trigger writes to a history table with the old ENUM list](#18-trigger-writes-to-a-table-with-the-old-list)
19. [Lowercase 'paid' into an ENUM with a _bin collation](#19-lowercase-value-with-bin-collation)
20. [ENUM('NEW,PAID'): the whole list in one pair of quotes](#20-whole-list-in-one-pair-of-quotes)
21. [Full date '2026-12-31' into a YEAR column](#21-full-date-into-year)
22. [A stored function returns a value outside its ENUM return type](#22-function-returns-a-value-outside-its-enum)

## 1. Inserting a value that is not in the ENUM list
<a id="1-enum-value-not-in-list"></a>

status is ENUM('NEW', 'PAID'). A new status 'SHIPPED' from the application is not in the list, so the INSERT fails at row 1.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1265 · Inserting a value that is not in the ENUM list
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, status ENUM('NEW', 'PAID'));

-- [2] Reproduce · run as lab_a · expect ERROR 1265
INSERT INTO orders VALUES (1, 'SHIPPED');

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE FROM information_schema.COLUMNS
WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'orders' AND COLUMN_NAME = 'status';

-- [4] Fix · run as lab_a
ALTER TABLE orders MODIFY status ENUM('NEW', 'PAID', 'SHIPPED');

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO orders VALUES (1, 'SHIPPED');
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1265 (01000): Data truncated for column 'status' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+---------+
| id | status  |
+----+---------+
|  1 | SHIPPED |
+----+---------+
1 row in set (0.00 sec)
```

## 2. ALTER TABLE removes an ENUM value that rows still use
<a id="2-alter-enum-remove-used-value"></a>

The column is changed from ENUM('NEW', 'PAID', 'HOLD') to ENUM('NEW', 'PAID'), but row 2 still holds 'HOLD'. The ALTER fails at row 2 and the table is not changed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1265 · ALTER TABLE removes an ENUM value that rows still use
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, status ENUM('NEW', 'PAID', 'HOLD'));
INSERT INTO orders VALUES (1, 'NEW'), (2, 'HOLD'), (3, 'PAID');

-- [2] Reproduce · run as lab_a · expect ERROR 1265
ALTER TABLE orders MODIFY status ENUM('NEW', 'PAID');

-- [3] Check the cause · run as lab_a
SELECT status, COUNT(*) FROM orders GROUP BY status;

-- [4] Fix · run as lab_a
UPDATE orders SET status = 'NEW' WHERE status = 'HOLD';

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE orders MODIFY status ENUM('NEW', 'PAID');
SELECT * FROM orders ORDER BY id;
```

Actual error output:

```
ERROR 1265 (01000): Data truncated for column 'status' at row 2
```

After the fix:

```
Query OK, 3 rows affected (0.03 sec)
Records: 3  Duplicates: 0  Warnings: 0

+----+--------+
| id | status |
+----+--------+
|  1 | NEW    |
|  2 | NEW    |
|  3 | PAID   |
+----+--------+
3 rows in set (0.00 sec)
```

## 3. Number with unit text (like '5 EA') into an INT column
<a id="3-number-with-unit-text"></a>

An upload table stores quantities as text. Row 2 has '5 EA', which is not a pure number, so INSERT … SELECT into the INT column fails at row 2.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1265 · Number with unit text (like '5 EA') into an INT column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock (item VARCHAR(10) PRIMARY KEY, qty INT);
CREATE TABLE stock_upload (item VARCHAR(10), qty VARCHAR(20));
INSERT INTO stock_upload VALUES ('A100', '12'), ('B200', '5 EA');

-- [2] Reproduce · run as lab_a · expect ERROR 1265
INSERT INTO stock SELECT item, qty FROM stock_upload;

-- [3] Check the cause · run as lab_a
SELECT item, qty FROM stock_upload WHERE qty NOT REGEXP '^[0-9]+$';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO stock SELECT item, CAST(REGEXP_REPLACE(qty, '[^0-9]', '') AS UNSIGNED) FROM stock_upload;
SELECT * FROM stock ORDER BY item;
```

Actual error output:

```
ERROR 1265 (01000): Data truncated for column 'qty' at row 2
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+------+------+
| item | qty  |
+------+------+
| A100 |   12 |
| B200 |    5 |
+------+------+
2 rows in set (0.00 sec)
```

## 4. ALTER shrinking a VARCHAR while longer values exist
<a id="4-alter-varchar-shrink"></a>

Shrinking name from VARCHAR(50) to VARCHAR(10) fails at row 2, because 'Alexandria Johnson' is 18 characters. The whole ALTER is rolled back, so the column stays VARCHAR(50).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1265 · ALTER shrinking a VARCHAR while longer values exist
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Alexandria Johnson'), (3, 'Lee');

-- [2] Reproduce · run as lab_a · expect ERROR 1265
ALTER TABLE customers MODIFY name VARCHAR(10);

-- [3] Check the cause · run as lab_a
SELECT id, name, CHAR_LENGTH(name) AS len FROM customers WHERE CHAR_LENGTH(name) > 10;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE customers MODIFY name VARCHAR(20);
SELECT * FROM customers ORDER BY id;
```

Actual error output:

```
ERROR 1265 (01000): Data truncated for column 'name' at row 2
```

After the fix:

```
Query OK, 3 rows affected (0.03 sec)
Records: 3  Duplicates: 0  Warnings: 0

+----+--------------------+
| id | name               |
+----+--------------------+
|  1 | Kim                |
|  2 | Alexandria Johnson |
|  3 | Lee                |
+----+--------------------+
3 rows in set (0.00 sec)
```

## 5. Empty string '' sent to an ENUM column
<a id="5-empty-string-into-enum"></a>

A form where no grade was picked sends grade as ''. The ENUM allows only GOLD and SILVER, and an empty string is not "no value"; it is a value outside the list.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1265 · Empty string '' sent to an ENUM column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, grade ENUM('GOLD', 'SILVER'));

-- [2] Reproduce · run as lab_a · expect ERROR 1265
INSERT INTO members VALUES (1, '');

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE, IS_NULLABLE FROM information_schema.COLUMNS
WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'members' AND COLUMN_NAME = 'grade';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO members VALUES (1, NULLIF('', ''));
SELECT * FROM members;
```

Actual error output:

```
ERROR 1265 (01000): Data truncated for column 'grade' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+-------+
| id | grade |
+----+-------+
|  1 | NULL  |
+----+-------+
1 row in set (0.00 sec)
```

## 6. Thousands separator: '1,250' into an INT column
<a id="6-thousands-separator-into-int"></a>

'980' is fine, but the second value '1,250' has a comma. MySQL reads digits up to the comma and stops, so the rest would be lost.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1265 · Thousands separator: '1,250' into an INT column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE payments (id INT PRIMARY KEY, amount INT);

-- [2] Reproduce · run as lab_a · expect ERROR 1265
INSERT INTO payments VALUES (1, '980'), (2, '1,250');

-- [3] Check the cause · run as lab_a
SELECT '1,250' + 0 AS read_as_number, REPLACE('1,250', ',', '') + 0 AS without_comma;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO payments VALUES (1, REPLACE('980', ',', '')), (2, REPLACE('1,250', ',', ''));
SELECT * FROM payments;
```

Actual error output:

```
ERROR 1265 (01000): Data truncated for column 'amount' at row 2
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+--------+
| id | amount |
+----+--------+
|  1 |    980 |
|  2 |   1250 |
+----+--------+
2 rows in set (0.00 sec)
```

## 7. Blank CSV field '' into a DOUBLE column
<a id="7-empty-string-into-double"></a>

Row 2 of the imported sensor data has a blank temperature, stored as ''. For a DOUBLE column this gives 1265, while the same '' into an INT or DECIMAL column gives 1366.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1265 · Blank CSV field '' into a DOUBLE column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE sensor (id INT PRIMARY KEY, temp DOUBLE);
CREATE TABLE sensor_csv (id INT, temp VARCHAR(20));
INSERT INTO sensor_csv VALUES (1, '21.5'), (2, ''), (3, '19.8');

-- [2] Reproduce · run as lab_a · expect ERROR 1265
INSERT INTO sensor SELECT id, temp FROM sensor_csv;

-- [3] Check the cause · run as lab_a
SELECT id, temp, CHAR_LENGTH(temp) AS len FROM sensor_csv WHERE TRIM(temp) = '';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO sensor SELECT id, NULLIF(TRIM(temp), '') FROM sensor_csv;
SELECT * FROM sensor;
```

Actual error output:

```
ERROR 1265 (01000): Data truncated for column 'temp' at row 2
```

After the fix:

```
Query OK, 3 rows affected (0.00 sec)
Records: 3  Duplicates: 0  Warnings: 0

+----+------+
| id | temp |
+----+------+
|  1 | 21.5 |
|  2 | NULL |
|  3 | 19.8 |
+----+------+
3 rows in set (0.00 sec)
```

## 8. Invisible \r from a Windows CSV file
<a id="8-carriage-return-at-end-of-line"></a>

The value looks like NEW, which is in the list, yet row 1 fails. When a Windows file (CR LF) is split on LF only, a carriage return stays at the end of the last column; that state is reproduced here with CHAR(13).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1265 · Invisible \r from a Windows CSV file
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, status ENUM('NEW', 'PAID'));
CREATE TABLE orders_csv (id INT, status VARCHAR(20));
INSERT INTO orders_csv VALUES (1, CONCAT('NEW', CHAR(13))), (2, CONCAT('PAID', CHAR(13)));

-- [2] Reproduce · run as lab_a · expect ERROR 1265
INSERT INTO orders SELECT id, status FROM orders_csv;

-- [3] Check the cause · run as lab_a
SELECT id, CHAR_LENGTH(status) AS len, HEX(status) AS hex FROM orders_csv;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO orders SELECT id, TRIM(TRAILING CHAR(13) FROM status) FROM orders_csv;
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1265 (01000): Data truncated for column 'status' at row 1
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+--------+
| id | status |
+----+--------+
|  1 | NEW    |
|  2 | PAID   |
+----+--------+
2 rows in set (0.00 sec)
```

## 9. Converting a VARCHAR column to ENUM with a stray value in it
<a id="9-varchar-column-to-enum"></a>

priority was free text, and row 3 holds MIDDLE while the new list has MID. Row 2 with lowercase low is not the problem; the ALTER passed it and stopped at row 3.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1265 · Converting a VARCHAR column to ENUM with a stray value in it
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE tickets (id INT PRIMARY KEY, priority VARCHAR(10));
INSERT INTO tickets VALUES (1, 'HIGH'), (2, 'low'), (3, 'MIDDLE'), (4, 'MID');

-- [2] Reproduce · run as lab_a · expect ERROR 1265
ALTER TABLE tickets MODIFY priority ENUM('HIGH', 'MID', 'LOW');

-- [3] Check the cause · run as lab_a
SELECT priority, COUNT(*) AS cnt FROM tickets
WHERE priority NOT IN ('HIGH', 'MID', 'LOW') GROUP BY priority;

-- [4] Fix · run as lab_a
UPDATE tickets SET priority = 'MID' WHERE priority = 'MIDDLE';

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE tickets MODIFY priority ENUM('HIGH', 'MID', 'LOW');
SELECT * FROM tickets;
```

Actual error output:

```
ERROR 1265 (01000): Data truncated for column 'priority' at row 3
```

After the fix:

```
Query OK, 4 rows affected (0.03 sec)
Records: 4  Duplicates: 0  Warnings: 0

+----+----------+
| id | priority |
+----+----------+
|  1 | HIGH     |
|  2 | LOW      |
|  3 | MID      |
|  4 | MID      |
+----+----------+
4 rows in set (0.00 sec)
```

## 10. Renaming an ENUM value in a single ALTER
<a id="10-rename-an-enum-value"></a>

The goal was to correct CANCELED to CANCELLED. MySQL does not see a rename; it sees one value removed and another added, and row 2 still uses the removed one.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1265 · Renaming an ENUM value in a single ALTER
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, status ENUM('NEW', 'CANCELED'));
INSERT INTO orders VALUES (1, 'NEW'), (2, 'CANCELED');

-- [2] Reproduce · run as lab_a · expect ERROR 1265
ALTER TABLE orders MODIFY status ENUM('NEW', 'CANCELLED');

-- [3] Check the cause · run as lab_a
SELECT id, status FROM orders WHERE status NOT IN ('NEW', 'CANCELLED');

-- [4] Fix · run as lab_a
ALTER TABLE orders MODIFY status ENUM('NEW', 'CANCELED', 'CANCELLED');
UPDATE orders SET status = 'CANCELLED' WHERE status = 'CANCELED';

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE orders MODIFY status ENUM('NEW', 'CANCELLED');
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1265 (01000): Data truncated for column 'status' at row 2
```

After the fix:

```
Query OK, 2 rows affected (0.03 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+-----------+
| id | status    |
+----+-----------+
|  1 | NEW       |
|  2 | CANCELLED |
+----+-----------+
2 rows in set (0.00 sec)
```

## 11. ALTER to NOT NULL plus a new type while NULLs exist
<a id="11-not-null-together-with-a-type-change"></a>

The ALTER changes qty from INT to BIGINT and adds NOT NULL at once. Row 2 is NULL. The message says "truncated" although nothing is too long. With NOT NULL alone, the same data gave ERROR 1138 Invalid use of NULL value (run separately).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1265 · ALTER to NOT NULL plus a new type while NULLs exist
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock (id INT PRIMARY KEY, qty INT);
INSERT INTO stock VALUES (1, 10), (2, NULL), (3, 7);

-- [2] Reproduce · run as lab_a · expect ERROR 1265
ALTER TABLE stock MODIFY qty BIGINT NOT NULL;

-- [3] Check the cause · run as lab_a
SELECT id, qty FROM stock WHERE qty IS NULL;

-- [4] Fix · run as lab_a
UPDATE stock SET qty = 0 WHERE qty IS NULL;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE stock MODIFY qty BIGINT NOT NULL;
SELECT * FROM stock;
```

Actual error output:

```
ERROR 1265 (01000): Data truncated for column 'qty' at row 2
```

After the fix:

```
Query OK, 3 rows affected (0.04 sec)
Records: 3  Duplicates: 0  Warnings: 0

+----+-----+
| id | qty |
+----+-----+
|  1 |  10 |
|  2 |   0 |
|  3 |   7 |
+----+-----+
3 rows in set (0.00 sec)
```

## 12. Number 0 into ENUM('0', '1')
<a id="12-number-zero-into-enum-0-1"></a>

Without quotes, a number is the position in the list, not the value. Positions start at 1, so 0 fails. Worse, the earlier INSERT … VALUES (1, 1) did not fail; it stored position 1, which is '0'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1265 · Number 0 into ENUM('0', '1')
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, agreed ENUM('0', '1'));
INSERT INTO members VALUES (1, 1);

-- [2] Reproduce · run as lab_a · expect ERROR 1265
INSERT INTO members VALUES (2, 0);

-- [3] Check the cause · run as lab_a
SELECT id, agreed, agreed + 0 AS position FROM members;

-- [4] Fix · run as lab_a
UPDATE members SET agreed = '1' WHERE id = 1;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO members VALUES (2, '0');
SELECT id, agreed, agreed + 0 AS position FROM members;
```

Actual error output:

```
ERROR 1265 (01000): Data truncated for column 'agreed' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+--------+----------+
| id | agreed | position |
+----+--------+----------+
|  1 | 1      |        2 |
|  2 | 0      |        1 |
+----+--------+----------+
2 rows in set (0.00 sec)
```

## 13. '2026-12-31' into an INT column that stores YYYYMMDD
<a id="13-dashed-date-into-int"></a>

sale_ymd keeps dates as numbers such as 20261230. The value '2026-12-31' is read as a number only up to the first dash.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1265 · '2026-12-31' into an INT column that stores YYYYMMDD
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE sales (id INT PRIMARY KEY, sale_ymd INT);
INSERT INTO sales VALUES (1, 20261230);

-- [2] Reproduce · run as lab_a · expect ERROR 1265
INSERT INTO sales VALUES (2, '2026-12-31');

-- [3] Check the cause · run as lab_a
SELECT COLUMN_TYPE, (SELECT sale_ymd FROM sales WHERE id = 1) AS stored_as FROM information_schema.COLUMNS
WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'sales' AND COLUMN_NAME = 'sale_ymd';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO sales VALUES (2, DATE_FORMAT('2026-12-31', '%Y%m%d'));
SELECT * FROM sales;
```

Actual error output:

```
ERROR 1265 (01000): Data truncated for column 'sale_ymd' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+----------+
| id | sale_ymd |
+----+----------+
|  1 | 20261230 |
|  2 | 20261231 |
+----+----------+
2 rows in set (0.00 sec)
```

## 14. JSON value taken with -> keeps its double quotes
<a id="14-json-value-keeps-its-quotes"></a>

The API body has "status": "PAID", and PAID is in the ENUM. But -> returns JSON, so the value arrives as "PAID", quotes included.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1265 · JSON value taken with -> keeps its double quotes
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, status ENUM('NEW', 'PAID'));
CREATE TABLE api_log (id INT PRIMARY KEY, body JSON);
INSERT INTO api_log VALUES (1, '{"status": "PAID"}');

-- [2] Reproduce · run as lab_a · expect ERROR 1265
INSERT INTO orders SELECT id, body->'$.status' FROM api_log;

-- [3] Check the cause · run as lab_a
SELECT body->'$.status' AS one_arrow, body->>'$.status' AS two_arrows FROM api_log;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO orders SELECT id, body->>'$.status' FROM api_log;
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1265 (01000): Data truncated for column 'status' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
Records: 1  Duplicates: 0  Warnings: 0

+----+--------+
| id | status |
+----+--------+
|  1 | PAID   |
+----+--------+
1 row in set (0.00 sec)
```

## 15. Space after the comma in a SET value: 'READ, WRITE'
<a id="15-set-column-with-space-after-comma"></a>

Both READ and WRITE are allowed. The space is the problem: after the comma MySQL looks for a member named ' WRITE', and the SET has none.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1265 · Space after the comma in a SET value: 'READ, WRITE'
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, perms SET('READ', 'WRITE', 'DELETE'));

-- [2] Reproduce · run as lab_a · expect ERROR 1265
INSERT INTO users VALUES (1, 'READ, WRITE');

-- [3] Check the cause · run as lab_a
SELECT FIND_IN_SET('WRITE', 'READ, WRITE') AS with_space, FIND_IN_SET('WRITE', 'READ,WRITE') AS without_space;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO users VALUES (1, REPLACE('READ, WRITE', ', ', ','));
SELECT * FROM users;
```

Actual error output:

```
ERROR 1265 (01000): Data truncated for column 'perms' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+------------+
| id | perms      |
+----+------------+
|  1 | READ,WRITE |
+----+------------+
1 row in set (0.00 sec)
```

## 16. Several ids in one value: '3,5,8' into an INT column
<a id="16-list-of-ids-into-int"></a>

A post with three tags sends tag_id as '3,5,8'. An INT column holds one number, and MySQL would keep only the 3.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1265 · Several ids in one value: '3,5,8' into an INT column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE posts (id INT PRIMARY KEY, tag_id INT);

-- [2] Reproduce · run as lab_a · expect ERROR 1265
INSERT INTO posts VALUES (1, '3,5,8');

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE FROM information_schema.COLUMNS
WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'posts' AND COLUMN_NAME = 'tag_id';

-- [4] Fix · run as lab_a
CREATE TABLE post_tags (post_id INT, tag_id INT, PRIMARY KEY (post_id, tag_id));

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO post_tags
SELECT 1, j.tag_id FROM JSON_TABLE(CONCAT('[', '3,5,8', ']'), '$[*]' COLUMNS (tag_id INT PATH '$')) AS j;
SELECT * FROM post_tags;
```

Actual error output:

```
ERROR 1265 (01000): Data truncated for column 'tag_id' at row 1
```

After the fix:

```
Query OK, 3 rows affected (0.00 sec)
Records: 3  Duplicates: 0  Warnings: 0

+---------+--------+
| post_id | tag_id |
+---------+--------+
|       1 |      3 |
|       1 |      5 |
|       1 |      8 |
+---------+--------+
3 rows in set (0.00 sec)
```

## 17. Text passed to an INT procedure parameter
<a id="17-procedure-parameter-is-int"></a>

The message says column 'p_qty', but no table has that column. It is a parameter of add_stock. '12 EA' was rejected while being converted to INT, before the UPDATE ran.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1265 · Text passed to an INT procedure parameter
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock (item VARCHAR(10) PRIMARY KEY, qty INT);
INSERT INTO stock VALUES ('A100', 10);
DELIMITER //
CREATE PROCEDURE add_stock(IN p_item VARCHAR(10), IN p_qty INT)
BEGIN
  UPDATE stock SET qty = qty + p_qty WHERE item = p_item;
END//
DELIMITER ;

-- [2] Reproduce · run as lab_a · expect ERROR 1265
CALL add_stock('A100', '12 EA');

-- [3] Check the cause · run as lab_a
SELECT SPECIFIC_NAME, PARAMETER_NAME, DTD_IDENTIFIER FROM information_schema.PARAMETERS
WHERE SPECIFIC_SCHEMA = DATABASE() ORDER BY ORDINAL_POSITION;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CALL add_stock('A100', 12);
SELECT * FROM stock;
```

Actual error output:

```
ERROR 1265 (01000): Data truncated for column 'p_qty' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+------+------+
| item | qty  |
+------+------+
| A100 |   22 |
+------+------+
1 row in set (0.00 sec)
```

## 18. A trigger writes to a history table with the old ENUM list
<a id="18-trigger-writes-to-a-table-with-the-old-list"></a>

SHIPPED was added to orders.status, and the UPDATE touches only orders. The column in the message is hist_status, though: a trigger copies the status into orders_hist, whose list was never extended.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1265 · A trigger writes to a history table with the old ENUM list
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, status ENUM('NEW', 'PAID', 'SHIPPED'));
CREATE TABLE orders_hist (order_id INT, hist_status ENUM('NEW', 'PAID'));
INSERT INTO orders VALUES (1, 'PAID');

-- [2] Setup · run as root
CREATE TRIGGER lab_a.trg_orders_hist AFTER UPDATE ON lab_a.orders
FOR EACH ROW INSERT INTO lab_a.orders_hist VALUES (NEW.id, NEW.status);

-- [3] Reproduce · run as lab_a · expect ERROR 1265
UPDATE orders SET status = 'SHIPPED' WHERE id = 1;

-- [4] Check the cause · run as lab_a
SELECT TABLE_NAME, COLUMN_NAME, COLUMN_TYPE FROM information_schema.COLUMNS
WHERE TABLE_SCHEMA = DATABASE() AND COLUMN_NAME IN ('status', 'hist_status')
ORDER BY TABLE_NAME;

-- [5] Fix · run as lab_a
ALTER TABLE orders_hist MODIFY hist_status ENUM('NEW', 'PAID', 'SHIPPED');

-- [6] After the fix · run as lab_a · expect no error
UPDATE orders SET status = 'SHIPPED' WHERE id = 1;
SELECT * FROM orders_hist;
```

Actual error output:

```
ERROR 1265 (01000): Data truncated for column 'hist_status' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----------+-------------+
| order_id | hist_status |
+----------+-------------+
|        1 | SHIPPED     |
+----------+-------------+
1 row in set (0.00 sec)
```

## 19. Lowercase 'paid' into an ENUM with a _bin collation
<a id="19-lowercase-value-with-bin-collation"></a>

The list has PAID and the application sent paid. An ENUM compares by its collation, and utf8mb4_bin treats upper and lower case as different. In a column with the default collation the same 'paid' was accepted (run separately).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1265 · Lowercase 'paid' into an ENUM with a _bin collation
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, status ENUM('NEW', 'PAID') COLLATE utf8mb4_bin);

-- [2] Reproduce · run as lab_a · expect ERROR 1265
INSERT INTO orders VALUES (1, 'paid');

-- [3] Check the cause · run as lab_a
SELECT COLUMN_TYPE, COLLATION_NAME FROM information_schema.COLUMNS
WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'orders' AND COLUMN_NAME = 'status';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO orders VALUES (1, UPPER('paid'));
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1265 (01000): Data truncated for column 'status' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+--------+
| id | status |
+----+--------+
|  1 | PAID   |
+----+--------+
1 row in set (0.00 sec)
```

## 20. ENUM('NEW,PAID'): the whole list in one pair of quotes
<a id="20-whole-list-in-one-pair-of-quotes"></a>

CREATE TABLE succeeded, so the typo goes unnoticed until the first INSERT. The column has a single allowed value, the 8-character string NEW,PAID.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1265 · ENUM('NEW,PAID'): the whole list in one pair of quotes
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, status ENUM('NEW,PAID'));

-- [2] Reproduce · run as lab_a · expect ERROR 1265
INSERT INTO orders VALUES (1, 'NEW');

-- [3] Check the cause · run as lab_a
SHOW COLUMNS FROM orders LIKE 'status';

-- [4] Fix · run as lab_a
ALTER TABLE orders MODIFY status ENUM('NEW', 'PAID');

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO orders VALUES (1, 'NEW');
```

Actual error output:

```
ERROR 1265 (01000): Data truncated for column 'status' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
```

## 21. Full date '2026-12-31' into a YEAR column
<a id="21-full-date-into-year"></a>

model_year is a YEAR column and accepts only a year. The month and day do not fit.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1265 · Full date '2026-12-31' into a YEAR column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE cars (id INT PRIMARY KEY, model_year YEAR);

-- [2] Reproduce · run as lab_a · expect ERROR 1265
INSERT INTO cars VALUES (1, '2026-12-31');

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE FROM information_schema.COLUMNS
WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'cars' AND COLUMN_NAME = 'model_year';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO cars VALUES (1, YEAR('2026-12-31'));
SELECT * FROM cars;
```

Actual error output:

```
ERROR 1265 (01000): Data truncated for column 'model_year' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+------------+
| id | model_year |
+----+------------+
|  1 |       2026 |
+----+------------+
1 row in set (0.00 sec)
```

## 22. A stored function returns a value outside its ENUM return type
<a id="22-function-returns-a-value-outside-its-enum"></a>

This is a plain SELECT with no table, and the "column" is stock_level(50). The function is declared RETURNS ENUM('LOW', 'HIGH'), but for 50 its CASE returns NORMAL.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1265 · A stored function returns a value outside its ENUM return type
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
USE lab_a;
CREATE FUNCTION stock_level(p_qty INT) RETURNS ENUM('LOW', 'HIGH') DETERMINISTIC
RETURN CASE WHEN p_qty < 10 THEN 'LOW' WHEN p_qty < 100 THEN 'NORMAL' ELSE 'HIGH' END;

-- [2] Reproduce · run as lab_a · expect ERROR 1265
SELECT stock_level(50);

-- [3] Check the cause · run as lab_a
SELECT ROUTINE_NAME, DTD_IDENTIFIER FROM information_schema.ROUTINES
WHERE ROUTINE_SCHEMA = DATABASE();

-- [4] Fix · run as root
USE lab_a;
DROP FUNCTION stock_level;
CREATE FUNCTION stock_level(p_qty INT) RETURNS VARCHAR(10) DETERMINISTIC
RETURN CASE WHEN p_qty < 10 THEN 'LOW' WHEN p_qty < 100 THEN 'NORMAL' ELSE 'HIGH' END;

-- [5] After the fix · run as lab_a · expect no error
SELECT stock_level(50);
```

Actual error output:

```
ERROR 1265 (01000): Data truncated for column 'stock_level(50)' at row 1
```

After the fix:

```
+-----------------+
| stock_level(50) |
+-----------------+
| NORMAL          |
+-----------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1265](https://errorfixlab.96ssg.com/en/mysql-1265/). Outputs are copied from the verification run, not written by hand.
