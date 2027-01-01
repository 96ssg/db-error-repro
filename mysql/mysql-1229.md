# MySQL ERROR 1229 (HY000): Variable is a GLOBAL variable and should be set with SET GLOBAL

The variable only exists at server (global) level, but the SET statement had no GLOBAL, so MySQL tried to set it for the session.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2027-01-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1229/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1229/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1229/)

## Causes

1. [SET max_connections = ... without GLOBAL](#1-max-connections-without-global)
2. [SET slow_query_log = ON without GLOBAL](#2-slow-query-log-without-global)
3. [SET @@max_connections (the @@ prefix alone means session)](#3-at-at-prefix-is-session)
4. [SET general_log = ON to trace queries](#4-general-log-on)
5. [SET log_bin_trust_function_creators = 1 (the ERROR 1419 workaround)](#5-log-bin-trust-function-creators)
6. [SET local_infile = 1 before LOAD DATA LOCAL INFILE](#6-local-infile)
7. [SET innodb_buffer_pool_size = ... to resize the buffer pool](#7-innodb-buffer-pool-size)
8. [SET innodb_flush_log_at_trx_commit = 2 for a bulk load](#8-innodb-flush-log-at-trx-commit)
9. [SET event_scheduler = ON when events do not run](#9-event-scheduler)
10. [SET max_connect_errors = 10000 (and wanting it to survive a restart)](#10-max-connect-errors-persist)
11. [One SET that mixes a global-only and a session variable](#11-mixed-assignment-list)
12. [SET SESSION table_open_cache = ...](#12-explicit-session-keyword)
13. [A stored procedure that runs SET max_connections](#13-inside-stored-procedure)
14. [An application account runs SET binlog_expire_logs_seconds](#14-app-account-without-admin)

## 1. SET max_connections = ... without GLOBAL
<a id="1-max-connections-without-global"></a>

max_connections is a server-wide limit. SET max_connections = 300; tries to set it for this session only, which is not possible.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1229 · SET max_connections = ... without GLOBAL
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SELECT @@GLOBAL.max_connections;

-- [2] Reproduce · run as root · expect ERROR 1229
SET max_connections = 300;

-- [3] Check the cause · run as root
SELECT VARIABLE_NAME, VARIABLE_VALUE
FROM performance_schema.global_variables
WHERE VARIABLE_NAME = 'max_connections';

-- [4] Fix · run as root
SET GLOBAL max_connections = 300;

-- [5] After the fix · run as root · expect no error
SELECT @@GLOBAL.max_connections;
```

Actual error output:

```
ERROR 1229 (HY000): Variable 'max_connections' is a GLOBAL variable and should be set with SET GLOBAL
```

After the fix:

```
+--------------------------+
| @@GLOBAL.max_connections |
+--------------------------+
|                      300 |
+--------------------------+
1 row in set (0.00 sec)
```

## 2. SET slow_query_log = ON without GLOBAL
<a id="2-slow-query-log-without-global"></a>

slow_query_log is global-only, so the first line fails with 1229. The second line SET long_query_time = 1; succeeded because that variable also has a session value, but it only applies to this session.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1229 · SET slow_query_log = ON without GLOBAL
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SELECT @@GLOBAL.slow_query_log, @@GLOBAL.long_query_time;

-- [2] Reproduce · run as root · expect ERROR 1229
SET slow_query_log = ON;
SET long_query_time = 1;

-- [3] Fix · run as root
SET GLOBAL slow_query_log = ON;
SET GLOBAL long_query_time = 1;

-- [4] After the fix · run as root · expect no error
SELECT @@GLOBAL.slow_query_log, @@GLOBAL.long_query_time;
```

Actual error output:

```
ERROR 1229 (HY000): Variable 'slow_query_log' is a GLOBAL variable and should be set with SET GLOBAL
Query OK, 0 rows affected (0.00 sec)
```

After the fix:

```
+-------------------------+--------------------------+
| @@GLOBAL.slow_query_log | @@GLOBAL.long_query_time |
+-------------------------+--------------------------+
|                       1 |                 1.000000 |
+-------------------------+--------------------------+
1 row in set (0.00 sec)
```

## 3. SET @@max_connections (the @@ prefix alone means session)
<a id="3-at-at-prefix-is-session"></a>

@@max_connections without GLOBAL. still targets the session value, so SET @@max_connections = 300; fails exactly like plain SET.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1229 · SET @@max_connections (the @@ prefix alone means session)
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SELECT @@GLOBAL.max_connections, @@SESSION.wait_timeout;

-- [2] Reproduce · run as root · expect ERROR 1229
SET @@max_connections = 300;

-- [3] Check the cause · run as root
SELECT VARIABLE_NAME, VARIABLE_VALUE
FROM performance_schema.session_variables
WHERE VARIABLE_NAME IN ('max_connections', 'wait_timeout');

-- [4] Fix · run as root
SET @@GLOBAL.max_connections = 300;

-- [5] After the fix · run as root · expect no error
SELECT @@GLOBAL.max_connections;
```

Actual error output:

```
ERROR 1229 (HY000): Variable 'max_connections' is a GLOBAL variable and should be set with SET GLOBAL
```

After the fix:

```
+--------------------------+
| @@GLOBAL.max_connections |
+--------------------------+
|                      300 |
+--------------------------+
1 row in set (0.00 sec)
```

## 4. SET general_log = ON to trace queries
<a id="4-general-log-on"></a>

The general query log is one log for the whole server, so general_log has no session value.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1229 · SET general_log = ON to trace queries
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SELECT @@GLOBAL.general_log, @@GLOBAL.log_output;

-- [2] Reproduce · run as root · expect ERROR 1229
SET general_log = ON;

-- [3] Check the cause · run as root
SHOW SESSION VARIABLES LIKE 'general_log%';

-- [4] Fix · run as root
SET GLOBAL general_log = ON;

-- [5] After the fix · run as root · expect no error
SELECT @@GLOBAL.general_log, @@GLOBAL.log_output;
```

Actual error output:

```
ERROR 1229 (HY000): Variable 'general_log' is a GLOBAL variable and should be set with SET GLOBAL
```

After the fix:

```
+----------------------+---------------------+
| @@GLOBAL.general_log | @@GLOBAL.log_output |
+----------------------+---------------------+
|                    1 | FILE                |
+----------------------+---------------------+
1 row in set (0.00 sec)
```

## 5. SET log_bin_trust_function_creators = 1 (the ERROR 1419 workaround)
<a id="5-log-bin-trust-function-creators"></a>

This is the setting people reach for when CREATE FUNCTION fails with ERROR 1419 on a server with binary logging. It is global-only, so plain SET gives 1229.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1229 · SET log_bin_trust_function_creators = 1 (the ERROR 1419 workaround)
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SELECT @@GLOBAL.log_bin, @@GLOBAL.log_bin_trust_function_creators;

-- [2] Reproduce · run as root · expect ERROR 1229
SET log_bin_trust_function_creators = 1;

-- [3] Check the cause · run as root
SELECT VARIABLE_NAME, VARIABLE_VALUE
FROM performance_schema.global_variables
WHERE VARIABLE_NAME IN ('log_bin', 'log_bin_trust_function_creators');

-- [4] Fix · run as root
SET GLOBAL log_bin_trust_function_creators = 1;

-- [5] After the fix · run as root · expect no error
SELECT @@GLOBAL.log_bin_trust_function_creators;
```

Actual error output:

```
ERROR 1229 (HY000): Variable 'log_bin_trust_function_creators' is a GLOBAL variable and should be set with SET GLOBAL
```

After the fix:

```
+------------------------------------------+
| @@GLOBAL.log_bin_trust_function_creators |
+------------------------------------------+
|                                        1 |
+------------------------------------------+
1 row in set, 1 warning (0.00 sec)
```

## 6. SET local_infile = 1 before LOAD DATA LOCAL INFILE
<a id="6-local-infile"></a>

local_infile decides whether the server accepts LOAD DATA LOCAL at all, so it is global-only.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1229 · SET local_infile = 1 before LOAD DATA LOCAL INFILE
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SELECT @@GLOBAL.local_infile;

-- [2] Reproduce · run as root · expect ERROR 1229
SET local_infile = 1;

-- [3] Check the cause · run as root
SHOW GLOBAL VARIABLES LIKE 'local_infile';

-- [4] Fix · run as root
SET GLOBAL local_infile = 1;

-- [5] After the fix · run as root · expect no error
SHOW GLOBAL VARIABLES LIKE 'local_infile';
```

Actual error output:

```
ERROR 1229 (HY000): Variable 'local_infile' is a GLOBAL variable and should be set with SET GLOBAL
```

After the fix:

```
+---------------+-------+
| Variable_name | Value |
+---------------+-------+
| local_infile  | ON    |
+---------------+-------+
1 row in set (0.00 sec)
```

## 7. SET innodb_buffer_pool_size = ... to resize the buffer pool
<a id="7-innodb-buffer-pool-size"></a>

The buffer pool is shared memory for the whole server. It can be resized online, but only with SET GLOBAL.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1229 · SET innodb_buffer_pool_size = ... to resize the buffer pool
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SELECT @@GLOBAL.innodb_buffer_pool_size / 1024 / 1024 AS mb;

-- [2] Reproduce · run as root · expect ERROR 1229
SET innodb_buffer_pool_size = 268435456;

-- [3] Check the cause · run as root
SHOW GLOBAL STATUS LIKE 'Innodb_buffer_pool_resize_status_code';

-- [4] Fix · run as root
SET GLOBAL innodb_buffer_pool_size = 268435456;

-- [5] After the fix · run as root · expect no error
SELECT @@GLOBAL.innodb_buffer_pool_size / 1024 / 1024 AS mb;
SHOW GLOBAL STATUS LIKE 'Innodb_buffer_pool_resize_status_code';
```

Actual error output:

```
ERROR 1229 (HY000): Variable 'innodb_buffer_pool_size' is a GLOBAL variable and should be set with SET GLOBAL
```

After the fix:

```
+--------------+
| mb           |
+--------------+
| 256.00000000 |
+--------------+
1 row in set (0.00 sec)

+---------------------------------------+-------+
| Variable_name                         | Value |
+---------------------------------------+-------+
| Innodb_buffer_pool_resize_status_code | 0     |
+---------------------------------------+-------+
1 row in set (0.00 sec)
```

## 8. SET innodb_flush_log_at_trx_commit = 2 for a bulk load
<a id="8-innodb-flush-log-at-trx-commit"></a>

Lowering this to 2 to speed up a big import is common, but it changes redo log flushing for every transaction on the server, so it is global-only.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1229 · SET innodb_flush_log_at_trx_commit = 2 for a bulk load
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SELECT @@GLOBAL.innodb_flush_log_at_trx_commit;

-- [2] Reproduce · run as root · expect ERROR 1229
SET innodb_flush_log_at_trx_commit = 2;

-- [3] Fix · run as root
SET GLOBAL innodb_flush_log_at_trx_commit = 2;

-- [4] After the fix · run as root · expect no error
SELECT @@GLOBAL.innodb_flush_log_at_trx_commit;
```

Actual error output:

```
ERROR 1229 (HY000): Variable 'innodb_flush_log_at_trx_commit' is a GLOBAL variable and should be set with SET GLOBAL
```

After the fix:

```
+-----------------------------------------+
| @@GLOBAL.innodb_flush_log_at_trx_commit |
+-----------------------------------------+
|                                       2 |
+-----------------------------------------+
1 row in set (0.00 sec)
```

## 9. SET event_scheduler = ON when events do not run
<a id="9-event-scheduler"></a>

We turned the scheduler off with SET GLOBAL first. Turning it back on without GLOBAL fails, because there is only one scheduler thread for the server.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1229 · SET event_scheduler = ON when events do not run
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SET GLOBAL event_scheduler = OFF;

-- [2] Reproduce · run as root · expect ERROR 1229
SET event_scheduler = ON;

-- [3] Check the cause · run as root
SELECT COUNT(*) AS scheduler_threads
FROM information_schema.processlist
WHERE user = 'event_scheduler';

-- [4] Fix · run as root
SET GLOBAL event_scheduler = ON;

-- [5] After the fix · run as root · expect no error
SELECT @@GLOBAL.event_scheduler;
SELECT user, command FROM information_schema.processlist WHERE user = 'event_scheduler';
```

Actual error output:

```
ERROR 1229 (HY000): Variable 'event_scheduler' is a GLOBAL variable and should be set with SET GLOBAL
```

After the fix:

```
+--------------------------+
| @@GLOBAL.event_scheduler |
+--------------------------+
| ON                       |
+--------------------------+
1 row in set (0.00 sec)

+-----------------+---------+
| user            | command |
+-----------------+---------+
| event_scheduler | Daemon  |
+-----------------+---------+
1 row in set, 1 warning (0.00 sec)
```

## 10. SET max_connect_errors = 10000 (and wanting it to survive a restart)
<a id="10-max-connect-errors-persist"></a>

max_connect_errors is the limit behind "Host is blocked because of many connection errors" (ERROR 1129). It is global-only.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1229 · SET max_connect_errors = 10000 (and wanting it to survive a restart)
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SELECT @@GLOBAL.max_connect_errors;

-- [2] Reproduce · run as root · expect ERROR 1229
SET max_connect_errors = 10000;

-- [3] Fix · run as root
SET PERSIST max_connect_errors = 10000;

-- [4] After the fix · run as root · expect no error
SELECT @@GLOBAL.max_connect_errors;
SELECT VARIABLE_NAME, VARIABLE_VALUE
FROM performance_schema.persisted_variables
WHERE VARIABLE_NAME = 'max_connect_errors';
```

Actual error output:

```
ERROR 1229 (HY000): Variable 'max_connect_errors' is a GLOBAL variable and should be set with SET GLOBAL
```

After the fix:

```
+-----------------------------+
| @@GLOBAL.max_connect_errors |
+-----------------------------+
|                       10000 |
+-----------------------------+
1 row in set (0.00 sec)

+--------------------+----------------+
| VARIABLE_NAME      | VARIABLE_VALUE |
+--------------------+----------------+
| max_connect_errors | 10000          |
+--------------------+----------------+
1 row in set (0.00 sec)
```

## 11. One SET that mixes a global-only and a session variable
<a id="11-mixed-assignment-list"></a>

SET max_connections = 300, wait_timeout = 600; stops at max_connections.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1229 · One SET that mixes a global-only and a session variable
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SELECT @@GLOBAL.max_connections, @@SESSION.wait_timeout;

-- [2] Reproduce · run as root · expect ERROR 1229
SET max_connections = 300, wait_timeout = 600;

-- [3] Check the cause · run as root
SELECT @@GLOBAL.max_connections, @@SESSION.wait_timeout;

-- [4] Fix · run as root
SET GLOBAL max_connections = 300, SESSION wait_timeout = 600;
SELECT @@GLOBAL.max_connections, @@SESSION.wait_timeout;

-- [5] After the fix · run as root · expect no error
SELECT @@GLOBAL.max_connections;
```

Actual error output:

```
ERROR 1229 (HY000): Variable 'max_connections' is a GLOBAL variable and should be set with SET GLOBAL
```

After the fix:

```
+--------------------------+
| @@GLOBAL.max_connections |
+--------------------------+
|                      300 |
+--------------------------+
1 row in set (0.00 sec)
```

## 12. SET SESSION table_open_cache = ...
<a id="12-explicit-session-keyword"></a>

Writing SESSION explicitly does not help; table_open_cache is a server-wide cache size.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1229 · SET SESSION table_open_cache = ...
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SELECT @@GLOBAL.table_open_cache;

-- [2] Reproduce · run as root · expect ERROR 1229
SET SESSION table_open_cache = 8000;

-- [3] Fix · run as root
SET GLOBAL table_open_cache = 8000;

-- [4] After the fix · run as root · expect no error
SELECT @@GLOBAL.table_open_cache;
```

Actual error output:

```
ERROR 1229 (HY000): Variable 'table_open_cache' is a GLOBAL variable and should be set with SET GLOBAL
```

After the fix:

```
+---------------------------+
| @@GLOBAL.table_open_cache |
+---------------------------+
|                      8000 |
+---------------------------+
1 row in set (0.00 sec)
```

## 13. A stored procedure that runs SET max_connections
<a id="13-inside-stored-procedure"></a>

CREATE PROCEDURE with SET max_connections = 300; inside succeeded (Query OK). The error only appears when someone runs CALL ops.raise_limit();.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1229 · A stored procedure that runs SET max_connections
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE ops;
USE ops;
DELIMITER //
CREATE PROCEDURE raise_limit()
BEGIN
  SET max_connections = 300;
END//
DELIMITER ;

-- [2] Reproduce · run as root · expect ERROR 1229
CALL ops.raise_limit();

-- [3] Check the cause · run as root
SELECT ROUTINE_NAME, ROUTINE_DEFINITION
FROM information_schema.routines
WHERE ROUTINE_SCHEMA = 'ops';

-- [4] Fix · run as root
USE ops;
DROP PROCEDURE raise_limit;
DELIMITER //
CREATE PROCEDURE raise_limit()
BEGIN
  SET GLOBAL max_connections = 300;
END//
DELIMITER ;

-- [5] After the fix · run as root · expect no error
CALL ops.raise_limit();
SELECT @@GLOBAL.max_connections;
```

Actual error output:

```
ERROR 1229 (HY000): Variable 'max_connections' is a GLOBAL variable and should be set with SET GLOBAL
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+--------------------------+
| @@GLOBAL.max_connections |
+--------------------------+
|                      300 |
+--------------------------+
1 row in set (0.00 sec)
```

## 14. An application account runs SET binlog_expire_logs_seconds
<a id="14-app-account-without-admin"></a>

lab_a got 1229 first, because MySQL checks the scope before the privilege. In a separate run, adding GLOBAL as lab_a moved on to ERROR 1227 (SUPER or SYSTEM_VARIABLES_ADMIN needed).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1229 · An application account runs SET binlog_expire_logs_seconds
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SELECT @@GLOBAL.binlog_expire_logs_seconds;

-- [2] Reproduce · run as lab_a · expect ERROR 1229
SET binlog_expire_logs_seconds = 604800;

-- [3] Check the cause · run as lab_a
SHOW GRANTS;

-- [4] Fix · run as root
GRANT SYSTEM_VARIABLES_ADMIN ON *.* TO lab_a;

-- [5] After the fix · run as lab_a · expect no error
SET GLOBAL binlog_expire_logs_seconds = 604800;
SELECT @@GLOBAL.binlog_expire_logs_seconds;
```

Actual error output:

```
ERROR 1229 (HY000): Variable 'binlog_expire_logs_seconds' is a GLOBAL variable and should be set with SET GLOBAL
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+-------------------------------------+
| @@GLOBAL.binlog_expire_logs_seconds |
+-------------------------------------+
|                              604800 |
+-------------------------------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1229](https://errorfixlab.96ssg.com/en/mysql-1229/). Outputs are copied from the verification run, not written by hand.
