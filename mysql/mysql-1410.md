# MySQL ERROR 1410 (42000): You are not allowed to create a user with GRANT

GRANT named an account (user@host) that does not exist; MySQL 8 no longer creates it for you.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1410/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1410/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1410/)

## Causes

1. [The user was never created](#1-grant-to-missing-user)
2. [The user exists, but with a different host](#2-host-part-differs)

## 1. The user was never created
<a id="1-grant-to-missing-user"></a>

GRANT SELECT, INSERT ON shop.* TO 'app_user'@'%' failed with ERROR 1410 because app_user did not exist.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1410 · The user was never created
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;

-- [2] Reproduce · run as root · expect ERROR 1410
GRANT SELECT, INSERT ON shop.* TO 'app_user'@'%';

-- [3] Fix · run as root
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App#Pass2026';

-- [4] After the fix · run as root · expect no error
GRANT SELECT, INSERT ON shop.* TO 'app_user'@'%';
SHOW GRANTS FOR 'app_user'@'%';
```

Actual error output:

```
ERROR 1410 (42000): You are not allowed to create a user with GRANT
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+----------------------------------------------------+
| Grants for app_user@%                              |
+----------------------------------------------------+
| GRANT USAGE ON *.* TO `app_user`@`%`               |
| GRANT SELECT, INSERT ON `shop`.* TO `app_user`@`%` |
+----------------------------------------------------+
2 rows in set (0.00 sec)
```

## 2. The user exists, but with a different host
<a id="2-host-part-differs"></a>

Only 'app_user'@'localhost' existed. GRANT SELECT ON shop.* TO 'app_user'@'%' failed with ERROR 1410, because app_user@% is a different account. SELECT user, host FROM mysql.user showed only the localhost row.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1410 · The user exists, but with a different host
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'localhost' IDENTIFIED BY 'App#Pass2026';

-- [2] Reproduce · run as root · expect ERROR 1410
GRANT SELECT ON shop.* TO 'app_user'@'%';

-- [3] Check · run as root
SELECT user, host FROM mysql.user WHERE user = 'app_user';

-- [4] Fix · run as root
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App#Pass2026';

-- [5] After the fix · run as root · expect no error
GRANT SELECT ON shop.* TO 'app_user'@'%';
SHOW GRANTS FOR 'app_user'@'%';
SELECT user, host FROM mysql.user WHERE user = 'app_user' ORDER BY host;
```

Actual error output:

```
ERROR 1410 (42000): You are not allowed to create a user with GRANT
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+--------------------------------------------+
| Grants for app_user@%                      |
+--------------------------------------------+
| GRANT USAGE ON *.* TO `app_user`@`%`       |
| GRANT SELECT ON `shop`.* TO `app_user`@`%` |
+--------------------------------------------+
2 rows in set (0.00 sec)

+----------+-----------+
| user     | host      |
+----------+-----------+
| app_user | %         |
| app_user | localhost |
+----------+-----------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1410](https://errorfixlab.96ssg.com/en/mysql-1410/). Outputs are copied from the verification run, not written by hand.
