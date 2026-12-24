# MySQL ERROR 1045 (28000): Access denied for user 'app_user'@'127.0.0.1' (using password: YES)

The server rejected the login: no account matched this user, host and password combination.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-24

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1045/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1045/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1045/)

## Causes

1. [Wrong password (case differs)](#1-wrong-password)
2. [No password sent (using password: NO)](#2-no-password-given)
3. [Account exists only for another host (e.g. localhost)](#3-account-host-mismatch)
4. [User name in different case (App_User vs app_user)](#4-user-name-case)
5. [Account created as 'app_user@%' with one pair of quotes](#5-quotes-around-user-at-host)
6. [Password changed, but an old account for the same user on another host remains](#6-same-user-two-hosts-old-password)
7. [mysql.user edited with UPDATE, but no FLUSH PRIVILEGES](#7-direct-update-without-flush)
8. [Plain-text password written into authentication_string](#8-plain-text-authentication-string)
9. [An anonymous user ''@'127.0.0.1' takes the login](#9-anonymous-user)
10. [Old password still used after DISCARD OLD PASSWORD](#10-old-password-discarded)
11. [Account requires a client certificate (REQUIRE X509)](#11-require-x509)
12. [LOAD DATA INFILE without the FILE privilege (already logged in)](#12-load-data-infile-file-privilege)

## 1. Wrong password (case differs)
<a id="1-wrong-password"></a>

The account was created with App_Pw_2026, and the client sent app_pw_2026. MySQL passwords are case-sensitive, so the login failed with Access denied for user 'app_user'@'127.0.0.1' (using password: YES). YES only means a password was sent, not that it was right.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · Wrong password (case differs)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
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
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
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
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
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

## 4. User name in different case (App_User vs app_user)
<a id="4-user-name-case"></a>

The account is app_user, but the client logged in as App_User with the correct password. MySQL user names are case-sensitive, so there was no such user. The message repeats the name you sent, 'App_User'@'127.0.0.1', which is the only clue.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · User name in different case (App_User vs app_user)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';

-- [2] Reproduce · run as App_User · expect ERROR 1045
-- $ mysql -h 127.0.0.1 -u App_User -p'App_Pw_2026' shop
SELECT USER(), CURRENT_USER();

-- [3] Check the cause · run as root
SELECT user, host, user = BINARY 'App_User' AS exact_match
FROM mysql.user
WHERE LOWER(user) = LOWER('App_User');

-- [4] Fix: run the corrected statement · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT USER(), CURRENT_USER();
```

Actual error output:

```
ERROR 1045 (28000): Access denied for user 'App_User'@'127.0.0.1' (using password: YES)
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

## 5. Account created as 'app_user@%' with one pair of quotes
<a id="5-quotes-around-user-at-host"></a>

The account was created with CREATE USER 'app_user@%'. With a single pair of quotes the whole text becomes the user name, and because no host was given MySQL filled in %. CREATE USER and GRANT both succeeded, so nothing looked wrong until app_user tried to log in.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · Account created as 'app_user@%' with one pair of quotes
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user@%' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user@%';

-- [2] Reproduce · run as app_user · expect ERROR 1045
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT USER(), CURRENT_USER();

-- [3] Check the cause · run as root
SELECT CONCAT('[', user, ']') AS user, CONCAT('[', host, ']') AS host
FROM mysql.user
WHERE user LIKE 'app_user%';

-- [4] Fix · run as root
RENAME USER 'app_user@%'@'%' TO 'app_user'@'%';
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

## 6. Password changed, but an old account for the same user on another host remains
<a id="6-same-user-two-hosts-old-password"></a>

Only 'app_user'@'%' got the new password New_Pw_2026. An older 'app_user'@'127.0.0.1' account still had the old password. When the user name is the same, MySQL picks the account with the more specific host first, so a connection from 127.0.0.1 was checked against the 127.0.0.1 account and the new password was rejected with 1045.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · Password changed, but an old account for the same user on another host remains
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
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

## 7. mysql.user edited with UPDATE, but no FLUSH PRIVILEGES
<a id="7-direct-update-without-flush"></a>

To open a localhost account to other hosts, host was changed to % with a plain UPDATE on mysql.user and mysql.db. The rows changed, but the server checks logins against the copy of the grant tables it holds in memory, which still had localhost.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · mysql.user edited with UPDATE, but no FLUSH PRIVILEGES
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'localhost' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'localhost';
UPDATE mysql.user SET host = '%' WHERE user = 'app_user';
UPDATE mysql.db SET host = '%' WHERE user = 'app_user';

-- [2] Reproduce · run as app_user · expect ERROR 1045
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT USER(), CURRENT_USER();

-- [3] Check the cause · run as root
SELECT user, host FROM mysql.user WHERE user = 'app_user';
SHOW GRANTS FOR 'app_user'@'localhost';

-- [4] Fix · run as root
FLUSH PRIVILEGES;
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

## 8. Plain-text password written into authentication_string
<a id="8-plain-text-authentication-string"></a>

An old "reset the password" recipe was followed: UPDATE mysql.user SET authentication_string = 'App_Pw_2026', then FLUSH PRIVILEGES. That column holds a hash, not the password. The text is not a valid caching_sha2_password hash, so logging in with exactly that password fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · Plain-text password written into authentication_string
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'Old_Pw_2025';
GRANT ALL ON shop.* TO 'app_user'@'%';
UPDATE mysql.user SET authentication_string = 'App_Pw_2026' WHERE user = 'app_user';
FLUSH PRIVILEGES;

-- [2] Reproduce · run as app_user · expect ERROR 1045
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT USER(), CURRENT_USER();

-- [3] Check the cause · run as root
SELECT user, host, plugin, LENGTH(authentication_string) AS len,
       authentication_string LIKE '$A$%' AS looks_hashed
FROM mysql.user
WHERE user = 'app_user';

-- [4] Fix · run as root
UPDATE mysql.user SET authentication_string = '' WHERE user = 'app_user';
FLUSH PRIVILEGES;
ALTER USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
SELECT LENGTH(authentication_string) AS len, authentication_string LIKE '$A$%' AS looks_hashed
FROM mysql.user
WHERE user = 'app_user';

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

## 9. An anonymous user ''@'127.0.0.1' takes the login
<a id="9-anonymous-user"></a>

'app_user'@'%' existed and the password App_Pw_2026 was correct, but there was also an anonymous account ''@'127.0.0.1' (empty user name). MySQL sorts accounts by host first, so the more specific 127.0.0.1 row was picked before app_user@%, even though its user name is blank. That account has no password, so the login with a password was rejected with 1045.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · An anonymous user ''@'127.0.0.1' takes the login
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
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

## 10. Old password still used after DISCARD OLD PASSWORD
<a id="10-old-password-discarded"></a>

The password was rotated with MySQL's dual-password feature: RETAIN CURRENT PASSWORD keeps the old one valid next to the new one, and DISCARD OLD PASSWORD ends that. One client still had Old_Pw_2025 in its settings, so it was refused from the moment the old password was discarded.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · Old password still used after DISCARD OLD PASSWORD
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'Old_Pw_2025';
GRANT ALL ON shop.* TO 'app_user'@'%';
ALTER USER 'app_user'@'%' IDENTIFIED BY 'New_Pw_2026' RETAIN CURRENT PASSWORD;
ALTER USER 'app_user'@'%' DISCARD OLD PASSWORD;

-- [2] Reproduce · run as app_user · expect ERROR 1045
-- $ mysql -h 127.0.0.1 -u app_user -p'Old_Pw_2025' shop
SELECT USER(), CURRENT_USER();

-- [3] Check the cause · run as root
SELECT user, host, password_last_changed IS NOT NULL AS was_changed,
       COALESCE(JSON_CONTAINS_PATH(user_attributes, 'one', '$.additional_password'), 0) AS old_password_kept
FROM mysql.user
WHERE user = 'app_user';

-- [4] Fix: run the corrected statement · run as app_user · expect no error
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

## 11. Account requires a client certificate (REQUIRE X509)
<a id="11-require-x509"></a>

User, host and password were all correct, but the account was created with REQUIRE X509 and the client sent no certificate. The message says nothing about certificates; it is the same Access denied ... (using password: YES) as a wrong password.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · Account requires a client certificate (REQUIRE X509)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026' REQUIRE X509;
GRANT ALL ON shop.* TO 'app_user'@'%';

-- [2] Reproduce · run as app_user · expect ERROR 1045
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT USER(), CURRENT_USER();

-- [3] Check the cause · run as root
SELECT user, host, ssl_type FROM mysql.user WHERE user = 'app_user';

-- [4] Fix · run as root
ALTER USER 'app_user'@'%' REQUIRE SSL;

-- [5] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT USER(), CURRENT_USER();
SHOW SESSION STATUS LIKE 'Ssl_cipher';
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

+---------------+------------------------+
| Variable_name | Value                  |
+---------------+------------------------+
| Ssl_cipher    | TLS_AES_128_GCM_SHA256 |
+---------------+------------------------+
1 row in set (0.00 sec)
```

## 12. LOAD DATA INFILE without the FILE privilege (already logged in)
<a id="12-load-data-infile-file-privilege"></a>

lab_a was connected and had ALL on its own database, yet LOAD DATA INFILE returned 1045. Reading a file on the server needs the global FILE privilege, which a database-level ALL does not include.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · LOAD DATA INFILE without the FILE privilege (already logged in)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-24
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
\! rm -f /var/lib/mysql-files/orders.csv
SELECT 1, 1200 UNION ALL SELECT 2, 500
INTO OUTFILE '/var/lib/mysql-files/orders.csv' FIELDS TERMINATED BY ',';

-- [2] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT);

-- [3] Reproduce · run as lab_a · expect ERROR 1045
LOAD DATA INFILE '/var/lib/mysql-files/orders.csv'
INTO TABLE orders FIELDS TERMINATED BY ',';

-- [4] Check the cause · run as lab_a
SELECT USER(), CURRENT_USER();
SHOW GRANTS;
SELECT @@secure_file_priv;

-- [5] Fix · run as root
GRANT FILE ON *.* TO 'lab_a'@'%';

-- [6] After the fix · run as lab_a · expect no error
LOAD DATA INFILE '/var/lib/mysql-files/orders.csv'
INTO TABLE orders FIELDS TERMINATED BY ',';
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1045 (28000): Access denied for user 'lab_a'@'%' (using password: YES)
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Deleted: 0  Skipped: 0  Warnings: 0

+----+--------+
| id | amount |
+----+--------+
|  1 |   1200 |
|  2 |    500 |
+----+--------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1045](https://errorfixlab.96ssg.com/en/mysql-1045/). Outputs are copied from the verification run, not written by hand.
