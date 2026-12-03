# MySQL ERROR 1292 (22007): Incorrect date value / Incorrect datetime value

The string you are storing into a DATE or DATETIME column is not a valid date for MySQL in strict mode.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1292/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1292/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1292/)

## Causes

1. [Date string in a different format (dd/mm/yyyy)](#1-date-format-dd-mm-yyyy)
2. [Empty string from CSV or a form into a DATETIME column](#2-empty-string-datetime)
3. [0000-00-00 used for "no date"](#3-zero-date)
4. [A day that does not exist, such as February 30](#4-invalid-calendar-date)
5. [Inserting a JavaScript toISOString() value ('…T10:00:00.000Z') as is](#5-js-iso-string-with-z)

## 1. Date string in a different format (dd/mm/yyyy)
<a id="1-date-format-dd-mm-yyyy"></a>

MySQL reads date strings as year-month-day. '30/11/2026' from Excel or a form is not understood.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1292 · Date string in a different format (dd/mm/yyyy)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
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
Query OK, 1 row affected (0.01 sec)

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
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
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
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+------+---------------------+
| id | name | last_login          |
+----+------+---------------------+
|  1 | Kim  | 2026-11-29 09:10:00 |
|  2 | Lee  | NULL                |
+----+------+---------------------+
2 rows in set (0.00 sec)
```

## 3. 0000-00-00 used for "no date"
<a id="3-zero-date"></a>

Old MySQL schemas often used '0000-00-00' for an empty end date. The session sql_mode contains NO_ZERO_DATE, so it is rejected.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1292 · 0000-00-00 used for "no date"
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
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
Query OK, 1 row affected (0.00 sec)

+----+----------+--------+
| id | end_date | no_end |
+----+----------+--------+
|  1 | NULL     |      1 |
+----+----------+--------+
1 row in set (0.00 sec)
```

## 4. A day that does not exist, such as February 30
<a id="4-invalid-calendar-date"></a>

'2026-02-30' has the right format but is not a real date. Month-end dates built by string concatenation often end up like this.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1292 · A day that does not exist, such as February 30
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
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

## 5. Inserting a JavaScript toISOString() value ('…T10:00:00.000Z') as is
<a id="5-js-iso-string-with-z"></a>

'2026-11-30T10:00:00.000Z' sent from new Date().toISOString() is rejected by the DATETIME column because of the trailing Z (UTC marker).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1292 · Inserting a JavaScript toISOString() value ('…T10:00:00.000Z') as is
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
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

---
Source: [ErrorFixLab — 1292](https://errorfixlab.96ssg.com/en/mysql-1292/). Outputs are copied from the verification run, not written by hand.
