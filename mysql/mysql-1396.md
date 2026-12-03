# MySQL ERROR 1396 (HY000): Operation CREATE USER failed for 'app'@'%'

The account 'user'@'host' already exists (CREATE) or does not exist with that exact host (DROP/ALTER).

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1396/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1396/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1396/)

## Causes

1. [CREATE USER for an account that already exists](#1-create-user-already-exists)
2. [DROP USER without the host (it means '%')](#2-drop-user-wrong-host)
3. [ALTER USER with a different host than the account](#3-alter-user-not-exists)

## 1. CREATE USER for an account that already exists
<a id="1-create-user-already-exists"></a>

'app'@'%' had already been created, so running the same CREATE USER again returned ERROR 1396 (HY000): Operation CREATE USER failed for 'app'@'%'. This often happens when a setup script runs twice.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1396 · CREATE USER for an account that already exists
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
DROP USER IF EXISTS 'app'@'%';
CREATE USER 'app'@'%' IDENTIFIED BY 'App#Pass1';

-- [2] Reproduce · run as root · expect ERROR 1396
CREATE USER 'app'@'%' IDENTIFIED BY 'App#Pass1';

-- [3] Check · run as root
SELECT user, host FROM mysql.user WHERE user = 'app';

-- [4] After the fix · run as root · expect no error
CREATE USER IF NOT EXISTS 'app'@'%' IDENTIFIED BY 'App#Pass1';
SHOW WARNINGS;
```

Actual error output:

```
ERROR 1396 (HY000): Operation CREATE USER failed for 'app'@'%'
```

After the fix:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

+-------+------+--------------------------------------------+
| Level | Code | Message                                    |
+-------+------+--------------------------------------------+
| Note  | 3163 | Authorization ID 'app'@'%' already exists. |
+-------+------+--------------------------------------------+
1 row in set (0.00 sec)
```

## 2. DROP USER without the host (it means '%')
<a id="2-drop-user-wrong-host"></a>

The account was 'report'@'localhost'. DROP USER 'report' failed with Operation DROP USER failed for 'report'@'%'. The message shows that MySQL filled in % as the host.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1396 · DROP USER without the host (it means '%')
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
DROP USER IF EXISTS 'report'@'localhost';
CREATE USER 'report'@'localhost' IDENTIFIED BY 'Rep#Pass1';

-- [2] Reproduce · run as root · expect ERROR 1396
DROP USER 'report';

-- [3] Check · run as root
SELECT user, host FROM mysql.user WHERE user = 'report';

-- [4] After the fix · run as root · expect no error
DROP USER 'report'@'localhost';
SELECT COUNT(*) FROM mysql.user WHERE user = 'report';
```

Actual error output:

```
ERROR 1396 (HY000): Operation DROP USER failed for 'report'@'%'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+----------+
| COUNT(*) |
+----------+
|        0 |
+----------+
1 row in set (0.00 sec)
```

## 3. ALTER USER with a different host than the account
<a id="3-alter-user-not-exists"></a>

The batch account was created for '10.0.0.%'. Changing its password with ALTER USER 'batch'@'%' ... returned Operation ALTER USER failed for 'batch'@'%', because no 'batch'@'%' account exists.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1396 · ALTER USER with a different host than the account
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
DROP USER IF EXISTS 'batch'@'10.0.0.%';
CREATE USER 'batch'@'10.0.0.%' IDENTIFIED BY 'Bat#Pass1';

-- [2] Reproduce · run as root · expect ERROR 1396
ALTER USER 'batch'@'%' IDENTIFIED BY 'Bat#Pass2';

-- [3] Check · run as root
SELECT user, host FROM mysql.user WHERE user = 'batch';

-- [4] After the fix · run as root · expect no error
ALTER USER 'batch'@'10.0.0.%' IDENTIFIED BY 'Bat#Pass2';
```

Actual error output:

```
ERROR 1396 (HY000): Operation ALTER USER failed for 'batch'@'%'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
```

---
Source: [ErrorFixLab — 1396](https://errorfixlab.96ssg.com/en/mysql-1396/). Outputs are copied from the verification run, not written by hand.
