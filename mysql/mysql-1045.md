# MySQL ERROR 1045 (28000): Access denied for user 'app_user'@'127.0.0.1' (using password: YES)

The server rejected the login: no account matched this user, host and password combination.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1045/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1045/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1045/)

## Causes

1. [Wrong password (case differs)](#1-wrong-password)
2. [No password sent (using password: NO)](#2-no-password-given)
3. [Account exists only for another host (e.g. localhost)](#3-account-host-mismatch)
4. [Password changed, but an old account for the same user on another host remains](#4-same-user-two-hosts-old-password)
5. [An anonymous user ''@'127.0.0.1' takes the login](#5-anonymous-user)

## 1. Wrong password (case differs)
<a id="1-wrong-password"></a>

The account was created with App_Pw_2026, and the client sent app_pw_2026. MySQL passwords are case-sensitive, so the login failed with Access denied for user 'app_user'@'127.0.0.1' (using password: YES). YES only means a password was sent, not that it was right.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · Wrong password (case differs)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';

-- [2] Reproduce · run as app_user · expect ERROR 1045
-- $ mysql -h 127.0.0.1 -u app_user -p'app_pw_2026' shop
SELECT CURRENT_USER();

-- [3] Check · run as root
SELECT user, host, plugin FROM mysql.user WHERE user = 'app_user';

-- [4] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 1045 (28000): Access denied for user 'app_user'@'127.0.0.1' (using password: YES)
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

## 2. No password sent (using password: NO)
<a id="2-no-password-given"></a>

The same account has a password, but the client connected without -p, so the message ends in using password: NO. This is common when an environment variable or config file that should hold the password is empty.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · No password sent (using password: NO)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';

-- [2] Reproduce · run as app_user · expect ERROR 1045
-- $ mysql -h 127.0.0.1 -u app_user shop
SELECT CURRENT_USER();

-- [3] Check · run as root
SELECT user, host, plugin, authentication_string = '' AS empty_password FROM mysql.user WHERE user = 'app_user';

-- [4] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 1045 (28000): Access denied for user 'app_user'@'127.0.0.1' (using password: NO)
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

## 3. Account exists only for another host (e.g. localhost)
<a id="3-account-host-mismatch"></a>

The account was created as 'app_user'@'localhost', but the client connected over TCP to 127.0.0.1. The server saw the host as 127.0.0.1, no account matched app_user from that host, and the password was correct yet the login still failed with 1045. An app server connecting from another machine hits the same thing with its own IP in the message.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · Account exists only for another host (e.g. localhost)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'localhost' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'localhost';

-- [2] Reproduce · run as app_user · expect ERROR 1045
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();

-- [3] Check · run as root
SELECT user, host FROM mysql.user WHERE user = 'app_user';

-- [4] Fix · run as root
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';
SHOW GRANTS FOR 'app_user'@'%';

-- [5] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT USER(), CURRENT_USER();
```

Actual error output:

```
ERROR 1045 (28000): Access denied for user 'app_user'@'127.0.0.1' (using password: YES)
```

After the fix:

```
+--------------------+----------------+
| USER()             | CURRENT_USER() |
+--------------------+----------------+
| app_user@127.0.0.1 | app_user@%     |
+--------------------+----------------+
1 row in set (0.00 sec)
```

## 4. Password changed, but an old account for the same user on another host remains
<a id="4-same-user-two-hosts-old-password"></a>

Only 'app_user'@'%' got the new password New_Pw_2026. An older 'app_user'@'127.0.0.1' account still had the old password. When the user name is the same, MySQL picks the account with the more specific host first, so a connection from 127.0.0.1 was checked against the 127.0.0.1 account and the new password was rejected with 1045.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · Password changed, but an old account for the same user on another host remains
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'Old_Pw_2025';
CREATE USER 'app_user'@'127.0.0.1' IDENTIFIED BY 'Old_Pw_2025';
GRANT ALL ON shop.* TO 'app_user'@'%';
GRANT ALL ON shop.* TO 'app_user'@'127.0.0.1';
ALTER USER 'app_user'@'%' IDENTIFIED BY 'New_Pw_2026';

-- [2] Reproduce · run as app_user · expect ERROR 1045
-- $ mysql -h 127.0.0.1 -u app_user -p'New_Pw_2026' shop
SELECT USER(), CURRENT_USER();

-- [3] Check the cause · run as root
SELECT user, host FROM mysql.user WHERE user = 'app_user' ORDER BY host;

-- [4] Fix · run as root
DROP USER 'app_user'@'127.0.0.1';

-- [5] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'New_Pw_2026' shop
SELECT USER(), CURRENT_USER();
```

Actual error output:

```
ERROR 1045 (28000): Access denied for user 'app_user'@'127.0.0.1' (using password: YES)
```

After the fix:

```
+--------------------+----------------+
| USER()             | CURRENT_USER() |
+--------------------+----------------+
| app_user@127.0.0.1 | app_user@%     |
+--------------------+----------------+
1 row in set (0.00 sec)
```

## 5. An anonymous user ''@'127.0.0.1' takes the login
<a id="5-anonymous-user"></a>

'app_user'@'%' existed and the password App_Pw_2026 was correct, but there was also an anonymous account ''@'127.0.0.1' (empty user name). MySQL sorts accounts by host first, so the more specific 127.0.0.1 row was picked before app_user@%, even though its user name is blank. That account has no password, so the login with a password was rejected with 1045.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · An anonymous user ''@'127.0.0.1' takes the login
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';
CREATE USER ''@'127.0.0.1';

-- [2] Reproduce · run as app_user · expect ERROR 1045
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT USER(), CURRENT_USER();

-- [3] Check the cause · run as root
SELECT CONCAT('[', user, ']') AS user, host, authentication_string = '' AS empty_password FROM mysql.user WHERE user IN ('app_user', '') ORDER BY host;

-- [4] Fix · run as root
DROP USER ''@'127.0.0.1';

-- [5] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT USER(), CURRENT_USER();
```

Actual error output:

```
ERROR 1045 (28000): Access denied for user 'app_user'@'127.0.0.1' (using password: YES)
```

After the fix:

```
+--------------------+----------------+
| USER()             | CURRENT_USER() |
+--------------------+----------------+
| app_user@127.0.0.1 | app_user@%     |
+--------------------+----------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1045](https://errorfixlab.96ssg.com/en/mysql-1045/). Outputs are copied from the verification run, not written by hand.
