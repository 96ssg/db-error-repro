# MySQL ERROR 1238 (HY000): Variable 'innodb_log_file_size' is a read only variable

The variable can only be set at server startup, so SET GLOBAL cannot change it.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-31

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1238/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1238/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1238/)

## Causes

1. [Tried to resize the redo log with innodb_log_file_size](#1-innodb-log-file-size)
2. [Trying to clear secure_file_priv because LOAD DATA / INTO OUTFILE is blocked](#2-secure-file-priv)
3. [Trying to change lower_case_table_names after a table-name case mismatch](#3-lower-case-table-names)
4. [Tried to switch off binary logging with SET GLOBAL log_bin](#4-log-bin-for-bulk-load)
5. [Trying to lower innodb_ft_min_token_size so two-letter words are searchable](#5-ft-min-token-size)
6. [Trying to set ngram_token_size to 1 for single-character search](#6-ngram-token-size)
7. [Trying to change innodb_buffer_pool_instances while tuning memory](#7-buffer-pool-instances)
8. [Using SET PERSIST on a read-only variable](#8-set-persist-read-only)
9. [Trying to change log_error to get an error log file](#9-log-error-path)

## 1. Tried to resize the redo log with innodb_log_file_size
<a id="1-innodb-log-file-size"></a>

Many tuning guides still say to raise innodb_log_file_size. On MySQL 8.4 it is read-only at runtime.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1238 · Tried to resize the redo log with innodb_log_file_size
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as root · expect ERROR 1238
SET GLOBAL innodb_log_file_size = 268435456;

-- [2] Check the cause · run as root
SELECT @@innodb_log_file_size, @@innodb_redo_log_capacity;

-- [3] Fix · run as root
SET GLOBAL innodb_redo_log_capacity = 268435456;
SELECT @@innodb_redo_log_capacity;

-- [4] After the fix · run as root · expect no error
SET GLOBAL innodb_redo_log_capacity = 268435456;
SELECT @@innodb_redo_log_capacity;
```

Actual error output:

```
ERROR 1238 (HY000): Variable 'innodb_log_file_size' is a read only variable
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+----------------------------+
| @@innodb_redo_log_capacity |
+----------------------------+
|                  268435456 |
+----------------------------+
1 row in set (0.00 sec)
```

## 2. Trying to clear secure_file_priv because LOAD DATA / INTO OUTFILE is blocked
<a id="2-secure-file-priv"></a>

A common answer to a blocked INTO OUTFILE is "set secure_file_priv to empty", but it can't be changed at runtime. In this container, exporting to /tmp/r.csv failed with ERROR 1290 (separate run).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1238 · Trying to clear secure_file_priv because LOAD DATA / INTO OUTFILE is blocked
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 1200), (2, 3400), (3, 560);

-- [2] Reproduce · run as root · expect ERROR 1238
SET GLOBAL secure_file_priv = '';

-- [3] Check the cause · run as root
SELECT @@secure_file_priv;
SELECT VARIABLE_NAME, VARIABLE_SOURCE FROM performance_schema.variables_info WHERE VARIABLE_NAME = 'secure_file_priv';

-- [4] Fix: run the corrected statement · run as root · expect no error
SET @f = CONCAT('/var/lib/mysql-files/orders_', REPLACE(UUID(), '-', ''), '.csv');
SET @s = CONCAT('SELECT id, amount FROM shop.orders INTO OUTFILE ''', @f, ''' FIELDS TERMINATED BY '',''');
PREPARE st FROM @s;
EXECUTE st;
DEALLOCATE PREPARE st;
SELECT LOAD_FILE(@f) AS file_content;
```

Actual error output:

```
ERROR 1238 (HY000): Variable 'secure_file_priv' is a read only variable
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
Statement prepared

Query OK, 3 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+----------------------+
| file_content         |
+----------------------+
| 1,1200
2,3400
3,560
 |
+----------------------+
1 row in set (0.00 sec)
```

## 3. Trying to change lower_case_table_names after a table-name case mismatch
<a id="3-lower-case-table-names"></a>

MySQL on Linux defaults to 0, so Orders and orders are different tables. This bites when SQL written on Windows moves to Linux. The value is fixed when the data directory is initialized.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1238 · Trying to change lower_case_table_names after a table-name case mismatch
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.Orders (id INT PRIMARY KEY, amount INT);
INSERT INTO shop.Orders VALUES (1, 1200);

-- [2] Reproduce · run as root · expect ERROR 1238
SET GLOBAL lower_case_table_names = 1;

-- [3] Check the cause · run as root
SELECT @@lower_case_table_names;
SELECT TABLE_NAME FROM information_schema.TABLES WHERE TABLE_SCHEMA = 'shop';

-- [4] Fix: run the corrected statement · run as root · expect no error
SELECT COUNT(*) FROM shop.Orders;
```

Actual error output:

```
ERROR 1238 (HY000): Variable 'lower_case_table_names' is a read only variable
```

After the fix:

```
+----------+
| COUNT(*) |
+----------+
|        1 |
+----------+
1 row in set (0.00 sec)
```

## 4. Tried to switch off binary logging with SET GLOBAL log_bin
<a id="4-log-bin-for-bulk-load"></a>

log_bin only reports whether binary logging was enabled at startup. It cannot be switched with SET.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1238 · Tried to switch off binary logging with SET GLOBAL log_bin
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.import_rows (id INT PRIMARY KEY, val VARCHAR(20));

-- [2] Reproduce · run as root · expect ERROR 1238
SET GLOBAL log_bin = OFF;

-- [3] Fix · run as root
SET SESSION sql_log_bin = 0;
INSERT INTO shop.import_rows VALUES (1, 'a'), (2, 'b');
SET SESSION sql_log_bin = 1;
SELECT COUNT(*) FROM shop.import_rows;

-- [4] After the fix · run as root · expect no error
SET SESSION sql_log_bin = 0;
INSERT INTO shop.import_rows VALUES (3, 'c');
SET SESSION sql_log_bin = 1;
SELECT COUNT(*) FROM shop.import_rows;
```

Actual error output:

```
ERROR 1238 (HY000): Variable 'log_bin' is a read only variable
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+----------+
| COUNT(*) |
+----------+
|        3 |
+----------+
1 row in set (0.00 sec)
```

## 5. Trying to lower innodb_ft_min_token_size so two-letter words are searchable
<a id="5-ft-min-token-size"></a>

The default InnoDB full-text parser doesn't index words shorter than three characters, which is why abbreviations like db return nothing.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1238 · Trying to lower innodb_ft_min_token_size so two-letter words are searchable
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.tickets (id INT PRIMARY KEY, body VARCHAR(100), FULLTEXT KEY ft_body (body)) ENGINE=InnoDB;
INSERT INTO shop.tickets VALUES (1, 'db error log'), (2, 'sql tuning'), (3, 'backup job');

-- [2] Reproduce · run as root · expect ERROR 1238
SET GLOBAL innodb_ft_min_token_size = 2;

-- [3] Check the cause · run as root
SELECT @@innodb_ft_min_token_size;
SELECT id FROM shop.tickets WHERE MATCH(body) AGAINST('db');

-- [4] Fix · run as root
ALTER TABLE shop.tickets DROP INDEX ft_body;
ALTER TABLE shop.tickets ADD FULLTEXT KEY ft_body (body) WITH PARSER ngram;

-- [5] After the fix · run as root · expect no error
SELECT id, body FROM shop.tickets WHERE MATCH(body) AGAINST('db');
```

Actual error output:

```
ERROR 1238 (HY000): Variable 'innodb_ft_min_token_size' is a read only variable
```

After the fix:

```
+----+--------------+
| id | body         |
+----+--------------+
|  1 | db error log |
+----+--------------+
1 row in set (0.00 sec)
```

## 6. Trying to set ngram_token_size to 1 for single-character search
<a id="6-ngram-token-size"></a>

With the ngram parser (common for Korean, Japanese and Chinese text), tokens are two characters by default. A one-character MATCH finds nothing, and lowering the value hits 1238.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1238 · Trying to set ngram_token_size to 1 for single-character search
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.memos (id INT PRIMARY KEY, body VARCHAR(100), FULLTEXT KEY ft_body (body) WITH PARSER ngram) ENGINE=InnoDB;
INSERT INTO shop.memos VALUES (1, '재고 부족'), (2, '입고 완료'), (3, '출하 대기');

-- [2] Reproduce · run as root · expect ERROR 1238
SET GLOBAL ngram_token_size = 1;

-- [3] Check the cause · run as root
SELECT @@ngram_token_size;
SELECT id FROM shop.memos WHERE MATCH(body) AGAINST('고');
SELECT id FROM shop.memos WHERE MATCH(body) AGAINST('재고');

-- [4] Fix: run the corrected statement · run as root · expect no error
SELECT id, body FROM shop.memos WHERE body LIKE '%고%';
```

Actual error output:

```
ERROR 1238 (HY000): Variable 'ngram_token_size' is a read only variable
```

After the fix:

```
+----+---------------+
| id | body          |
+----+---------------+
|  1 | 재고 부족     |
|  2 | 입고 완료     |
+----+---------------+
2 rows in set (0.00 sec)
```

## 7. Trying to change innodb_buffer_pool_instances while tuning memory
<a id="7-buffer-pool-instances"></a>

The number of buffer pool instances is set at startup. The buffer pool size itself, however, can change at runtime.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1238 · Trying to change innodb_buffer_pool_instances while tuning memory
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as root · expect ERROR 1238
SET GLOBAL innodb_buffer_pool_instances = 8;

-- [2] Check the cause · run as root
SELECT @@innodb_buffer_pool_instances, @@innodb_buffer_pool_size, @@innodb_buffer_pool_chunk_size;

-- [3] Fix · run as root
SET GLOBAL innodb_buffer_pool_size = 268435456;
SELECT @@innodb_buffer_pool_size;

-- [4] After the fix · run as root · expect no error
SHOW STATUS LIKE 'Innodb_buffer_pool_resize_status';
SET GLOBAL innodb_buffer_pool_size = 134217728;
SELECT @@innodb_buffer_pool_size;
```

Actual error output:

```
ERROR 1238 (HY000): Variable 'innodb_buffer_pool_instances' is a read only variable
```

After the fix:

```
+----------------------------------+----------------------------------------------------+
| Variable_name                    | Value                                              |
+----------------------------------+----------------------------------------------------+
| Innodb_buffer_pool_resize_status | Completed resizing buffer pool at 261231  0:33:30. |
+----------------------------------+----------------------------------------------------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+---------------------------+
| @@innodb_buffer_pool_size |
+---------------------------+
|                 134217728 |
+---------------------------+
1 row in set (0.00 sec)
```

## 8. Using SET PERSIST on a read-only variable
<a id="8-set-persist-read-only"></a>

SET PERSIST changes the current value and saves it, so it fails with 1238 on variables whose current value can't change. SET PERSIST_ONLY only saves.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1238 · Using SET PERSIST on a read-only variable
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as root · expect ERROR 1238
SET PERSIST innodb_autoinc_lock_mode = 1;

-- [2] Check the cause · run as root
SELECT @@innodb_autoinc_lock_mode;
SELECT VARIABLE_NAME, VARIABLE_SOURCE FROM performance_schema.variables_info WHERE VARIABLE_NAME = 'innodb_autoinc_lock_mode';

-- [3] Fix: run the corrected statement · run as root · expect no error
SET PERSIST_ONLY innodb_autoinc_lock_mode = 1;
SELECT VARIABLE_NAME, VARIABLE_VALUE FROM performance_schema.persisted_variables WHERE VARIABLE_NAME = 'innodb_autoinc_lock_mode';
SELECT @@innodb_autoinc_lock_mode;
RESET PERSIST innodb_autoinc_lock_mode;
```

Actual error output:

```
ERROR 1238 (HY000): Variable 'innodb_autoinc_lock_mode' is a read only variable
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+--------------------------+----------------+
| VARIABLE_NAME            | VARIABLE_VALUE |
+--------------------------+----------------+
| innodb_autoinc_lock_mode | 1              |
+--------------------------+----------------+
1 row in set (0.00 sec)

+----------------------------+
| @@innodb_autoinc_lock_mode |
+----------------------------+
|                          2 |
+----------------------------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 9. Trying to change log_error to get an error log file
<a id="9-log-error-path"></a>

The error log destination is set at startup. The official Docker image sends it to stderr, so people looking for a file often try to change the path.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1238 · Trying to change log_error to get an error log file
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as root · expect ERROR 1238
SET GLOBAL log_error = '/var/log/mysql/error.log';

-- [2] Check the cause · run as root
SELECT @@log_error, @@log_error_verbosity;

-- [3] Fix: run the corrected statement · run as root · expect no error
SELECT PRIO, ERROR_CODE, SUBSYSTEM FROM performance_schema.error_log WHERE PRIO IN ('System', 'Warning') ORDER BY LOGGED LIMIT 3;
```

Actual error output:

```
ERROR 1238 (HY000): Variable 'log_error' is a read only variable
```

After the fix:

```
+--------+------------+-----------+
| PRIO   | ERROR_CODE | SUBSYSTEM |
+--------+------------+-----------+
| System | MY-015015  | Server    |
| System | MY-010116  | Server    |
| System | MY-015150  | Server    |
+--------+------------+-----------+
3 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1238](https://errorfixlab.96ssg.com/en/mysql-1238/). Outputs are copied from the verification run, not written by hand.
