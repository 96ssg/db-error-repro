# MySQL ERROR 1820 (HY000): You must reset your password using ALTER USER statement before executing this statement.

The account's password has expired. You can log in, but nothing runs until you set a new one.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2027-01-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1820/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1820/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1820/)

## Causes

1. [New account: the temporary password must be changed at first login](#1-password-expired-change-yourself)
2. [You ran ALTER USER, but for 'app_user'@'localhost'](#2-alter-user-with-the-wrong-host)
3. [default_password_lifetime ran out, while password_expired still says N](#3-global-password-lifetime-ran-out)
4. [The account has its own limit: PASSWORD EXPIRE INTERVAL 30 DAY](#4-account-interval-ran-out)
5. [An admin expired a batch account by hand](#5-service-account-expired)
6. [PASSWORD EXPIRE NEVER was set, but the error stays](#6-expire-never-set-too-late)
7. [mysql.user was updated directly and the change is not active](#7-mysql-user-edited-by-hand)
8. [The password was reset for '%', but the login uses '127.0.0.1'](#8-another-host-entry-was-reset)
9. [The new password was refused: 3638 password history policy](#9-old-password-rejected-by-history)
10. [ALTER USER needs the current password: 3892 REPLACE clause](#10-current-password-required)
11. [SET PASSWORD = PASSWORD('...') from an old guide](#11-old-password-function)
12. [The admin account itself is expired](#12-admin-account-itself-expired)

## 1. New account: the temporary password must be changed at first login
<a id="1-password-expired-change-yourself"></a>

The admin created app_user with a temporary password and PASSWORD EXPIRE. The login itself works, but SELECT * FROM orders is refused.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1820 · New account: the temporary password must be changed at first login
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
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

-- [3] Check the cause · run as root
SELECT user, host, password_expired FROM mysql.user WHERE user = 'app_user';

-- [4] Fix: run the corrected statement · run as app_user · expect no error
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
Query OK, 0 rows affected (0.01 sec)

+----+--------+
| id | amount |
+----+--------+
|  1 |    100 |
+----+--------+
1 row in set (0.00 sec)
```

## 2. You ran ALTER USER, but for 'app_user'@'localhost'
<a id="2-alter-user-with-the-wrong-host"></a>

Many guides show 'user'@'localhost'. This account is 'app_user'@'%', so MySQL took the statement as an attempt to change someone else's password: ERROR 1227, and the next SELECT still gave 1820.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1820 · You ran ALTER USER, but for 'app_user'@'localhost'
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 100);
CREATE USER 'app_user'@'%' IDENTIFIED BY 'Temp_Pw_2026' PASSWORD EXPIRE;
GRANT ALL ON shop.* TO 'app_user'@'%';

-- [2] Reproduce · run as app_user · expect ERROR 1820
-- $ mysql --connect-expired-password -h 127.0.0.1 -u app_user -p'Temp_Pw_2026' shop
ALTER USER 'app_user'@'localhost' IDENTIFIED BY 'My_New_Pw_2026';
SELECT * FROM orders;

-- [3] Check the cause · run as root
SELECT user, host, password_expired FROM mysql.user WHERE user = 'app_user';

-- [4] Fix: run the corrected statement · run as app_user · expect no error
-- $ mysql --connect-expired-password -h 127.0.0.1 -u app_user -p'Temp_Pw_2026' shop
ALTER USER USER() IDENTIFIED BY 'My_New_Pw_2026';
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1227 (42000): Access denied; you need (at least one of) the CREATE USER privilege(s) for this operation
ERROR 1820 (HY000): You must reset your password using ALTER USER statement before executing this statement.
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+----+--------+
| id | amount |
+----+--------+
|  1 |    100 |
+----+--------+
1 row in set (0.00 sec)
```

## 3. default_password_lifetime ran out, while password_expired still says N
<a id="3-global-password-lifetime-ran-out"></a>

Nobody touched the account. The server has default_password_lifetime = 90 and the password is 100 days old. To avoid waiting, we moved password_last_changed back in the lab.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1820 · default_password_lifetime ran out, while password_expired still says N
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 100);
CREATE USER 'report_user'@'%' IDENTIFIED BY 'Report_Pw_2026';
GRANT SELECT ON shop.* TO 'report_user'@'%';
SET GLOBAL default_password_lifetime = 90;
-- lab only: pretend the password was set 100 days ago
UPDATE mysql.user SET password_last_changed = NOW() - INTERVAL 100 DAY WHERE user = 'report_user';
FLUSH PRIVILEGES;

-- [2] Reproduce · run as report_user · expect ERROR 1820
-- $ mysql --connect-expired-password -h 127.0.0.1 -u report_user -p'Report_Pw_2026' shop
SELECT * FROM orders;

-- [3] Check the cause · run as root
SELECT user, password_expired, password_lifetime,
       DATEDIFF(NOW(), password_last_changed) AS age_days,
       @@global.default_password_lifetime AS global_limit
  FROM mysql.user WHERE user = 'report_user';

-- [4] Fix · run as root
ALTER USER 'report_user'@'%' PASSWORD EXPIRE NEVER;

-- [5] After the fix · run as report_user · expect no error
-- $ mysql -h 127.0.0.1 -u report_user -p'Report_Pw_2026' shop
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

## 4. The account has its own limit: PASSWORD EXPIRE INTERVAL 30 DAY
<a id="4-account-interval-ran-out"></a>

partner was created with a 30-day limit, and the password is 31 days old (again moved back in the lab). The server-wide setting plays no part.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1820 · The account has its own limit: PASSWORD EXPIRE INTERVAL 30 DAY
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 100);
CREATE USER 'partner'@'%' IDENTIFIED BY 'Partner_Pw_2026' PASSWORD EXPIRE INTERVAL 30 DAY;
GRANT SELECT ON shop.* TO 'partner'@'%';
-- lab only: pretend the password was set 31 days ago
UPDATE mysql.user SET password_last_changed = NOW() - INTERVAL 31 DAY WHERE user = 'partner';
FLUSH PRIVILEGES;

-- [2] Reproduce · run as partner · expect ERROR 1820
-- $ mysql --connect-expired-password -h 127.0.0.1 -u partner -p'Partner_Pw_2026' shop
SELECT * FROM orders;

-- [3] Check the cause · run as root
SELECT user, host, password_expired, password_lifetime,
       DATEDIFF(password_last_changed + INTERVAL password_lifetime DAY, NOW()) AS days_left
  FROM mysql.user WHERE password_lifetime > 0;

-- [4] Fix · run as root
ALTER USER 'partner'@'%' IDENTIFIED BY 'Partner_Pw_2026_b';
SELECT user, password_lifetime,
       DATEDIFF(password_last_changed + INTERVAL password_lifetime DAY, NOW()) AS days_left
  FROM mysql.user WHERE user = 'partner';

-- [5] After the fix · run as partner · expect no error
-- $ mysql -h 127.0.0.1 -u partner -p'Partner_Pw_2026_b' shop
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

## 5. An admin expired a batch account by hand
<a id="5-service-account-expired"></a>

ALTER USER ... PASSWORD EXPIRE was run on batch_user. A person could type a new password, but a batch job just fails on its first query.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1820 · An admin expired a batch account by hand
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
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

-- [3] Check the cause · run as root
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

## 6. PASSWORD EXPIRE NEVER was set, but the error stays
<a id="6-expire-never-set-too-late"></a>

web_user had already been expired by hand. PASSWORD EXPIRE NEVER only switches off the time limit; it does not undo an expiry that has been set.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1820 · PASSWORD EXPIRE NEVER was set, but the error stays
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 100);
CREATE USER 'web_user'@'%' IDENTIFIED BY 'Web_Pw_2026';
GRANT SELECT ON shop.* TO 'web_user'@'%';
ALTER USER 'web_user'@'%' PASSWORD EXPIRE;
ALTER USER 'web_user'@'%' PASSWORD EXPIRE NEVER;

-- [2] Reproduce · run as web_user · expect ERROR 1820
-- $ mysql --connect-expired-password -h 127.0.0.1 -u web_user -p'Web_Pw_2026' shop
SELECT * FROM orders;

-- [3] Check the cause · run as root
SELECT user, password_expired, password_lifetime FROM mysql.user WHERE user = 'web_user';

-- [4] Fix · run as root
ALTER USER 'web_user'@'%' IDENTIFIED BY 'Web_Pw_2026';
SELECT user, password_expired, password_lifetime FROM mysql.user WHERE user = 'web_user';

-- [5] After the fix · run as web_user · expect no error
-- $ mysql -h 127.0.0.1 -u web_user -p'Web_Pw_2026' shop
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

## 7. mysql.user was updated directly and the change is not active
<a id="7-mysql-user-edited-by-hand"></a>

Someone ran UPDATE mysql.user SET password_expired = 'N'. The server checks logins against its copy in memory, which a plain UPDATE does not refresh.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1820 · mysql.user was updated directly and the change is not active
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 100);
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026' PASSWORD EXPIRE;
GRANT SELECT ON shop.* TO 'app_user'@'%';
UPDATE mysql.user SET password_expired = 'N' WHERE user = 'app_user';

-- [2] Reproduce · run as app_user · expect ERROR 1820
-- $ mysql --connect-expired-password -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT * FROM orders;

-- [3] Check the cause · run as root
SELECT user, host, password_expired FROM mysql.user WHERE user = 'app_user';

-- [4] Fix · run as root
FLUSH PRIVILEGES;

-- [5] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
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

## 8. The password was reset for '%', but the login uses '127.0.0.1'
<a id="8-another-host-entry-was-reset"></a>

There are two app_user accounts. The admin reset 'app_user'@'%', but a connection from 127.0.0.1 is matched to the more specific 'app_user'@'127.0.0.1', which is still expired.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1820 · The password was reset for '%', but the login uses '127.0.0.1'
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 100);
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026' PASSWORD EXPIRE;
CREATE USER 'app_user'@'127.0.0.1' IDENTIFIED BY 'App_Pw_2026' PASSWORD EXPIRE;
GRANT SELECT ON shop.* TO 'app_user'@'%', 'app_user'@'127.0.0.1';
ALTER USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';

-- [2] Reproduce · run as app_user · expect ERROR 1820
-- $ mysql --connect-expired-password -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT * FROM orders;

-- [3] Check the cause · run as root
SELECT user, host, password_expired FROM mysql.user WHERE user = 'app_user' ORDER BY host;

-- [4] Fix · run as root
ALTER USER 'app_user'@'127.0.0.1' IDENTIFIED BY 'App_Pw_2026';

-- [5] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1820 (HY000): You must reset your password using ALTER USER statement before executing this statement.
```

After the fix:

```
+--------------------+
| CURRENT_USER()     |
+--------------------+
| app_user@127.0.0.1 |
+--------------------+
1 row in set (0.00 sec)

+----+--------+
| id | amount |
+----+--------+
|  1 |    100 |
+----+--------+
1 row in set (0.00 sec)
```

## 9. The new password was refused: 3638 password history policy
<a id="9-old-password-rejected-by-history"></a>

The user typed the old password again. The account remembers the last 3 passwords, so ALTER USER failed with ERROR 3638, the expiry stayed, and the SELECT gave 1820.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1820 · The new password was refused: 3638 password history policy
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 100);
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026' PASSWORD HISTORY 3 PASSWORD EXPIRE;
GRANT SELECT ON shop.* TO 'app_user'@'%';

-- [2] Reproduce · run as app_user · expect ERROR 1820
-- $ mysql --connect-expired-password -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
ALTER USER USER() IDENTIFIED BY 'App_Pw_2026';
SELECT * FROM orders;

-- [3] Check the cause · run as root
SELECT user, password_expired, password_reuse_history, password_reuse_time
  FROM mysql.user WHERE user = 'app_user';

-- [4] Fix: run the corrected statement · run as app_user · expect no error
-- $ mysql --connect-expired-password -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
ALTER USER USER() IDENTIFIED BY 'App_Pw_2027';
SELECT * FROM orders;
```

Actual error output:

```
ERROR 3638 (HY000): Cannot use these credentials for 'app_user@%' because they contradict the password history policy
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

## 10. ALTER USER needs the current password: 3892 REPLACE clause
<a id="10-current-password-required"></a>

This account has PASSWORD REQUIRE CURRENT. Without the current password, ALTER USER USER() stops with ERROR 3892 and the account stays expired.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1820 · ALTER USER needs the current password: 3892 REPLACE clause
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 100);
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026' PASSWORD REQUIRE CURRENT PASSWORD EXPIRE;
GRANT SELECT ON shop.* TO 'app_user'@'%';

-- [2] Reproduce · run as app_user · expect ERROR 1820
-- $ mysql --connect-expired-password -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
ALTER USER USER() IDENTIFIED BY 'App_Pw_2027';
SELECT * FROM orders;

-- [3] Check the cause · run as root
SELECT user, password_expired, password_require_current FROM mysql.user WHERE user = 'app_user';

-- [4] Fix: run the corrected statement · run as app_user · expect no error
-- $ mysql --connect-expired-password -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
ALTER USER USER() IDENTIFIED BY 'App_Pw_2027' REPLACE 'App_Pw_2026';
SELECT * FROM orders;
```

Actual error output:

```
ERROR 3892 (HY000): Current password needs to be specified in the REPLACE clause in order to change it.
ERROR 1820 (HY000): You must reset your password using ALTER USER statement before executing this statement.
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+----+--------+
| id | amount |
+----+--------+
|  1 |    100 |
+----+--------+
1 row in set (0.00 sec)
```

## 11. SET PASSWORD = PASSWORD('...') from an old guide
<a id="11-old-password-function"></a>

The PASSWORD() function no longer exists in MySQL 8. The line is a syntax error (1064), nothing is changed, and the next statement gets 1820.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1820 · SET PASSWORD = PASSWORD('...') from an old guide
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 100);
CREATE USER 'app_user'@'%' IDENTIFIED BY 'Temp_Pw_2026' PASSWORD EXPIRE;
GRANT SELECT ON shop.* TO 'app_user'@'%';

-- [2] Reproduce · run as app_user · expect ERROR 1820
-- $ mysql --connect-expired-password -h 127.0.0.1 -u app_user -p'Temp_Pw_2026' shop
SET PASSWORD = PASSWORD('My_New_Pw_2026');
SELECT * FROM orders;

-- [3] Check the cause · run as root
SELECT VERSION();
SELECT user, password_expired FROM mysql.user WHERE user = 'app_user';

-- [4] Fix: run the corrected statement · run as app_user · expect no error
-- $ mysql --connect-expired-password -h 127.0.0.1 -u app_user -p'Temp_Pw_2026' shop
SET PASSWORD = 'My_New_Pw_2026';
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'PASSWORD('My_New_Pw_2026')' at line 1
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

## 12. The admin account itself is expired
<a id="12-admin-account-itself-expired"></a>

dba has every privilege and tries to reset another user's password. Privileges do not help: an expired session may only change its own password first.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1820 · The admin account itself is expired
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER 'dba'@'%' IDENTIFIED BY 'Dba_Pw_2026' PASSWORD EXPIRE;
GRANT ALL ON *.* TO 'dba'@'%' WITH GRANT OPTION;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';

-- [2] Reproduce · run as dba · expect ERROR 1820
-- $ mysql --connect-expired-password -h 127.0.0.1 -u dba -p'Dba_Pw_2026'
ALTER USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2027';

-- [3] Check the cause · run as root
SELECT user, super_priv, password_expired FROM mysql.user WHERE user IN ('dba', 'app_user') ORDER BY user;

-- [4] Fix: run the corrected statement · run as dba · expect no error
-- $ mysql --connect-expired-password -h 127.0.0.1 -u dba -p'Dba_Pw_2026'
ALTER USER USER() IDENTIFIED BY 'Dba_Pw_2027';
ALTER USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2027';
```

Actual error output:

```
ERROR 1820 (HY000): You must reset your password using ALTER USER statement before executing this statement.
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.01 sec)
```

---
Source: [ErrorFixLab — 1820](https://errorfixlab.96ssg.com/en/mysql-1820/). Outputs are copied from the verification run, not written by hand.
