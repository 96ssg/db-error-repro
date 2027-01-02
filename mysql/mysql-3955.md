# MySQL ERROR 3955 (HY000): Account is blocked due to consecutive failed logins

Too many wrong passwords in a row blocked the account, so even the correct password is now refused.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2027-01-02

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-3955/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-3955/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-3955/)

## Causes

1. [Wrong password typed until the limit was reached](#1-failed-login-attempts)
2. [An app keeps retrying the old password after a password change](#2-old-password-retries-after-rotation)
3. [The admin reset the password but did not unlock the account](#3-password-reset-does-not-unlock)
4. [Unlocked, but a client with the old password blocks it again](#4-blocked-again-right-after-unlock)
5. [FAILED_LOGIN_ATTEMPTS is 1, so a single typo blocks the account](#5-limit-set-to-one-attempt)
6. [ACCOUNT UNLOCK was run on 'app_user'@'%', but another host entry is blocked](#6-unlocked-the-other-host-entry)
7. [A health check runs mysqladmin ping without a password](#7-health-check-without-a-password)
8. [The password contains $ and the shell changed it inside double quotes](#8-dollar-sign-in-double-quotes)
9. [The password in the option file contains # without quotes](#9-hash-sign-in-my-cnf)
10. [A replica keeps reconnecting with the old password](#10-replica-with-the-old-password)
11. [Only new connections fail while the open ones keep working](#11-open-connections-still-work)
12. [Several accounts are blocked at once after a deployment or a password scan](#12-several-accounts-blocked-at-once)
13. [The admin account itself is blocked](#13-admin-account-is-blocked)

## 1. Wrong password typed until the limit was reached
<a id="1-failed-login-attempts"></a>

The account allows 2 failures. shop2026 was typed instead of Shop2026: the first try gave the usual 1045, the second already gave 3955. After that the correct password was refused with 3955 too.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3955 · Wrong password typed until the limit was reached
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER app_user IDENTIFIED BY 'Shop2026' FAILED_LOGIN_ATTEMPTS 2 PASSWORD_LOCK_TIME 1;

-- [2] Setup · run as app_user · expect 1045
-- $ mysql -h 127.0.0.1 -u app_user -p'shop2026'
SELECT CURRENT_USER();

-- [3] Setup · run as app_user · expect 3955
-- $ mysql -h 127.0.0.1 -u app_user -p'shop2026'
SELECT CURRENT_USER();

-- [4] Reproduce · run as app_user · expect ERROR 3955
-- $ mysql -h 127.0.0.1 -u app_user -p'Shop2026'
SELECT CURRENT_USER();

-- [5] Check the cause · run as root
SELECT user, host, account_locked, user_attributes->'$.Password_locking' AS password_locking
FROM mysql.user WHERE user = 'app_user';

-- [6] Fix · run as root
ALTER USER app_user ACCOUNT UNLOCK;

-- [7] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'Shop2026'
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 3955 (HY000): Access denied for user 'app_user'@'127.0.0.1'. Account is blocked for 1 day(s) (1 day(s) remaining) due to 2 consecutive failed logins.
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

## 2. An app keeps retrying the old password after a password change
<a id="2-old-password-retries-after-rotation"></a>

The password is now New2026pw, but a batch job still sends Old2025pw. Its retries gave 1045 twice and 3955 the third time, and then the person with the new password was refused as well.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3955 · An app keeps retrying the old password after a password change
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER app_user IDENTIFIED BY 'Old2025pw' FAILED_LOGIN_ATTEMPTS 3 PASSWORD_LOCK_TIME UNBOUNDED;
ALTER USER app_user IDENTIFIED BY 'New2026pw';

-- [2] Setup · run as app_user · expect 1045
-- $ mysql -h 127.0.0.1 -u app_user -p'Old2025pw'
SELECT CURRENT_USER();

-- [3] Setup · run as app_user · expect 1045
-- $ mysql -h 127.0.0.1 -u app_user -p'Old2025pw'
SELECT CURRENT_USER();

-- [4] Setup · run as app_user · expect 3955
-- $ mysql -h 127.0.0.1 -u app_user -p'Old2025pw'
SELECT CURRENT_USER();

-- [5] Reproduce · run as app_user · expect ERROR 3955
-- $ mysql -h 127.0.0.1 -u app_user -p'New2026pw'
SELECT CURRENT_USER();

-- [6] Check the cause · run as root
SELECT user, host, password_last_changed > NOW() - INTERVAL 1 DAY AS changed_today,
       user_attributes->'$.Password_locking' AS password_locking
FROM mysql.user WHERE user = 'app_user';

-- [7] Fix · run as root
ALTER USER app_user ACCOUNT UNLOCK;

-- [8] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'New2026pw'
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 3955 (HY000): Access denied for user 'app_user'@'127.0.0.1'. Account is blocked for unlimited day(s) (unlimited day(s) remaining) due to 3 consecutive failed logins.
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

## 3. The admin reset the password but did not unlock the account
<a id="3-password-reset-does-not-unlock"></a>

After the block, the password was reset with ALTER USER app_user IDENTIFIED BY 'New2026pw';. The statement succeeded, yet logging in with the new password still gave 3955, with 7 days remaining.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3955 · The admin reset the password but did not unlock the account
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER app_user IDENTIFIED BY 'Shop2026' FAILED_LOGIN_ATTEMPTS 2 PASSWORD_LOCK_TIME 7;

-- [2] Setup · run as app_user · expect 1045
-- $ mysql -h 127.0.0.1 -u app_user -p'Shop2025'
SELECT CURRENT_USER();

-- [3] Setup · run as app_user · expect 3955
-- $ mysql -h 127.0.0.1 -u app_user -p'Shop2025'
SELECT CURRENT_USER();

-- [4] Setup · run as root
ALTER USER app_user IDENTIFIED BY 'New2026pw';

-- [5] Reproduce · run as app_user · expect ERROR 3955
-- $ mysql -h 127.0.0.1 -u app_user -p'New2026pw'
SELECT CURRENT_USER();

-- [6] Check the cause · run as root
SELECT user, host, account_locked, user_attributes->'$.Password_locking' AS password_locking
FROM mysql.user WHERE user = 'app_user';

-- [7] Fix · run as root
ALTER USER app_user IDENTIFIED BY 'New2026pw' ACCOUNT UNLOCK;

-- [8] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'New2026pw'
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 3955 (HY000): Access denied for user 'app_user'@'127.0.0.1'. Account is blocked for 7 day(s) (7 day(s) remaining) due to 2 consecutive failed logins.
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

## 4. Unlocked, but a client with the old password blocks it again
<a id="4-blocked-again-right-after-unlock"></a>

shop_api was unlocked while one client was still sending Old2025pw. Two more failures and it was blocked again.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3955 · Unlocked, but a client with the old password blocks it again
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SET GLOBAL log_error_verbosity = 3;
CREATE USER shop_api IDENTIFIED BY 'New2026pw' FAILED_LOGIN_ATTEMPTS 2 PASSWORD_LOCK_TIME 1;

-- [2] Setup · run as shop_api · expect 1045
-- $ mysql -h 127.0.0.1 -u shop_api -p'Old2025pw'
SELECT CURRENT_USER();

-- [3] Setup · run as shop_api · expect 3955
-- $ mysql -h 127.0.0.1 -u shop_api -p'Old2025pw'
SELECT CURRENT_USER();

-- [4] Setup · run as root
ALTER USER shop_api ACCOUNT UNLOCK;

-- [5] Setup · run as shop_api · expect 1045
-- $ mysql -h 127.0.0.1 -u shop_api -p'Old2025pw'
SELECT CURRENT_USER();

-- [6] Reproduce · run as shop_api · expect ERROR 3955
-- $ mysql -h 127.0.0.1 -u shop_api -p'Old2025pw'
SELECT CURRENT_USER();

-- [7] Check the cause · run as root
SELECT error_code, COUNT(*) AS times, data
FROM performance_schema.error_log
WHERE data LIKE '%''shop_api''@%'
GROUP BY error_code, data
ORDER BY MIN(logged);

-- [8] Fix · run as root
ALTER USER shop_api IDENTIFIED BY 'Old2025pw' ACCOUNT UNLOCK;
ALTER USER shop_api IDENTIFIED BY 'New2026pw' RETAIN CURRENT PASSWORD;

-- [9] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as shop_api
-- $ mysql -h 127.0.0.1 -u shop_api -p'Old2025pw'
SELECT CURRENT_USER();
-- Session B · run as shop_api
-- $ mysql -h 127.0.0.1 -u shop_api -p'New2026pw'
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 3955 (HY000): Access denied for user 'shop_api'@'127.0.0.1'. Account is blocked for 1 day(s) (1 day(s) remaining) due to 2 consecutive failed logins.
```

After the fix:

```
[A] +----------------+
| CURRENT_USER() |
+----------------+
| shop_api@%     |
+----------------+
1 row in set (0.00 sec)
[B] +----------------+
| CURRENT_USER() |
+----------------+
| shop_api@%     |
+----------------+
1 row in set (0.00 sec)
```

## 5. FAILED_LOGIN_ATTEMPTS is 1, so a single typo blocks the account
<a id="5-limit-set-to-one-attempt"></a>

Shop2O26 has the letter O instead of a zero. With a limit of 1 there is no 1045 at all: the very first mistake returns 3955 and starts a one-day block.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3955 · FAILED_LOGIN_ATTEMPTS is 1, so a single typo blocks the account
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER app_user IDENTIFIED BY 'Shop2026' FAILED_LOGIN_ATTEMPTS 1 PASSWORD_LOCK_TIME 1;

-- [2] Reproduce · run as app_user · expect ERROR 3955
-- $ mysql -h 127.0.0.1 -u app_user -p'Shop2O26'
SELECT CURRENT_USER();

-- [3] Check the cause · run as root
SELECT user, host, account_locked, user_attributes->'$.Password_locking' AS password_locking
FROM mysql.user WHERE user = 'app_user';

-- [4] Fix · run as root
ALTER USER app_user FAILED_LOGIN_ATTEMPTS 5 PASSWORD_LOCK_TIME 1;

-- [5] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'Shop2026'
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 3955 (HY000): Access denied for user 'app_user'@'127.0.0.1'. Account is blocked for 1 day(s) (1 day(s) remaining) due to 1 consecutive failed logins.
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

## 6. ACCOUNT UNLOCK was run on 'app_user'@'%', but another host entry is blocked
<a id="6-unlocked-the-other-host-entry"></a>

There are two accounts called app_user. The client connects from 127.0.0.1, so it uses 'app_user'@'127.0.0.1', and that is the one that got blocked. ALTER USER app_user ACCOUNT UNLOCK; without a host means 'app_user'@'%', so it succeeded without helping.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3955 · ACCOUNT UNLOCK was run on 'app_user'@'%', but another host entry is blocked
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER app_user@'%' IDENTIFIED BY 'Shop2026' FAILED_LOGIN_ATTEMPTS 2 PASSWORD_LOCK_TIME 1;
CREATE USER app_user@'127.0.0.1' IDENTIFIED BY 'Shop2026' FAILED_LOGIN_ATTEMPTS 2 PASSWORD_LOCK_TIME 1;

-- [2] Setup · run as app_user · expect 1045
-- $ mysql -h 127.0.0.1 -u app_user -p'shop2026'
SELECT CURRENT_USER();

-- [3] Setup · run as app_user · expect 3955
-- $ mysql -h 127.0.0.1 -u app_user -p'shop2026'
SELECT CURRENT_USER();

-- [4] Setup · run as root
ALTER USER app_user ACCOUNT UNLOCK;

-- [5] Reproduce · run as app_user · expect ERROR 3955
-- $ mysql -h 127.0.0.1 -u app_user -p'Shop2026'
SELECT CURRENT_USER();

-- [6] Check the cause · run as root
SELECT user, host, account_locked, user_attributes->'$.Password_locking' AS password_locking
FROM mysql.user WHERE user = 'app_user';

-- [7] Fix · run as root
ALTER USER app_user@'127.0.0.1' ACCOUNT UNLOCK;

-- [8] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'Shop2026'
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 3955 (HY000): Access denied for user 'app_user'@'127.0.0.1'. Account is blocked for 1 day(s) (1 day(s) remaining) due to 2 consecutive failed logins.
```

After the fix:

```
+--------------------+
| CURRENT_USER()     |
+--------------------+
| app_user@127.0.0.1 |
+--------------------+
1 row in set (0.00 sec)
```

## 7. A health check runs mysqladmin ping without a password
<a id="7-health-check-without-a-password"></a>

mysqladmin ping -u app_user with no password is a failed login (using password: NO), and it counts. The third ping blocked the account. The command still ended with exit code 0, so a monitor that only checks the exit code reports a healthy server. In our SQL, env -u MYSQL_PWD only makes sure no password is sent.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3955 · A health check runs mysqladmin ping without a password
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER app_user IDENTIFIED BY 'Shop2026' FAILED_LOGIN_ATTEMPTS 3 PASSWORD_LOCK_TIME 1;

-- [2] Setup · run as root
\! env -u MYSQL_PWD mysqladmin ping -h 127.0.0.1 -u app_user && echo "exit code 0"
\! env -u MYSQL_PWD mysqladmin ping -h 127.0.0.1 -u app_user && echo "exit code 0"
\! env -u MYSQL_PWD mysqladmin ping -h 127.0.0.1 -u app_user && echo "exit code 0"

-- [3] Reproduce · run as app_user · expect ERROR 3955
-- $ mysql -h 127.0.0.1 -u app_user -p'Shop2026'
SELECT CURRENT_USER();

-- [4] Check the cause · run as root
SELECT user, host, account_locked, user_attributes->'$.Password_locking' AS password_locking
FROM mysql.user WHERE user = 'app_user';

-- [5] Fix · run as root
ALTER USER app_user ACCOUNT UNLOCK;
CREATE USER health IDENTIFIED BY 'Ping2026';

-- [6] Check · run as root
\! MYSQL_PWD=Ping2026 mysqladmin ping -h 127.0.0.1 -u health

-- [7] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'Shop2026'
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 3955 (HY000): Access denied for user 'app_user'@'127.0.0.1'. Account is blocked for 1 day(s) (1 day(s) remaining) due to 3 consecutive failed logins.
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

## 8. The password contains $ and the shell changed it inside double quotes
<a id="8-dollar-sign-in-double-quotes"></a>

The password is Shop$2026. In -p"Shop$2026" the shell treats $2 as a variable and removes it, so MySQL receives a different password. Running the same command twice was enough to get blocked.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3955 · The password contains $ and the shell changed it inside double quotes
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER app_user IDENTIFIED BY 'Shop$2026' FAILED_LOGIN_ATTEMPTS 2 PASSWORD_LOCK_TIME 1;

-- [2] Reproduce · run as root · expect ERROR 3955
\! mysql -h 127.0.0.1 -u app_user -p"Shop$2026" -e "SELECT CURRENT_USER()"
\! mysql -h 127.0.0.1 -u app_user -p"Shop$2026" -e "SELECT CURRENT_USER()"

-- [3] Check the cause · run as root
\! echo "Shop$2026"

-- [4] Fix · run as root
ALTER USER app_user ACCOUNT UNLOCK;

-- [5] After the fix · run as root · expect no error
\! mysql -h 127.0.0.1 -u app_user -p'Shop$2026' -e "SELECT CURRENT_USER()"
```

Actual error output:

```
mysql: [Warning] Using a password on the command line interface can be insecure.
ERROR 1045 (28000): Access denied for user 'app_user'@'127.0.0.1' (using password: YES)
mysql: [Warning] Using a password on the command line interface can be insecure.
ERROR 3955 (HY000): Access denied for user 'app_user'@'127.0.0.1'. Account is blocked for 1 day(s) (1 day(s) remaining) due to 2 consecutive failed logins.
```

After the fix:

```
mysql: [Warning] Using a password on the command line interface can be insecure.
CURRENT_USER()
app_user@%
```

## 9. The password in the option file contains # without quotes
<a id="9-hash-sign-in-my-cnf"></a>

In an option file # starts a comment, so password=Shop#2026 is read as Shop. The file looks right when you open it, and every run of the script counts as a failed login.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3955 · The password in the option file contains # without quotes
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER app_user IDENTIFIED BY 'Shop#2026' FAILED_LOGIN_ATTEMPTS 2 PASSWORD_LOCK_TIME 1;
\! printf '[client]\nuser=app_user\npassword=Shop#2026\n' > /tmp/shop_client.cnf
\! cat /tmp/shop_client.cnf

-- [2] Reproduce · run as root · expect ERROR 3955
\! mysql --defaults-extra-file=/tmp/shop_client.cnf -h 127.0.0.1 -e "SELECT CURRENT_USER()"
\! mysql --defaults-extra-file=/tmp/shop_client.cnf -h 127.0.0.1 -e "SELECT CURRENT_USER()"

-- [3] Check the cause · run as root
\! my_print_defaults --defaults-file=/tmp/shop_client.cnf --show client

-- [4] Fix · run as root
ALTER USER app_user ACCOUNT UNLOCK;
\! printf '[client]\nuser=app_user\npassword="Shop#2026"\n' > /tmp/shop_client.cnf
\! cat /tmp/shop_client.cnf

-- [5] After the fix · run as root · expect no error
\! mysql --defaults-extra-file=/tmp/shop_client.cnf -h 127.0.0.1 -e "SELECT CURRENT_USER()"
```

Actual error output:

```
ERROR 1045 (28000): Access denied for user 'app_user'@'127.0.0.1' (using password: YES)
ERROR 3955 (HY000): Access denied for user 'app_user'@'127.0.0.1'. Account is blocked for 1 day(s) (1 day(s) remaining) due to 2 consecutive failed logins.
```

After the fix:

```
CURRENT_USER()
app_user@%
```

## 10. A replica keeps reconnecting with the old password
<a id="10-replica-with-the-old-password"></a>

The repl password was changed on the source, but the replica still has Old2025pw and retries on its own. Within 4 seconds the account was blocked, and then a manual test with the correct password failed too. In the lab the server was its own source and retried every second.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3955 · A replica keeps reconnecting with the old password
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER repl IDENTIFIED BY 'New2026pw' FAILED_LOGIN_ATTEMPTS 2 PASSWORD_LOCK_TIME 1;
GRANT REPLICATION SLAVE ON *.* TO repl;

-- [2] Setup · run as root
CHANGE REPLICATION SOURCE TO SOURCE_HOST = '127.0.0.1', SOURCE_USER = 'repl',
  SOURCE_PASSWORD = 'Old2025pw', SOURCE_SSL = 1, SOURCE_CONNECT_RETRY = 1;
START REPLICA;
DO SLEEP(4);

-- [3] Reproduce · run as repl · expect ERROR 3955
-- $ mysql -h 127.0.0.1 -u repl -p'New2026pw'
SELECT CURRENT_USER();

-- [4] Check the cause · run as root
SELECT service_state, last_error_number, last_error_message
FROM performance_schema.replication_connection_status\G

-- [5] Fix · run as root
STOP REPLICA;
CHANGE REPLICATION SOURCE TO SOURCE_PASSWORD = 'New2026pw';
ALTER USER repl ACCOUNT UNLOCK;

-- [6] After the fix · run as repl · expect no error
-- $ mysql -h 127.0.0.1 -u repl -p'New2026pw'
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 3955 (HY000): Access denied for user 'repl'@'127.0.0.1'. Account is blocked for 1 day(s) (1 day(s) remaining) due to 2 consecutive failed logins.
```

After the fix:

```
+----------------+
| CURRENT_USER() |
+----------------+
| repl@%         |
+----------------+
1 row in set (0.00 sec)
```

## 11. Only new connections fail while the open ones keep working
<a id="11-open-connections-still-work"></a>

Session B logged in before the block and could still run queries after it. Session E used the same correct password a moment later and got 3955. In an application with a connection pool this looks random: some requests work and some fail.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3955 · Only new connections fail while the open ones keep working
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER app_user IDENTIFIED BY 'Shop2026';

-- [2] Reproduce · expect ERROR 3955 · 5 sessions open at the same time (A, B, C, D, E), run in this order
-- Session A · run as root
ALTER USER app_user FAILED_LOGIN_ATTEMPTS 2 PASSWORD_LOCK_TIME 1;
-- Session B · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'Shop2026'
SELECT CURRENT_USER();
-- Session C · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'shop2026'
SELECT CURRENT_USER();
-- Session D · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'shop2026'
SELECT CURRENT_USER();
-- Session B · run as app_user
SELECT CURRENT_USER();
-- Session E · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'Shop2026'
SELECT CURRENT_USER();

-- [3] Fix · run as root
ALTER USER app_user ACCOUNT UNLOCK;

-- [4] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'Shop2026'
SELECT CURRENT_USER();
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)
[B] +----------------+
| CURRENT_USER() |
+----------------+
| app_user@%     |
+----------------+
1 row in set (0.00 sec)
[C] ERROR 1045 (28000): Access denied for user 'app_user'@'127.0.0.1' (using password: YES)
[D] ERROR 3955 (HY000): Access denied for user 'app_user'@'127.0.0.1'. Account is blocked for 1 day(s) (1 day(s) remaining) due to 2 consecutive failed logins.
[B] +----------------+
| CURRENT_USER() |
+----------------+
| app_user@%     |
+----------------+
1 row in set (0.00 sec)
[E] ERROR 3955 (HY000): Access denied for user 'app_user'@'127.0.0.1'. Account is blocked for 1 day(s) (1 day(s) remaining) due to 2 consecutive failed logins.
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

## 12. Several accounts are blocked at once after a deployment or a password scan
<a id="12-several-accounts-blocked-at-once"></a>

app_user and report_user each received the password changeme, for example from a configuration template that was never filled in. Both are now blocked.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3955 · Several accounts are blocked at once after a deployment or a password scan
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER app_user IDENTIFIED BY 'Shop2026' FAILED_LOGIN_ATTEMPTS 1 PASSWORD_LOCK_TIME 1;
CREATE USER report_user IDENTIFIED BY 'Report2026' FAILED_LOGIN_ATTEMPTS 1 PASSWORD_LOCK_TIME 1;

-- [2] Setup · run as app_user · expect 3955
-- $ mysql -h 127.0.0.1 -u app_user -p'changeme'
SELECT CURRENT_USER();

-- [3] Setup · run as report_user · expect 3955
-- $ mysql -h 127.0.0.1 -u report_user -p'changeme'
SELECT CURRENT_USER();

-- [4] Reproduce · expect ERROR 3955 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'Shop2026'
SELECT CURRENT_USER();
-- Session B · run as report_user
-- $ mysql -h 127.0.0.1 -u report_user -p'Report2026'
SELECT CURRENT_USER();

-- [5] Check the cause · run as root
SELECT user, host, user_attributes->'$.Password_locking' AS password_locking
FROM mysql.user
WHERE user_attributes->'$.Password_locking' IS NOT NULL;

-- [6] Fix · run as root
FLUSH PRIVILEGES;

-- [7] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'Shop2026'
SELECT CURRENT_USER();
-- Session B · run as report_user
-- $ mysql -h 127.0.0.1 -u report_user -p'Report2026'
SELECT CURRENT_USER();
```

Actual error output:

```
[A] ERROR 3955 (HY000): Access denied for user 'app_user'@'127.0.0.1'. Account is blocked for 1 day(s) (1 day(s) remaining) due to 1 consecutive failed logins.
[B] ERROR 3955 (HY000): Access denied for user 'report_user'@'127.0.0.1'. Account is blocked for 1 day(s) (1 day(s) remaining) due to 1 consecutive failed logins.
```

After the fix:

```
[A] +----------------+
| CURRENT_USER() |
+----------------+
| app_user@%     |
+----------------+
1 row in set (0.00 sec)
[B] +----------------+
| CURRENT_USER() |
+----------------+
| report_user@%  |
+----------------+
1 row in set (0.00 sec)
```

## 13. The admin account itself is blocked
<a id="13-admin-account-is-blocked"></a>

dba_kim has the privilege to unlock accounts but cannot log in to use it. With PASSWORD_LOCK_TIME UNBOUNDED the block never ends by itself.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3955 · The admin account itself is blocked
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER dba_kim IDENTIFIED BY 'Admin2026' FAILED_LOGIN_ATTEMPTS 2 PASSWORD_LOCK_TIME UNBOUNDED;
GRANT CREATE USER, RELOAD ON *.* TO dba_kim;

-- [2] Setup · run as dba_kim · expect 1045
-- $ mysql -h 127.0.0.1 -u dba_kim -p'admin2026'
SELECT CURRENT_USER();

-- [3] Setup · run as dba_kim · expect 3955
-- $ mysql -h 127.0.0.1 -u dba_kim -p'admin2026'
SELECT CURRENT_USER();

-- [4] Reproduce · run as dba_kim · expect ERROR 3955
-- $ mysql -h 127.0.0.1 -u dba_kim -p'Admin2026'
ALTER USER dba_kim ACCOUNT UNLOCK;

-- [5] Check the cause · run as root
SELECT grantee, GROUP_CONCAT(privilege_type) AS can_unlock_with
FROM information_schema.user_privileges
WHERE privilege_type IN ('CREATE USER', 'RELOAD')
GROUP BY grantee;

-- [6] Fix · run as lab_a
SELECT CURRENT_USER();
-- The database server was restarted after this step.

-- [7] After the fix · run as dba_kim · expect no error
-- $ mysql -h 127.0.0.1 -u dba_kim -p'Admin2026'
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 3955 (HY000): Access denied for user 'dba_kim'@'127.0.0.1'. Account is blocked for unlimited day(s) (unlimited day(s) remaining) due to 2 consecutive failed logins.
```

After the fix:

```
+----------------+
| CURRENT_USER() |
+----------------+
| dba_kim@%      |
+----------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 3955](https://errorfixlab.96ssg.com/en/mysql-3955/). Outputs are copied from the verification run, not written by hand.
