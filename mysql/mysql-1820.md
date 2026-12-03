# MySQL ERROR 1820 (HY000): You must reset your password using ALTER USER statement before executing this statement.

The account's password is marked expired, so the session can log in but may not run anything until the password is changed.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1820/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1820/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1820/)

## Causes

1. [New account created with PASSWORD EXPIRE (must change on first login)](#1-password-expired-change-yourself)
2. [Batch/app account whose password expired](#2-service-account-expired)

## 1. New account created with PASSWORD EXPIRE (must change on first login)
<a id="1-password-expired-change-yourself"></a>

The admin created app_user with a temporary password and PASSWORD EXPIRE. Logging in worked, but SELECT * FROM orders returned ERROR 1820.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1820 · New account created with PASSWORD EXPIRE (must change on first login)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 100);
CREATE USER 'app_user'@'%' IDENTIFIED BY 'Temp_Pw_2026' PASSWORD EXPIRE;
GRANT ALL ON shop.* TO 'app_user'@'%';

-- [2] Reproduce · run as app_user · expect ERROR 1820
-- $ mysql --connect-expired-password -h 127.0.0.1 -u app_user -p'Temp_Pw_2026' shop
SELECT * FROM orders;

-- [3] Check · run as root
SELECT user, host, password_expired FROM mysql.user WHERE user = 'app_user';

-- [4] After the fix · run as app_user · expect no error
-- $ mysql --connect-expired-password -h 127.0.0.1 -u app_user -p'Temp_Pw_2026' shop
ALTER USER USER() IDENTIFIED BY 'My_New_Pw_2026';
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1820 (HY000): You must reset your password using ALTER USER statement before executing this statement.
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+----+--------+
| id | amount |
+----+--------+
|  1 |    100 |
+----+--------+
1 row in set (0.00 sec)
```

## 2. Batch/app account whose password expired
<a id="2-service-account-expired"></a>

batch_user had its password expired (here with ALTER USER ... PASSWORD EXPIRE, the same state a password lifetime leaves when it runs out). Its SELECT failed with ERROR 1820, which for a batch job means every query fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1820 · Batch/app account whose password expired
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 100);
CREATE USER 'batch_user'@'%' IDENTIFIED BY 'Batch_Pw_2026';
GRANT SELECT ON shop.* TO 'batch_user'@'%';
ALTER USER 'batch_user'@'%' PASSWORD EXPIRE;

-- [2] Reproduce · run as batch_user · expect ERROR 1820
-- $ mysql --connect-expired-password -h 127.0.0.1 -u batch_user -p'Batch_Pw_2026' shop
SELECT * FROM orders;

-- [3] Check · run as root
SELECT user, host, password_expired, password_lifetime FROM mysql.user WHERE user = 'batch_user';

-- [4] Fix · run as root
ALTER USER 'batch_user'@'%' IDENTIFIED BY 'Batch_Pw_2026_b' PASSWORD EXPIRE NEVER;
SELECT user, host, password_expired, password_lifetime FROM mysql.user WHERE user = 'batch_user';

-- [5] After the fix · run as batch_user · expect no error
-- $ mysql -h 127.0.0.1 -u batch_user -p'Batch_Pw_2026_b' shop
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1820 (HY000): You must reset your password using ALTER USER statement before executing this statement.
```

After the fix:

```
+----+--------+
| id | amount |
+----+--------+
|  1 |    100 |
+----+--------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1820](https://errorfixlab.96ssg.com/en/mysql-1820/). Outputs are copied from the verification run, not written by hand.
