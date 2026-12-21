# MySQL ERROR 1229 (HY000): Variable is a GLOBAL variable and should be set with SET GLOBAL

The variable only exists at server (global) level, but the SET statement had no GLOBAL, so MySQL tried to set it for the session.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1229/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1229/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1229/)

## Causes

1. [SET max_connections = ... without GLOBAL](#1-max-connections-without-global)
2. [SET slow_query_log = ON without GLOBAL](#2-slow-query-log-without-global)

## 1. SET max_connections = ... without GLOBAL
<a id="1-max-connections-without-global"></a>

max_connections is a server-wide limit. SET max_connections = 300; tries to set it for this session only, which is not possible.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1229 · SET max_connections = ... without GLOBAL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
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
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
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

---
Source: [ErrorFixLab — 1229](https://errorfixlab.96ssg.com/en/mysql-1229/). Outputs are copied from the verification run, not written by hand.
