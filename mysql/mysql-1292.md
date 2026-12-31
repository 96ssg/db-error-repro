# MySQL ERROR 1292 (22007): Incorrect date value / Incorrect datetime value

The string you are storing into a DATE or DATETIME column is not a valid date for MySQL in strict mode.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-31

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1292/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1292/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1292/)

## Causes

1. [Date string in a different format (dd/mm/yyyy)](#1-date-format-dd-mm-yyyy)
2. [Empty string from CSV or a form into a DATETIME column](#2-empty-string-datetime)
3. [VARCHAR column compared with a number in UPDATE/DELETE (Truncated incorrect DOUBLE value)](#3-varchar-compared-to-number)
4. [0000-00-00 used for "no date"](#4-zero-date)
5. [Inserting a JavaScript toISOString() value ('…T10:00:00.000Z') as is](#5-js-iso-string-with-z)
6. [Comma-separated ID list passed as one string to IN (@ids)](#6-in-list-as-one-string)
7. [A day that does not exist, such as February 30](#7-invalid-calendar-date)
8. [Old 0000-00-00 rows break an unrelated ALTER TABLE](#8-legacy-zero-date-blocks-alter)
9. [ALTER TABLE changing a VARCHAR date column to DATE when some rows are not dates](#9-alter-varchar-to-date)
10. [Unix timestamp (seconds) inserted directly into DATETIME](#10-unix-epoch-integer)
11. [US-style date with AM/PM ('11/30/2026 02:30 PM')](#11-us-format-with-ampm)
12. [CAST to DECIMAL on a number with thousands separator ('1,200')](#12-cast-decimal-with-comma)
13. [Date after 2038-01-19 in a TIMESTAMP column](#13-timestamp-2038-limit)

## 1. Date string in a different format (dd/mm/yyyy)
<a id="1-date-format-dd-mm-yyyy"></a>

MySQL reads date strings as year-month-day. '30/11/2026' from Excel or a form is not understood.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1292 · Date string in a different format (dd/mm/yyyy)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, order_date DATE);

-- [2] Reproduce · run as lab_a · expect ERROR 1292
INSERT INTO orders VALUES (1, '30/11/2026');

-- [3] Check the cause · run as lab_a
SELECT STR_TO_DATE('30/11/2026', '%Y-%m-%d') AS as_ymd, STR_TO_DATE('30/11/2026', '%d/%m/%Y') AS as_dmy;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO orders VALUES (1, STR_TO_DATE('30/11/2026', '%d/%m/%Y'));
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1292 (22007): Incorrect date value: '30/11/2026' for column 'order_date' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+------------+
| id | order_date |
+----+------------+
|  1 | 2026-11-30 |
+----+------------+
1 row in set (0.00 sec)
```

## 2. Empty string from CSV or a form into a DATETIME column
<a id="2-empty-string-datetime"></a>

Row 2 in the staging table has last_login = ''. An empty string is not NULL and not a date, so the whole INSERT … SELECT fails at row 2 and row 1 is not inserted either.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1292 · Empty string from CSV or a form into a DATETIME column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, name VARCHAR(20), last_login DATETIME NULL);
CREATE TABLE members_csv (id INT, name VARCHAR(20), last_login VARCHAR(20));
INSERT INTO members_csv VALUES (1, 'Kim', '2026-11-29 09:10:00'), (2, 'Lee', '');

-- [2] Reproduce · run as lab_a · expect ERROR 1292
INSERT INTO members SELECT id, name, last_login FROM members_csv;

-- [3] Check the cause · run as lab_a
SELECT id, name, last_login, last_login = '' AS is_empty FROM members_csv;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO members SELECT id, name, NULLIF(last_login, '') FROM members_csv;
SELECT * FROM members;
```

Actual error output:

```
ERROR 1292 (22007): Incorrect datetime value: '' for column 'last_login' at row 2
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+------+---------------------+
| id | name | last_login          |
+----+------+---------------------+
|  1 | Kim  | 2026-11-29 09:10:00 |
|  2 | Lee  | NULL                |
+----+------+---------------------+
2 rows in set (0.00 sec)
```

## 3. VARCHAR column compared with a number in UPDATE/DELETE (Truncated incorrect DOUBLE value)
<a id="3-varchar-compared-to-number"></a>

order_no is VARCHAR, but the WHERE clause writes order_no = 1001 without quotes. MySQL then converts every order_no to a number, and 'A-1002' cannot be converted. In UPDATE and DELETE, strict mode turns that conversion warning into ERROR 1292, even though the bad row is not the one you wanted to change.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1292 · VARCHAR column compared with a number in UPDATE/DELETE (Truncated incorrect DOUBLE value)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, order_no VARCHAR(20), status VARCHAR(10));
INSERT INTO orders VALUES (1, '1001', 'NEW'), (2, 'A-1002', 'NEW'), (3, '1003', 'NEW');

-- [2] Reproduce · run as lab_a · expect ERROR 1292
UPDATE orders SET status = 'PAID' WHERE order_no = 1001;

-- [3] Check the cause · run as lab_a
SELECT id FROM orders WHERE order_no = 1001;
SHOW WARNINGS;
SELECT id, order_no, order_no REGEXP '^[0-9]+$' AS numeric_only FROM orders;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
UPDATE orders SET status = 'PAID' WHERE order_no = '1001';
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1292 (22007): Truncated incorrect DOUBLE value: 'A-1002'
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+----------+--------+
| id | order_no | status |
+----+----------+--------+
|  1 | 1001     | PAID   |
|  2 | A-1002   | NEW    |
|  3 | 1003     | NEW    |
+----+----------+--------+
3 rows in set (0.00 sec)
```

## 4. 0000-00-00 used for "no date"
<a id="4-zero-date"></a>

Old MySQL schemas often used '0000-00-00' for an empty end date. The session sql_mode contains NO_ZERO_DATE, so it is rejected.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1292 · 0000-00-00 used for "no date"
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE contracts (id INT PRIMARY KEY, end_date DATE NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1292
INSERT INTO contracts VALUES (1, '0000-00-00');

-- [3] Check the cause · run as lab_a
SELECT FIND_IN_SET('NO_ZERO_DATE', @@SESSION.sql_mode) > 0 AS no_zero_date,
       (SELECT is_nullable FROM information_schema.columns
         WHERE table_schema = DATABASE() AND table_name = 'contracts' AND column_name = 'end_date') AS end_date_nullable;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO contracts VALUES (1, NULL);
SELECT id, end_date, end_date IS NULL AS no_end FROM contracts;
```

Actual error output:

```
ERROR 1292 (22007): Incorrect date value: '0000-00-00' for column 'end_date' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+----------+--------+
| id | end_date | no_end |
+----+----------+--------+
|  1 | NULL     |      1 |
+----+----------+--------+
1 row in set (0.00 sec)
```

## 5. Inserting a JavaScript toISOString() value ('…T10:00:00.000Z') as is
<a id="5-js-iso-string-with-z"></a>

'2026-11-30T10:00:00.000Z' sent from new Date().toISOString() is rejected by the DATETIME column because of the trailing Z (UTC marker).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1292 · Inserting a JavaScript toISOString() value ('…T10:00:00.000Z') as is
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE events (id INT PRIMARY KEY, happened_at DATETIME);

-- [2] Reproduce · run as lab_a · expect ERROR 1292
INSERT INTO events VALUES (1, '2026-11-30T10:00:00.000Z');

-- [3] Check the cause · run as lab_a
SELECT CAST('2026-11-30T10:00:00.000' AS DATETIME) AS without_z, @@session.time_zone AS tz;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO events VALUES (1, REPLACE('2026-11-30T10:00:00.000Z', 'Z', '+00:00'));
SELECT * FROM events;
```

Actual error output:

```
ERROR 1292 (22007): Incorrect datetime value: '2026-11-30T10:00:00.000Z' for column 'happened_at' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+---------------------+
| id | happened_at         |
+----+---------------------+
|  1 | 2026-11-30 10:00:00 |
+----+---------------------+
1 row in set (0.00 sec)
```

## 6. Comma-separated ID list passed as one string to IN (@ids)
<a id="6-in-list-as-one-string"></a>

@ids holds '2,3'. IN (@ids) does not split it; it is one string compared with the INT id, so MySQL tries to read '2,3' as a number and the UPDATE stops with Truncated incorrect DOUBLE value: '2,3'. This happens when an app or procedure builds the list as one parameter.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1292 · Comma-separated ID list passed as one string to IN (@ids)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE tickets (id INT PRIMARY KEY, status VARCHAR(10));
INSERT INTO tickets VALUES (1, 'OPEN'), (2, 'OPEN'), (3, 'OPEN'), (4, 'OPEN');

-- [2] Reproduce · run as lab_a · expect ERROR 1292
SET @ids = '2,3';
UPDATE tickets SET status = 'CLOSED' WHERE id IN (@ids);

-- [3] Check the cause · run as lab_a
SET @ids = '2,3';
SELECT @ids AS one_string, CAST(@ids AS UNSIGNED) AS read_as;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET @ids = '2,3';
UPDATE tickets SET status = 'CLOSED' WHERE FIND_IN_SET(id, @ids);
SELECT * FROM tickets;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1292 (22007): Truncated incorrect DOUBLE value: '2,3'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 2 rows affected (0.00 sec)
Rows matched: 2  Changed: 2  Warnings: 0

+----+--------+
| id | status |
+----+--------+
|  1 | OPEN   |
|  2 | CLOSED |
|  3 | CLOSED |
|  4 | OPEN   |
+----+--------+
4 rows in set (0.00 sec)
```

## 7. A day that does not exist, such as February 30
<a id="7-invalid-calendar-date"></a>

'2026-02-30' has the right format but is not a real date. Month-end dates built by string concatenation often end up like this.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1292 · A day that does not exist, such as February 30
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE closings (id INT PRIMARY KEY, close_date DATE);

-- [2] Reproduce · run as lab_a · expect ERROR 1292
INSERT INTO closings VALUES (1, '2026-02-30');

-- [3] Check the cause · run as lab_a
SELECT DAY(LAST_DAY('2026-02-01')) AS feb_days;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO closings VALUES (1, LAST_DAY('2026-02-01'));
SELECT * FROM closings;
```

Actual error output:

```
ERROR 1292 (22007): Incorrect date value: '2026-02-30' for column 'close_date' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+------------+
| id | close_date |
+----+------------+
|  1 | 2026-02-28 |
+----+------------+
1 row in set (0.00 sec)
```

## 8. Old 0000-00-00 rows break an unrelated ALTER TABLE
<a id="8-legacy-zero-date-blocks-alter"></a>

The rows were inserted earlier with an empty sql_mode (as on old servers), so contracts already holds '0000-00-00'. Now ALTER TABLE contracts MODIFY id BIGINT — a change to a different column — copies the table, re-checks every row under the current mode, and fails on end_date.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1292 · Old 0000-00-00 rows break an unrelated ALTER TABLE
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SET SESSION sql_mode = '';
CREATE TABLE contracts (id INT PRIMARY KEY, end_date DATE NOT NULL);
INSERT INTO contracts VALUES (1, '0000-00-00'), (2, '2026-12-31');

-- [2] Reproduce · run as lab_a · expect ERROR 1292
ALTER TABLE contracts MODIFY id BIGINT;

-- [3] Check the cause · run as lab_a
SELECT @@SESSION.sql_mode LIKE '%NO_ZERO_DATE%' AS no_zero_date;
SELECT id, end_date FROM contracts WHERE end_date = 0;

-- [4] Fix · run as lab_a
ALTER TABLE contracts MODIFY end_date DATE NULL;
UPDATE contracts SET end_date = NULL WHERE end_date = 0;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE contracts MODIFY id BIGINT;
SELECT * FROM contracts;
```

Actual error output:

```
ERROR 1292 (22007): Incorrect date value: '0000-00-00' for column 'end_date' at row 1
```

After the fix:

```
Query OK, 2 rows affected (0.04 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+------------+
| id | end_date   |
+----+------------+
|  1 | NULL       |
|  2 | 2026-12-31 |
+----+------------+
2 rows in set (0.00 sec)
```

## 9. ALTER TABLE changing a VARCHAR date column to DATE when some rows are not dates
<a id="9-alter-varchar-to-date"></a>

ship_date was imported as VARCHAR. Changing it with ALTER TABLE … MODIFY ship_date DATE converts every row, and row 3 holds 'N/A', so the whole ALTER fails with at row 3. The table is left unchanged.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1292 · ALTER TABLE changing a VARCHAR date column to DATE when some rows are not dates
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE imports (id INT PRIMARY KEY, ship_date VARCHAR(20));
INSERT INTO imports VALUES (1, '2026-11-01'), (2, '2026-11-15'), (3, 'N/A');

-- [2] Reproduce · run as lab_a · expect ERROR 1292
ALTER TABLE imports MODIFY ship_date DATE;

-- [3] Check the cause · run as lab_a
SELECT id, ship_date FROM imports WHERE ship_date NOT REGEXP '^[0-9]{4}-[0-9]{2}-[0-9]{2}$';

-- [4] Fix · run as lab_a
UPDATE imports SET ship_date = NULL WHERE ship_date NOT REGEXP '^[0-9]{4}-[0-9]{2}-[0-9]{2}$';

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE imports MODIFY ship_date DATE;
SELECT * FROM imports;
```

Actual error output:

```
ERROR 1292 (22007): Incorrect date value: 'N/A' for column 'ship_date' at row 3
```

After the fix:

```
Query OK, 3 rows affected (0.03 sec)
Records: 3  Duplicates: 0  Warnings: 0

+----+------------+
| id | ship_date  |
+----+------------+
|  1 | 2026-11-01 |
|  2 | 2026-11-15 |
|  3 | NULL       |
+----+------------+
3 rows in set (0.01 sec)
```

## 10. Unix timestamp (seconds) inserted directly into DATETIME
<a id="10-unix-epoch-integer"></a>

The app sent 1796032800 (seconds since 1970) into the DATETIME column logged_at. MySQL does not treat that number as epoch seconds, so it reports Incorrect datetime value: '1796032800'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1292 · Unix timestamp (seconds) inserted directly into DATETIME
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE logins (id INT PRIMARY KEY, logged_at DATETIME);

-- [2] Reproduce · run as lab_a · expect ERROR 1292
INSERT INTO logins VALUES (1, 1796032800);

-- [3] Check the cause · run as lab_a
SELECT FROM_UNIXTIME(1796032800) AS converted, @@session.time_zone AS tz;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO logins VALUES (1, FROM_UNIXTIME(1796032800));
SELECT * FROM logins;
```

Actual error output:

```
ERROR 1292 (22007): Incorrect datetime value: '1796032800' for column 'logged_at' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+---------------------+
| id | logged_at           |
+----+---------------------+
|  1 | 2026-11-30 10:00:00 |
+----+---------------------+
1 row in set (0.00 sec)
```

## 11. US-style date with AM/PM ('11/30/2026 02:30 PM')
<a id="11-us-format-with-ampm"></a>

Values from a US-locale form or CSV look like '11/30/2026 02:30 PM': month first and a 12-hour clock. MySQL cannot read that as a DATETIME.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1292 · US-style date with AM/PM ('11/30/2026 02:30 PM')
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE bookings (id INT PRIMARY KEY, start_at DATETIME);

-- [2] Reproduce · run as lab_a · expect ERROR 1292
INSERT INTO bookings VALUES (1, '11/30/2026 02:30 PM');

-- [3] Check the cause · run as lab_a
SELECT STR_TO_DATE('11/30/2026 02:30 PM', '%m/%d/%Y %h:%i %p') AS as_us_ampm;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO bookings VALUES (1, STR_TO_DATE('11/30/2026 02:30 PM', '%m/%d/%Y %h:%i %p'));
SELECT * FROM bookings;
```

Actual error output:

```
ERROR 1292 (22007): Incorrect datetime value: '11/30/2026 02:30 PM' for column 'start_at' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+---------------------+
| id | start_at            |
+----+---------------------+
|  1 | 2026-11-30 14:30:00 |
+----+---------------------+
1 row in set (0.00 sec)
```

## 12. CAST to DECIMAL on a number with thousands separator ('1,200')
<a id="12-cast-decimal-with-comma"></a>

price_text holds '1,200'. CAST(price_text AS DECIMAL(10,2)) cannot read the comma, and inside INSERT … SELECT strict mode makes it Truncated incorrect DECIMAL value: '1,200'. No rows are inserted, not even 900.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1292 · CAST to DECIMAL on a number with thousands separator ('1,200')
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE raw_prices (id INT, price_text VARCHAR(20));
INSERT INTO raw_prices VALUES (1, '900'), (2, '1,200');
CREATE TABLE prices (id INT, price DECIMAL(10,2));

-- [2] Reproduce · run as lab_a · expect ERROR 1292
INSERT INTO prices SELECT id, CAST(price_text AS DECIMAL(10,2)) FROM raw_prices;

-- [3] Check the cause · run as lab_a
SELECT id, price_text, price_text REGEXP '^[0-9]+(\\.[0-9]+)?$' AS is_number FROM raw_prices;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO prices SELECT id, CAST(REPLACE(price_text, ',', '') AS DECIMAL(10,2)) FROM raw_prices;
SELECT * FROM prices;
```

Actual error output:

```
ERROR 1292 (22007): Truncated incorrect DECIMAL value: '1,200'
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+------+---------+
| id   | price   |
+------+---------+
|    1 |  900.00 |
|    2 | 1200.00 |
+------+---------+
2 rows in set (0.00 sec)
```

## 13. Date after 2038-01-19 in a TIMESTAMP column
<a id="13-timestamp-2038-limit"></a>

expires_at is TIMESTAMP. A TIMESTAMP is stored as Unix seconds, and '2038-01-20 00:00:00' is past its upper limit, so a valid date is still rejected. Long expiry dates or "9999 means forever" values hit this.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1292 · Date after 2038-01-19 in a TIMESTAMP column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE subscriptions (id INT PRIMARY KEY, expires_at TIMESTAMP NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1292
INSERT INTO subscriptions VALUES (1, '2038-01-20 00:00:00');

-- [3] Check the cause · run as lab_a
SELECT data_type FROM information_schema.columns
 WHERE table_schema = DATABASE() AND table_name = 'subscriptions' AND column_name = 'expires_at';
SELECT UNIX_TIMESTAMP('2038-01-19 03:14:07') AS last_ok, UNIX_TIMESTAMP('2038-01-20 00:00:00') AS wanted;

-- [4] Fix · run as lab_a
ALTER TABLE subscriptions MODIFY expires_at DATETIME NULL;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO subscriptions VALUES (1, '2038-01-20 00:00:00');
SELECT * FROM subscriptions;
```

Actual error output:

```
ERROR 1292 (22007): Incorrect datetime value: '2038-01-20 00:00:00' for column 'expires_at' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+---------------------+
| id | expires_at          |
+----+---------------------+
|  1 | 2038-01-20 00:00:00 |
+----+---------------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1292](https://errorfixlab.96ssg.com/en/mysql-1292/). Outputs are copied from the verification run, not written by hand.
