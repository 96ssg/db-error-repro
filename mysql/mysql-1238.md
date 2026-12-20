# MySQL ERROR 1238 (HY000): Variable 'innodb_log_file_size' is a read only variable

The variable can only be set at server startup, so SET GLOBAL cannot change it.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1238/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1238/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1238/)

## Causes

1. [Tried to resize the redo log with innodb_log_file_size](#1-innodb-log-file-size)
2. [Tried to switch off binary logging with SET GLOBAL log_bin](#2-log-bin-for-bulk-load)

## 1. Tried to resize the redo log with innodb_log_file_size
<a id="1-innodb-log-file-size"></a>

Many tuning guides still say to raise innodb_log_file_size. On MySQL 8.4 it is read-only at runtime.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1238 · Tried to resize the redo log with innodb_log_file_size
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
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

## 2. Tried to switch off binary logging with SET GLOBAL log_bin
<a id="2-log-bin-for-bulk-load"></a>

log_bin only reports whether binary logging was enabled at startup. It cannot be switched with SET.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1238 · Tried to switch off binary logging with SET GLOBAL log_bin
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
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

---
Source: [ErrorFixLab — 1238](https://errorfixlab.96ssg.com/en/mysql-1238/). Outputs are copied from the verification run, not written by hand.
