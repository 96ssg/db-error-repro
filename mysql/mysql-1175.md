# MySQL ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column

Safe update mode is on, and MySQL cannot find the rows for your UPDATE or DELETE through an index.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2027-01-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1175/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1175/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1175/)

## Causes

1. [The WHERE column has no index](#1-update-non-key-where)
2. [DELETE with no WHERE at all](#2-delete-all-rows)
3. [DATE() around an indexed column](#3-function-on-indexed-column)
4. [A string column compared with a number](#4-string-column-compared-to-number)
5. [WHERE 1 = 1 or WHERE id IS NOT NULL added to get past the check](#5-where-that-is-always-true)
6. [The mysql client was started with --safe-updates](#6-client-started-with-safe-updates)
7. [An administrator turned it on for the whole server](#7-turned-on-for-the-whole-server)
8. [SET GLOBAL ... = 0 was run, but the same window still fails](#8-set-global-does-not-change-this-session)
9. [Date arithmetic on the column in a cleanup job](#9-old-rows-deleted-by-date-arithmetic)
10. [LIKE '2026-11%' on a DATETIME column](#10-like-on-a-date-column)
11. [LIKE that starts with %, such as '%@test.com'](#11-like-starts-with-percent)
12. [LOWER(email) used for a case-insensitive search](#12-lower-on-an-indexed-column)
13. [The column is only second in a composite index](#13-second-column-of-a-composite-index)
14. [OR between two columns that both have an index](#14-or-across-two-indexes)
15. [The index exists but is INVISIBLE](#15-index-is-invisible)
16. [WHERE id IN (SELECT ... GROUP BY ...)](#16-in-subquery-with-group-by)
17. [Deleting orphan rows with NOT IN (SELECT ...)](#17-delete-orphans-with-not-in)
18. [UPDATE ... JOIN where the updated table has no index on the join column](#18-joined-column-has-no-index)
19. [The joined columns use different character sets](#19-joined-columns-use-different-charsets)
20. [Tens of thousands of ids in one IN list](#20-in-list-is-too-long)
21. [Filling a newly added column for every row](#21-fill-a-new-column)
22. [An INSERT fails because of an UPDATE in a trigger](#22-trigger-updates-another-table)
23. [A stored procedure works from the application but not from your client](#23-update-inside-a-procedure)

## 1. The WHERE column has no index
<a id="1-update-non-key-where"></a>

name has no index, so MySQL has to read the whole users table to find kim. Only one row matches, but safe update mode looks at how the rows are found, not at how many there are.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1175 · The WHERE column has no index
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, name VARCHAR(20), status VARCHAR(10));
INSERT INTO users VALUES (1, 'kim', 'active'), (2, 'lee', 'active');

-- [2] Reproduce · run as lab_a · expect ERROR 1175
SET SESSION sql_safe_updates = 1;
UPDATE users SET status = 'locked' WHERE name = 'kim';

-- [3] Check the cause · run as lab_a
EXPLAIN UPDATE users SET status = 'locked' WHERE name = 'kim';
SELECT id, name, status FROM users WHERE name = 'kim';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET SESSION sql_safe_updates = 1;
UPDATE users SET status = 'locked' WHERE id = 1;
SELECT * FROM users;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column.
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+------+--------+
| id | name | status |
+----+------+--------+
|  1 | kim  | locked |
|  2 | lee  | active |
+----+------+--------+
2 rows in set (0.00 sec)
```

## 2. DELETE with no WHERE at all
<a id="2-delete-all-rows"></a>

DELETE FROM temp_import; is the statement this mode was made to stop.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1175 · DELETE with no WHERE at all
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE temp_import (id INT PRIMARY KEY, line VARCHAR(100));
INSERT INTO temp_import VALUES (1, 'a'), (2, 'b'), (3, 'c');

-- [2] Reproduce · run as lab_a · expect ERROR 1175
SET SESSION sql_safe_updates = 1;
DELETE FROM temp_import;

-- [3] Check the cause · run as lab_a
SELECT @@SESSION.sql_safe_updates AS session_value, @@GLOBAL.sql_safe_updates AS global_value;
SELECT COUNT(*) FROM temp_import;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET SESSION sql_safe_updates = 1;
SET SESSION sql_safe_updates = 0;
DELETE FROM temp_import;
SET SESSION sql_safe_updates = 1;
SELECT COUNT(*) FROM temp_import;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column.
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 3 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+----------+
| COUNT(*) |
+----------+
|        0 |
+----------+
1 row in set (0.00 sec)
```

## 3. DATE() around an indexed column
<a id="3-function-on-indexed-column"></a>

created_at is indexed, but the index stores created_at, not DATE(created_at). MySQL has to compute the date for every row.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1175 · DATE() around an indexed column
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, created_at DATETIME, status VARCHAR(10), KEY idx_created (created_at));
INSERT INTO orders VALUES (1, '2026-11-01 09:00:00', 'new'), (2, '2026-11-02 10:00:00', 'new');

-- [2] Reproduce · run as lab_a · expect ERROR 1175
SET SESSION sql_safe_updates = 1;
UPDATE orders SET status = 'closed' WHERE DATE(created_at) = '2026-11-01';

-- [3] Check the cause · run as lab_a
EXPLAIN UPDATE orders SET status = 'closed' WHERE DATE(created_at) = '2026-11-01';
EXPLAIN UPDATE orders SET status = 'closed' WHERE created_at >= '2026-11-01' AND created_at < '2026-11-02';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET SESSION sql_safe_updates = 1;
UPDATE orders SET status = 'closed'
WHERE created_at >= '2026-11-01' AND created_at < '2026-11-02';
SELECT * FROM orders;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column.
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+---------------------+--------+
| id | created_at          | status |
+----+---------------------+--------+
|  1 | 2026-11-01 09:00:00 | closed |
|  2 | 2026-11-02 10:00:00 | new    |
+----+---------------------+--------+
2 rows in set (0.00 sec)
```

## 4. A string column compared with a number
<a id="4-string-column-compared-to-number"></a>

phone is VARCHAR(20) and has an index, but the value was written without quotes. To compare it with a number, MySQL has to convert every stored phone number first. The end of the message says so: due to type or collation conversion on field 'phone'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1175 · A string column compared with a number
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, phone VARCHAR(20), status VARCHAR(10), KEY idx_phone (phone));
INSERT INTO members VALUES (1, '01012345678', 'active'), (2, '01098765432', 'active');

-- [2] Reproduce · run as lab_a · expect ERROR 1175
SET SESSION sql_safe_updates = 1;
UPDATE members SET status = 'blocked' WHERE phone = 01012345678;

-- [3] Check the cause · run as lab_a
EXPLAIN SELECT * FROM members WHERE phone = 01012345678;
EXPLAIN SELECT * FROM members WHERE phone = '01012345678';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET SESSION sql_safe_updates = 1;
UPDATE members SET status = 'blocked' WHERE phone = '01012345678';
SELECT * FROM members ORDER BY id;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column. Cannot use range access on index 'idx_phone' due to type or collation conversion on field 'phone'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+-------------+---------+
| id | phone       | status  |
+----+-------------+---------+
|  1 | 01012345678 | blocked |
|  2 | 01098765432 | active  |
+----+-------------+---------+
2 rows in set (0.00 sec)
```

## 5. WHERE 1 = 1 or WHERE id IS NOT NULL added to get past the check
<a id="5-where-that-is-always-true"></a>

Adding any WHERE is not enough. Both WHERE 1 = 1 and WHERE id IS NOT NULL were refused, even though id is the primary key, because neither narrows the search.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1175 · WHERE 1 = 1 or WHERE id IS NOT NULL added to get past the check
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE temp_import (id INT PRIMARY KEY, line VARCHAR(100));
INSERT INTO temp_import VALUES (1, 'a'), (2, 'b'), (3, 'c');

-- [2] Reproduce · run as lab_a · expect ERROR 1175
SET SESSION sql_safe_updates = 1;
DELETE FROM temp_import WHERE 1 = 1;
DELETE FROM temp_import WHERE id IS NOT NULL;

-- [3] Check the cause · run as lab_a
EXPLAIN DELETE FROM temp_import WHERE id IS NOT NULL;
SHOW WARNINGS;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET SESSION sql_safe_updates = 1;
TRUNCATE TABLE temp_import;
SELECT COUNT(*) FROM temp_import;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column.
ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column.
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.02 sec)

+----------+
| COUNT(*) |
+----------+
|        0 |
+----------+
1 row in set (0.00 sec)
```

## 6. The mysql client was started with --safe-updates
<a id="6-client-started-with-safe-updates"></a>

The server setting is off. The client turned it on when it connected. -U and --i-am-a-dummy are other names for the same option.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1175 · The mysql client was started with --safe-updates
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, email VARCHAR(50), region VARCHAR(10), grade VARCHAR(10), status VARCHAR(10));
INSERT INTO members VALUES
  (1, 'Kim@shop.com', 'seoul', 'A', 'active'),
  (2, 'lee@test.com', 'busan', 'B', 'active'),
  (3, 'park@test.com', 'busan', 'A', 'active');

-- [2] Reproduce · run as lab_a · expect ERROR 1175
\! mysql -h 127.0.0.1 -u lab_a --safe-updates --table lab_a -e "UPDATE members SET status = 'check' WHERE grade = 'A'"

-- [3] Check the cause · run as lab_a
\! mysql -h 127.0.0.1 -u lab_a --safe-updates --table lab_a -e "SELECT @@sql_safe_updates, @@sql_select_limit, @@max_join_size"
\! mysql -h 127.0.0.1 -u lab_a --table lab_a -e "SELECT @@sql_safe_updates, @@sql_select_limit, @@max_join_size"

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
\! mysql -h 127.0.0.1 -u lab_a --table lab_a -e "UPDATE members SET status = 'check' WHERE grade = 'A'"
SELECT id, grade, status FROM members;
```

Actual error output:

```
ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column.
```

After the fix:

```
+----+-------+--------+
| id | grade | status |
+----+-------+--------+
|  1 | A     | check  |
|  2 | B     | active |
|  3 | A     | check  |
+----+-------+--------+
3 rows in set (0.00 sec)
```

## 7. An administrator turned it on for the whole server
<a id="7-turned-on-for-the-whole-server"></a>

The application sends a plain UPDATE and never touches the setting. SET GLOBAL sql_safe_updates = 1 makes every new connection start with it on.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1175 · An administrator turned it on for the whole server
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, email VARCHAR(50), region VARCHAR(10), grade VARCHAR(10), status VARCHAR(10));
INSERT INTO members VALUES
  (1, 'Kim@shop.com', 'seoul', 'A', 'active'),
  (2, 'lee@test.com', 'busan', 'B', 'active'),
  (3, 'park@test.com', 'busan', 'A', 'active');

-- [2] Setup · run as root
SET GLOBAL sql_safe_updates = 1;

-- [3] Reproduce · run as lab_a · expect ERROR 1175
UPDATE members SET status = 'check' WHERE grade = 'A';

-- [4] Check the cause · run as lab_a
SELECT @@SESSION.sql_safe_updates AS session_value, @@GLOBAL.sql_safe_updates AS global_value;

-- [5] Fix · run as root
SET GLOBAL sql_safe_updates = 0;

-- [6] After the fix · run as lab_a · expect no error
UPDATE members SET status = 'check' WHERE grade = 'A';
SELECT id, grade, status FROM members;
```

Actual error output:

```
ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column.
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Rows matched: 2  Changed: 2  Warnings: 0

+----+-------+--------+
| id | grade | status |
+----+-------+--------+
|  1 | A     | check  |
|  2 | B     | active |
|  3 | A     | check  |
+----+-------+--------+
3 rows in set (0.00 sec)
```

## 8. SET GLOBAL ... = 0 was run, but the same window still fails
<a id="8-set-global-does-not-change-this-session"></a>

A connection copies the global value once, when it starts. Changing the global value later does not reach connections that are already open, including the one that ran SET GLOBAL. At the end of the failed run the session value is still 1 while the global value is 0.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1175 · SET GLOBAL ... = 0 was run, but the same window still fails
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, email VARCHAR(50), region VARCHAR(10), grade VARCHAR(10), status VARCHAR(10));
INSERT INTO members VALUES
  (1, 'Kim@shop.com', 'seoul', 'A', 'active'),
  (2, 'lee@test.com', 'busan', 'B', 'active'),
  (3, 'park@test.com', 'busan', 'A', 'active');

-- [2] Reproduce · run as root · expect ERROR 1175
SET SESSION sql_safe_updates = 1;
SET GLOBAL sql_safe_updates = 0;
UPDATE lab_a.members SET status = 'check' WHERE grade = 'A';
SELECT @@SESSION.sql_safe_updates AS session_value, @@GLOBAL.sql_safe_updates AS global_value;

-- [3] Check the cause · run as root
SELECT @@SESSION.sql_safe_updates AS session_value, @@GLOBAL.sql_safe_updates AS global_value;

-- [4] Fix: run the corrected statement · run as root · expect no error
SET SESSION sql_safe_updates = 1;
SET SESSION sql_safe_updates = 0;
UPDATE lab_a.members SET status = 'check' WHERE grade = 'A';
SELECT id, grade, status FROM lab_a.members;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column.
+---------------+--------------+
| session_value | global_value |
+---------------+--------------+
|             1 |            0 |
+---------------+--------------+
1 row in set (0.00 sec)
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 2 rows affected (0.01 sec)
Rows matched: 2  Changed: 2  Warnings: 0

+----+-------+--------+
| id | grade | status |
+----+-------+--------+
|  1 | A     | check  |
|  2 | B     | active |
|  3 | A     | check  |
+----+-------+--------+
3 rows in set (0.00 sec)
```

## 9. Date arithmetic on the column in a cleanup job
<a id="9-old-rows-deleted-by-date-arithmetic"></a>

created_at + INTERVAL 30 DAY < ... has to be calculated for every row, so idx_created is no help.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1175 · Date arithmetic on the column in a cleanup job
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE access_log (id INT PRIMARY KEY, created_at DATETIME, path VARCHAR(50), KEY idx_created (created_at));
INSERT INTO access_log VALUES
  (1, '2026-10-05 09:00:00', '/login'), (2, '2026-11-10 09:00:00', '/cart'),
  (3, '2026-11-20 09:00:00', '/pay'), (4, '2026-12-20 09:00:00', '/login');

-- [2] Reproduce · run as lab_a · expect ERROR 1175
SET SESSION sql_safe_updates = 1;
DELETE FROM access_log WHERE created_at + INTERVAL 30 DAY < '2026-12-15';

-- [3] Check the cause · run as lab_a
EXPLAIN DELETE FROM access_log WHERE created_at + INTERVAL 30 DAY < '2026-12-15';
EXPLAIN DELETE FROM access_log WHERE created_at < '2026-12-15' - INTERVAL 30 DAY;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET SESSION sql_safe_updates = 1;
DELETE FROM access_log WHERE created_at < '2026-12-15' - INTERVAL 30 DAY;
SELECT * FROM access_log;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column.
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 2 rows affected (0.01 sec)

+----+---------------------+--------+
| id | created_at          | path   |
+----+---------------------+--------+
|  3 | 2026-11-20 09:00:00 | /pay   |
|  4 | 2026-12-20 09:00:00 | /login |
+----+---------------------+--------+
2 rows in set (0.00 sec)
```

## 10. LIKE '2026-11%' on a DATETIME column
<a id="10-like-on-a-date-column"></a>

LIKE compares text, so each created_at has to be turned into text before it can be compared.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1175 · LIKE '2026-11%' on a DATETIME column
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE access_log (id INT PRIMARY KEY, created_at DATETIME, path VARCHAR(50), KEY idx_created (created_at));
INSERT INTO access_log VALUES
  (1, '2026-10-05 09:00:00', '/login'), (2, '2026-11-10 09:00:00', '/cart'),
  (3, '2026-11-20 09:00:00', '/pay'), (4, '2026-12-20 09:00:00', '/login');

-- [2] Reproduce · run as lab_a · expect ERROR 1175
SET SESSION sql_safe_updates = 1;
DELETE FROM access_log WHERE created_at LIKE '2026-11%';

-- [3] Check the cause · run as lab_a
EXPLAIN SELECT * FROM access_log WHERE created_at LIKE '2026-11%';
SHOW WARNINGS;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET SESSION sql_safe_updates = 1;
DELETE FROM access_log WHERE created_at >= '2026-11-01' AND created_at < '2026-12-01';
SELECT * FROM access_log;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column.
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 2 rows affected (0.01 sec)

+----+---------------------+--------+
| id | created_at          | path   |
+----+---------------------+--------+
|  1 | 2026-10-05 09:00:00 | /login |
|  4 | 2026-12-20 09:00:00 | /login |
+----+---------------------+--------+
2 rows in set (0.00 sec)
```

## 11. LIKE that starts with %, such as '%@test.com'
<a id="11-like-starts-with-percent"></a>

An index is sorted from the first character. With % in front there is no starting point, so idx_email cannot be used.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1175 · LIKE that starts with %, such as '%@test.com'
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, email VARCHAR(50), region VARCHAR(10), grade VARCHAR(10), status VARCHAR(10), KEY idx_email (email));
INSERT INTO members VALUES
  (1, 'Kim@shop.com', 'seoul', 'A', 'active'),
  (2, 'lee@test.com', 'busan', 'B', 'active'),
  (3, 'park@test.com', 'busan', 'A', 'active');

-- [2] Reproduce · run as lab_a · expect ERROR 1175
SET SESSION sql_safe_updates = 1;
UPDATE members SET status = 'test' WHERE email LIKE '%@test.com';

-- [3] Check the cause · run as lab_a
EXPLAIN UPDATE members SET status = 'test' WHERE email LIKE '%@test.com';
SELECT COUNT(*) FROM members WHERE email LIKE '%@test.com';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET SESSION sql_safe_updates = 1;
UPDATE members SET status = 'test' WHERE email LIKE '%@test.com' LIMIT 100;
SELECT id, email, status FROM members;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column.
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 2 rows affected (0.00 sec)
Rows matched: 2  Changed: 2  Warnings: 0

+----+---------------+--------+
| id | email         | status |
+----+---------------+--------+
|  1 | Kim@shop.com  | active |
|  2 | lee@test.com  | test   |
|  3 | park@test.com | test   |
+----+---------------+--------+
3 rows in set (0.00 sec)
```

## 12. LOWER(email) used for a case-insensitive search
<a id="12-lower-on-an-indexed-column"></a>

idx_email stores Kim@shop.com as it was typed, not the lowercase form.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1175 · LOWER(email) used for a case-insensitive search
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, email VARCHAR(50), region VARCHAR(10), grade VARCHAR(10), status VARCHAR(10), KEY idx_email (email)) COLLATE utf8mb4_bin;
INSERT INTO members VALUES
  (1, 'Kim@shop.com', 'seoul', 'A', 'active'),
  (2, 'lee@test.com', 'busan', 'B', 'active'),
  (3, 'park@test.com', 'busan', 'A', 'active');

-- [2] Reproduce · run as lab_a · expect ERROR 1175
SET SESSION sql_safe_updates = 1;
UPDATE members SET status = 'locked' WHERE LOWER(email) = 'kim@shop.com';

-- [3] Check the cause · run as lab_a
EXPLAIN UPDATE members SET status = 'locked' WHERE LOWER(email) = 'kim@shop.com';
SELECT collation_name FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'members' AND column_name = 'email';

-- [4] Fix · run as lab_a
ALTER TABLE members ADD INDEX idx_email_lower ((LOWER(email)));

-- [5] After the fix · run as lab_a · expect no error
SET SESSION sql_safe_updates = 1;
UPDATE members SET status = 'locked' WHERE LOWER(email) = 'kim@shop.com';
SELECT id, email, status FROM members;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column.
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+---------------+--------+
| id | email         | status |
+----+---------------+--------+
|  1 | Kim@shop.com  | locked |
|  2 | lee@test.com  | active |
|  3 | park@test.com | active |
+----+---------------+--------+
3 rows in set (0.00 sec)
```

## 13. The column is only second in a composite index
<a id="13-second-column-of-a-composite-index"></a>

grade is in an index, but that index is sorted by region first. It helps when you also filter on region, not with grade alone.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1175 · The column is only second in a composite index
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, email VARCHAR(50), region VARCHAR(10), grade VARCHAR(10), status VARCHAR(10), KEY idx_region_grade (region, grade));
INSERT INTO members VALUES
  (1, 'Kim@shop.com', 'seoul', 'A', 'active'),
  (2, 'lee@test.com', 'busan', 'B', 'active'),
  (3, 'park@test.com', 'busan', 'A', 'active');

-- [2] Reproduce · run as lab_a · expect ERROR 1175
SET SESSION sql_safe_updates = 1;
UPDATE members SET status = 'vip' WHERE grade = 'A';

-- [3] Check the cause · run as lab_a
SELECT index_name, seq_in_index, column_name FROM information_schema.statistics
WHERE table_schema = DATABASE() AND table_name = 'members' ORDER BY index_name, seq_in_index;

-- [4] Fix · run as lab_a
ALTER TABLE members ADD INDEX idx_grade (grade);

-- [5] After the fix · run as lab_a · expect no error
SET SESSION sql_safe_updates = 1;
UPDATE members SET status = 'vip' WHERE grade = 'A';
SELECT id, region, grade, status FROM members;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column.
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 2 rows affected (0.01 sec)
Rows matched: 2  Changed: 2  Warnings: 0

+----+--------+-------+--------+
| id | region | grade | status |
+----+--------+-------+--------+
|  1 | seoul  | A     | vip    |
|  2 | busan  | B     | active |
|  3 | busan  | A     | vip    |
+----+--------+-------+--------+
3 rows in set (0.00 sec)
```

## 14. OR between two columns that both have an index
<a id="14-or-across-two-indexes"></a>

This one is surprising. id and email are both indexed and the plan uses both, yet the UPDATE is refused. On 8.4.13 the two-index plan did not pass safe update mode.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1175 · OR between two columns that both have an index
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, email VARCHAR(50), status VARCHAR(10), KEY idx_email (email));
INSERT INTO members WITH RECURSIVE s AS (SELECT 1 AS n UNION ALL SELECT n + 1 FROM s WHERE n < 1000)
SELECT n, CONCAT('user', n, '@test.com'), 'active' FROM s;
ANALYZE TABLE members;

-- [2] Reproduce · run as lab_a · expect ERROR 1175
SET SESSION sql_safe_updates = 1;
UPDATE members SET status = 'locked' WHERE id = 1 OR email = 'user5@test.com';

-- [3] Check the cause · run as lab_a
EXPLAIN UPDATE members SET status = 'locked' WHERE id = 1 OR email = 'user5@test.com';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET SESSION sql_safe_updates = 1;
UPDATE members SET status = 'locked' WHERE id = 1;
UPDATE members SET status = 'locked' WHERE email = 'user5@test.com';
SELECT * FROM members WHERE status = 'locked';
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column.
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+----------------+--------+
| id | email          | status |
+----+----------------+--------+
|  1 | user1@test.com | locked |
|  5 | user5@test.com | locked |
+----+----------------+--------+
2 rows in set (0.00 sec)
```

## 15. The index exists but is INVISIBLE
<a id="15-index-is-invisible"></a>

Someone hid idx_email to see whether it could be dropped. The optimizer ignores an invisible index, so the column counts as having none.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1175 · The index exists but is INVISIBLE
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, email VARCHAR(50), region VARCHAR(10), grade VARCHAR(10), status VARCHAR(10), KEY idx_email (email));
INSERT INTO members VALUES
  (1, 'Kim@shop.com', 'seoul', 'A', 'active'),
  (2, 'lee@test.com', 'busan', 'B', 'active'),
  (3, 'park@test.com', 'busan', 'A', 'active');

-- [2] Setup · run as lab_a
ALTER TABLE members ALTER INDEX idx_email INVISIBLE;

-- [3] Reproduce · run as lab_a · expect ERROR 1175
SET SESSION sql_safe_updates = 1;
UPDATE members SET status = 'locked' WHERE email = 'lee@test.com';

-- [4] Check the cause · run as lab_a
SELECT index_name, column_name, is_visible FROM information_schema.statistics
WHERE table_schema = DATABASE() AND table_name = 'members';

-- [5] Fix · run as lab_a
ALTER TABLE members ALTER INDEX idx_email VISIBLE;

-- [6] After the fix · run as lab_a · expect no error
SET SESSION sql_safe_updates = 1;
UPDATE members SET status = 'locked' WHERE email = 'lee@test.com';
SELECT id, email, status FROM members;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column.
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+---------------+--------+
| id | email         | status |
+----+---------------+--------+
|  1 | Kim@shop.com  | active |
|  2 | lee@test.com  | locked |
|  3 | park@test.com | active |
+----+---------------+--------+
3 rows in set (0.00 sec)
```

## 16. WHERE id IN (SELECT ... GROUP BY ...)
<a id="16-in-subquery-with-group-by"></a>

id is the primary key, but MySQL reads every customer and checks each one against the grouped result.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1175 · WHERE id IN (SELECT ... GROUP BY ...)
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20), grade VARCHAR(10));
INSERT INTO customers WITH RECURSIVE s AS (SELECT 1 AS n UNION ALL SELECT n + 1 FROM s WHERE n < 200)
SELECT n, CONCAT('cust', n), 'B' FROM s;

-- [2] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount INT, status VARCHAR(10));
INSERT INTO orders WITH RECURSIVE s AS (SELECT 1 AS n UNION ALL SELECT n + 1 FROM s WHERE n < 400)
SELECT n, 1 + n % 210, n, 'new' FROM s;
ANALYZE TABLE customers, orders;

-- [3] Reproduce · run as lab_a · expect ERROR 1175
SET SESSION sql_safe_updates = 1;
UPDATE customers SET grade = 'VIP'
WHERE id IN (SELECT customer_id FROM orders GROUP BY customer_id HAVING SUM(amount) >= 585);

-- [4] Check the cause · run as lab_a
EXPLAIN UPDATE customers SET grade = 'VIP'
WHERE id IN (SELECT customer_id FROM orders GROUP BY customer_id HAVING SUM(amount) >= 585);

-- [5] Fix: run the corrected statement · run as lab_a · expect no error
SET SESSION sql_safe_updates = 1;
UPDATE customers c
JOIN (SELECT customer_id FROM orders GROUP BY customer_id HAVING SUM(amount) >= 585) t ON t.customer_id = c.id
SET c.grade = 'VIP';
SELECT * FROM customers WHERE grade = 'VIP';
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column.
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 3 rows affected (0.00 sec)
Rows matched: 3  Changed: 3  Warnings: 0

+-----+---------+-------+
| id  | name    | grade |
+-----+---------+-------+
| 189 | cust189 | VIP   |
| 190 | cust190 | VIP   |
| 191 | cust191 | VIP   |
+-----+---------+-------+
3 rows in set (0.00 sec)
```

## 17. Deleting orphan rows with NOT IN (SELECT ...)
<a id="17-delete-orphans-with-not-in"></a>

The delete looks for orders whose customer no longer exists. To find what is missing, MySQL has to check every order, even though customer_id has an index.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1175 · Deleting orphan rows with NOT IN (SELECT ...)
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20), grade VARCHAR(10));
INSERT INTO customers WITH RECURSIVE s AS (SELECT 1 AS n UNION ALL SELECT n + 1 FROM s WHERE n < 200)
SELECT n, CONCAT('cust', n), 'B' FROM s;

-- [2] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount INT, status VARCHAR(10), KEY idx_customer (customer_id));
INSERT INTO orders WITH RECURSIVE s AS (SELECT 1 AS n UNION ALL SELECT n + 1 FROM s WHERE n < 400)
SELECT n, 1 + n % 210, n, 'new' FROM s;
ANALYZE TABLE customers, orders;

-- [3] Reproduce · run as lab_a · expect ERROR 1175
SET SESSION sql_safe_updates = 1;
DELETE FROM orders WHERE customer_id NOT IN (SELECT id FROM customers);

-- [4] Check the cause · run as lab_a
EXPLAIN DELETE FROM orders WHERE customer_id NOT IN (SELECT id FROM customers);
SELECT COUNT(*) FROM orders WHERE customer_id NOT IN (SELECT id FROM customers);

-- [5] Fix: run the corrected statement · run as lab_a · expect no error
SET SESSION sql_safe_updates = 1;
CREATE TEMPORARY TABLE orphan_ids (id INT PRIMARY KEY)
SELECT o.id FROM orders o LEFT JOIN customers c ON c.id = o.customer_id WHERE c.id IS NULL;
DELETE o FROM orphan_ids t JOIN orders o ON o.id = t.id;
SELECT COUNT(*) FROM orders WHERE customer_id NOT IN (SELECT id FROM customers);
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column.
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 10 rows affected (0.00 sec)
Records: 10  Duplicates: 0  Warnings: 0

Query OK, 10 rows affected (0.01 sec)

+----------+
| COUNT(*) |
+----------+
|        0 |
+----------+
1 row in set (0.00 sec)
```

## 18. UPDATE ... JOIN where the updated table has no index on the join column
<a id="18-joined-column-has-no-index"></a>

The WHERE is on customers, but the rows to change are in orders, and orders.customer_id has no index. The only way in is to read all orders.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1175 · UPDATE ... JOIN where the updated table has no index on the join column
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20), grade VARCHAR(10));
INSERT INTO customers WITH RECURSIVE s AS (SELECT 1 AS n UNION ALL SELECT n + 1 FROM s WHERE n < 200)
SELECT n, CONCAT('cust', n), 'B' FROM s;

-- [2] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount INT, status VARCHAR(10));
INSERT INTO orders WITH RECURSIVE s AS (SELECT 1 AS n UNION ALL SELECT n + 1 FROM s WHERE n < 400)
SELECT n, 1 + n % 210, n, 'new' FROM s;
ANALYZE TABLE customers, orders;

-- [3] Reproduce · run as lab_a · expect ERROR 1175
SET SESSION sql_safe_updates = 1;
UPDATE orders o JOIN customers c ON c.id = o.customer_id
SET o.status = 'hold' WHERE c.name = 'cust5';

-- [4] Check the cause · run as lab_a
EXPLAIN UPDATE orders o JOIN customers c ON c.id = o.customer_id
SET o.status = 'hold' WHERE c.name = 'cust5';

-- [5] Fix · run as lab_a
ALTER TABLE orders ADD INDEX idx_customer (customer_id);

-- [6] After the fix · run as lab_a · expect no error
SET SESSION sql_safe_updates = 1;
UPDATE orders o JOIN customers c ON c.id = o.customer_id
SET o.status = 'hold' WHERE c.name = 'cust5';
SELECT * FROM orders WHERE status = 'hold';
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column.
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 2 rows affected (0.00 sec)
Rows matched: 2  Changed: 2  Warnings: 0

+-----+-------------+--------+--------+
| id  | customer_id | amount | status |
+-----+-------------+--------+--------+
|   4 |           5 |      4 | hold   |
| 214 |           5 |    214 | hold   |
+-----+-------------+--------+--------+
2 rows in set (0.00 sec)
```

## 19. The joined columns use different character sets
<a id="19-joined-columns-use-different-charsets"></a>

Both sku columns are primary keys, but one is utf8mb3 and the other utf8mb4. MySQL has to convert the utf8mb3 side, and then its index is useless. The message names the index: Cannot use ref access on index 'PRIMARY' due to type or collation conversion on field 'sku'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1175 · The joined columns use different character sets
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (sku VARCHAR(20) CHARACTER SET utf8mb3 PRIMARY KEY, price INT);
INSERT INTO products WITH RECURSIVE s AS (SELECT 1 AS n UNION ALL SELECT n + 1 FROM s WHERE n < 100)
SELECT CONCAT('S', n), n FROM s;
CREATE TABLE price_import (sku VARCHAR(20) CHARACTER SET utf8mb4 PRIMARY KEY, price INT);
INSERT INTO price_import VALUES ('S1', 500), ('S2', 600);
ANALYZE TABLE products, price_import;

-- [2] Reproduce · run as lab_a · expect ERROR 1175
SET SESSION sql_safe_updates = 1;
UPDATE products p JOIN price_import i ON i.sku = p.sku SET p.price = i.price;

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, character_set_name, collation_name FROM information_schema.columns
WHERE table_schema = DATABASE() AND column_name = 'sku';

-- [4] Fix · run as lab_a
ALTER TABLE products CONVERT TO CHARACTER SET utf8mb4;

-- [5] After the fix · run as lab_a · expect no error
SET SESSION sql_safe_updates = 1;
UPDATE products p JOIN price_import i ON i.sku = p.sku SET p.price = i.price;
SELECT * FROM products WHERE sku IN ('S1', 'S2');
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column. Cannot use ref access on index 'PRIMARY' due to type or collation conversion on field 'sku'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 2 rows affected (0.01 sec)
Rows matched: 2  Changed: 2  Warnings: 0

+-----+-------+
| sku | price |
+-----+-------+
| S1  |   500 |
| S2  |   600 |
+-----+-------+
2 rows in set (0.00 sec)
```

## 20. Tens of thousands of ids in one IN list
<a id="20-in-list-is-too-long"></a>

The condition is on the primary key and small lists work. With 50,000 ids, working out the ranges needed more than 8 MB, so MySQL gave up on the index. The message ends with Range optimization was not done for this query.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1175 · Tens of thousands of ids in one IN list
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SET SESSION cte_max_recursion_depth = 100000;
CREATE TABLE coupons (id INT PRIMARY KEY, used INT DEFAULT 0);
INSERT INTO coupons (id) WITH RECURSIVE s AS (SELECT 1 AS n UNION ALL SELECT n + 1 FROM s WHERE n < 100000)
SELECT n FROM s;
ANALYZE TABLE coupons;

-- [2] Reproduce · run as lab_a · expect ERROR 1175
SET SESSION sql_safe_updates = 1;
SET SESSION group_concat_max_len = 1000000;
SET @ids = (SELECT GROUP_CONCAT(id) FROM coupons WHERE id <= 50000);
SET @stmt = CONCAT('UPDATE coupons SET used = 1 WHERE id IN (', @ids, ')');
PREPARE bulk FROM @stmt;
EXECUTE bulk;

-- [3] Check the cause · run as lab_a
SELECT @@range_optimizer_max_mem_size;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET SESSION sql_safe_updates = 1;
CREATE TEMPORARY TABLE used_ids (id INT PRIMARY KEY)
SELECT id FROM coupons WHERE id <= 50000;
UPDATE used_ids t JOIN coupons c ON c.id = t.id SET c.used = 1;
SELECT used, COUNT(*) FROM coupons GROUP BY used;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.02 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.01 sec)
Statement prepared

ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column. Memory capacity of 8388608 bytes for 'range_optimizer_max_mem_size' exceeded. Range optimization was not done for this query.
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 50000 rows affected (0.06 sec)
Records: 50000  Duplicates: 0  Warnings: 0

Query OK, 50000 rows affected (0.17 sec)
Rows matched: 50000  Changed: 50000  Warnings: 0

+------+----------+
| used | COUNT(*) |
+------+----------+
|    1 |    50000 |
|    0 |    50000 |
+------+----------+
2 rows in set (0.02 sec)
```

## 21. Filling a newly added column for every row
<a id="21-fill-a-new-column"></a>

points was just added, so every row is NULL and the column has no index.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1175 · Filling a newly added column for every row
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20), grade VARCHAR(10));
INSERT INTO customers WITH RECURSIVE s AS (SELECT 1 AS n UNION ALL SELECT n + 1 FROM s WHERE n < 200)
SELECT n, CONCAT('cust', n), 'B' FROM s;

-- [2] Setup · run as lab_a
ALTER TABLE customers ADD COLUMN points INT;

-- [3] Reproduce · run as lab_a · expect ERROR 1175
SET SESSION sql_safe_updates = 1;
UPDATE customers SET points = 0 WHERE points IS NULL;

-- [4] Check the cause · run as lab_a
EXPLAIN UPDATE customers SET points = 0 WHERE points IS NULL;
SELECT MIN(id), MAX(id), COUNT(*) FROM customers WHERE points IS NULL;

-- [5] Fix: run the corrected statement · run as lab_a · expect no error
SET SESSION sql_safe_updates = 1;
UPDATE customers SET points = 0 WHERE id BETWEEN 1 AND 100 AND points IS NULL;
UPDATE customers SET points = 0 WHERE id BETWEEN 101 AND 200 AND points IS NULL;
SELECT COUNT(*) FROM customers WHERE points IS NULL;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column.
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 100 rows affected (0.01 sec)
Rows matched: 100  Changed: 100  Warnings: 0

Query OK, 100 rows affected (0.01 sec)
Rows matched: 100  Changed: 100  Warnings: 0

+----------+
| COUNT(*) |
+----------+
|        0 |
+----------+
1 row in set (0.00 sec)
```

## 22. An INSERT fails because of an UPDATE in a trigger
<a id="22-trigger-updates-another-table"></a>

You ran an INSERT, which safe update mode does not check. The trigger on sales then updates stock, and that UPDATE is the one being refused.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1175 · An INSERT fails because of an UPDATE in a trigger
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock (item_id INT, warehouse VARCHAR(10), qty INT);
INSERT INTO stock VALUES (10, 'A', 50), (20, 'A', 30);
CREATE TABLE sales (id INT PRIMARY KEY, item_id INT, qty INT);

-- [2] Setup · run as root
CREATE TRIGGER lab_a.sales_ai AFTER INSERT ON lab_a.sales FOR EACH ROW
  UPDATE lab_a.stock SET qty = qty - NEW.qty WHERE item_id = NEW.item_id;

-- [3] Reproduce · run as lab_a · expect ERROR 1175
SET SESSION sql_safe_updates = 1;
INSERT INTO sales VALUES (1, 10, 3);

-- [4] Check the cause · run as lab_a
SELECT trigger_name, event_object_table, action_statement FROM information_schema.triggers
WHERE trigger_schema = DATABASE();
SELECT COUNT(*) AS index_columns_on_stock FROM information_schema.statistics
WHERE table_schema = DATABASE() AND table_name = 'stock';

-- [5] Fix · run as lab_a
ALTER TABLE stock ADD INDEX idx_item (item_id);

-- [6] After the fix · run as lab_a · expect no error
SET SESSION sql_safe_updates = 1;
INSERT INTO sales VALUES (1, 10, 3);
SELECT * FROM stock;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column.
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

+---------+-----------+------+
| item_id | warehouse | qty  |
+---------+-----------+------+
|      10 | A         |   47 |
|      20 | A         |   30 |
+---------+-----------+------+
2 rows in set (0.00 sec)
```

## 23. A stored procedure works from the application but not from your client
<a id="23-update-inside-a-procedure"></a>

The procedure runs with the settings of whoever calls it. Your session has safe update mode on, so the UPDATE inside is refused.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1175 · A stored procedure works from the application but not from your client
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, email VARCHAR(50), region VARCHAR(10), grade VARCHAR(10), status VARCHAR(10));
INSERT INTO members VALUES
  (1, 'Kim@shop.com', 'seoul', 'A', 'active'),
  (2, 'lee@test.com', 'busan', 'B', 'active'),
  (3, 'park@test.com', 'busan', 'A', 'active');
DELIMITER //
CREATE PROCEDURE close_grade(IN p_grade VARCHAR(10))
BEGIN
  UPDATE members SET status = 'closed' WHERE grade = p_grade;
END//
DELIMITER ;

-- [2] Reproduce · run as lab_a · expect ERROR 1175
SET SESSION sql_safe_updates = 1;
CALL close_grade('A');

-- [3] Check the cause · run as lab_a
SELECT routine_name, routine_definition FROM information_schema.routines WHERE routine_schema = DATABASE();

-- [4] Fix · run as lab_a
DROP PROCEDURE close_grade;
DELIMITER //
CREATE PROCEDURE close_grade(IN p_grade VARCHAR(10))
BEGIN
  DECLARE old_value INT DEFAULT @@SESSION.sql_safe_updates;
  DECLARE EXIT HANDLER FOR SQLEXCEPTION
  BEGIN
    SET SESSION sql_safe_updates = old_value;
    RESIGNAL;
  END;
  SET SESSION sql_safe_updates = 0;
  UPDATE members SET status = 'closed' WHERE grade = p_grade;
  SET SESSION sql_safe_updates = old_value;
END//
DELIMITER ;

-- [5] After the fix · run as lab_a · expect no error
SET SESSION sql_safe_updates = 1;
CALL close_grade('A');
SELECT id, grade, status FROM members;
SELECT @@SESSION.sql_safe_updates;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column.
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+----+-------+--------+
| id | grade | status |
+----+-------+--------+
|  1 | A     | closed |
|  2 | B     | active |
|  3 | A     | closed |
+----+-------+--------+
3 rows in set (0.00 sec)

+----------------------------+
| @@SESSION.sql_safe_updates |
+----------------------------+
|                          1 |
+----------------------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1175](https://errorfixlab.96ssg.com/en/mysql-1175/). Outputs are copied from the verification run, not written by hand.
