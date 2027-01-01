# MySQL ERROR 1067 (42000): Invalid default value

A column's DEFAULT is not a value that column can hold. The message names the first such column.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2027-01-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1067/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1067/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1067/)

## Causes

1. [DATETIME DEFAULT '0000-00-00 00:00:00' in a new table](#1-zero-date-default)
2. [Adding another column to an old table that has a zero-date default](#2-old-table-blocks-unrelated-alter)
3. [Loading an old dump whose rows also contain zero dates](#3-dump-restore-zero-date)
4. [CREATE TABLE ... LIKE copies a bad default](#4-create-table-like-old-table)
5. [Two TIMESTAMP NOT NULL columns with no default (old servers and settings)](#5-second-timestamp-column)
6. [DATE column with DEFAULT CURRENT_TIMESTAMP](#6-date-default-current-timestamp)
7. [DATETIME(6) with CURRENT_TIMESTAMP that has no (6)](#7-datetime-precision-mismatch)
8. ['CURRENT_TIMESTAMP' written in quotes](#8-quoted-current-timestamp)
9. [DEFAULT 'NULL' on a date column](#9-quoted-null-default)
10. [NOT NULL and DEFAULT NULL on the same column](#10-not-null-default-null)
11. [AUTO_INCREMENT column that also has a DEFAULT](#11-auto-increment-with-default)
12. [DEFAULT '' on a number column](#12-empty-string-for-number)
13. [BOOLEAN DEFAULT 'true' in quotes](#13-boolean-quoted-true)
14. [ENUM default that is not in the list](#14-enum-default-not-in-list)
15. [VARCHAR default longer than the column](#15-default-too-long-or-wrong-type)
16. [Default outside the range of the type](#16-enlarge-default-only-type-stays)
17. [DECIMAL(3,2) cannot hold 10.00](#17-decimal-too-few-digits)
18. [TIMESTAMP default before 1970](#18-timestamp-out-of-range)
19. [TIMESTAMP with a "no end date" default of 9999-12-31](#19-timestamp-9999-end-date)
20. ['1970-01-01 00:00:01' fails in a +09:00 session](#20-epoch-in-other-time-zone)
21. [Date written as 31/12/2027](#21-day-first-date-format)
22. [Non-Latin default text on a latin1 table](#22-latin1-column-korean-default)
23. [BIT(1) DEFAULT '1'](#23-bit-default-as-string)

## 1. DATETIME DEFAULT '0000-00-00 00:00:00' in a new table
<a id="1-zero-date-default"></a>

The default sql_mode of 8.4 refuses a zero date, even as a default nobody has used yet. With DEFAULT CURRENT_TIMESTAMP the table was created, and a row inserted without created_at got the current time.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1067 · DATETIME DEFAULT '0000-00-00 00:00:00' in a new table
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1067
CREATE TABLE orders (id INT PRIMARY KEY, created_at DATETIME NOT NULL DEFAULT '0000-00-00 00:00:00');

-- [2] Check the cause · run as lab_a
SELECT @@sql_mode\G

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE orders (id INT PRIMARY KEY, created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP);
INSERT INTO orders (id) VALUES (1);
SELECT id, created_at IS NOT NULL AS has_created_at FROM orders;
```

Actual error output:

```
ERROR 1067 (42000): Invalid default value for 'created_at'
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

Query OK, 1 row affected (0.00 sec)

+----+----------------+
| id | has_created_at |
+----+----------------+
|  1 |              1 |
+----+----------------+
1 row in set (0.00 sec)
```

## 2. Adding another column to an old table that has a zero-date default
<a id="2-old-table-blocks-unrelated-alter"></a>

The ALTER only adds views, yet the message names created_at. MySQL checks the defaults already in the table again, and posts was created when zero dates were allowed. Repair that default first; the same ADD COLUMN then works.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1067 · Adding another column to an old table that has a zero-date default
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SET SESSION sql_mode = '';
CREATE TABLE posts (id INT PRIMARY KEY, title VARCHAR(50), created_at DATETIME NOT NULL DEFAULT '0000-00-00 00:00:00');
INSERT INTO posts (id, title) VALUES (1, 'hello'), (2, 'world');

-- [2] Reproduce · run as lab_a · expect ERROR 1067
ALTER TABLE posts ADD COLUMN views INT NOT NULL DEFAULT 0;

-- [3] Check the cause · run as lab_a
SELECT column_name, column_type, column_default FROM information_schema.columns WHERE table_schema = 'lab_a' AND column_default LIKE '0000-00-00%';

-- [4] Fix · run as lab_a
ALTER TABLE posts MODIFY created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE posts ADD COLUMN views INT NOT NULL DEFAULT 0;
INSERT INTO posts (id, title) VALUES (3, 'new');
SELECT id, title, CAST(created_at AS CHAR) LIKE '0000%' AS zero_date, views FROM posts;
```

Actual error output:

```
ERROR 1067 (42000): Invalid default value for 'created_at'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0

Query OK, 1 row affected (0.00 sec)

+----+-------+-----------+-------+
| id | title | zero_date | views |
+----+-------+-----------+-------+
|  1 | hello |         1 |     0 |
|  2 | world |         1 |     0 |
|  3 | new   |         0 |     0 |
+----+-------+-----------+-------+
3 rows in set (0.00 sec)
```

## 3. Loading an old dump whose rows also contain zero dates
<a id="3-dump-restore-zero-date"></a>

Here the zero date is in the default and in Kim's row, so editing the CREATE TABLE is not enough. Drop the two zero-date modes for this session only, load the data, then turn the zero dates into NULL before going back to normal.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1067 · Loading an old dump whose rows also contain zero dates
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1067
CREATE TABLE members (id INT NOT NULL, name VARCHAR(50), last_login DATETIME NOT NULL DEFAULT '0000-00-00 00:00:00', PRIMARY KEY (id));
INSERT INTO members VALUES (1, 'Kim', '0000-00-00 00:00:00'), (2, 'Lee', '2015-03-02 10:00:00');

-- [2] Check the cause · run as lab_a
SELECT @@SESSION.sql_mode LIKE '%NO_ZERO_DATE%' AS no_zero_date, @@SESSION.sql_mode LIKE '%STRICT_TRANS_TABLES%' AS strict_mode;

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
SET SESSION sql_mode = REPLACE(REPLACE(@@SESSION.sql_mode, 'NO_ZERO_IN_DATE,', ''), 'NO_ZERO_DATE,', '');
CREATE TABLE members (id INT NOT NULL, name VARCHAR(50), last_login DATETIME NOT NULL DEFAULT '0000-00-00 00:00:00', PRIMARY KEY (id));
INSERT INTO members VALUES (1, 'Kim', '0000-00-00 00:00:00'), (2, 'Lee', '2015-03-02 10:00:00');
ALTER TABLE members MODIFY last_login DATETIME NULL DEFAULT NULL;
UPDATE members SET last_login = NULL WHERE last_login = '0000-00-00 00:00:00';
SELECT * FROM members;
```

Actual error output:

```
ERROR 1067 (42000): Invalid default value for 'last_login'
ERROR 1146 (42S02): Table 'lab_a.members' doesn't exist
```

After the fix:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

Query OK, 0 rows affected (0.02 sec)

Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

Query OK, 0 rows affected (0.04 sec)
Records: 0  Duplicates: 0  Warnings: 0

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+------+---------------------+
| id | name | last_login          |
+----+------+---------------------+
|  1 | Kim  | NULL                |
|  2 | Lee  | 2015-03-02 10:00:00 |
+----+------+---------------------+
2 rows in set (0.00 sec)
```

## 4. CREATE TABLE ... LIKE copies a bad default
<a id="4-create-table-like-old-table"></a>

The statement contains no DEFAULT at all. It copies the one in orders, and paid_on there is 0000-00-00. An unpaid order has no payment date, so the source column was changed to NULL. The copy then worked and its first row shows NULL.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1067 · CREATE TABLE ... LIKE copies a bad default
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SET SESSION sql_mode = '';
CREATE TABLE orders (id INT PRIMARY KEY, paid_on DATE NOT NULL DEFAULT '0000-00-00');

-- [2] Reproduce · run as lab_a · expect ERROR 1067
CREATE TABLE orders_2027 LIKE orders;

-- [3] Check the cause · run as lab_a
SELECT column_name, column_default, is_nullable FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'orders' ORDER BY ordinal_position;

-- [4] Fix · run as lab_a
ALTER TABLE orders MODIFY paid_on DATE NULL DEFAULT NULL;

-- [5] After the fix · run as lab_a · expect no error
CREATE TABLE orders_2027 LIKE orders;
INSERT INTO orders_2027 (id) VALUES (1);
SELECT * FROM orders_2027;
```

Actual error output:

```
ERROR 1067 (42000): Invalid default value for 'paid_on'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

Query OK, 1 row affected (0.00 sec)

+----+---------+
| id | paid_on |
+----+---------+
|  1 | NULL    |
+----+---------+
1 row in set (0.00 sec)
```

## 5. Two TIMESTAMP NOT NULL columns with no default (old servers and settings)
<a id="5-second-timestamp-column"></a>

Neither column has a DEFAULT, but with explicit_defaults_for_timestamp off MySQL adds one. The first TIMESTAMP gets CURRENT_TIMESTAMP; the next gets a zero date, which is refused. That is why the error names updated_at and not created_at. Write both defaults yourself.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1067 · Two TIMESTAMP NOT NULL columns with no default (old servers and settings)
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
GRANT SESSION_VARIABLES_ADMIN ON *.* TO lab_a;

-- [2] Reproduce · run as lab_a · expect ERROR 1067
SET SESSION explicit_defaults_for_timestamp = OFF;
CREATE TABLE tickets (id INT PRIMARY KEY, created_at TIMESTAMP NOT NULL, updated_at TIMESTAMP NOT NULL);

-- [3] Check the cause · run as lab_a
SET SESSION explicit_defaults_for_timestamp = OFF;
CREATE TABLE one_ts (created_at TIMESTAMP NOT NULL);
SHOW CREATE TABLE one_ts\G
DROP TABLE one_ts;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET SESSION explicit_defaults_for_timestamp = OFF;
CREATE TABLE tickets (id INT PRIMARY KEY, created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP, updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP);
INSERT INTO tickets (id) VALUES (1);
SELECT id, created_at = updated_at AS same_time FROM tickets;
```

Actual error output:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

ERROR 1067 (42000): Invalid default value for 'updated_at'
```

After the fix:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

Query OK, 0 rows affected (0.02 sec)

Query OK, 1 row affected (0.00 sec)

+----+-----------+
| id | same_time |
+----+-----------+
|  1 |         1 |
+----+-----------+
1 row in set (0.00 sec)
```

## 6. DATE column with DEFAULT CURRENT_TIMESTAMP
<a id="6-date-default-current-timestamp"></a>

CURRENT_TIMESTAMP as a plain default only works on DATETIME and TIMESTAMP. For a DATE column use an expression in parentheses: DEFAULT (CURRENT_DATE). The new row got today's date.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1067 · DATE column with DEFAULT CURRENT_TIMESTAMP
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1067
CREATE TABLE attendance (id INT PRIMARY KEY, work_date DATE NOT NULL DEFAULT CURRENT_TIMESTAMP);

-- [2] Fix · run as lab_a
CREATE TABLE attendance (id INT PRIMARY KEY, work_date DATE NOT NULL DEFAULT (CURRENT_DATE));

-- [3] After the fix · run as lab_a · expect no error
INSERT INTO attendance (id) VALUES (1);
SELECT id, work_date = CURRENT_DATE AS is_today FROM attendance;
```

Actual error output:

```
ERROR 1067 (42000): Invalid default value for 'work_date'
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+----------+
| id | is_today |
+----+----------+
|  1 |        1 |
+----+----------+
1 row in set (0.00 sec)
```

## 7. DATETIME(6) with CURRENT_TIMESTAMP that has no (6)
<a id="7-datetime-precision-mismatch"></a>

The number of fractional digits has to match on both sides. DATETIME(6) needs CURRENT_TIMESTAMP(6). The reverse, a plain DATETIME with CURRENT_TIMESTAMP(6), failed with 1067 as well.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1067 · DATETIME(6) with CURRENT_TIMESTAMP that has no (6)
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1067
CREATE TABLE events (id INT PRIMARY KEY, created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP);

-- [2] Fix · run as lab_a
CREATE TABLE events (id INT PRIMARY KEY, created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6));

-- [3] After the fix · run as lab_a · expect no error
INSERT INTO events (id) VALUES (1);
SELECT column_type, column_default FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'events' AND column_name = 'created_at';
```

Actual error output:

```
ERROR 1067 (42000): Invalid default value for 'created_at'
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+-------------+----------------------+
| COLUMN_TYPE | COLUMN_DEFAULT       |
+-------------+----------------------+
| datetime(6) | CURRENT_TIMESTAMP(6) |
+-------------+----------------------+
1 row in set (0.00 sec)
```

## 8. 'CURRENT_TIMESTAMP' written in quotes
<a id="8-quoted-current-timestamp"></a>

In quotes it is a 17-character string, and MySQL tries to read that string as a date. Remove the quotes. DEFAULT NOW() without quotes is accepted too.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1067 · 'CURRENT_TIMESTAMP' written in quotes
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1067
CREATE TABLE comments (id INT PRIMARY KEY, created_at DATETIME NOT NULL DEFAULT 'CURRENT_TIMESTAMP');

-- [2] Fix · run as lab_a
CREATE TABLE comments (id INT PRIMARY KEY, created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP);

-- [3] After the fix · run as lab_a · expect no error
INSERT INTO comments (id) VALUES (1);
SELECT id, created_at > NOW() - INTERVAL 1 MINUTE AS just_now FROM comments;
```

Actual error output:

```
ERROR 1067 (42000): Invalid default value for 'created_at'
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+----------+
| id | just_now |
+----+----------+
|  1 |        1 |
+----+----------+
1 row in set (0.00 sec)
```

## 9. DEFAULT 'NULL' on a date column
<a id="9-quoted-null-default"></a>

'NULL' is a four-letter word, not an empty value. On this DATE column it fails; write DEFAULT NULL without quotes.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1067 · DEFAULT 'NULL' on a date column
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1067
CREATE TABLE contracts (id INT PRIMARY KEY, end_date DATE DEFAULT 'NULL');

-- [2] Fix · run as lab_a
CREATE TABLE contracts (id INT PRIMARY KEY, end_date DATE DEFAULT NULL);

-- [3] After the fix · run as lab_a · expect no error
INSERT INTO contracts (id) VALUES (1);
SELECT * FROM contracts;
```

Actual error output:

```
ERROR 1067 (42000): Invalid default value for 'end_date'
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+----------+
| id | end_date |
+----+----------+
|  1 | NULL     |
+----+----------+
1 row in set (0.00 sec)
```

## 10. NOT NULL and DEFAULT NULL on the same column
<a id="10-not-null-default-null"></a>

The two contradict each other: NULL is the default, and NULL is forbidden. Decide which one you meant. With NOT NULL DEFAULT 0, Kim's existing row and the new one both got 0 points.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1067 · NOT NULL and DEFAULT NULL on the same column
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, name VARCHAR(50));
INSERT INTO users VALUES (1, 'Kim');

-- [2] Reproduce · run as lab_a · expect ERROR 1067
ALTER TABLE users ADD COLUMN point INT NOT NULL DEFAULT NULL;

-- [3] Fix · run as lab_a
ALTER TABLE users ADD COLUMN point INT NOT NULL DEFAULT 0;

-- [4] After the fix · run as lab_a · expect no error
INSERT INTO users (id, name) VALUES (2, 'Lee');
SELECT * FROM users;
```

Actual error output:

```
ERROR 1067 (42000): Invalid default value for 'point'
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+------+-------+
| id | name | point |
+----+------+-------+
|  1 | Kim  |     0 |
|  2 | Lee  |     0 |
+----+------+-------+
2 rows in set (0.00 sec)
```

## 11. AUTO_INCREMENT column that also has a DEFAULT
<a id="11-auto-increment-with-default"></a>

The counter supplies the value, so a default has no job here and MySQL rejects it. Remove DEFAULT 0. The two invoices were numbered 1 and 2.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1067 · AUTO_INCREMENT column that also has a DEFAULT
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1067
CREATE TABLE invoices (id INT NOT NULL DEFAULT 0 AUTO_INCREMENT, amount INT, PRIMARY KEY (id));

-- [2] Fix · run as lab_a
CREATE TABLE invoices (id INT NOT NULL AUTO_INCREMENT, amount INT, PRIMARY KEY (id));

-- [3] After the fix · run as lab_a · expect no error
INSERT INTO invoices (amount) VALUES (100), (200);
SELECT * FROM invoices;
```

Actual error output:

```
ERROR 1067 (42000): Invalid default value for 'id'
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+--------+
| id | amount |
+----+--------+
|  1 |    100 |
|  2 |    200 |
+----+--------+
2 rows in set (0.00 sec)
```

## 12. DEFAULT '' on a number column
<a id="12-empty-string-for-number"></a>

An empty string is not a number, and for a default MySQL does not turn it into 0. Use DEFAULT 0, or allow NULL if "unknown" is different from zero in your data.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1067 · DEFAULT '' on a number column
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, name VARCHAR(50));
INSERT INTO products VALUES (1, 'pen');

-- [2] Reproduce · run as lab_a · expect ERROR 1067
ALTER TABLE products ADD COLUMN stock INT NOT NULL DEFAULT '';

-- [3] Fix · run as lab_a
ALTER TABLE products ADD COLUMN stock INT NOT NULL DEFAULT 0;

-- [4] After the fix · run as lab_a · expect no error
SELECT * FROM products;
```

Actual error output:

```
ERROR 1067 (42000): Invalid default value for 'stock'
```

After the fix:

```
+----+------+-------+
| id | name | stock |
+----+------+-------+
|  1 | pen  |     0 |
+----+------+-------+
1 row in set (0.00 sec)
```

## 13. BOOLEAN DEFAULT 'true' in quotes
<a id="13-boolean-quoted-true"></a>

BOOLEAN is stored as tinyint(1), as SHOW COLUMNS shows, and the string 'true' is not a number. Without quotes TRUE is simply 1, so DEFAULT TRUE works.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1067 · BOOLEAN DEFAULT 'true' in quotes
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1067
CREATE TABLE features (name VARCHAR(30) PRIMARY KEY, enabled BOOLEAN NOT NULL DEFAULT 'true');

-- [2] Fix · run as lab_a
CREATE TABLE features (name VARCHAR(30) PRIMARY KEY, enabled BOOLEAN NOT NULL DEFAULT TRUE);

-- [3] After the fix · run as lab_a · expect no error
INSERT INTO features (name) VALUES ('dark_mode');
SELECT * FROM features;
SHOW COLUMNS FROM features LIKE 'enabled';
```

Actual error output:

```
ERROR 1067 (42000): Invalid default value for 'enabled'
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+-----------+---------+
| name      | enabled |
+-----------+---------+
| dark_mode |       1 |
+-----------+---------+
1 row in set (0.00 sec)

+---------+------------+------+-----+---------+-------+
| Field   | Type       | Null | Key | Default | Extra |
+---------+------------+------+-----+---------+-------+
| enabled | tinyint(1) | NO   |     | 1       |       |
+---------+------------+------+-----+---------+-------+
1 row in set (0.00 sec)
```

## 14. ENUM default that is not in the list
<a id="14-enum-default-not-in-list"></a>

The new status exists in the application but not in the column. A default has to be one of the ENUM values, so add 'pending' to the list and set the default in the same MODIFY.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1067 · ENUM default that is not in the list
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE deliveries (id INT PRIMARY KEY, status ENUM('ready', 'shipped', 'done') NOT NULL DEFAULT 'ready');
INSERT INTO deliveries VALUES (1, 'ready'), (2, 'done');

-- [2] Reproduce · run as lab_a · expect ERROR 1067
ALTER TABLE deliveries ALTER status SET DEFAULT 'pending';

-- [3] Check the cause · run as lab_a
SELECT column_type, column_default FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'deliveries' AND column_name = 'status';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE deliveries MODIFY status ENUM('ready', 'shipped', 'done', 'pending') NOT NULL DEFAULT 'pending';
INSERT INTO deliveries (id) VALUES (3);
SELECT * FROM deliveries;
```

Actual error output:

```
ERROR 1067 (42000): Invalid default value for 'status'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0

Query OK, 1 row affected (0.00 sec)

+----+---------+
| id | status  |
+----+---------+
|  1 | ready   |
|  2 | done    |
|  3 | pending |
+----+---------+
3 rows in set (0.00 sec)
```

## 15. VARCHAR default longer than the column
<a id="15-default-too-long-or-wrong-type"></a>

'active' has 6 letters and the column takes 5. The same statement has a second mistake, stock INT DEFAULT 'none', which the error does not mention. MySQL stops at the first bad column, so check the other defaults before running it again.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1067 · VARCHAR default longer than the column
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1067
CREATE TABLE products (id INT PRIMARY KEY, status VARCHAR(5) DEFAULT 'active', stock INT DEFAULT 'none');

-- [2] Check · run as lab_a
SELECT CHAR_LENGTH('active') AS status_len;

-- [3] After the fix · run as lab_a · expect no error
CREATE TABLE products (id INT PRIMARY KEY, status VARCHAR(10) DEFAULT 'active', stock INT DEFAULT 0);
INSERT INTO products (id) VALUES (1);
SELECT * FROM products;
```

Actual error output:

```
ERROR 1067 (42000): Invalid default value for 'status'
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

Query OK, 1 row affected (0.00 sec)

+----+--------+-------+
| id | status | stock |
+----+--------+-------+
|  1 | active |     0 |
+----+--------+-------+
1 row in set (0.00 sec)
```

## 16. Default outside the range of the type
<a id="16-enlarge-default-only-type-stays"></a>

TINYINT stops at 127, so 200 cannot be its default. ALTER ... SET DEFAULT changes nothing but the default. Use MODIFY to widen the type and set the default together.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1067 · Default outside the range of the type
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE settings (id INT PRIMARY KEY, max_users TINYINT NOT NULL DEFAULT 100);
INSERT INTO settings (id) VALUES (1);

-- [2] Reproduce · run as lab_a · expect ERROR 1067
ALTER TABLE settings ALTER max_users SET DEFAULT 200;

-- [3] Check the cause · run as lab_a
SELECT column_type, column_default FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'settings' AND column_name = 'max_users';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE settings MODIFY max_users SMALLINT NOT NULL DEFAULT 200;
INSERT INTO settings (id) VALUES (2);
SELECT * FROM settings;
```

Actual error output:

```
ERROR 1067 (42000): Invalid default value for 'max_users'
```

After the fix:

```
Query OK, 1 row affected (0.04 sec)
Records: 1  Duplicates: 0  Warnings: 0

Query OK, 1 row affected (0.00 sec)

+----+-----------+
| id | max_users |
+----+-----------+
|  1 |       100 |
|  2 |       200 |
+----+-----------+
2 rows in set (0.01 sec)
```

## 17. DECIMAL(3,2) cannot hold 10.00
<a id="17-decimal-too-few-digits"></a>

The first number is the total of digits, not the digits before the point. DECIMAL(3,2) leaves one digit before the point, so 9.99 is the largest value. DECIMAL(5,2) took 10.00.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1067 · DECIMAL(3,2) cannot hold 10.00
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1067
CREATE TABLE tax_rates (id INT PRIMARY KEY, rate DECIMAL(3,2) NOT NULL DEFAULT 10.00);

-- [2] Fix · run as lab_a
CREATE TABLE tax_rates (id INT PRIMARY KEY, rate DECIMAL(5,2) NOT NULL DEFAULT 10.00);

-- [3] After the fix · run as lab_a · expect no error
INSERT INTO tax_rates (id) VALUES (1);
SELECT * FROM tax_rates;
```

Actual error output:

```
ERROR 1067 (42000): Invalid default value for 'rate'
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+-------+
| id | rate  |
+----+-------+
|  1 | 10.00 |
+----+-------+
1 row in set (0.00 sec)
```

## 18. TIMESTAMP default before 1970
<a id="18-timestamp-out-of-range"></a>

TIMESTAMP counts seconds from 1970, so a 1960 date has no place in it. Birthdays and other old dates belong in DATETIME or DATE. As DATETIME, the same default was stored unchanged.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1067 · TIMESTAMP default before 1970
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1067
CREATE TABLE members (id INT PRIMARY KEY, birth_at TIMESTAMP DEFAULT '1960-01-01 00:00:00');

-- [2] Check the cause · run as lab_a
SELECT UNIX_TIMESTAMP('1960-01-01 00:00:00') AS ts_1960, UNIX_TIMESTAMP('1970-01-02 00:00:00') > 0 AS ts_1970_ok;

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE members (id INT PRIMARY KEY, birth_at DATETIME DEFAULT '1960-01-01 00:00:00');
INSERT INTO members (id) VALUES (1);
SELECT * FROM members;
```

Actual error output:

```
ERROR 1067 (42000): Invalid default value for 'birth_at'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

Query OK, 1 row affected (0.00 sec)

+----+---------------------+
| id | birth_at            |
+----+---------------------+
|  1 | 1960-01-01 00:00:00 |
+----+---------------------+
1 row in set (0.00 sec)
```

## 19. TIMESTAMP with a "no end date" default of 9999-12-31
<a id="19-timestamp-9999-end-date"></a>

The far-future date used for "never expires" is past the end of TIMESTAMP, which is 2038-01-19 03:14:07 UTC. DATETIME accepts it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1067 · TIMESTAMP with a "no end date" default of 9999-12-31
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1067
CREATE TABLE coupons (id INT PRIMARY KEY, expires_at TIMESTAMP NOT NULL DEFAULT '9999-12-31 23:59:59');

-- [2] Check the cause · run as lab_a
SELECT UNIX_TIMESTAMP('2038-01-19 03:14:07') AS last_ok, FROM_UNIXTIME(2147483647) AS last_timestamp, @@time_zone, @@system_time_zone;

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE coupons (id INT PRIMARY KEY, expires_at DATETIME NOT NULL DEFAULT '9999-12-31 23:59:59');
INSERT INTO coupons (id) VALUES (1);
SELECT * FROM coupons;
```

Actual error output:

```
ERROR 1067 (42000): Invalid default value for 'expires_at'
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

Query OK, 1 row affected (0.00 sec)

+----+---------------------+
| id | expires_at          |
+----+---------------------+
|  1 | 9999-12-31 23:59:59 |
+----+---------------------+
1 row in set (0.00 sec)
```

## 20. '1970-01-01 00:00:01' fails in a +09:00 session
<a id="20-epoch-in-other-time-zone"></a>

This default works on a UTC server and fails in Korea or Japan. The literal is read in the session time zone, and 00:00:01 at +09:00 is still 1969 in UTC. Set time_zone to +00:00 while creating the table.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1067 · '1970-01-01 00:00:01' fails in a +09:00 session
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1067
SET time_zone = '+09:00';
CREATE TABLE jobs (id INT PRIMARY KEY, last_run TIMESTAMP NOT NULL DEFAULT '1970-01-01 00:00:01');

-- [2] Check the cause · run as lab_a
SET time_zone = '+09:00';
SELECT @@time_zone, CONVERT_TZ('1970-01-01 00:00:01', '+00:00', '+09:00') AS earliest_here;

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
SET time_zone = '+00:00';
CREATE TABLE jobs (id INT PRIMARY KEY, last_run TIMESTAMP NOT NULL DEFAULT '1970-01-01 00:00:01');
INSERT INTO jobs (id) VALUES (1);
SET time_zone = '+09:00';
SELECT * FROM jobs;
SHOW COLUMNS FROM jobs LIKE 'last_run';
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1067 (42000): Invalid default value for 'last_run'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.02 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+----+---------------------+
| id | last_run            |
+----+---------------------+
|  1 | 1970-01-01 09:00:01 |
+----+---------------------+
1 row in set (0.00 sec)

+----------+-----------+------+-----+---------------------+-------+
| Field    | Type      | Null | Key | Default             | Extra |
+----------+-----------+------+-----+---------------------+-------+
| last_run | timestamp | NO   |     | 1970-01-01 00:00:01 |       |
+----------+-----------+------+-----+---------------------+-------+
1 row in set (0.00 sec)
```

## 21. Date written as 31/12/2027
<a id="21-day-first-date-format"></a>

MySQL reads dates as year, month, day. Write '2027-12-31'. A day that does not exist, such as '2024-02-30', gives the same error.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1067 · Date written as 31/12/2027
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1067
CREATE TABLE campaigns (id INT PRIMARY KEY, ends_on DATE NOT NULL DEFAULT '31/12/2027');

-- [2] Check the cause · run as lab_a
SELECT CAST('31/12/2027' AS DATE) AS day_first, CAST('2027-12-31' AS DATE) AS year_first;

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE campaigns (id INT PRIMARY KEY, ends_on DATE NOT NULL DEFAULT '2027-12-31');
INSERT INTO campaigns (id) VALUES (1);
SELECT * FROM campaigns;
```

Actual error output:

```
ERROR 1067 (42000): Invalid default value for 'ends_on'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

Query OK, 1 row affected (0.00 sec)

+----+------------+
| id | ends_on    |
+----+------------+
|  1 | 2027-12-31 |
+----+------------+
1 row in set (0.00 sec)
```

## 22. Non-Latin default text on a latin1 table
<a id="22-latin1-column-korean-default"></a>

'대기' (Korean for "waiting") has no characters in latin1, and the new column inherits the charset of the table. After converting requests to utf8mb4, the same ALTER worked.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1067 · Non-Latin default text on a latin1 table
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE requests (id INT PRIMARY KEY, memo VARCHAR(50)) DEFAULT CHARSET = latin1;
INSERT INTO requests VALUES (1, 'first');

-- [2] Reproduce · run as lab_a · expect ERROR 1067
ALTER TABLE requests ADD COLUMN state VARCHAR(10) NOT NULL DEFAULT '대기';

-- [3] Check the cause · run as lab_a
SELECT table_name, table_collation FROM information_schema.tables WHERE table_schema = 'lab_a' AND table_name = 'requests';

-- [4] Fix · run as lab_a
ALTER TABLE requests CONVERT TO CHARACTER SET utf8mb4;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE requests ADD COLUMN state VARCHAR(10) NOT NULL DEFAULT '대기';
SELECT * FROM requests;
```

Actual error output:

```
ERROR 1067 (42000): Invalid default value for 'state'
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)
Records: 0  Duplicates: 0  Warnings: 0

+----+-------+--------+
| id | memo  | state  |
+----+-------+--------+
|  1 | first | 대기   |
+----+-------+--------+
1 row in set (0.00 sec)
```

## 23. BIT(1) DEFAULT '1'
<a id="23-bit-default-as-string"></a>

'1' in quotes is the character 1, whose code is 31 in hex. That needs more than one bit. Write the bit literal b'1'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1067 · BIT(1) DEFAULT '1'
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1067
CREATE TABLE accounts (id INT PRIMARY KEY, active BIT(1) NOT NULL DEFAULT '1');

-- [2] Check the cause · run as lab_a
SELECT HEX('1') AS as_string, HEX(b'1') AS as_bit;

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE accounts (id INT PRIMARY KEY, active BIT(1) NOT NULL DEFAULT b'1');
INSERT INTO accounts (id) VALUES (1);
SELECT id, active + 0 AS active FROM accounts;
```

Actual error output:

```
ERROR 1067 (42000): Invalid default value for 'active'
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

Query OK, 1 row affected (0.00 sec)

+----+--------+
| id | active |
+----+--------+
|  1 |      1 |
+----+--------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1067](https://errorfixlab.96ssg.com/en/mysql-1067/). Outputs are copied from the verification run, not written by hand.
