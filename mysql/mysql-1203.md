# MySQL ERROR 1203 (42000): User already has more than 'max_user_connections' active connections

The server variable max_user_connections caps how many connections each account may have open, and this account is at the cap.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1203/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1203/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1203/)

## Causes

1. [max_user_connections is lower than the number of connections the app opens](#1-server-wide-per-user-limit)
2. [Idle connections were never closed](#2-idle-connections-hold-the-slots)
3. [Only one account needs more connections than the rest](#3-one-account-needs-more)
4. [max_connections was raised, but the error stayed](#4-max-connections-was-raised-instead)
5. [MAX_USER_CONNECTIONS 0 was set to make the account unlimited](#5-zero-on-the-account-is-not-unlimited)
6. [A batch job and the web app log in with the same account](#6-batch-and-web-share-one-account)
7. [The limit was lowered while the application was running](#7-limit-lowered-while-the-app-was-running)
8. [A monitoring or admin account is refused as well](#8-monitoring-account-is-limited-too)

## 1. max_user_connections is lower than the number of connections the app opens
<a id="1-server-wide-per-user-limit"></a>

The server allows 1 connection per account. Session A connected as app_user; session B used the same password and was refused.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1203 · max_user_connections is lower than the number of connections the app opens
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER app_user IDENTIFIED BY 'App#2026';
SET GLOBAL max_user_connections = 1;

-- [2] Reproduce · expect ERROR 1203 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session B · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;

-- [3] Check the cause · run as root
SHOW GLOBAL VARIABLES LIKE 'max_user_connections';
SELECT user, host, max_user_connections
FROM mysql.user
WHERE user = 'app_user';

-- [4] Fix · run as root
SET GLOBAL max_user_connections = 10;

-- [5] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session B · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
```

Actual error output:

```
[A] +------------+
| who        |
+------------+
| app_user@% |
+------------+
1 row in set (0.00 sec)
[B] ERROR 1203 (42000): User app_user already has more than 'max_user_connections' active connections
```

After the fix:

```
[A] +------------+
| who        |
+------------+
| app_user@% |
+------------+
1 row in set (0.00 sec)
[B] +------------+
| who        |
+------------+
| app_user@% |
+------------+
1 row in set (0.00 sec)
```

## 2. Idle connections were never closed
<a id="2-idle-connections-hold-the-slots"></a>

The limit is 2. A and B each ran one SELECT and stayed open. The process list shows both as Sleep with no query in info, and C was refused.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1203 · Idle connections were never closed
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER app_user IDENTIFIED BY 'App#2026';
SET GLOBAL max_user_connections = 2;

-- [2] Reproduce · expect ERROR 1203 · 4 sessions open at the same time (A, B, R, C), run in this order
-- Session A · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session B · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session R · run as root
DO SLEEP(1);
SELECT user, command, state, info
FROM information_schema.processlist
WHERE user = 'app_user';
-- Session C · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;

-- [3] Check the cause · run as root
SHOW GLOBAL VARIABLES
WHERE Variable_name IN ('max_user_connections', 'wait_timeout');

-- [4] After the fix · expect no error · 4 sessions open at the same time (A, B, R, C), run in this order
-- Session A · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session B · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session R · Fix · run as root
SELECT MIN(id) INTO @idle
FROM information_schema.processlist
WHERE user = 'app_user' AND command = 'Sleep';
SET @stmt = CONCAT('KILL ', @idle);
PREPARE k FROM @stmt;
EXECUTE k;
DO SLEEP(1);
-- Session C · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
```

Actual error output:

```
[A] +------------+
| who        |
+------------+
| app_user@% |
+------------+
1 row in set (0.00 sec)
[B] +------------+
| who        |
+------------+
| app_user@% |
+------------+
1 row in set (0.00 sec)
[R] Query OK, 0 rows affected (1.00 sec)

+----------+---------+-------+------+
| user     | command | state | info |
+----------+---------+-------+------+
| app_user | Sleep   |       | NULL |
| app_user | Sleep   |       | NULL |
+----------+---------+-------+------+
2 rows in set, 1 warning (0.00 sec)
[C] ERROR 1203 (42000): User app_user already has more than 'max_user_connections' active connections
```

After the fix:

```
[A] +------------+
| who        |
+------------+
| app_user@% |
+------------+
1 row in set (0.00 sec)
[B] +------------+
| who        |
+------------+
| app_user@% |
+------------+
1 row in set (0.00 sec)
[R] Query OK, 1 row affected, 1 warning (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
Statement prepared

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (1.00 sec)
[C] +------------+
| who        |
+------------+
| app_user@% |
+------------+
1 row in set (0.00 sec)
```

## 3. Only one account needs more connections than the rest
<a id="3-one-account-needs-more"></a>

Same refusal, but here the low server-wide cap is intentional and should stay for the other accounts.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1203 · Only one account needs more connections than the rest
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER app_user IDENTIFIED BY 'App#2026';
SET GLOBAL max_user_connections = 1;

-- [2] Reproduce · expect ERROR 1203 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session B · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;

-- [3] Check the cause · run as root
SHOW GLOBAL VARIABLES LIKE 'max_user_connections';
SELECT user, host, max_user_connections
FROM mysql.user
WHERE user = 'app_user';

-- [4] Fix · run as root
ALTER USER app_user WITH MAX_USER_CONNECTIONS 10;

-- [5] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session B · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
```

Actual error output:

```
[A] +------------+
| who        |
+------------+
| app_user@% |
+------------+
1 row in set (0.00 sec)
[B] ERROR 1203 (42000): User app_user already has more than 'max_user_connections' active connections
```

After the fix:

```
[A] +------------+
| who        |
+------------+
| app_user@% |
+------------+
1 row in set (0.00 sec)
[B] +------------+
| who        |
+------------+
| app_user@% |
+------------+
1 row in set (0.00 sec)
```

## 4. max_connections was raised, but the error stayed
<a id="4-max-connections-was-raised-instead"></a>

Someone set max_connections = 500. The third login of app_user still failed, because that setting is the size of the whole server and not the share of one account.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1203 · max_connections was raised, but the error stayed
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER app_user IDENTIFIED BY 'App#2026';
SET GLOBAL max_user_connections = 2;

-- [2] Setup · run as root
SET GLOBAL max_connections = 500;

-- [3] Reproduce · expect ERROR 1203 · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session B · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session C · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;

-- [4] Check the cause · run as root
SHOW GLOBAL VARIABLES
WHERE Variable_name IN ('max_connections', 'max_user_connections');
SHOW GLOBAL STATUS LIKE 'Connection_errors_max_connections';

-- [5] Fix · run as root
SET GLOBAL max_user_connections = 100;

-- [6] After the fix · expect no error · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session B · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session C · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
```

Actual error output:

```
[A] +------------+
| who        |
+------------+
| app_user@% |
+------------+
1 row in set (0.00 sec)
[B] +------------+
| who        |
+------------+
| app_user@% |
+------------+
1 row in set (0.00 sec)
[C] ERROR 1203 (42000): User app_user already has more than 'max_user_connections' active connections
```

After the fix:

```
[A] +------------+
| who        |
+------------+
| app_user@% |
+------------+
1 row in set (0.00 sec)
[B] +------------+
| who        |
+------------+
| app_user@% |
+------------+
1 row in set (0.00 sec)
[C] +------------+
| who        |
+------------+
| app_user@% |
+------------+
1 row in set (0.00 sec)
```

## 5. MAX_USER_CONNECTIONS 0 was set to make the account unlimited
<a id="5-zero-on-the-account-is-not-unlimited"></a>

ALTER USER app_user WITH MAX_USER_CONNECTIONS 0 ran without an error, and session A still sees a limit of 1 in @@max_user_connections. Zero on an account means "no value here, use the server variable".

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1203 · MAX_USER_CONNECTIONS 0 was set to make the account unlimited
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER app_user IDENTIFIED BY 'App#2026';
SET GLOBAL max_user_connections = 1;

-- [2] Setup · run as root
ALTER USER app_user WITH MAX_USER_CONNECTIONS 0;

-- [3] Reproduce · expect ERROR 1203 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT @@max_user_connections AS my_limit;
-- Session B · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT @@max_user_connections AS my_limit;

-- [4] Check the cause · run as root
SHOW GLOBAL VARIABLES LIKE 'max_user_connections';
SELECT user, host, max_user_connections
FROM mysql.user
WHERE user = 'app_user';

-- [5] Fix · run as root
ALTER USER app_user WITH MAX_USER_CONNECTIONS 50;

-- [6] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT @@max_user_connections AS my_limit;
-- Session B · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT @@max_user_connections AS my_limit;
```

Actual error output:

```
[A] +----------+
| my_limit |
+----------+
|        1 |
+----------+
1 row in set (0.00 sec)
[B] ERROR 1203 (42000): User app_user already has more than 'max_user_connections' active connections
```

After the fix:

```
[A] +----------+
| my_limit |
+----------+
|       50 |
+----------+
1 row in set (0.00 sec)
[B] +----------+
| my_limit |
+----------+
|       50 |
+----------+
1 row in set (0.00 sec)
```

## 6. A batch job and the web app log in with the same account
<a id="6-batch-and-web-share-one-account"></a>

Two batch workers took both slots of app_user. The web app sent the correct password and got the error, although it had no connection open itself.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1203 · A batch job and the web app log in with the same account
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER app_user IDENTIFIED BY 'App#2026';
SET GLOBAL max_user_connections = 2;

-- [2] Reproduce · expect ERROR 1203 · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT 'batch 1' AS client;
-- Session B · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT 'batch 2' AS client;
-- Session C · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT 'web' AS client;

-- [3] Check the cause · run as root
SHOW GLOBAL VARIABLES LIKE 'max_user_connections';

-- [4] Fix · run as root
CREATE USER batch_user IDENTIFIED BY 'App#2026';

-- [5] After the fix · expect no error · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as batch_user
-- $ mysql -h 127.0.0.1 -u batch_user -p'App#2026'
SELECT 'batch 1' AS client;
-- Session B · run as batch_user
-- $ mysql -h 127.0.0.1 -u batch_user -p'App#2026'
SELECT 'batch 2' AS client;
-- Session C · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT 'web' AS client;
```

Actual error output:

```
[A] +---------+
| client  |
+---------+
| batch 1 |
+---------+
1 row in set (0.00 sec)
[B] +---------+
| client  |
+---------+
| batch 2 |
+---------+
1 row in set (0.00 sec)
[C] ERROR 1203 (42000): User app_user already has more than 'max_user_connections' active connections
```

After the fix:

```
[A] +---------+
| client  |
+---------+
| batch 1 |
+---------+
1 row in set (0.00 sec)
[B] +---------+
| client  |
+---------+
| batch 2 |
+---------+
1 row in set (0.00 sec)
[C] +--------+
| client |
+--------+
| web    |
+--------+
1 row in set (0.00 sec)
```

## 7. The limit was lowered while the application was running
<a id="7-limit-lowered-while-the-app-was-running"></a>

A and B connected under a limit of 10. Root then set it to 1. The two open connections were not cut off, but C, the next login, was refused. The change can therefore look harmless until the pool replaces a connection.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1203 · The limit was lowered while the application was running
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER app_user IDENTIFIED BY 'App#2026';
SET GLOBAL max_user_connections = 10;

-- [2] Reproduce · expect ERROR 1203 · 4 sessions open at the same time (R, A, B, C), run in this order
-- Session R · run as root
SET GLOBAL max_user_connections = 10;
-- Session A · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session B · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session R · run as root
SET GLOBAL max_user_connections = 1;
SELECT user, COUNT(*) AS open_connections
FROM information_schema.processlist
WHERE user = 'app_user'
GROUP BY user;
-- Session C · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;

-- [3] Check the cause · run as root
SHOW GLOBAL VARIABLES LIKE 'max_user_connections';
SELECT variable_name, variable_source, set_user
FROM performance_schema.variables_info
WHERE variable_name = 'max_user_connections';

-- [4] Fix · run as root
SET GLOBAL max_user_connections = 20;

-- [5] After the fix · expect no error · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session B · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session C · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
```

Actual error output:

```
[R] Query OK, 0 rows affected (0.00 sec)
[A] +------------+
| who        |
+------------+
| app_user@% |
+------------+
1 row in set (0.00 sec)
[B] +------------+
| who        |
+------------+
| app_user@% |
+------------+
1 row in set (0.00 sec)
[R] Query OK, 0 rows affected (0.00 sec)

+----------+------------------+
| user     | open_connections |
+----------+------------------+
| app_user |                2 |
+----------+------------------+
1 row in set, 1 warning (0.00 sec)
[C] ERROR 1203 (42000): User app_user already has more than 'max_user_connections' active connections
```

After the fix:

```
[A] +------------+
| who        |
+------------+
| app_user@% |
+------------+
1 row in set (0.00 sec)
[B] +------------+
| who        |
+------------+
| app_user@% |
+------------+
1 row in set (0.00 sec)
[C] +------------+
| who        |
+------------+
| app_user@% |
+------------+
1 row in set (0.00 sec)
```

## 8. A monitoring or admin account is refused as well
<a id="8-monitoring-account-is-limited-too"></a>

monitor has CONNECTION_ADMIN, the privilege that lets an account in when max_connections is full. It did not help here: the second monitor login got ERROR 1203.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1203 · A monitoring or admin account is refused as well
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER monitor IDENTIFIED BY 'App#2026';
GRANT PROCESS, CONNECTION_ADMIN ON *.* TO monitor;
SET GLOBAL max_user_connections = 1;

-- [2] Reproduce · expect ERROR 1203 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as monitor
-- $ mysql -h 127.0.0.1 -u monitor -p'App#2026'
SHOW GLOBAL STATUS LIKE 'Uptime';
-- Session B · run as monitor
-- $ mysql -h 127.0.0.1 -u monitor -p'App#2026'
SHOW GLOBAL STATUS LIKE 'Uptime';

-- [3] Check the cause · run as root
SHOW GRANTS FOR monitor;
SELECT user, host, max_user_connections
FROM mysql.user
WHERE user = 'monitor';

-- [4] Fix · run as root
ALTER USER monitor WITH MAX_USER_CONNECTIONS 5;

-- [5] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as monitor
-- $ mysql -h 127.0.0.1 -u monitor -p'App#2026'
SHOW GLOBAL STATUS LIKE 'Uptime';
-- Session B · run as monitor
-- $ mysql -h 127.0.0.1 -u monitor -p'App#2026'
SHOW GLOBAL STATUS LIKE 'Uptime';
```

Actual error output:

```
[A] +---------------+-------+
| Variable_name | Value |
+---------------+-------+
| Uptime        | 411   |
+---------------+-------+
1 row in set (0.00 sec)
[B] ERROR 1203 (42000): User monitor already has more than 'max_user_connections' active connections
```

After the fix:

```
[A] +---------------+-------+
| Variable_name | Value |
+---------------+-------+
| Uptime        | 418   |
+---------------+-------+
1 row in set (0.00 sec)
[B] +---------------+-------+
| Variable_name | Value |
+---------------+-------+
| Uptime        | 419   |
+---------------+-------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1203](https://errorfixlab.96ssg.com/en/mysql-1203/). Outputs are copied from the verification run, not written by hand.
