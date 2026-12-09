# MySQL ERROR 1193 (HY000): Unknown system variable

The SET or SELECT names a system variable this MySQL server does not have.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1193/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1193/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1193/)

## Causes

1. [Old variable name tx_isolation (now transaction_isolation)](#1-tx-isolation-removed)
2. [Old variable name expire_logs_days (now binlog_expire_logs_seconds)](#2-expire-logs-days-removed)
3. [Typo in the variable name](#3-variable-name-typo)

## 1. Old variable name tx_isolation (now transaction_isolation)
<a id="1-tx-isolation-removed"></a>

SET SESSION tx_isolation = 'READ-COMMITTED' comes from an old script or application setting. MySQL 8.4 does not have tx_isolation, so the statement fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1193 · Old variable name tx_isolation (now transaction_isolation)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SELECT VERSION();

-- [2] Reproduce · run as lab_a · expect ERROR 1193
SET SESSION tx_isolation = 'READ-COMMITTED';

-- [3] Check · run as lab_a
SHOW VARIABLES LIKE '%isolation%';

-- [4] After the fix · run as lab_a · expect no error
SET SESSION transaction_isolation = 'READ-COMMITTED';
SELECT @@transaction_isolation;
```

Actual error output:

```
ERROR 1193 (HY000): Unknown system variable 'tx_isolation'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+-------------------------+
| @@transaction_isolation |
+-------------------------+
| READ-COMMITTED          |
+-------------------------+
1 row in set (0.00 sec)
```

## 2. Old variable name expire_logs_days (now binlog_expire_logs_seconds)
<a id="2-expire-logs-days-removed"></a>

An old binary log retention setting SET GLOBAL expire_logs_days = 7 fails on MySQL 8.4 because the variable no longer exists.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1193 · Old variable name expire_logs_days (now binlog_expire_logs_seconds)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SET GLOBAL binlog_expire_logs_seconds = DEFAULT;
SELECT VERSION();

-- [2] Reproduce · run as root · expect ERROR 1193
SET GLOBAL expire_logs_days = 7;

-- [3] Check · run as root
SHOW VARIABLES LIKE '%expire_logs%';

-- [4] After the fix · run as root · expect no error
SET GLOBAL binlog_expire_logs_seconds = 604800;
SELECT @@GLOBAL.binlog_expire_logs_seconds / 86400 AS days;
```

Actual error output:

```
ERROR 1193 (HY000): Unknown system variable 'expire_logs_days'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+--------+
| days   |
+--------+
| 7.0000 |
+--------+
1 row in set (0.00 sec)
```

## 3. Typo in the variable name
<a id="3-variable-name-typo"></a>

innodb_lock_wait_timout is missing an e. MySQL does not suggest the right name; it only says the variable is unknown.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1193 · Typo in the variable name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SELECT VERSION();

-- [2] Reproduce · run as lab_a · expect ERROR 1193
SET SESSION innodb_lock_wait_timout = 10;

-- [3] Check · run as lab_a
SHOW VARIABLES LIKE 'innodb_lock_wait%';

-- [4] After the fix · run as lab_a · expect no error
SET SESSION innodb_lock_wait_timeout = 10;
SELECT @@SESSION.innodb_lock_wait_timeout;
```

Actual error output:

```
ERROR 1193 (HY000): Unknown system variable 'innodb_lock_wait_timout'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+------------------------------------+
| @@SESSION.innodb_lock_wait_timeout |
+------------------------------------+
|                                 10 |
+------------------------------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1193](https://errorfixlab.96ssg.com/en/mysql-1193/). Outputs are copied from the verification run, not written by hand.
