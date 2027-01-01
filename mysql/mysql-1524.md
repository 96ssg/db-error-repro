# MySQL ERROR 1524 (HY000): Plugin 'mysql_native_password' is not loaded

The statement or the account uses a plugin that is not active on this server. On MySQL 8.4 that is usually mysql_native_password, which is off by default.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2027-01-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1524/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1524/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1524/)

## Causes

1. [CREATE USER ... IDENTIFIED WITH mysql_native_password (old script)](#1-create-user-native-password)
2. [ALTER USER ... IDENTIFIED WITH mysql_native_password (for an old client)](#2-alter-user-native-password)
3. [Login fails after moving to 8.4: the account still uses the old plugin](#3-login-after-upgrade)
4. [Accounts copied from an old server with their password hash](#4-accounts-copied-from-old-server)
5. [Changing only the password of an account on the old plugin](#5-change-password-of-old-account)
6. [GRANT to an account on the old plugin](#6-grant-to-old-account)
7. [Locking an old account (ACCOUNT LOCK)](#7-lock-old-account)
8. [CREATE USER IF NOT EXISTS, although the user already exists](#8-create-user-if-not-exists)
9. [One account in a multi-user CREATE USER uses the old plugin](#9-one-account-in-the-list)
10. [auth_socket is not installed](#10-auth-socket-not-installed)
11. [unix_socket is the MariaDB name](#11-unix-socket-is-mariadb)
12. [ed25519 accounts from MariaDB](#12-ed25519-is-mariadb)
13. [A misspelled plugin name (caching_sha256_password)](#13-misspelled-plugin-name)
14. [The password was written after WITH instead of BY](#14-password-written-after-with)
15. [The plugin column in mysql.user was changed with UPDATE](#15-plugin-column-edited-by-hand)
16. [mysql_no_login for an account that only owns views](#16-mysql-no-login-not-installed)
17. [CLONE without the clone plugin](#17-clone-plugin-not-installed)

## 1. CREATE USER ... IDENTIFIED WITH mysql_native_password (old script)
<a id="1-create-user-native-password"></a>

Setup scripts written for 5.7 and 8.0 often name the old plugin. On 8.4.13 the statement fails and no user is created.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1524 · CREATE USER ... IDENTIFIED WITH mysql_native_password (old script)
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;

-- [2] Reproduce · run as root · expect ERROR 1524
CREATE USER 'app_user'@'%' IDENTIFIED WITH mysql_native_password BY 'App_Pw_2026';

-- [3] Check the cause · run as root
SELECT plugin_name, plugin_status FROM information_schema.plugins WHERE plugin_type = 'AUTHENTICATION';

-- [4] Fix · run as root
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';
SELECT user, host, plugin FROM mysql.user WHERE user = 'app_user';

-- [5] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 1524 (HY000): Plugin 'mysql_native_password' is not loaded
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

## 2. ALTER USER ... IDENTIFIED WITH mysql_native_password (for an old client)
<a id="2-alter-user-native-password"></a>

A common answer to login trouble with an old driver is to switch the account to the old plugin. On 8.4 the switch itself fails with 1524.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1524 · ALTER USER ... IDENTIFIED WITH mysql_native_password (for an old client)
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';

-- [2] Reproduce · run as root · expect ERROR 1524
ALTER USER 'app_user'@'%' IDENTIFIED WITH mysql_native_password BY 'App_Pw_2026';

-- [3] Check the cause · run as root
SELECT user, host, plugin FROM mysql.user WHERE user = 'app_user';
SELECT plugin_name, plugin_status FROM information_schema.plugins WHERE plugin_type = 'AUTHENTICATION';

-- [4] Fix · run as root
ALTER USER 'app_user'@'%' IDENTIFIED WITH caching_sha2_password BY 'App_Pw_2026';
SELECT user, host, plugin FROM mysql.user WHERE user = 'app_user';

-- [5] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 1524 (HY000): Plugin 'mysql_native_password' is not loaded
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

## 3. Login fails after moving to 8.4: the account still uses the old plugin
<a id="3-login-after-upgrade"></a>

app_user was created while mysql_native_password was on. The server was then restarted with the plugin off, which is the 8.4 default. The password is correct, but the login is refused with 1524.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1524 · Login fails after moving to 8.4: the account still uses the old plugin
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
-- my.cnf: [mysqld]
-- mysql_native_password=ON
-- This setting was added to my.cnf and the MySQL server was restarted before running the SQL below.
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED WITH mysql_native_password BY 'App_Pw_2026';
GRANT SELECT ON shop.* TO 'app_user'@'%';

-- [2] Setup · run as root
-- my.cnf: [mysqld]
-- mysql_native_password=OFF
-- This setting was added to my.cnf and the MySQL server was restarted before running the SQL below.
SELECT plugin_name, plugin_status FROM information_schema.plugins WHERE plugin_name = 'mysql_native_password';

-- [3] Reproduce · run as app_user · expect ERROR 1524
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();

-- [4] Check the cause · run as root
SELECT user, host, plugin FROM mysql.user
WHERE plugin NOT IN (SELECT plugin_name FROM information_schema.plugins WHERE plugin_status = 'ACTIVE');

-- [5] Fix · run as root
ALTER USER 'app_user'@'%' IDENTIFIED WITH caching_sha2_password BY 'App_Pw_2026';

-- [6] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();
SHOW GRANTS;
```

Actual error output:

```
ERROR 1524 (HY000): Plugin 'mysql_native_password' is not loaded
```

After the fix:

```
+----------------+
| CURRENT_USER() |
+----------------+
| app_user@%     |
+----------------+
1 row in set (0.00 sec)

+--------------------------------------------+
| Grants for app_user@%                      |
+--------------------------------------------+
| GRANT USAGE ON *.* TO `app_user`@`%`       |
| GRANT SELECT ON `shop`.* TO `app_user`@`%` |
+--------------------------------------------+
2 rows in set (0.00 sec)
```

## 4. Accounts copied from an old server with their password hash
<a id="4-accounts-copied-from-old-server"></a>

SHOW CREATE USER on an old server prints IDENTIFIED WITH 'mysql_native_password' AS '*C832...'. Running that line on 8.4 fails. It matters when nobody knows the original passwords: the hash cannot be reused for the new plugin (caching_sha2_password AS '*...' was refused with 1827).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1524 · Accounts copied from an old server with their password hash
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;

-- [2] Reproduce · run as root · expect ERROR 1524
CREATE USER 'app_user'@'%' IDENTIFIED WITH 'mysql_native_password' AS '*C83213FFDDDD51D7668F18C4A822F5355313E8AE';

-- [3] Check the cause · run as root
SELECT plugin_name, plugin_status FROM information_schema.plugins WHERE plugin_type = 'AUTHENTICATION';

-- [4] Fix · run as root
-- my.cnf: [mysqld]
-- mysql_native_password=ON
-- This setting was added to my.cnf and the MySQL server was restarted before running the SQL below.
SELECT plugin_name, plugin_status FROM information_schema.plugins WHERE plugin_name = 'mysql_native_password';

-- [5] Fix · run as root
CREATE USER 'app_user'@'%' IDENTIFIED WITH 'mysql_native_password' AS '*C83213FFDDDD51D7668F18C4A822F5355313E8AE';
GRANT ALL ON shop.* TO 'app_user'@'%';

-- [6] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 1524 (HY000): Plugin 'mysql_native_password' is not loaded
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

## 5. Changing only the password of an account on the old plugin
<a id="5-change-password-of-old-account"></a>

ALTER USER ... IDENTIFIED BY 'New_Pw_2027' does not mention any plugin, yet it fails. Without WITH, MySQL keeps the account's current plugin, and that one is off.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1524 · Changing only the password of an account on the old plugin
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
-- my.cnf: [mysqld]
-- mysql_native_password=ON
-- This setting was added to my.cnf and the MySQL server was restarted before running the SQL below.
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED WITH mysql_native_password BY 'App_Pw_2026';
GRANT SELECT ON shop.* TO 'app_user'@'%';

-- [2] Setup · run as root
-- my.cnf: [mysqld]
-- mysql_native_password=OFF
-- This setting was added to my.cnf and the MySQL server was restarted before running the SQL below.
SELECT plugin_name, plugin_status FROM information_schema.plugins WHERE plugin_name = 'mysql_native_password';

-- [3] Reproduce · run as root · expect ERROR 1524
ALTER USER 'app_user'@'%' IDENTIFIED BY 'New_Pw_2027';

-- [4] Check the cause · run as root
SELECT user, host, plugin FROM mysql.user WHERE user = 'app_user';

-- [5] Fix · run as root
ALTER USER 'app_user'@'%' IDENTIFIED WITH caching_sha2_password BY 'New_Pw_2027';

-- [6] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'New_Pw_2027' shop
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 1524 (HY000): Plugin 'mysql_native_password' is not loaded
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

## 6. GRANT to an account on the old plugin
<a id="6-grant-to-old-account"></a>

Nothing about passwords here: GRANT INSERT ON shop.* alone fails with 1524, because report_user uses a plugin that is off. It looks like a privilege problem, but it is the account.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1524 · GRANT to an account on the old plugin
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
-- my.cnf: [mysqld]
-- mysql_native_password=ON
-- This setting was added to my.cnf and the MySQL server was restarted before running the SQL below.
CREATE DATABASE shop;
CREATE USER 'report_user'@'%' IDENTIFIED WITH mysql_native_password BY 'App_Pw_2026';
GRANT SELECT ON shop.* TO 'report_user'@'%';
CREATE TABLE shop.orders (id INT PRIMARY KEY);
INSERT INTO shop.orders VALUES (1), (2);

-- [2] Setup · run as root
-- my.cnf: [mysqld]
-- mysql_native_password=OFF
-- This setting was added to my.cnf and the MySQL server was restarted before running the SQL below.
SELECT plugin_name, plugin_status FROM information_schema.plugins WHERE plugin_name = 'mysql_native_password';

-- [3] Reproduce · run as root · expect ERROR 1524
GRANT INSERT ON shop.* TO 'report_user'@'%';

-- [4] Check the cause · run as root
SELECT user, host, plugin FROM mysql.user WHERE user = 'report_user';
SHOW GRANTS FOR 'report_user'@'%';

-- [5] Fix · run as root
ALTER USER 'report_user'@'%' IDENTIFIED WITH caching_sha2_password BY 'App_Pw_2026';
GRANT INSERT ON shop.* TO 'report_user'@'%';

-- [6] After the fix · run as report_user · expect no error
-- $ mysql -h 127.0.0.1 -u report_user -p'App_Pw_2026' shop
INSERT INTO orders VALUES (3);
SELECT COUNT(*) FROM orders;
```

Actual error output:

```
ERROR 1524 (HY000): Plugin 'mysql_native_password' is not loaded
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----------+
| COUNT(*) |
+----------+
|        3 |
+----------+
1 row in set (0.00 sec)
```

## 7. Locking an old account (ACCOUNT LOCK)
<a id="7-lock-old-account"></a>

kim has left and the account should be locked. ALTER USER ... ACCOUNT LOCK fails with 1524, so the account is not locked.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1524 · Locking an old account (ACCOUNT LOCK)
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
-- my.cnf: [mysqld]
-- mysql_native_password=ON
-- This setting was added to my.cnf and the MySQL server was restarted before running the SQL below.
CREATE DATABASE shop;
CREATE USER 'kim'@'%' IDENTIFIED WITH mysql_native_password BY 'App_Pw_2026';
GRANT SELECT ON shop.* TO 'kim'@'%';

-- [2] Setup · run as root
-- my.cnf: [mysqld]
-- mysql_native_password=OFF
-- This setting was added to my.cnf and the MySQL server was restarted before running the SQL below.
SELECT plugin_name, plugin_status FROM information_schema.plugins WHERE plugin_name = 'mysql_native_password';

-- [3] Reproduce · run as root · expect ERROR 1524
ALTER USER 'kim'@'%' ACCOUNT LOCK;

-- [4] Check the cause · run as root
SELECT user, host, plugin, account_locked FROM mysql.user WHERE user = 'kim';

-- [5] Fix: run the corrected statement · run as root · expect no error
ALTER USER 'kim'@'%' IDENTIFIED WITH caching_sha2_password BY 'Left_Company_2027' ACCOUNT LOCK;
SELECT user, host, plugin, account_locked FROM mysql.user WHERE user = 'kim';
```

Actual error output:

```
ERROR 1524 (HY000): Plugin 'mysql_native_password' is not loaded
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+------+------+-----------------------+----------------+
| user | host | plugin                | account_locked |
+------+------+-----------------------+----------------+
| kim  | %    | caching_sha2_password | Y              |
+------+------+-----------------------+----------------+
1 row in set (0.00 sec)
```

## 8. CREATE USER IF NOT EXISTS, although the user already exists
<a id="8-create-user-if-not-exists"></a>

A start-up script runs CREATE USER IF NOT EXISTS every time. The user is already there, so you would expect it to be skipped, but the plugin name is checked anyway and the script stops.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1524 · CREATE USER IF NOT EXISTS, although the user already exists
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';

-- [2] Reproduce · run as root · expect ERROR 1524
CREATE USER IF NOT EXISTS 'app_user'@'%' IDENTIFIED WITH mysql_native_password BY 'App_Pw_2026';

-- [3] Check the cause · run as root
SELECT user, host, plugin FROM mysql.user WHERE user = 'app_user';

-- [4] Fix: run the corrected statement · run as root · expect no error
CREATE USER IF NOT EXISTS 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
SHOW WARNINGS;
```

Actual error output:

```
ERROR 1524 (HY000): Plugin 'mysql_native_password' is not loaded
```

After the fix:

```
Query OK, 0 rows affected, 1 warning (0.01 sec)

+-------+------+-------------------------------------------------+
| Level | Code | Message                                         |
+-------+------+-------------------------------------------------+
| Note  | 3163 | Authorization ID 'app_user'@'%' already exists. |
+-------+------+-------------------------------------------------+
1 row in set (0.00 sec)
```

## 9. One account in a multi-user CREATE USER uses the old plugin
<a id="9-one-account-in-the-list"></a>

web and batch are fine; only legacy names mysql_native_password. The whole statement fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1524 · One account in a multi-user CREATE USER uses the old plugin
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;

-- [2] Reproduce · run as root · expect ERROR 1524
CREATE USER
  'web'@'%' IDENTIFIED BY 'App_Pw_2026',
  'batch'@'%' IDENTIFIED BY 'App_Pw_2026',
  'legacy'@'%' IDENTIFIED WITH mysql_native_password BY 'App_Pw_2026';

-- [3] Check the cause · run as root
SELECT user, host FROM mysql.user WHERE user IN ('web', 'batch', 'legacy');

-- [4] Fix: run the corrected statement · run as root · expect no error
CREATE USER
  'web'@'%' IDENTIFIED BY 'App_Pw_2026',
  'batch'@'%' IDENTIFIED BY 'App_Pw_2026',
  'legacy'@'%' IDENTIFIED BY 'App_Pw_2026';
SELECT user, host, plugin FROM mysql.user WHERE user IN ('web', 'batch', 'legacy');
```

Actual error output:

```
ERROR 1524 (HY000): Plugin 'mysql_native_password' is not loaded
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+--------+------+-----------------------+
| user   | host | plugin                |
+--------+------+-----------------------+
| batch  | %    | caching_sha2_password |
| legacy | %    | caching_sha2_password |
| web    | %    | caching_sha2_password |
+--------+------+-----------------------+
3 rows in set (0.00 sec)
```

## 10. auth_socket is not installed
<a id="10-auth-socket-not-installed"></a>

auth_socket lets an operating system user log in without a password. Guides for Ubuntu use it for root, but on a server where the plugin was never installed, IDENTIFIED WITH auth_socket fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1524 · auth_socket is not installed
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as root · expect ERROR 1524
CREATE USER 'ops'@'localhost' IDENTIFIED WITH auth_socket;

-- [2] Check the cause · run as root
SELECT plugin_name, plugin_status FROM information_schema.plugins WHERE plugin_name = 'auth_socket';
SHOW VARIABLES LIKE 'plugin_dir';

-- [3] Fix · run as root
INSTALL PLUGIN auth_socket SONAME 'auth_socket.so';
SELECT plugin_name, plugin_status, plugin_library FROM information_schema.plugins WHERE plugin_name = 'auth_socket';

-- [4] After the fix · run as root · expect no error
CREATE USER 'ops'@'localhost' IDENTIFIED WITH auth_socket;
SELECT user, host, plugin FROM mysql.user WHERE user = 'ops';
```

Actual error output:

```
ERROR 1524 (HY000): Plugin 'auth_socket' is not loaded
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+------+-----------+-------------+
| user | host      | plugin      |
+------+-----------+-------------+
| ops  | localhost | auth_socket |
+------+-----------+-------------+
1 row in set (0.00 sec)
```

## 11. unix_socket is the MariaDB name
<a id="11-unix-socket-is-mariadb"></a>

Many answers for root access say unix_socket. That is the plugin of MariaDB. MySQL calls its own version auth_socket.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1524 · unix_socket is the MariaDB name
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as root · expect ERROR 1524
CREATE USER 'ops'@'localhost' IDENTIFIED WITH unix_socket;

-- [2] Check the cause · run as root
SELECT VERSION(), @@version_comment;
SELECT plugin_name FROM information_schema.plugins WHERE plugin_name LIKE '%socket%';

-- [3] Fix · run as root
INSTALL PLUGIN auth_socket SONAME 'auth_socket.so';

-- [4] After the fix · run as root · expect no error
CREATE USER 'ops'@'localhost' IDENTIFIED WITH auth_socket;
SELECT user, host, plugin FROM mysql.user WHERE user = 'ops';
```

Actual error output:

```
ERROR 1524 (HY000): Plugin 'unix_socket' is not loaded
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+------+-----------+-------------+
| user | host      | plugin      |
+------+-----------+-------------+
| ops  | localhost | auth_socket |
+------+-----------+-------------+
1 row in set (0.00 sec)
```

## 12. ed25519 accounts from MariaDB
<a id="12-ed25519-is-mariadb"></a>

ed25519 is a MariaDB authentication plugin. An account script moved from MariaDB to MySQL stops at this line.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1524 · ed25519 accounts from MariaDB
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;

-- [2] Reproduce · run as root · expect ERROR 1524
CREATE USER 'app_user'@'%' IDENTIFIED WITH ed25519 BY 'App_Pw_2026';

-- [3] Check the cause · run as root
SELECT plugin_name, plugin_status FROM information_schema.plugins WHERE plugin_type = 'AUTHENTICATION';

-- [4] Fix · run as root
CREATE USER 'app_user'@'%' IDENTIFIED WITH caching_sha2_password BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';

-- [5] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 1524 (HY000): Plugin 'ed25519' is not loaded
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

## 13. A misspelled plugin name (caching_sha256_password)
<a id="13-misspelled-plugin-name"></a>

MySQL has sha256_password and caching_sha2_password. Mixing them gives caching_sha256_password, which does not exist. The message is the same as for a plugin that is off.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1524 · A misspelled plugin name (caching_sha256_password)
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;

-- [2] Reproduce · run as root · expect ERROR 1524
CREATE USER 'app_user'@'%' IDENTIFIED WITH caching_sha256_password BY 'App_Pw_2026';

-- [3] Check the cause · run as root
SELECT plugin_name, plugin_status FROM information_schema.plugins WHERE plugin_name LIKE '%sha%password';

-- [4] Fix · run as root
CREATE USER 'app_user'@'%' IDENTIFIED WITH caching_sha2_password BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';

-- [5] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 1524 (HY000): Plugin 'caching_sha256_password' is not loaded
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

## 14. The password was written after WITH instead of BY
<a id="14-password-written-after-with"></a>

IDENTIFIED WITH 'App_Pw_2026' means "use the plugin named App_Pw_2026". The error then prints the password as a plugin name.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1524 · The password was written after WITH instead of BY
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;

-- [2] Reproduce · run as root · expect ERROR 1524
CREATE USER 'app_user'@'%' IDENTIFIED WITH 'App_Pw_2026';

-- [3] Check the cause · run as root
SELECT plugin_name, plugin_status FROM information_schema.plugins WHERE plugin_type = 'AUTHENTICATION';

-- [4] Fix · run as root
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';

-- [5] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 1524 (HY000): Plugin 'App_Pw_2026' is not loaded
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

## 15. The plugin column in mysql.user was changed with UPDATE
<a id="15-plugin-column-edited-by-hand"></a>

Old answers for a lost root password change mysql.user directly. Here plugin was set to auth_socket, which is not installed. UPDATE does not check the name, so the error appears only at the next login.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1524 · The plugin column in mysql.user was changed with UPDATE
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';
UPDATE mysql.user SET plugin = 'auth_socket' WHERE user = 'app_user';
FLUSH PRIVILEGES;

-- [2] Reproduce · run as app_user · expect ERROR 1524
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();

-- [3] Check the cause · run as root
SELECT user, host, plugin FROM mysql.user
WHERE plugin NOT IN (SELECT plugin_name FROM information_schema.plugins WHERE plugin_status = 'ACTIVE');

-- [4] Fix · run as root
ALTER USER 'app_user'@'%' IDENTIFIED WITH caching_sha2_password BY 'App_Pw_2026';

-- [5] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 1524 (HY000): Plugin 'auth_socket' is not loaded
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

## 16. mysql_no_login for an account that only owns views
<a id="16-mysql-no-login-not-installed"></a>

mysql_no_login is for accounts nobody should log in to, such as the DEFINER of views and procedures. It is not installed by default.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1524 · mysql_no_login for an account that only owns views
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;

-- [2] Reproduce · run as root · expect ERROR 1524
CREATE USER 'view_owner'@'localhost' IDENTIFIED WITH mysql_no_login;

-- [3] Check the cause · run as root
SELECT plugin_name, plugin_status FROM information_schema.plugins WHERE plugin_name = 'mysql_no_login';

-- [4] Fix · run as root
INSTALL PLUGIN mysql_no_login SONAME 'mysql_no_login.so';

-- [5] After the fix · run as root · expect no error
CREATE USER 'view_owner'@'localhost' IDENTIFIED WITH mysql_no_login;
SELECT user, host, plugin FROM mysql.user WHERE user = 'view_owner';
```

Actual error output:

```
ERROR 1524 (HY000): Plugin 'mysql_no_login' is not loaded
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+------------+-----------+----------------+
| user       | host      | plugin         |
+------------+-----------+----------------+
| view_owner | localhost | mysql_no_login |
+------------+-----------+----------------+
1 row in set (0.00 sec)
```

## 17. CLONE without the clone plugin
<a id="17-clone-plugin-not-installed"></a>

1524 is not only about accounts. CLONE LOCAL DATA DIRECTORY copies the whole data directory, and it needs the clone plugin.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1524 · CLONE without the clone plugin
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY);

-- [2] Reproduce · run as root · expect ERROR 1524
CLONE LOCAL DATA DIRECTORY = '/tmp/shop_clone';

-- [3] Check the cause · run as root
SELECT plugin_name, plugin_status FROM information_schema.plugins WHERE plugin_name = 'clone';

-- [4] Fix · run as root
INSTALL PLUGIN clone SONAME 'mysql_clone.so';

-- [5] After the fix · run as root · expect no error
CLONE LOCAL DATA DIRECTORY = '/tmp/shop_clone';
SELECT state, error_no FROM performance_schema.clone_status;
```

Actual error output:

```
ERROR 1524 (HY000): Plugin 'clone' is not loaded
```

After the fix:

```
Query OK, 0 rows affected (0.18 sec)

+-----------+----------+
| state     | error_no |
+-----------+----------+
| Completed |        0 |
+-----------+----------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1524](https://errorfixlab.96ssg.com/en/mysql-1524/). Outputs are copied from the verification run, not written by hand.
