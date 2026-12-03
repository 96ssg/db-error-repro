# MySQL ERROR 3118 (HY000): Access denied for user 'app_user'@'127.0.0.1'. Account is locked.

The account exists, but it is marked as locked, so MySQL refuses the login even with the right password.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-3118/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-3118/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-3118/)

## Causes

1. [The account was locked with ACCOUNT LOCK](#1-account-locked)
2. [Logged in with a role name instead of a user](#2-login-with-role-name)

## 1. The account was locked with ACCOUNT LOCK
<a id="1-account-locked"></a>

app_user was created normally and then locked with ALTER USER 'app_user'@'%' ACCOUNT LOCK. Logging in with the correct password returned Account is locked.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3118 · The account was locked with ACCOUNT LOCK
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';
ALTER USER 'app_user'@'%' ACCOUNT LOCK;

-- [2] Reproduce · run as app_user · expect ERROR 3118
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();

-- [3] Check · run as root
SELECT user, host, account_locked FROM mysql.user WHERE user = 'app_user';

-- [4] Fix · run as root
ALTER USER 'app_user'@'%' ACCOUNT UNLOCK;
SELECT user, host, account_locked FROM mysql.user WHERE user = 'app_user';

-- [5] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 3118 (HY000): Access denied for user 'app_user'@'127.0.0.1'. Account is locked.
```

After the fix:

```
+----------------+
| CURRENT_USER() |
+----------------+
| app_user@%     |
+----------------+
1 row in set (0.00 sec)
```

## 2. Logged in with a role name instead of a user
<a id="2-login-with-role-name"></a>

report_role was created with CREATE ROLE and given SELECT ON shop.*. Logging in as report_role returned ERROR 3118. In MySQL a role is stored in mysql.user as a locked account with no password, so it can never log in.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3118 · Logged in with a role name instead of a user
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 100);
CREATE ROLE report_role;
GRANT SELECT ON shop.* TO report_role;

-- [2] Reproduce · run as report_role · expect ERROR 3118
-- $ mysql -h 127.0.0.1 -u report_role shop
SELECT * FROM orders;

-- [3] Check · run as root
SELECT user, host, account_locked, authentication_string = '' AS no_password FROM mysql.user WHERE user = 'report_role';

-- [4] Fix · run as root
CREATE USER 'report_user'@'%' IDENTIFIED BY 'Report_Pw_2026';
GRANT report_role TO 'report_user'@'%';
SET DEFAULT ROLE report_role TO 'report_user'@'%';

-- [5] After the fix · run as report_user · expect no error
-- $ mysql -h 127.0.0.1 -u report_user -p'Report_Pw_2026' shop
SELECT CURRENT_ROLE();
SELECT * FROM orders;
```

Actual error output:

```
ERROR 3118 (HY000): Access denied for user 'report_role'@'127.0.0.1'. Account is locked.
```

After the fix:

```
+-------------------+
| CURRENT_ROLE()    |
+-------------------+
| `report_role`@`%` |
+-------------------+
1 row in set (0.00 sec)

+----+--------+
| id | amount |
+----+--------+
|  1 |    100 |
+----+--------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 3118](https://errorfixlab.96ssg.com/en/mysql-3118/). Outputs are copied from the verification run, not written by hand.
