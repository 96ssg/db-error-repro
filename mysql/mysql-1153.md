# MySQL ERROR 1153 (08S01): Got a packet bigger than 'max_allowed_packet' bytes

One SQL statement sent to the server is larger than the server's max_allowed_packet.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2027-01-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1153/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1153/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1153/)

## Causes

1. [Multi-row INSERT larger than max_allowed_packet](#1-bulk-insert-over-packet)
2. [SET GLOBAL max_allowed_packet = 64 was meant as 64 MB](#2-value-in-megabytes)
3. [The limit was raised, but the connection was opened earlier](#3-open-connection-keeps-old-limit)
4. [SET SESSION max_allowed_packet was refused](#4-set-session-is-read-only)
5. [It worked until the server restarted](#5-lost-after-restart)
6. [mysql --max-allowed-packet=64M, but the server still has 1 MB](#6-only-the-client-option-was-raised)
7. [Restoring a mysqldump file made with --hex-blob](#7-dump-with-hex-blob)
8. [The dump packs too many rows into each INSERT](#8-dump-with-large-net-buffer)
9. [A file is uploaded as a 0x... literal](#9-file-sent-as-hex-literal)
10. [A CSV file was turned into one big INSERT](#10-csv-as-one-insert)
11. [WHERE order_no IN (...) with 100,000 numbers](#11-long-in-list)
12. [Bulk UPDATE with CASE id WHEN ... for 70,000 rows](#12-bulk-update-with-case-when)
13. [DELIMITER $$ was never changed back to ;](#13-delimiter-not-changed-back)

## 1. Multi-row INSERT larger than max_allowed_packet
<a id="1-bulk-insert-over-packet"></a>

A 30-row INSERT ... VALUES is sent as one statement of more than 1 KB. To show it with a short statement, the lab limit is only 1024 bytes here. The server stops the statement and no rows are inserted.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1153 · Multi-row INSERT larger than max_allowed_packet
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SET GLOBAL net_buffer_length = 1024;
SET GLOBAL max_allowed_packet = 1024;

-- [2] Setup · run as lab_a
CREATE TABLE order_memo (memo_id INT PRIMARY KEY, memo VARCHAR(100));

-- [3] Reproduce · run as lab_a · expect ERROR 1153
INSERT INTO order_memo VALUES
(1, 'order memo 01 - deliver before noon'),
(2, 'order memo 02 - deliver before noon'),
(3, 'order memo 03 - deliver before noon'),
(4, 'order memo 04 - deliver before noon'),
(5, 'order memo 05 - deliver before noon'),
(6, 'order memo 06 - deliver before noon'),
(7, 'order memo 07 - deliver before noon'),
(8, 'order memo 08 - deliver before noon'),
(9, 'order memo 09 - deliver before noon'),
(10, 'order memo 10 - deliver before noon'),
(11, 'order memo 11 - deliver before noon'),
(12, 'order memo 12 - deliver before noon'),
(13, 'order memo 13 - deliver before noon'),
(14, 'order memo 14 - deliver before noon'),
(15, 'order memo 15 - deliver before noon'),
(16, 'order memo 16 - deliver before noon'),
(17, 'order memo 17 - deliver before noon'),
(18, 'order memo 18 - deliver before noon'),
(19, 'order memo 19 - deliver before noon'),
(20, 'order memo 20 - deliver before noon'),
(21, 'order memo 21 - deliver before noon'),
(22, 'order memo 22 - deliver before noon'),
(23, 'order memo 23 - deliver before noon'),
(24, 'order memo 24 - deliver before noon'),
(25, 'order memo 25 - deliver before noon'),
(26, 'order memo 26 - deliver before noon'),
(27, 'order memo 27 - deliver before noon'),
(28, 'order memo 28 - deliver before noon'),
(29, 'order memo 29 - deliver before noon'),
(30, 'order memo 30 - deliver before noon');

-- [4] Check the cause · run as lab_a
SELECT @@SESSION.max_allowed_packet, @@SESSION.net_buffer_length;

-- [5] Fix · run as root
SET GLOBAL max_allowed_packet = 67108864;
SET GLOBAL net_buffer_length = 16384;
SELECT @@GLOBAL.max_allowed_packet, @@GLOBAL.net_buffer_length;

-- [6] After the fix · run as lab_a · expect no error
INSERT INTO order_memo VALUES
(1, 'order memo 01 - deliver before noon'),
(2, 'order memo 02 - deliver before noon'),
(3, 'order memo 03 - deliver before noon'),
(4, 'order memo 04 - deliver before noon'),
(5, 'order memo 05 - deliver before noon'),
(6, 'order memo 06 - deliver before noon'),
(7, 'order memo 07 - deliver before noon'),
(8, 'order memo 08 - deliver before noon'),
(9, 'order memo 09 - deliver before noon'),
(10, 'order memo 10 - deliver before noon'),
(11, 'order memo 11 - deliver before noon'),
(12, 'order memo 12 - deliver before noon'),
(13, 'order memo 13 - deliver before noon'),
(14, 'order memo 14 - deliver before noon'),
(15, 'order memo 15 - deliver before noon'),
(16, 'order memo 16 - deliver before noon'),
(17, 'order memo 17 - deliver before noon'),
(18, 'order memo 18 - deliver before noon'),
(19, 'order memo 19 - deliver before noon'),
(20, 'order memo 20 - deliver before noon'),
(21, 'order memo 21 - deliver before noon'),
(22, 'order memo 22 - deliver before noon'),
(23, 'order memo 23 - deliver before noon'),
(24, 'order memo 24 - deliver before noon'),
(25, 'order memo 25 - deliver before noon'),
(26, 'order memo 26 - deliver before noon'),
(27, 'order memo 27 - deliver before noon'),
(28, 'order memo 28 - deliver before noon'),
(29, 'order memo 29 - deliver before noon'),
(30, 'order memo 30 - deliver before noon');
SELECT COUNT(*) FROM order_memo;
```

Actual error output:

```
ERROR 1153 (08S01): Got a packet bigger than 'max_allowed_packet' bytes
```

After the fix:

```
Query OK, 30 rows affected (0.01 sec)
Records: 30  Duplicates: 0  Warnings: 0

+----------+
| COUNT(*) |
+----------+
|       30 |
+----------+
1 row in set (0.00 sec)
```

## 2. SET GLOBAL max_allowed_packet = 64 was meant as 64 MB
<a id="2-value-in-megabytes"></a>

The value is in bytes. 64 is below the minimum, so MySQL raised it to 1024 bytes and only left a warning (Truncated incorrect max_allowed_packet value: '64'). The server now accepts less than before, and a 42 KB file fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1153 · SET GLOBAL max_allowed_packet = 64 was meant as 64 MB
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SET GLOBAL max_allowed_packet = 64;
SHOW WARNINGS;

-- [2] Setup · run as lab_a
CREATE TABLE order_memo (id INT PRIMARY KEY, memo VARCHAR(100));
\! (echo "INSERT INTO order_memo VALUES (0, 'first row')" && seq -f ",(%.0f, 'order memo - deliver before noon')" 1 1000) > /tmp/shop_memo.sql
\! ls -l /tmp/shop_memo.sql

-- [3] Reproduce · run as lab_a · expect ERROR 1153
source /tmp/shop_memo.sql
SELECT COUNT(*) FROM order_memo;

-- [4] Check the cause · run as lab_a
SELECT @@SESSION.max_allowed_packet AS session_limit, @@GLOBAL.max_allowed_packet AS global_limit;
\! wc -c /tmp/shop_memo.sql

-- [5] Fix · run as root
SET GLOBAL max_allowed_packet = 64 * 1024 * 1024;
SELECT @@GLOBAL.max_allowed_packet;

-- [6] After the fix · run as lab_a · expect no error
source /tmp/shop_memo.sql
SELECT COUNT(*) FROM order_memo;
```

Actual error output:

```
ERROR 1153 (08S01): Got a packet bigger than 'max_allowed_packet' bytes
ERROR 2013 (HY000): Lost connection to MySQL server during query
```

After the fix:

```
Query OK, 1001 rows affected (0.02 sec)
Records: 1001  Duplicates: 0  Warnings: 0

+----------+
| COUNT(*) |
+----------+
|     1001 |
+----------+
1 row in set (0.00 sec)
```

## 3. The limit was raised, but the connection was opened earlier
<a id="3-open-connection-keeps-old-limit"></a>

Session A was open when the admin (B) ran SET GLOBAL. The two values in A differ: 1048576 for the session, 67108864 for the server. A still fails. Connections kept in an application's pool are in the same position.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1153 · The limit was raised, but the connection was opened earlier
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE order_memo (id INT PRIMARY KEY, memo VARCHAR(100));
\! (echo "INSERT INTO order_memo VALUES (0, 'first row')" && seq -f ",(%.0f, 'order memo - deliver before noon')" 1 30000) > /tmp/shop_memo.sql
\! ls -l /tmp/shop_memo.sql

-- [2] Reproduce · expect ERROR 1153 · 2 sessions open at the same time (B, A), run in this order
-- Session B · run as root
SET GLOBAL max_allowed_packet = 1048576;
-- Session A · run as lab_a
SELECT @@SESSION.max_allowed_packet;
-- Session B · run as root
SET GLOBAL max_allowed_packet = 67108864;
-- Session A · run as lab_a
SELECT @@SESSION.max_allowed_packet AS session_limit, @@GLOBAL.max_allowed_packet AS global_limit;
-- Session A · run as lab_a
source /tmp/shop_memo.sql

-- [3] Check the cause · run as lab_a
SELECT @@SESSION.max_allowed_packet AS session_limit, @@GLOBAL.max_allowed_packet AS global_limit;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT @@SESSION.max_allowed_packet;
\! mysql -h 127.0.0.1 -u lab_a lab_a < /tmp/shop_memo.sql
SELECT COUNT(*) FROM order_memo;
```

Actual error output:

```
[B] Query OK, 0 rows affected (0.00 sec)
[A] +------------------------------+
| @@SESSION.max_allowed_packet |
+------------------------------+
|                      1048576 |
+------------------------------+
1 row in set (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)
[A] +---------------+--------------+
| session_limit | global_limit |
+---------------+--------------+
|       1048576 |     67108864 |
+---------------+--------------+
1 row in set (0.00 sec)
[A] ERROR 1153 (08S01): Got a packet bigger than 'max_allowed_packet' bytes
```

After the fix:

```
+------------------------------+
| @@SESSION.max_allowed_packet |
+------------------------------+
|                     67108864 |
+------------------------------+
1 row in set (0.00 sec)

+----------+
| COUNT(*) |
+----------+
|    30001 |
+----------+
1 row in set (0.00 sec)
```

## 4. SET SESSION max_allowed_packet was refused
<a id="4-set-session-is-read-only"></a>

The script tries to raise the limit for itself. That line fails with ERROR 1621 because the session value is read-only, and the INSERT that follows still meets the 1 MB limit.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1153 · SET SESSION max_allowed_packet was refused
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SET GLOBAL max_allowed_packet = 1048576;

-- [2] Setup · run as lab_a
CREATE TABLE order_memo (id INT PRIMARY KEY, memo VARCHAR(100));
\! (echo "INSERT INTO order_memo VALUES (0, 'first row')" && seq -f ",(%.0f, 'order memo - deliver before noon')" 1 30000) > /tmp/shop_memo.sql
\! ls -l /tmp/shop_memo.sql

-- [3] Reproduce · run as lab_a · expect ERROR 1153
SET SESSION max_allowed_packet = 67108864;
\! mysql -h 127.0.0.1 -u lab_a lab_a < /tmp/shop_memo.sql

-- [4] Check the cause · run as lab_a
SELECT @@SESSION.max_allowed_packet AS session_limit, @@GLOBAL.max_allowed_packet AS global_limit;

-- [5] Fix · run as root
SET GLOBAL max_allowed_packet = 67108864;
SELECT @@GLOBAL.max_allowed_packet;

-- [6] After the fix · run as lab_a · expect no error
\! mysql -h 127.0.0.1 -u lab_a lab_a < /tmp/shop_memo.sql
SELECT COUNT(*) FROM order_memo;
```

Actual error output:

```
ERROR 1621 (HY000): SESSION variable 'max_allowed_packet' is read-only. Use SET GLOBAL to assign the value
ERROR 1153 (08S01): Got a packet bigger than 'max_allowed_packet' bytes
```

After the fix:

```
+----------+
| COUNT(*) |
+----------+
|    30001 |
+----------+
1 row in set (0.00 sec)
```

## 5. It worked until the server restarted
<a id="5-lost-after-restart"></a>

my.cnf says max_allowed_packet=1M. Someone raised it with SET GLOBAL, which lives only in memory. After the restart the server read my.cnf again and the error came back.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1153 · It worked until the server restarted
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
-- my.cnf: [mysqld]
-- max_allowed_packet=1M
-- This setting was added to my.cnf and the MySQL server was restarted before running the SQL below.
SET GLOBAL max_allowed_packet = 67108864;
SELECT @@GLOBAL.max_allowed_packet;
-- The database server was restarted after this step.

-- [2] Setup · run as lab_a
CREATE TABLE order_memo (id INT PRIMARY KEY, memo VARCHAR(100));
\! (echo "INSERT INTO order_memo VALUES (0, 'first row')" && seq -f ",(%.0f, 'order memo - deliver before noon')" 1 30000) > /tmp/shop_memo.sql
\! ls -l /tmp/shop_memo.sql

-- [3] Reproduce · run as lab_a · expect ERROR 1153
\! mysql -h 127.0.0.1 -u lab_a lab_a < /tmp/shop_memo.sql
SELECT COUNT(*) FROM order_memo;

-- [4] Check the cause · run as root
SELECT variable_name, variable_source, variable_path
  FROM performance_schema.variables_info WHERE variable_name = 'max_allowed_packet';
SELECT @@GLOBAL.max_allowed_packet;

-- [5] Fix · run as root
SET PERSIST max_allowed_packet = 67108864;
-- The database server was restarted after this step.

-- [6] After the fix · run as lab_a · expect no error
SELECT @@max_allowed_packet;
\! mysql -h 127.0.0.1 -u lab_a lab_a < /tmp/shop_memo.sql
SELECT COUNT(*) FROM order_memo;
```

Actual error output:

```
ERROR 1153 (08S01): Got a packet bigger than 'max_allowed_packet' bytes
+----------+
| COUNT(*) |
+----------+
|        0 |
+----------+
1 row in set (0.00 sec)
```

After the fix:

```
+----------------------+
| @@max_allowed_packet |
+----------------------+
|             67108864 |
+----------------------+
1 row in set (0.00 sec)

+----------+
| COUNT(*) |
+----------+
|    30001 |
+----------+
1 row in set (0.00 sec)
```

## 6. mysql --max-allowed-packet=64M, but the server still has 1 MB
<a id="6-only-the-client-option-was-raised"></a>

The option on the command line belongs to the mysql client. The server checks its own limit and refuses the file.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1153 · mysql --max-allowed-packet=64M, but the server still has 1 MB
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SET GLOBAL max_allowed_packet = 1048576;

-- [2] Setup · run as lab_a
CREATE TABLE order_memo (id INT PRIMARY KEY, memo VARCHAR(100));
\! (echo "INSERT INTO order_memo VALUES (0, 'first row')" && seq -f ",(%.0f, 'order memo - deliver before noon')" 1 30000) > /tmp/shop_memo.sql
\! ls -l /tmp/shop_memo.sql

-- [3] Reproduce · run as lab_a · expect ERROR 1153
\! mysql -h 127.0.0.1 -u lab_a --max-allowed-packet=64M lab_a < /tmp/shop_memo.sql

-- [4] Check the cause · run as lab_a
\! mysql -h 127.0.0.1 -u lab_a --max-allowed-packet=64M -e "SELECT @@max_allowed_packet" --table

-- [5] Fix · run as root
SET GLOBAL max_allowed_packet = 67108864;
SELECT @@GLOBAL.max_allowed_packet;

-- [6] After the fix · run as lab_a · expect no error
\! mysql -h 127.0.0.1 -u lab_a --max-allowed-packet=64M lab_a < /tmp/shop_memo.sql
SELECT COUNT(*) FROM order_memo;
```

Actual error output:

```
ERROR 1153 (08S01): Got a packet bigger than 'max_allowed_packet' bytes
```

After the fix:

```
+----------+
| COUNT(*) |
+----------+
|    30001 |
+----------+
1 row in set (0.00 sec)
```

## 7. Restoring a mysqldump file made with --hex-blob
<a id="7-dump-with-hex-blob"></a>

--hex-blob writes each byte of a BLOB as two characters. A 700 KB PDF becomes 1.4 MB in the dump. It was stored without trouble, but it cannot be restored into a server with a 1 MB limit.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1153 · Restoring a mysqldump file made with --hex-blob
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.files (id INT PRIMARY KEY, name VARCHAR(50), body LONGBLOB);
INSERT INTO shop.files VALUES (1, 'invoice.pdf', REPEAT('A', 700000));
\! mysqldump --hex-blob shop files > /tmp/shop_files.sql
\! ls -l /tmp/shop_files.sql
SET GLOBAL max_allowed_packet = 1048576;

-- [2] Reproduce · run as lab_a · expect ERROR 1153
\! mysql -h 127.0.0.1 -u lab_a lab_a < /tmp/shop_files.sql

-- [3] Check the cause · run as root
SELECT id, name, LENGTH(body) AS stored_bytes, LENGTH(HEX(body)) AS bytes_in_dump,
       @@GLOBAL.max_allowed_packet AS global_limit FROM shop.files;

-- [4] Fix · run as root
SET GLOBAL max_allowed_packet = 67108864;
SELECT @@GLOBAL.max_allowed_packet;

-- [5] After the fix · run as lab_a · expect no error
\! mysql -h 127.0.0.1 -u lab_a lab_a < /tmp/shop_files.sql
SELECT id, name, LENGTH(body) FROM files;
```

Actual error output:

```
ERROR 1153 (08S01): Got a packet bigger than 'max_allowed_packet' bytes
```

After the fix:

```
+----+-------------+--------------+
| id | name        | LENGTH(body) |
+----+-------------+--------------+
|  1 | invoice.pdf |       700000 |
+----+-------------+--------------+
1 row in set (0.00 sec)
```

## 8. The dump packs too many rows into each INSERT
<a id="8-dump-with-large-net-buffer"></a>

This dump was made with --net-buffer-length=16M, so all 40,000 rows are in a single INSERT.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1153 · The dump packs too many rows into each INSERT
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, note VARCHAR(100));
SET SESSION cte_max_recursion_depth = 100000;
INSERT INTO shop.orders WITH RECURSIVE r(n) AS (SELECT 1 UNION ALL SELECT n + 1 FROM r WHERE n < 40000) SELECT n, 'order memo - deliver before noon' FROM r;
\! mysqldump --net-buffer-length=16M shop orders > /tmp/shop_orders.sql
SET GLOBAL max_allowed_packet = 1048576;

-- [2] Reproduce · run as lab_a · expect ERROR 1153
\! mysql -h 127.0.0.1 -u lab_a lab_a < /tmp/shop_orders.sql

-- [3] Check the cause · run as lab_a
SELECT @@SESSION.max_allowed_packet AS session_limit, @@GLOBAL.max_allowed_packet AS global_limit;
\! grep -c "INSERT INTO" /tmp/shop_orders.sql
\! wc -L /tmp/shop_orders.sql

-- [4] Fix · run as root
\! mysqldump --net-buffer-length=512K shop orders > /tmp/shop_orders.sql
\! grep -c "INSERT INTO" /tmp/shop_orders.sql
\! wc -L /tmp/shop_orders.sql

-- [5] After the fix · run as lab_a · expect no error
\! mysql -h 127.0.0.1 -u lab_a lab_a < /tmp/shop_orders.sql
SELECT COUNT(*) FROM orders;
```

Actual error output:

```
ERROR 1153 (08S01): Got a packet bigger than 'max_allowed_packet' bytes
```

After the fix:

```
+----------+
| COUNT(*) |
+----------+
|    40000 |
+----------+
1 row in set (0.00 sec)
```

## 9. A file is uploaded as a 0x... literal
<a id="9-file-sent-as-hex-literal"></a>

The program puts a 600 KB file into the SQL text as hex. The text is twice the size of the file, so a file well under the limit still fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1153 · A file is uploaded as a 0x... literal
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE files (id INT PRIMARY KEY, body LONGBLOB);
\! mysql -h 127.0.0.1 -u lab_a -N -e "SELECT CONCAT('INSERT INTO files VALUES (1, 0x', HEX(REPEAT('A', 600000)), ')')" > /tmp/shop_hex.sql
\! mysql -h 127.0.0.1 -u lab_a -N -e "SELECT CONCAT('INSERT INTO files VALUES (1, FROM_BASE64(''', TO_BASE64(REPEAT('A', 600000)), '''))')" > /tmp/shop_base64.sql

-- [2] Setup · run as root
SET GLOBAL max_allowed_packet = 1048576;

-- [3] Reproduce · run as lab_a · expect ERROR 1153
\! mysql -h 127.0.0.1 -u lab_a lab_a < /tmp/shop_hex.sql

-- [4] Check the cause · run as lab_a
SELECT @@max_allowed_packet;
\! wc -c /tmp/shop_hex.sql /tmp/shop_base64.sql

-- [5] Fix: run the corrected statement · run as lab_a · expect no error
\! mysql -h 127.0.0.1 -u lab_a lab_a < /tmp/shop_base64.sql
SELECT id, LENGTH(body) FROM files;
```

Actual error output:

```
ERROR 1153 (08S01): Got a packet bigger than 'max_allowed_packet' bytes
```

After the fix:

```
+----+--------------+
| id | LENGTH(body) |
+----+--------------+
|  1 |       600000 |
+----+--------------+
1 row in set (0.00 sec)
```

## 10. A CSV file was turned into one big INSERT
<a id="10-csv-as-one-insert"></a>

A script built one INSERT from 30,000 CSV lines. Every further line brings it closer to the limit.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1153 · A CSV file was turned into one big INSERT
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SET GLOBAL max_allowed_packet = 1048576;
SET GLOBAL local_infile = ON;

-- [2] Setup · run as lab_a
CREATE TABLE order_memo (id INT PRIMARY KEY, memo VARCHAR(100));
\! (echo "INSERT INTO order_memo VALUES (0, 'first row')" && seq -f ",(%.0f, 'order memo - deliver before noon')" 1 30000) > /tmp/shop_memo.sql
\! ls -l /tmp/shop_memo.sql
\! seq -f "%.0f,order memo - deliver before noon" 1 30000 > /tmp/shop_memo.csv

-- [3] Reproduce · run as lab_a · expect ERROR 1153
\! mysql -h 127.0.0.1 -u lab_a lab_a < /tmp/shop_memo.sql
SELECT COUNT(*) FROM order_memo;

-- [4] Check the cause · run as lab_a
SELECT @@max_allowed_packet;
\! wc -c /tmp/shop_memo.sql /tmp/shop_memo.csv

-- [5] Fix: run the corrected statement · run as lab_a · expect no error
\! mysql -h 127.0.0.1 -u lab_a --local-infile=1 lab_a -e "LOAD DATA LOCAL INFILE '/tmp/shop_memo.csv' INTO TABLE order_memo FIELDS TERMINATED BY ','"
SELECT COUNT(*) FROM order_memo;
```

Actual error output:

```
ERROR 1153 (08S01): Got a packet bigger than 'max_allowed_packet' bytes
+----------+
| COUNT(*) |
+----------+
|        0 |
+----------+
1 row in set (0.00 sec)
```

After the fix:

```
+----------+
| COUNT(*) |
+----------+
|    30000 |
+----------+
1 row in set (0.00 sec)
```

## 11. WHERE order_no IN (...) with 100,000 numbers
<a id="11-long-in-list"></a>

A SELECT can be too large as well. The program read order numbers with one query and pasted all of them into the next.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1153 · WHERE order_no IN (...) with 100,000 numbers
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SET GLOBAL max_allowed_packet = 1048576;

-- [2] Setup · run as lab_a
CREATE TABLE orders (order_no BIGINT PRIMARY KEY, batch_id INT, KEY (batch_id));
INSERT INTO orders VALUES (202600000001, 7), (202600000002, 7), (202600000003, 8);
\! (echo "SELECT COUNT(*) FROM orders WHERE order_no IN (0" && seq -f ",%.0f" 202600000001 202600100000 && echo ")") > /tmp/shop_in.sql

-- [3] Reproduce · run as lab_a · expect ERROR 1153
\! mysql -h 127.0.0.1 -u lab_a lab_a < /tmp/shop_in.sql

-- [4] Check the cause · run as lab_a
SELECT @@max_allowed_packet;
\! wc /tmp/shop_in.sql

-- [5] Fix: run the corrected statement · run as lab_a · expect no error
SELECT COUNT(*) FROM orders WHERE order_no IN (SELECT order_no FROM orders WHERE batch_id = 7);
```

Actual error output:

```
ERROR 1153 (08S01): Got a packet bigger than 'max_allowed_packet' bytes
```

After the fix:

```
+----------+
| COUNT(*) |
+----------+
|        2 |
+----------+
1 row in set (0.00 sec)
```

## 12. Bulk UPDATE with CASE id WHEN ... for 70,000 rows
<a id="12-bulk-update-with-case-when"></a>

Some batch code updates many rows with one long CASE id WHEN 1 THEN ... WHEN 2 THEN .... Every row adds another WHEN.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1153 · Bulk UPDATE with CASE id WHEN ... for 70,000 rows
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SET GLOBAL max_allowed_packet = 1048576;

-- [2] Setup · run as lab_a
SET SESSION cte_max_recursion_depth = 100000;
CREATE TABLE stock (id INT PRIMARY KEY, qty INT);
INSERT INTO stock WITH RECURSIVE r(n) AS (SELECT 1 UNION ALL SELECT n + 1 FROM r WHERE n < 70000) SELECT n, 0 FROM r;
CREATE TABLE stock_count (id INT PRIMARY KEY, qty INT);
INSERT INTO stock_count SELECT id, 5 FROM stock;
\! (echo "UPDATE stock SET qty = CASE id" && seq -f "WHEN %.0f THEN 5" 1 70000 && echo "END") > /tmp/shop_case.sql

-- [3] Reproduce · run as lab_a · expect ERROR 1153
\! mysql -h 127.0.0.1 -u lab_a lab_a < /tmp/shop_case.sql

-- [4] Check the cause · run as lab_a
SELECT @@max_allowed_packet;
\! wc /tmp/shop_case.sql

-- [5] Fix: run the corrected statement · run as lab_a · expect no error
UPDATE stock s JOIN stock_count c ON c.id = s.id SET s.qty = c.qty;
```

Actual error output:

```
ERROR 1153 (08S01): Got a packet bigger than 'max_allowed_packet' bytes
```

After the fix:

```
Query OK, 70000 rows affected (0.20 sec)
Rows matched: 70000  Changed: 70000  Warnings: 0
```

## 13. DELIMITER $$ was never changed back to ;
<a id="13-delimiter-not-changed-back"></a>

The script creates a procedure with DELIMITER $$ and then continues with 3,000 ordinary INSERTs. Without DELIMITER ;, the client no longer treats ; as the end and sends all of them as one statement.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1153 · DELIMITER $$ was never changed back to ;
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, note VARCHAR(400));
SET SESSION cte_max_recursion_depth = 100000;
INSERT INTO shop.orders WITH RECURSIVE r(n) AS (SELECT 1 UNION ALL SELECT n + 1 FROM r WHERE n < 3000) SELECT n, RPAD('order memo ', 400, '-') FROM r;
\! mysqldump --skip-extended-insert --skip-add-locks --no-create-info --compact shop orders > /tmp/shop_rows.sql
SET GLOBAL max_allowed_packet = 1048576;

-- [2] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, note VARCHAR(400));
\! (echo 'DELIMITER $$' && echo 'DROP PROCEDURE IF EXISTS order_count $$' && echo 'CREATE PROCEDURE order_count() SELECT COUNT(*) FROM orders $$' && cat /tmp/shop_rows.sql) > /tmp/shop_restore.sql

-- [3] Reproduce · run as lab_a · expect ERROR 1153
\! mysql -h 127.0.0.1 -u lab_a lab_a < /tmp/shop_restore.sql

-- [4] Check the cause · run as lab_a
SELECT @@max_allowed_packet;
\! wc -c /tmp/shop_restore.sql && cut -c 1-70 /tmp/shop_restore.sql | head -n 5

-- [5] Fix: run the corrected statement · run as lab_a · expect no error
DROP PROCEDURE IF EXISTS order_count;
DELIMITER $$
CREATE PROCEDURE order_count() SELECT COUNT(*) FROM orders $$
DELIMITER ;
\! mysql -h 127.0.0.1 -u lab_a lab_a < /tmp/shop_rows.sql
CALL order_count();
```

Actual error output:

```
ERROR 1153 (08S01): Got a packet bigger than 'max_allowed_packet' bytes
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

Query OK, 0 rows affected (0.00 sec)

+----------+
| COUNT(*) |
+----------+
|     3000 |
+----------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

---
Source: [ErrorFixLab — 1153](https://errorfixlab.96ssg.com/en/mysql-1153/). Outputs are copied from the verification run, not written by hand.
