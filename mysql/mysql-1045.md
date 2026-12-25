# MySQL ERROR 1045 (28000): Access denied for user 'app_user'@'127.0.0.1' (using password: YES)

The server rejected the login: no account matched this user, host and password combination.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-25

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1045/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1045/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1045/)

## Causes

1. [Wrong password (case differs)](#1-wrong-password)
2. [No password sent (using password: NO)](#2-no-password-given)
3. [Account exists only for another host (e.g. localhost)](#3-account-host-mismatch)
4. [Docker: MYSQL_ROOT_PASSWORD changed, but the old volume is still there](#4-docker-volume-keeps-old-root-password)
5. [Connecting with -h localhost while the account is for 127.0.0.1](#5-localhost-uses-socket)
6. [No -u option, so the operating system user name was sent](#6-user-omitted-os-user)
7. [A # in the password, unquoted in my.cnf](#7-option-file-hash-sign)
8. [A $ in the password, inside double quotes in the shell](#8-shell-dollar-in-password)
9. [CREATE USER IF NOT EXISTS does not change an existing password](#9-create-user-if-not-exists)
10. [An old password in ~/.my.cnf wins over MYSQL_PWD](#10-old-password-in-home-my-cnf)
11. [Password copied from a connection URL, still containing %40](#11-url-encoded-password)
12. [Quotes from the .env file became part of the password](#12-quotes-kept-from-env-file)
13. [User name in different case (App_User vs app_user)](#13-user-name-case)
14. [Account created as 'app_user@%' with one pair of quotes](#14-quotes-around-user-at-host)
15. [Account created with host * instead of %](#15-host-asterisk-wildcard)
16. [The password file has a Windows line ending (hidden \r)](#16-secret-file-carriage-return)
17. [Password changed, but an old account for the same user on another host remains](#17-same-user-two-hosts-old-password)
18. [Account uses a host name, but the server runs with skip_name_resolve](#18-hostname-account-skip-name-resolve)
19. [mysql.user edited with UPDATE, but no FLUSH PRIVILEGES](#19-direct-update-without-flush)
20. [Plain-text password written into authentication_string](#20-plain-text-authentication-string)
21. [A 5.7-style hash (*...) given to IDENTIFIED BY as the password](#21-hash-pasted-as-password)
22. [A backslash in the password disappeared in the SQL string](#22-backslash-in-identified-by)
23. [An anonymous user ''@'127.0.0.1' takes the login](#23-anonymous-user)
24. [Old password still used after DISCARD OLD PASSWORD](#24-old-password-discarded)
25. [Logging in with a role name instead of a user name](#25-role-used-as-login)
26. [Account has REQUIRE SSL, but the client connects without TLS](#26-require-ssl-plain-connection)
27. [Account requires a client certificate (REQUIRE X509)](#27-require-x509)
28. [LOAD DATA INFILE without the FILE privilege (already logged in)](#28-load-data-infile-file-privilege)

## 1. Wrong password (case differs)
<a id="1-wrong-password"></a>

The account was created with App_Pw_2026, and the client sent app_pw_2026. MySQL passwords are case-sensitive, so the login failed with Access denied for user 'app_user'@'127.0.0.1' (using password: YES). YES only means a password was sent, not that it was right.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · Wrong password (case differs)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';

-- [2] Reproduce · run as app_user · expect ERROR 1045
-- $ mysql -h 127.0.0.1 -u app_user -p'app_pw_2026' shop
SELECT CURRENT_USER();

-- [3] Check the cause · run as root
SELECT user, host, plugin FROM mysql.user WHERE user = 'app_user';

-- [4] Fix: run the corrected statement · run as app_user · expect no error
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
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';

-- [2] Reproduce · run as app_user · expect ERROR 1045
-- $ mysql -h 127.0.0.1 -u app_user shop
SELECT CURRENT_USER();

-- [3] Check the cause · run as root
SELECT user, host, plugin, authentication_string = '' AS empty_password FROM mysql.user WHERE user = 'app_user';

-- [4] Fix: run the corrected statement · run as app_user · expect no error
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
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'localhost' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'localhost';

-- [2] Reproduce · run as app_user · expect ERROR 1045
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();

-- [3] Check the cause · run as root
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

## 4. Docker: MYSQL_ROOT_PASSWORD changed, but the old volume is still there
<a id="4-docker-volume-keeps-old-root-password"></a>

We ran the start script of the mysql:8.4 image once with MYSQL_ROOT_PASSWORD=Old_Pw_2025 to create the data directory, then started it again on the same directory with New_Pw_2026. The new password was refused and the old one still worked. The variable is only used on the first start, when the data directory is empty.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · Docker: MYSQL_ROOT_PASSWORD changed, but the old volume is still there
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
\! pid=$(cat /tmp/vol/mysqld.pid 2>/dev/null) && kill $pid && tail --pid=$pid -f /dev/null
\! rm -rf /tmp/vol && mkdir -p /tmp/vol
\! env -u MYSQL_PWD MYSQL_ROOT_PASSWORD=Old_Pw_2025 nohup timeout 180 docker-entrypoint.sh mysqld --datadir=/tmp/vol/data --port=3307 --socket=/tmp/vol/mysqld.sock --pid-file=/tmp/vol/mysqld.pid --mysqlx=OFF > /tmp/vol/first.log 2>&1 < /dev/null &
\! mysql --wait -h 127.0.0.1 -P 3307 -u root -p'Old_Pw_2025' -e 'SELECT 1' > /dev/null 2>&1
\! mysql -h 127.0.0.1 -P 3307 -u root -p'Old_Pw_2025' -e 'SHUTDOWN' 2>/dev/null && tail --pid=$(cat /tmp/vol/mysqld.pid) -f /dev/null

-- [2] Setup · run as root
\! env -u MYSQL_PWD MYSQL_ROOT_PASSWORD=New_Pw_2026 nohup timeout 60 docker-entrypoint.sh mysqld --datadir=/tmp/vol/data --port=3307 --socket=/tmp/vol/mysqld.sock --pid-file=/tmp/vol/mysqld.pid --mysqlx=OFF > /tmp/vol/second.log 2>&1 < /dev/null &
\! mysql --wait -h 127.0.0.1 -P 3307 -u root -p'Old_Pw_2025' -e 'SELECT 1' > /dev/null 2>&1

-- [3] Reproduce · run as root · expect ERROR 1045
\! mysql -h 127.0.0.1 -P 3307 -u root -p'New_Pw_2026' --table -e 'SELECT CURRENT_USER()' 2>&1

-- [4] Check the cause · run as root
\! grep -o 'Entrypoint.: .*' /tmp/vol/first.log | grep -i 'database files'
\! grep -c 'Initializing database files' /tmp/vol/second.log
\! ls -d /tmp/vol/data/mysql

-- [5] Fix · run as root
\! mysql -h 127.0.0.1 -P 3307 -u root -p'Old_Pw_2025' -vv -e "ALTER USER 'root'@'%' IDENTIFIED BY 'New_Pw_2026', 'root'@'localhost' IDENTIFIED BY 'New_Pw_2026'" 2>&1

-- [6] After the fix · run as root · expect no error
\! mysql -h 127.0.0.1 -P 3307 -u root -p'New_Pw_2026' --table -e 'SELECT CURRENT_USER()' 2>&1
```

Actual error output:

```
mysql: [Warning] Using a password on the command line interface can be insecure.
ERROR 1045 (28000): Access denied for user 'root'@'127.0.0.1' (using password: YES)
```

After the fix:

```
mysql: [Warning] Using a password on the command line interface can be insecure.
+----------------+
| CURRENT_USER() |
+----------------+
| root@%         |
+----------------+
```

## 5. Connecting with -h localhost while the account is for 127.0.0.1
<a id="5-localhost-uses-socket"></a>

The account is 'app_user'@'127.0.0.1' and the client used -h localhost. On Linux the mysql client takes localhost as "use the Unix socket", not as a TCP address. The server therefore sees the host localhost, and no account matches even though the password is right.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · Connecting with -h localhost while the account is for 127.0.0.1
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'127.0.0.1' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'127.0.0.1';

-- [2] Reproduce · run as lab_a · expect ERROR 1045
\! mysql -h localhost -u app_user -p'App_Pw_2026' --table -e 'SELECT CURRENT_USER()' shop 2>&1

-- [3] Check the cause · run as root
SELECT user, host FROM mysql.user WHERE user = 'app_user';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
\! mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' --table -e 'SELECT CURRENT_USER()' shop 2>&1
```

Actual error output:

```
mysql: [Warning] Using a password on the command line interface can be insecure.
ERROR 1045 (28000): Access denied for user 'app_user'@'localhost' (using password: YES)
```

After the fix:

```
mysql: [Warning] Using a password on the command line interface can be insecure.
+--------------------+
| CURRENT_USER()     |
+--------------------+
| app_user@127.0.0.1 |
+--------------------+
```

## 6. No -u option, so the operating system user name was sent
<a id="6-user-omitted-os-user"></a>

The command had a password but no -u app_user. The client then sends the name of the operating system user. Here that was root, so the error complains about 'root'@'127.0.0.1', a name nobody typed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · No -u option, so the operating system user name was sent
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';

-- [2] Reproduce · run as lab_a · expect ERROR 1045
\! mysql -h 127.0.0.1 -p'App_Pw_2026' --table -e 'SELECT CURRENT_USER()' shop 2>&1

-- [3] Check the cause · run as lab_a
\! id -un

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
\! mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' --table -e 'SELECT CURRENT_USER()' shop 2>&1
```

Actual error output:

```
mysql: [Warning] Using a password on the command line interface can be insecure.
ERROR 1045 (28000): Access denied for user 'root'@'127.0.0.1' (using password: YES)
```

After the fix:

```
mysql: [Warning] Using a password on the command line interface can be insecure.
+----------------+
| CURRENT_USER() |
+----------------+
| app_user@%     |
+----------------+
```

## 7. A # in the password, unquoted in my.cnf
<a id="7-option-file-hash-sign"></a>

The password is App#Pw_2026 and the option file says password=App#Pw_2026. In a MySQL option file, an unquoted # in the middle of a line starts a comment, so the client sent only App. The file looks right when you read it, and the server just says the password was wrong.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · A # in the password, unquoted in my.cnf
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App#Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';

-- [2] Setup · run as lab_a
\! printf '[client]\nuser=app_user\npassword=App#Pw_2026\nhost=127.0.0.1\n' > /tmp/shop.cnf

-- [3] Reproduce · run as lab_a · expect ERROR 1045
\! mysql --defaults-file=/tmp/shop.cnf --table -e 'SELECT CURRENT_USER()' shop 2>&1

-- [4] Check the cause · run as lab_a
\! cat /tmp/shop.cnf
\! my_print_defaults --defaults-file=/tmp/shop.cnf --show client

-- [5] Fix · run as lab_a
\! printf '[client]\nuser=app_user\npassword="App#Pw_2026"\nhost=127.0.0.1\n' > /tmp/shop.cnf
\! my_print_defaults --defaults-file=/tmp/shop.cnf --show client

-- [6] After the fix · run as lab_a · expect no error
\! mysql --defaults-file=/tmp/shop.cnf --table -e 'SELECT CURRENT_USER()' shop 2>&1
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
```

## 8. A $ in the password, inside double quotes in the shell
<a id="8-shell-dollar-in-password"></a>

The password is App$Pw_2026. In -p"App$Pw_2026" the shell treats $Pw_2026 as a variable, and since no such variable exists it becomes nothing. The client sent App. The same thing happens in shell scripts and CI jobs that build the command with double quotes.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · A $ in the password, inside double quotes in the shell
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App$Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';

-- [2] Reproduce · run as lab_a · expect ERROR 1045
\! mysql -h 127.0.0.1 -u app_user -p"App$Pw_2026" --table -e 'SELECT CURRENT_USER()' shop 2>&1

-- [3] Check the cause · run as lab_a
\! echo "App$Pw_2026"
\! echo 'App$Pw_2026'

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
\! mysql -h 127.0.0.1 -u app_user -p'App$Pw_2026' --table -e 'SELECT CURRENT_USER()' shop 2>&1
```

Actual error output:

```
mysql: [Warning] Using a password on the command line interface can be insecure.
ERROR 1045 (28000): Access denied for user 'app_user'@'127.0.0.1' (using password: YES)
```

After the fix:

```
mysql: [Warning] Using a password on the command line interface can be insecure.
+----------------+
| CURRENT_USER() |
+----------------+
| app_user@%     |
+----------------+
```

## 9. CREATE USER IF NOT EXISTS does not change an existing password
<a id="9-create-user-if-not-exists"></a>

A setup script ran CREATE USER IF NOT EXISTS 'app_user'@'%' IDENTIFIED BY 'New_Pw_2026'. The account was already there with Old_Pw_2025, so the statement did nothing, including the password. It still ends with Query OK, so the script looks successful while the new password is refused.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · CREATE USER IF NOT EXISTS does not change an existing password
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'Old_Pw_2025';
GRANT ALL ON shop.* TO 'app_user'@'%';

-- [2] Setup · run as root
CREATE USER IF NOT EXISTS 'app_user'@'%' IDENTIFIED BY 'New_Pw_2026';

-- [3] Reproduce · run as app_user · expect ERROR 1045
-- $ mysql -h 127.0.0.1 -u app_user -p'New_Pw_2026' shop
SELECT USER(), CURRENT_USER();

-- [4] Check the cause · run as root
CREATE USER IF NOT EXISTS 'app_user'@'%' IDENTIFIED BY 'New_Pw_2026';
SHOW WARNINGS;

-- [5] Fix · run as root
ALTER USER 'app_user'@'%' IDENTIFIED BY 'New_Pw_2026';

-- [6] After the fix · run as app_user · expect no error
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

## 10. An old password in ~/.my.cnf wins over MYSQL_PWD
<a id="10-old-password-in-home-my-cnf"></a>

MYSQL_PWD held the correct new password, New_Pw_2026. But .my.cnf in the home directory still had password=Old_Pw_2025, and the client used the file instead of the environment variable. It is easy to miss when the job runs under a service account whose home directory you rarely open.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · An old password in ~/.my.cnf wins over MYSQL_PWD
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'New_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';

-- [2] Setup · run as lab_a
\! mkdir -p /tmp/app_home && printf '[client]\nuser=app_user\npassword=Old_Pw_2025\n' > /tmp/app_home/.my.cnf

-- [3] Reproduce · run as lab_a · expect ERROR 1045
\! HOME=/tmp/app_home MYSQL_PWD='New_Pw_2026' mysql -h 127.0.0.1 --table -e 'SELECT CURRENT_USER()' shop 2>&1

-- [4] Check the cause · run as lab_a
\! HOME=/tmp/app_home my_print_defaults --show client

-- [5] Fix · run as lab_a
\! printf '[client]\nuser=app_user\n' > /tmp/app_home/.my.cnf

-- [6] After the fix · run as lab_a · expect no error
\! HOME=/tmp/app_home MYSQL_PWD='New_Pw_2026' mysql -h 127.0.0.1 --table -e 'SELECT CURRENT_USER()' shop 2>&1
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
```

## 11. Password copied from a connection URL, still containing %40
<a id="11-url-encoded-password"></a>

The password is App@Pw_2026. Inside a connection URL @ is a separator, so it is written as App%40Pw_2026, and that form was pasted into -p. The mysql client does not decode %40; it sent those characters as they are.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · Password copied from a connection URL, still containing %40
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App@Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';

-- [2] Reproduce · run as lab_a · expect ERROR 1045
\! mysql -h 127.0.0.1 -u app_user -p'App%40Pw_2026' --table -e 'SELECT CURRENT_USER()' shop 2>&1

-- [3] Check the cause · run as lab_a
\! echo 'App%40Pw_2026' | sed 's/%40/@/g'

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
\! mysql -h 127.0.0.1 -u app_user -p'App@Pw_2026' --table -e 'SELECT CURRENT_USER()' shop 2>&1
```

Actual error output:

```
mysql: [Warning] Using a password on the command line interface can be insecure.
ERROR 1045 (28000): Access denied for user 'app_user'@'127.0.0.1' (using password: YES)
```

After the fix:

```
mysql: [Warning] Using a password on the command line interface can be insecure.
+----------------+
| CURRENT_USER() |
+----------------+
| app_user@%     |
+----------------+
```

## 12. Quotes from the .env file became part of the password
<a id="12-quotes-kept-from-env-file"></a>

/tmp/app.env contains DB_PASSWORD="App_Pw_2026", and the script extracted the value with cut -d= -f2. cut does not strip quotes, so the password was sent with a double quote on each side.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · Quotes from the .env file became part of the password
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';

-- [2] Setup · run as lab_a
\! printf 'DB_PASSWORD="App_Pw_2026"\n' > /tmp/app.env

-- [3] Reproduce · run as lab_a · expect ERROR 1045
\! mysql -h 127.0.0.1 -u app_user -p"$(cut -d= -f2 /tmp/app.env)" --table -e 'SELECT CURRENT_USER()' shop 2>&1

-- [4] Check the cause · run as lab_a
\! cut -d= -f2 /tmp/app.env

-- [5] Fix: run the corrected statement · run as lab_a · expect no error
\! . /tmp/app.env && mysql -h 127.0.0.1 -u app_user -p"$DB_PASSWORD" --table -e 'SELECT CURRENT_USER()' shop 2>&1
```

Actual error output:

```
mysql: [Warning] Using a password on the command line interface can be insecure.
ERROR 1045 (28000): Access denied for user 'app_user'@'127.0.0.1' (using password: YES)
```

After the fix:

```
mysql: [Warning] Using a password on the command line interface can be insecure.
+----------------+
| CURRENT_USER() |
+----------------+
| app_user@%     |
+----------------+
```

## 13. User name in different case (App_User vs app_user)
<a id="13-user-name-case"></a>

The account is app_user, but the client logged in as App_User with the correct password. MySQL user names are case-sensitive, so there was no such user. The message repeats the name you sent, 'App_User'@'127.0.0.1', which is the only clue.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · User name in different case (App_User vs app_user)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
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

## 14. Account created as 'app_user@%' with one pair of quotes
<a id="14-quotes-around-user-at-host"></a>

The account was created with CREATE USER 'app_user@%'. With a single pair of quotes the whole text becomes the user name, and because no host was given MySQL filled in %. CREATE USER and GRANT both succeeded, so nothing looked wrong until app_user tried to log in.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · Account created as 'app_user@%' with one pair of quotes
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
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

## 15. Account created with host * instead of %
<a id="15-host-asterisk-wildcard"></a>

The account was meant to work from anywhere, so it was created as 'app_user'@'*'. Both CREATE USER and GRANT succeed, but the wildcards in a MySQL host are % and _. A * is just an asterisk and matches no client address.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · Account created with host * instead of %
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'*' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'*';
SHOW WARNINGS;

-- [2] Reproduce · run as app_user · expect ERROR 1045
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT USER(), CURRENT_USER();

-- [3] Check the cause · run as root
SELECT user, host, '127.0.0.1' LIKE host AS host_matches FROM mysql.user WHERE user = 'app_user';

-- [4] Fix · run as root
RENAME USER 'app_user'@'*' TO 'app_user'@'%';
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

## 16. The password file has a Windows line ending (hidden \r)
<a id="16-secret-file-carriage-return"></a>

The password is read from a file with -p"$(cat /tmp/db_password)". The shell drops the final \n, but the file was saved with Windows line endings, so a \r stays at the end. The client sent App_Pw_2026 plus one invisible character.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · The password file has a Windows line ending (hidden \r)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';

-- [2] Setup · run as lab_a
\! printf 'App_Pw_2026\r\n' > /tmp/db_password

-- [3] Reproduce · run as lab_a · expect ERROR 1045
\! mysql -h 127.0.0.1 -u app_user -p"$(cat /tmp/db_password)" --table -e 'SELECT CURRENT_USER()' shop 2>&1

-- [4] Check the cause · run as lab_a
\! cat /tmp/db_password
\! od -c /tmp/db_password

-- [5] Fix: run the corrected statement · run as lab_a · expect no error
\! mysql -h 127.0.0.1 -u app_user -p"$(tr -d '\r\n' < /tmp/db_password)" --table -e 'SELECT CURRENT_USER()' shop 2>&1
```

Actual error output:

```
mysql: [Warning] Using a password on the command line interface can be insecure.
ERROR 1045 (28000): Access denied for user 'app_user'@'127.0.0.1' (using password: YES)
```

After the fix:

```
mysql: [Warning] Using a password on the command line interface can be insecure.
+----------------+
| CURRENT_USER() |
+----------------+
| app_user@%     |
+----------------+
```

## 17. Password changed, but an old account for the same user on another host remains
<a id="17-same-user-two-hosts-old-password"></a>

Only 'app_user'@'%' got the new password New_Pw_2026. An older 'app_user'@'127.0.0.1' account still had the old password. When the user name is the same, MySQL picks the account with the more specific host first, so a connection from 127.0.0.1 was checked against the 127.0.0.1 account and the new password was rejected with 1045.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · Password changed, but an old account for the same user on another host remains
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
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

## 18. Account uses a host name, but the server runs with skip_name_resolve
<a id="18-hostname-account-skip-name-resolve"></a>

The account was created with a machine name: 'app_user'@'web01.internal'. This server has skip_name_resolve on, so it never turns the client's IP address into a name, and an account defined by name is not used. Warning 1285, attached to the GRANT in the setup, says exactly that. The official mysql:8.4 Docker image has skip-name-resolve in its /etc/my.cnf.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · Account uses a host name, but the server runs with skip_name_resolve
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'web01.internal' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'web01.internal';
SHOW WARNINGS;

-- [2] Reproduce · run as app_user · expect ERROR 1045
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT USER(), CURRENT_USER();

-- [3] Check the cause · run as root
SELECT user, host FROM mysql.user WHERE user = 'app_user';
SELECT @@skip_name_resolve;

-- [4] Fix · run as root
RENAME USER 'app_user'@'web01.internal' TO 'app_user'@'127.0.0.1';
SHOW GRANTS FOR 'app_user'@'127.0.0.1';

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
+--------------------+--------------------+
| USER()             | CURRENT_USER()     |
+--------------------+--------------------+
| app_user@127.0.0.1 | app_user@127.0.0.1 |
+--------------------+--------------------+
1 row in set (0.00 sec)
```

## 19. mysql.user edited with UPDATE, but no FLUSH PRIVILEGES
<a id="19-direct-update-without-flush"></a>

To open a localhost account to other hosts, host was changed to % with a plain UPDATE on mysql.user and mysql.db. The rows changed, but the server checks logins against the copy of the grant tables it holds in memory, which still had localhost.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · mysql.user edited with UPDATE, but no FLUSH PRIVILEGES
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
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

## 20. Plain-text password written into authentication_string
<a id="20-plain-text-authentication-string"></a>

An old "reset the password" recipe was followed: UPDATE mysql.user SET authentication_string = 'App_Pw_2026', then FLUSH PRIVILEGES. That column holds a hash, not the password. The text is not a valid caching_sha2_password hash, so logging in with exactly that password fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · Plain-text password written into authentication_string
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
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

## 21. A 5.7-style hash (*...) given to IDENTIFIED BY as the password
<a id="21-hash-pasted-as-password"></a>

When accounts are moved from an old server, the 41-character value starting with * is sometimes copied into CREATE USER ... IDENTIFIED BY '*...'. IDENTIFIED BY takes the plain password, so that whole *... text became the password. Logging in with the real one, App_Pw_2026, is refused.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · A 5.7-style hash (*...) given to IDENTIFIED BY as the password
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY '*C83213FFDDDD51D7668F18C4A822F5355313E8AE';
GRANT ALL ON shop.* TO 'app_user'@'%';

-- [2] Reproduce · run as app_user · expect ERROR 1045
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT USER(), CURRENT_USER();

-- [3] Check the cause · run as root
SELECT user, host, plugin, LENGTH(authentication_string) AS len FROM mysql.user WHERE user = 'app_user';
SELECT CONCAT('*', UPPER(SHA1(UNHEX(SHA1('App_Pw_2026'))))) AS old_hash_of_password;

-- [4] Fix · run as root
ALTER USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';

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

## 22. A backslash in the password disappeared in the SQL string
<a id="22-backslash-in-identified-by"></a>

The account was created with IDENTIFIED BY 'App\Pw_2026'. In a MySQL string \ starts an escape sequence, and when the sequence has no meaning, as with \P, only the backslash is dropped. The real password became AppPw_2026, which is not the App\Pw_2026 sent at login.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · A backslash in the password disappeared in the SQL string
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App\Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';

-- [2] Reproduce · run as lab_a · expect ERROR 1045
\! mysql -h 127.0.0.1 -u app_user -p'App\Pw_2026' --table -e 'SELECT CURRENT_USER()' shop 2>&1

-- [3] Check the cause · run as root
SELECT 'App\Pw_2026' AS one_backslash, 'App\\Pw_2026' AS two_backslashes;

-- [4] Fix · run as root
ALTER USER 'app_user'@'%' IDENTIFIED BY 'App\\Pw_2026';

-- [5] After the fix · run as lab_a · expect no error
\! mysql -h 127.0.0.1 -u app_user -p'App\Pw_2026' --table -e 'SELECT CURRENT_USER()' shop 2>&1
```

Actual error output:

```
mysql: [Warning] Using a password on the command line interface can be insecure.
ERROR 1045 (28000): Access denied for user 'app_user'@'127.0.0.1' (using password: YES)
```

After the fix:

```
mysql: [Warning] Using a password on the command line interface can be insecure.
+----------------+
| CURRENT_USER() |
+----------------+
| app_user@%     |
+----------------+
```

## 23. An anonymous user ''@'127.0.0.1' takes the login
<a id="23-anonymous-user"></a>

'app_user'@'%' existed and the password App_Pw_2026 was correct, but there was also an anonymous account ''@'127.0.0.1' (empty user name). MySQL sorts accounts by host first, so the more specific 127.0.0.1 row was picked before app_user@%, even though its user name is blank. That account has no password, so the login with a password was rejected with 1045.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · An anonymous user ''@'127.0.0.1' takes the login
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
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

## 24. Old password still used after DISCARD OLD PASSWORD
<a id="24-old-password-discarded"></a>

The password was rotated with MySQL's dual-password feature: RETAIN CURRENT PASSWORD keeps the old one valid next to the new one, and DISCARD OLD PASSWORD ends that. One client still had Old_Pw_2025 in its settings, so it was refused from the moment the old password was discarded.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · Old password still used after DISCARD OLD PASSWORD
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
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

## 25. Logging in with a role name instead of a user name
<a id="25-role-used-as-login"></a>

The privileges were granted to the role app_role, the role was granted to app_user, and then app_role was put in the connection settings. A role is also a row in mysql.user, but it has an empty password and is locked. If you send a password, you only get 1045, with no mention of the lock.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · Logging in with a role name instead of a user name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE ROLE 'app_role';
GRANT ALL ON shop.* TO 'app_role';
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT 'app_role' TO 'app_user'@'%';
SET DEFAULT ROLE 'app_role' TO 'app_user'@'%';

-- [2] Reproduce · run as app_role · expect ERROR 1045
-- $ mysql -h 127.0.0.1 -u app_role -p'App_Pw_2026' shop
SELECT USER(), CURRENT_USER();

-- [3] Check the cause · run as root
SELECT user, host, account_locked, authentication_string = '' AS empty_password
FROM mysql.user
WHERE user IN ('app_role', 'app_user');

-- [4] Fix: run the corrected statement · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER(), CURRENT_ROLE();
```

Actual error output:

```
ERROR 1045 (28000): Access denied for user 'app_role'@'127.0.0.1' (using password: YES)
```

After the fix:

```
+----------------+----------------+
| CURRENT_USER() | CURRENT_ROLE() |
+----------------+----------------+
| app_user@%     | `app_role`@`%` |
+----------------+----------------+
1 row in set (0.00 sec)
```

## 26. Account has REQUIRE SSL, but the client connects without TLS
<a id="26-require-ssl-plain-connection"></a>

The user, host and password are correct, but the account was created with REQUIRE SSL and the client was told --ssl-mode=DISABLED. The server refuses the login with the ordinary 1045 and does not mention TLS. Look for the equivalent setting in your driver's connection options.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · Account has REQUIRE SSL, but the client connects without TLS
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026' REQUIRE SSL;
GRANT ALL ON shop.* TO 'app_user'@'%';

-- [2] Reproduce · run as lab_a · expect ERROR 1045
\! mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' --ssl-mode=DISABLED --get-server-public-key --table -e 'SELECT CURRENT_USER()' shop 2>&1

-- [3] Check the cause · run as root
SELECT user, host, ssl_type FROM mysql.user WHERE user = 'app_user';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
\! mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' --ssl-mode=REQUIRED --table -e "SHOW SESSION STATUS LIKE 'Ssl_cipher'" shop 2>&1
```

Actual error output:

```
mysql: [Warning] Using a password on the command line interface can be insecure.
ERROR 1045 (28000): Access denied for user 'app_user'@'127.0.0.1' (using password: YES)
```

After the fix:

```
mysql: [Warning] Using a password on the command line interface can be insecure.
+---------------+------------------------+
| Variable_name | Value                  |
+---------------+------------------------+
| Ssl_cipher    | TLS_AES_128_GCM_SHA256 |
+---------------+------------------------+
```

## 27. Account requires a client certificate (REQUIRE X509)
<a id="27-require-x509"></a>

User, host and password were all correct, but the account was created with REQUIRE X509 and the client sent no certificate. The message says nothing about certificates; it is the same Access denied ... (using password: YES) as a wrong password.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · Account requires a client certificate (REQUIRE X509)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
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

## 28. LOAD DATA INFILE without the FILE privilege (already logged in)
<a id="28-load-data-infile-file-privilege"></a>

lab_a was connected and had ALL on its own database, yet LOAD DATA INFILE returned 1045. Reading a file on the server needs the global FILE privilege, which a database-level ALL does not include.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1045 · LOAD DATA INFILE without the FILE privilege (already logged in)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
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
