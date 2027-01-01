# MySQL ERROR 1410 (42000): You are not allowed to create a user with GRANT

GRANT named an account (user@host) that does not exist. Since MySQL 8.0, GRANT no longer creates it.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2027-01-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1410/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1410/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1410/)

## Causes

1. [The user was never created](#1-grant-to-missing-user)
2. [The user exists, but with a different host](#2-host-part-differs)
3. [The host was left out of the GRANT](#3-host-left-out)
4. [One pair of quotes around user@host](#4-quotes-around-the-whole-account)
5. [Opening root to another machine](#5-root-from-another-machine)
6. [One IP address, while the account covers a subnet](#6-one-ip-of-a-subnet-account)
7. [Upper and lower case in the user name](#7-user-name-case-differs)
8. [A hyphen in the name, typed as an underscore](#8-hyphen-and-underscore)
9. [Curly quotes copied from a document or chat](#9-curly-quotes-from-a-document)
10. [One missing account in a GRANT to several](#10-one-missing-account-in-the-list)
11. [The account was renamed](#11-account-was-renamed)
12. [The user was removed with DELETE FROM mysql.user](#12-deleted-from-mysql-user)
13. [The CREATE USER before it failed on the password policy](#13-create-user-failed-on-password-policy)
14. [The CREATE USER before it asked for mysql_native_password](#14-create-user-failed-on-old-plugin)
15. [You may grant, but not create users](#15-grantor-cannot-create-users)
16. [The role was never created](#16-role-was-never-created)
17. [A procedure parameter used as the user name](#17-procedure-variable-taken-as-a-name)
18. [GRANT PROXY to an account that does not exist](#18-grant-proxy-to-missing-account)

## 1. The user was never created
<a id="1-grant-to-missing-user"></a>

In MySQL 5.7 a GRANT could create the user on the way, and many tutorials still do it. On 8.4 the GRANT to app_user fails because there is no such account.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1410 · The user was never created
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;

-- [2] Reproduce · run as root · expect ERROR 1410
GRANT SELECT, INSERT ON shop.* TO 'app_user'@'%';

-- [3] Check the cause · run as root
SELECT user, host FROM mysql.user WHERE user = 'app_user';

-- [4] Fix · run as root
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';

-- [5] After the fix · run as root · expect no error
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

Only 'app_user'@'localhost' exists and the GRANT names 'app_user'@'%'. For MySQL these are two accounts with separate passwords and privileges.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1410 · The user exists, but with a different host
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'localhost' IDENTIFIED BY 'App_Pw_2026';

-- [2] Reproduce · run as root · expect ERROR 1410
GRANT SELECT ON shop.* TO 'app_user'@'%';

-- [3] Check the cause · run as root
SELECT user, host FROM mysql.user WHERE user = 'app_user';

-- [4] Fix · run as root
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';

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
Query OK, 0 rows affected (0.01 sec)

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

## 3. The host was left out of the GRANT
<a id="3-host-left-out"></a>

GRANT ... TO batch has no host, and MySQL reads it as 'batch'@'%'. The account is 'batch'@'localhost'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1410 · The host was left out of the GRANT
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'batch'@'localhost' IDENTIFIED BY 'App_Pw_2026';

-- [2] Reproduce · run as root · expect ERROR 1410
GRANT SELECT, INSERT ON shop.* TO batch;

-- [3] Check the cause · run as root
SELECT user, host FROM mysql.user WHERE user = 'batch';

-- [4] Fix: run the corrected statement · run as root · expect no error
GRANT SELECT, INSERT ON shop.* TO 'batch'@'localhost';
SHOW GRANTS FOR 'batch'@'localhost';
```

Actual error output:

```
ERROR 1410 (42000): You are not allowed to create a user with GRANT
```

After the fix:

```
Query OK, 0 rows affected, 1 warning (0.01 sec)

+---------------------------------------------------------+
| Grants for batch@localhost                              |
+---------------------------------------------------------+
| GRANT USAGE ON *.* TO `batch`@`localhost`               |
| GRANT SELECT, INSERT ON `shop`.* TO `batch`@`localhost` |
+---------------------------------------------------------+
2 rows in set (0.00 sec)
```

## 4. One pair of quotes around user@host
<a id="4-quotes-around-the-whole-account"></a>

'app_user@localhost' in one pair of quotes is a user name that contains an @ sign, at host %. The same happens with one pair of backticks.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1410 · One pair of quotes around user@host
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'localhost' IDENTIFIED BY 'App_Pw_2026';

-- [2] Reproduce · run as root · expect ERROR 1410
GRANT SELECT ON shop.* TO 'app_user@localhost';

-- [3] Check the cause · run as root
SELECT user, host FROM mysql.user WHERE user LIKE 'app_user%';

-- [4] Fix: run the corrected statement · run as root · expect no error
GRANT SELECT ON shop.* TO 'app_user'@'localhost';
SHOW GRANTS FOR 'app_user'@'localhost';
```

Actual error output:

```
ERROR 1410 (42000): You are not allowed to create a user with GRANT
```

After the fix:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

+----------------------------------------------------+
| Grants for app_user@localhost                      |
+----------------------------------------------------+
| GRANT USAGE ON *.* TO `app_user`@`localhost`       |
| GRANT SELECT ON `shop`.* TO `app_user`@`localhost` |
+----------------------------------------------------+
2 rows in set (0.00 sec)
```

## 5. Opening root to another machine
<a id="5-root-from-another-machine"></a>

The old one-liner for remote access, GRANT ALL PRIVILEGES ON *.* TO 'root'@'192.168.0.10' WITH GRANT OPTION, tried to create a second root. On 8.4 it fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1410 · Opening root to another machine
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as root · expect ERROR 1410
GRANT ALL PRIVILEGES ON *.* TO 'root'@'192.168.0.10' WITH GRANT OPTION;

-- [2] Check the cause · run as root
SELECT user, host FROM mysql.user WHERE user = 'root';

-- [3] Fix · run as root
CREATE USER 'dba_kim'@'192.168.0.10' IDENTIFIED BY 'App_Pw_2026';

-- [4] After the fix · run as root · expect no error
GRANT ALL PRIVILEGES ON *.* TO 'dba_kim'@'192.168.0.10' WITH GRANT OPTION;
SELECT user, host, grant_priv, super_priv FROM mysql.user WHERE user = 'dba_kim';
```

Actual error output:

```
ERROR 1410 (42000): You are not allowed to create a user with GRANT
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+---------+--------------+------------+------------+
| user    | host         | grant_priv | super_priv |
+---------+--------------+------------+------------+
| dba_kim | 192.168.0.10 | Y          | Y          |
+---------+--------------+------------+------------+
1 row in set (0.00 sec)
```

## 6. One IP address, while the account covers a subnet
<a id="6-one-ip-of-a-subnet-account"></a>

'web'@'192.168.0.%' accepts logins from 192.168.0.15, so granting to that address seems natural. GRANT does not match patterns; it needs the account exactly as it was created.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1410 · One IP address, while the account covers a subnet
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'web'@'192.168.0.%' IDENTIFIED BY 'App_Pw_2026';

-- [2] Reproduce · run as root · expect ERROR 1410
GRANT SELECT ON shop.* TO 'web'@'192.168.0.15';

-- [3] Check the cause · run as root
SELECT user, host FROM mysql.user WHERE user = 'web';

-- [4] Fix: run the corrected statement · run as root · expect no error
GRANT SELECT ON shop.* TO 'web'@'192.168.0.%';
SHOW GRANTS FOR 'web'@'192.168.0.%';
```

Actual error output:

```
ERROR 1410 (42000): You are not allowed to create a user with GRANT
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+-------------------------------------------------+
| Grants for web@192.168.0.%                      |
+-------------------------------------------------+
| GRANT USAGE ON *.* TO `web`@`192.168.0.%`       |
| GRANT SELECT ON `shop`.* TO `web`@`192.168.0.%` |
+-------------------------------------------------+
2 rows in set (0.00 sec)
```

## 7. Upper and lower case in the user name
<a id="7-user-name-case-differs"></a>

User names are case-sensitive. The account is ShopApp, the GRANT says shopapp.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1410 · Upper and lower case in the user name
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'ShopApp'@'%' IDENTIFIED BY 'App_Pw_2026';

-- [2] Reproduce · run as root · expect ERROR 1410
GRANT SELECT ON shop.* TO 'shopapp'@'%';

-- [3] Check the cause · run as root
SELECT user, host FROM mysql.user WHERE LOWER(user) = 'shopapp';

-- [4] Fix: run the corrected statement · run as root · expect no error
GRANT SELECT ON shop.* TO 'ShopApp'@'%';
SHOW GRANTS FOR 'ShopApp'@'%';
```

Actual error output:

```
ERROR 1410 (42000): You are not allowed to create a user with GRANT
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+-------------------------------------------+
| Grants for ShopApp@%                      |
+-------------------------------------------+
| GRANT USAGE ON *.* TO `ShopApp`@`%`       |
| GRANT SELECT ON `shop`.* TO `ShopApp`@`%` |
+-------------------------------------------+
2 rows in set (0.00 sec)
```

## 8. A hyphen in the name, typed as an underscore
<a id="8-hyphen-and-underscore"></a>

The account is shop-app; the GRANT says shop_app.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1410 · A hyphen in the name, typed as an underscore
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'shop-app'@'%' IDENTIFIED BY 'App_Pw_2026';

-- [2] Reproduce · run as root · expect ERROR 1410
GRANT SELECT ON shop.* TO 'shop_app'@'%';

-- [3] Check the cause · run as root
SELECT user, host FROM mysql.user WHERE user LIKE 'shop_app';

-- [4] Fix: run the corrected statement · run as root · expect no error
GRANT SELECT ON shop.* TO 'shop-app'@'%';
SHOW GRANTS FOR 'shop-app'@'%';
```

Actual error output:

```
ERROR 1410 (42000): You are not allowed to create a user with GRANT
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+--------------------------------------------+
| Grants for shop-app@%                      |
+--------------------------------------------+
| GRANT USAGE ON *.* TO `shop-app`@`%`       |
| GRANT SELECT ON `shop`.* TO `shop-app`@`%` |
+--------------------------------------------+
2 rows in set (0.00 sec)
```

## 9. Curly quotes copied from a document or chat
<a id="9-curly-quotes-from-a-document"></a>

Word processors and chat tools turn ' into ‘ and ’. MySQL does not treat those as quotes, so they become part of the name.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1410 · Curly quotes copied from a document or chat
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'localhost' IDENTIFIED BY 'App_Pw_2026';

-- [2] Reproduce · run as root · expect ERROR 1410
GRANT SELECT ON shop.* TO ‘app_user’@‘localhost’;

-- [3] Check the cause · run as root
SELECT user, host, CHAR_LENGTH(user) AS len FROM mysql.user WHERE user LIKE '%app_user%';
SELECT CHAR_LENGTH('‘app_user’') AS len_in_grant;

-- [4] Fix: run the corrected statement · run as root · expect no error
GRANT SELECT ON shop.* TO 'app_user'@'localhost';
SHOW GRANTS FOR 'app_user'@'localhost';
```

Actual error output:

```
ERROR 1410 (42000): You are not allowed to create a user with GRANT
```

After the fix:

```
Query OK, 0 rows affected, 1 warning (0.01 sec)

+----------------------------------------------------+
| Grants for app_user@localhost                      |
+----------------------------------------------------+
| GRANT USAGE ON *.* TO `app_user`@`localhost`       |
| GRANT SELECT ON `shop`.* TO `app_user`@`localhost` |
+----------------------------------------------------+
2 rows in set (0.00 sec)
```

## 10. One missing account in a GRANT to several
<a id="10-one-missing-account-in-the-list"></a>

The GRANT lists web, batch and report. Only report is missing, and the message does not say which one.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1410 · One missing account in a GRANT to several
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'web'@'%' IDENTIFIED BY 'App_Pw_2026';
CREATE USER 'batch'@'%' IDENTIFIED BY 'App_Pw_2026';

-- [2] Reproduce · run as root · expect ERROR 1410
GRANT SELECT ON shop.* TO 'web'@'%', 'batch'@'%', 'report'@'%';

-- [3] Check the cause · run as root
SELECT user, host FROM mysql.user WHERE user IN ('web', 'batch', 'report');
SHOW GRANTS FOR 'web'@'%';

-- [4] Fix · run as root
CREATE USER 'report'@'%' IDENTIFIED BY 'App_Pw_2026';

-- [5] After the fix · run as root · expect no error
GRANT SELECT ON shop.* TO 'web'@'%', 'batch'@'%', 'report'@'%';
SHOW GRANTS FOR 'web'@'%';
SHOW GRANTS FOR 'report'@'%';
```

Actual error output:

```
ERROR 1410 (42000): You are not allowed to create a user with GRANT
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+---------------------------------------+
| Grants for web@%                      |
+---------------------------------------+
| GRANT USAGE ON *.* TO `web`@`%`       |
| GRANT SELECT ON `shop`.* TO `web`@`%` |
+---------------------------------------+
2 rows in set (0.00 sec)

+------------------------------------------+
| Grants for report@%                      |
+------------------------------------------+
| GRANT USAGE ON *.* TO `report`@`%`       |
| GRANT SELECT ON `shop`.* TO `report`@`%` |
+------------------------------------------+
2 rows in set (0.00 sec)
```

## 11. The account was renamed
<a id="11-account-was-renamed"></a>

app_user became shop_web with RENAME USER. An older script still grants to the old name.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1410 · The account was renamed
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT SELECT ON shop.* TO 'app_user'@'%';
RENAME USER 'app_user'@'%' TO 'shop_web'@'%';

-- [2] Reproduce · run as root · expect ERROR 1410
GRANT INSERT ON shop.* TO 'app_user'@'%';

-- [3] Check the cause · run as root
SELECT user, host, db FROM mysql.db WHERE db = 'shop';

-- [4] Fix: run the corrected statement · run as root · expect no error
GRANT INSERT ON shop.* TO 'shop_web'@'%';
SHOW GRANTS FOR 'shop_web'@'%';
```

Actual error output:

```
ERROR 1410 (42000): You are not allowed to create a user with GRANT
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+----------------------------------------------------+
| Grants for shop_web@%                              |
+----------------------------------------------------+
| GRANT USAGE ON *.* TO `shop_web`@`%`               |
| GRANT SELECT, INSERT ON `shop`.* TO `shop_web`@`%` |
+----------------------------------------------------+
2 rows in set (0.00 sec)
```

## 12. The user was removed with DELETE FROM mysql.user
<a id="12-deleted-from-mysql-user"></a>

DELETE FROM mysql.user removes the account but leaves its privileges in the other tables. GRANT then fails with 1410, and CREATE USER may fail too: in a separate test it gave 1396.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1410 · The user was removed with DELETE FROM mysql.user
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT SELECT ON shop.* TO 'app_user'@'%';
DELETE FROM mysql.user WHERE user = 'app_user';
FLUSH PRIVILEGES;

-- [2] Reproduce · run as root · expect ERROR 1410
GRANT INSERT ON shop.* TO 'app_user'@'%';

-- [3] Check the cause · run as root
SELECT user, host FROM mysql.user WHERE user = 'app_user';
SELECT user, host, db FROM mysql.db WHERE user = 'app_user';

-- [4] Fix · run as root
DROP USER IF EXISTS 'app_user'@'%';
SELECT user, host, db FROM mysql.db WHERE user = 'app_user';
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';

-- [5] After the fix · run as root · expect no error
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

## 13. The CREATE USER before it failed on the password policy
<a id="13-create-user-failed-on-password-policy"></a>

Two lines run together: CREATE USER with the password 1234, then GRANT. The server has validate_password, so the user is refused with 1819, and the GRANT fails with 1410 as a result.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1410 · The CREATE USER before it failed on the password policy
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
INSTALL COMPONENT 'file://component_validate_password';

-- [2] Reproduce · run as root · expect ERROR 1410
CREATE USER 'app_user'@'%' IDENTIFIED BY '1234';
GRANT SELECT ON shop.* TO 'app_user'@'%';

-- [3] Check the cause · run as root
SELECT user, host FROM mysql.user WHERE user = 'app_user';
SHOW VARIABLES LIKE 'validate_password.%';

-- [4] Fix: run the corrected statement · run as root · expect no error
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT SELECT ON shop.* TO 'app_user'@'%';
SHOW GRANTS FOR 'app_user'@'%';
```

Actual error output:

```
ERROR 1819 (HY000): Your password does not satisfy the current policy requirements
ERROR 1410 (42000): You are not allowed to create a user with GRANT
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

Query OK, 0 rows affected (0.00 sec)

+--------------------------------------------+
| Grants for app_user@%                      |
+--------------------------------------------+
| GRANT USAGE ON *.* TO `app_user`@`%`       |
| GRANT SELECT ON `shop`.* TO `app_user`@`%` |
+--------------------------------------------+
2 rows in set (0.00 sec)
```

## 14. The CREATE USER before it asked for mysql_native_password
<a id="14-create-user-failed-on-old-plugin"></a>

An 8.0 setup script creates the user WITH mysql_native_password and then grants. On 8.4 that plugin is off, so CREATE USER fails with 1524 and the GRANT finds no user.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1410 · The CREATE USER before it asked for mysql_native_password
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;

-- [2] Reproduce · run as root · expect ERROR 1410
CREATE USER 'app_user'@'%' IDENTIFIED WITH mysql_native_password BY 'App_Pw_2026';
GRANT SELECT ON shop.* TO 'app_user'@'%';

-- [3] Check the cause · run as root
SELECT user, host FROM mysql.user WHERE user = 'app_user';

-- [4] Fix: run the corrected statement · run as root · expect no error
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT SELECT ON shop.* TO 'app_user'@'%';
SHOW GRANTS FOR 'app_user'@'%';
```

Actual error output:

```
ERROR 1524 (HY000): Plugin 'mysql_native_password' is not loaded
ERROR 1410 (42000): You are not allowed to create a user with GRANT
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

Query OK, 0 rows affected (0.00 sec)

+--------------------------------------------+
| Grants for app_user@%                      |
+--------------------------------------------+
| GRANT USAGE ON *.* TO `app_user`@`%`       |
| GRANT SELECT ON `shop`.* TO `app_user`@`%` |
+--------------------------------------------+
2 rows in set (0.00 sec)
```

## 15. You may grant, but not create users
<a id="15-grantor-cannot-create-users"></a>

lab_a has WITH GRANT OPTION on shop and wants to share it with partner, who has no account yet. Granting is allowed; creating accounts is a separate privilege.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1410 · You may grant, but not create users
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
GRANT SELECT, INSERT ON shop.* TO 'lab_a'@'%' WITH GRANT OPTION;

-- [2] Reproduce · run as lab_a · expect ERROR 1410
GRANT SELECT ON shop.* TO 'partner'@'%';

-- [3] Check the cause · run as lab_a
SHOW GRANTS;

-- [4] Fix · run as root
CREATE USER 'partner'@'%' IDENTIFIED BY 'App_Pw_2026';

-- [5] After the fix · run as lab_a · expect no error
GRANT SELECT ON shop.* TO 'partner'@'%';
```

Actual error output:

```
ERROR 1410 (42000): You are not allowed to create a user with GRANT
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)
```

## 16. The role was never created
<a id="16-role-was-never-created"></a>

shop_read is meant to be a role. GRANT treats it like any account, so the message talks about creating a user.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1410 · The role was never created
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';

-- [2] Reproduce · run as root · expect ERROR 1410
GRANT SELECT ON shop.* TO 'shop_read';

-- [3] Check the cause · run as root
SELECT user, host FROM mysql.user WHERE user = 'shop_read';

-- [4] Fix · run as root
CREATE ROLE 'shop_read';

-- [5] After the fix · run as root · expect no error
GRANT SELECT ON shop.* TO 'shop_read';
GRANT 'shop_read' TO 'app_user'@'%';
SHOW GRANTS FOR 'app_user'@'%' USING 'shop_read';
```

Actual error output:

```
ERROR 1410 (42000): You are not allowed to create a user with GRANT
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

Query OK, 0 rows affected (0.00 sec)

+--------------------------------------------+
| Grants for app_user@%                      |
+--------------------------------------------+
| GRANT USAGE ON *.* TO `app_user`@`%`       |
| GRANT SELECT ON `shop`.* TO `app_user`@`%` |
| GRANT `shop_read`@`%` TO `app_user`@`%`    |
+--------------------------------------------+
3 rows in set (0.00 sec)
```

## 17. A procedure parameter used as the user name
<a id="17-procedure-variable-taken-as-a-name"></a>

The procedure is called with 'kim', who exists. But in GRANT ... TO p_user, MySQL takes p_user as a literal name and looks for a user called p_user.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1410 · A procedure parameter used as the user name
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'kim'@'%' IDENTIFIED BY 'App_Pw_2026';
DELIMITER //
CREATE PROCEDURE shop.grant_read(IN p_user VARCHAR(32))
BEGIN
  GRANT SELECT ON shop.* TO p_user;
END//
DELIMITER ;

-- [2] Reproduce · run as root · expect ERROR 1410
CALL shop.grant_read('kim');

-- [3] Check the cause · run as root
SELECT user, host FROM mysql.user WHERE user IN ('kim', 'p_user');
SELECT routine_definition FROM information_schema.routines WHERE routine_schema = 'shop' AND routine_name = 'grant_read';

-- [4] Fix · run as root
DROP PROCEDURE shop.grant_read;
DELIMITER //
CREATE PROCEDURE shop.grant_read(IN p_user VARCHAR(32))
BEGIN
  SET @s = CONCAT('GRANT SELECT ON shop.* TO ', QUOTE(p_user), '@', QUOTE('%'));
  PREPARE st FROM @s;
  EXECUTE st;
  DEALLOCATE PREPARE st;
END//
DELIMITER ;

-- [5] After the fix · run as root · expect no error
CALL shop.grant_read('kim');
SHOW GRANTS FOR 'kim'@'%';
```

Actual error output:

```
ERROR 1410 (42000): You are not allowed to create a user with GRANT
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+---------------------------------------+
| Grants for kim@%                      |
+---------------------------------------+
| GRANT USAGE ON *.* TO `kim`@`%`       |
| GRANT SELECT ON `shop`.* TO `kim`@`%` |
+---------------------------------------+
2 rows in set (0.00 sec)
```

## 18. GRANT PROXY to an account that does not exist
<a id="18-grant-proxy-to-missing-account"></a>

GRANT PROXY lets lee act as shop_admin. The account after TO must exist.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1410 · GRANT PROXY to an account that does not exist
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER 'shop_admin'@'%' IDENTIFIED BY 'App_Pw_2026';

-- [2] Reproduce · run as root · expect ERROR 1410
GRANT PROXY ON 'shop_admin'@'%' TO 'lee'@'%';

-- [3] Check the cause · run as root
SELECT user, host FROM mysql.user WHERE user IN ('shop_admin', 'lee');

-- [4] Fix · run as root
CREATE USER 'lee'@'%' IDENTIFIED BY 'App_Pw_2026';

-- [5] After the fix · run as root · expect no error
GRANT PROXY ON 'shop_admin'@'%' TO 'lee'@'%';
SHOW GRANTS FOR 'lee'@'%';
```

Actual error output:

```
ERROR 1410 (42000): You are not allowed to create a user with GRANT
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+----------------------------------------------+
| Grants for lee@%                             |
+----------------------------------------------+
| GRANT USAGE ON *.* TO `lee`@`%`              |
| GRANT PROXY ON `shop_admin`@`%` TO `lee`@`%` |
+----------------------------------------------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1410](https://errorfixlab.96ssg.com/en/mysql-1410/). Outputs are copied from the verification run, not written by hand.
