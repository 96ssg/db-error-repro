# MySQL ERROR 1226 (42000): User has exceeded the 'max_user_connections' resource

One account reached a limit set on that account: open connections, or queries, updates or logins per hour.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1226/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1226/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1226/)

## Causes

1. [MAX_USER_CONNECTIONS: too many simultaneous connections for the account](#1-max-user-connections)
2. [Idle connections still hold the account's slots](#2-idle-connections-hold-the-slots)
3. [MAX_QUERIES_PER_HOUR: the hourly query limit was used up](#3-max-queries-per-hour)
4. [The limit was raised on the same user name with a different host](#4-other-host-account-was-raised)
5. [MAX_CONNECTIONS_PER_HOUR: a new login for every request](#5-new-connection-for-every-request)
6. [MAX_UPDATES_PER_HOUR: a load that inserts one row per statement](#6-row-by-row-inserts)
7. [The limit was hit inside a transaction and COMMIT saved half of it](#7-commit-after-the-limit-saves-half)
8. [A report job used up the queries of the account the web app uses](#8-report-job-shares-the-account)

## 1. MAX_USER_CONNECTIONS: too many simultaneous connections for the account
<a id="1-max-user-connections"></a>

app_user was created WITH MAX_USER_CONNECTIONS 1. Session A connected; session B, with the same correct password, was refused with has exceeded the 'max_user_connections' resource (current value: 1).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1226 · MAX_USER_CONNECTIONS: too many simultaneous connections for the account
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER app_user IDENTIFIED BY 'App#2026' WITH MAX_USER_CONNECTIONS 1;

-- [2] Reproduce · expect ERROR 1226 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session B · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;

-- [3] Check the cause · run as root
SELECT user, max_user_connections FROM mysql.user WHERE user = 'app_user';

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
[B] ERROR 1226 (42000): User 'app_user' has exceeded the 'max_user_connections' resource (current value: 1)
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

## 2. Idle connections still hold the account's slots
<a id="2-idle-connections-hold-the-slots"></a>

app_user may have two connections. A and B ran one query each and then stayed open. C was refused, and the process list shows why: both connections are in Sleep, doing nothing.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1226 · Idle connections still hold the account's slots
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER app_user IDENTIFIED BY 'App#2026' WITH MAX_USER_CONNECTIONS 2;

-- [2] Reproduce · expect ERROR 1226 · 4 sessions open at the same time (A, B, C, D), run in this order
-- Session A · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session B · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session C · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session D · Check · run as root
SELECT user, command, state
FROM performance_schema.processlist
WHERE user = 'app_user'
ORDER BY id;

-- [3] Check the cause · run as root
SHOW GLOBAL VARIABLES WHERE Variable_name IN ('max_connections', 'wait_timeout');

-- [4] After the fix · expect no error · 4 sessions open at the same time (A, B, D, C), run in this order
-- Session A · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session B · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session D · Fix · run as root
SELECT MIN(id) INTO @idle
FROM performance_schema.processlist
WHERE user = 'app_user' AND command = 'Sleep';
SET @kill = CONCAT('KILL ', @idle);
PREPARE stmt FROM @kill;
EXECUTE stmt;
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
[C] ERROR 1226 (42000): User 'app_user' has exceeded the 'max_user_connections' resource (current value: 2)
[D] +----------+---------+-------+
| user     | command | state |
+----------+---------+-------+
| app_user | Sleep   |       |
| app_user | Sleep   |       |
+----------+---------+-------+
2 rows in set (0.00 sec)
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
[D] Query OK, 1 row affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
Statement prepared

Query OK, 0 rows affected (0.00 sec)
[C] +------------+
| who        |
+------------+
| app_user@% |
+------------+
1 row in set (0.00 sec)
```

## 3. MAX_QUERIES_PER_HOUR: the hourly query limit was used up
<a id="3-max-queries-per-hour"></a>

app_user has MAX_QUERIES_PER_HOUR 3, yet only two SELECTs returned rows. The third and fourth failed on max_questions.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1226 · MAX_QUERIES_PER_HOUR: the hourly query limit was used up
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER app_user IDENTIFIED BY 'App#2026' WITH MAX_QUERIES_PER_HOUR 3;

-- [2] Reproduce · run as app_user · expect ERROR 1226
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT 1 AS q1;
SELECT 2 AS q2;
SELECT 3 AS q3;
SELECT 4 AS q4;

-- [3] Check the cause · run as root
SELECT user, max_questions FROM mysql.user WHERE user = 'app_user';

-- [4] Fix · run as root
ALTER USER app_user WITH MAX_QUERIES_PER_HOUR 0;

-- [5] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT 1 AS q1;
SELECT 2 AS q2;
SELECT 3 AS q3;
SELECT 4 AS q4;
```

Actual error output:

```
+----+
| q1 |
+----+
|  1 |
+----+
1 row in set (0.00 sec)

+----+
| q2 |
+----+
|  2 |
+----+
1 row in set (0.00 sec)

ERROR 1226 (42000): User 'app_user' has exceeded the 'max_questions' resource (current value: 3)
ERROR 1226 (42000): User 'app_user' has exceeded the 'max_questions' resource (current value: 3)
```

After the fix:

```
+----+
| q1 |
+----+
|  1 |
+----+
1 row in set (0.00 sec)

+----+
| q2 |
+----+
|  2 |
+----+
1 row in set (0.00 sec)

+----+
| q3 |
+----+
|  3 |
+----+
1 row in set (0.00 sec)

+----+
| q4 |
+----+
|  4 |
+----+
1 row in set (0.00 sec)
```

## 4. The limit was raised on the same user name with a different host
<a id="4-other-host-account-was-raised"></a>

ALTER USER app_user WITH MAX_USER_CONNECTIONS 10 had succeeded, but session B was still refused with current value: 1. Session A shows the account MySQL really picked: app_user@127.0.0.1. The ALTER without a host changed app_user@%.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1226 · The limit was raised on the same user name with a different host
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER app_user@'%' IDENTIFIED BY 'App#2026' WITH MAX_USER_CONNECTIONS 1;
CREATE USER app_user@'127.0.0.1' IDENTIFIED BY 'App#2026' WITH MAX_USER_CONNECTIONS 1;
ALTER USER app_user WITH MAX_USER_CONNECTIONS 10;

-- [2] Reproduce · expect ERROR 1226 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session B · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;

-- [3] Check the cause · run as root
SELECT user, host, max_user_connections
FROM mysql.user
WHERE user = 'app_user';

-- [4] Fix · run as root
ALTER USER app_user@'127.0.0.1' WITH MAX_USER_CONNECTIONS 10;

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
[A] +--------------------+
| who                |
+--------------------+
| app_user@127.0.0.1 |
+--------------------+
1 row in set (0.01 sec)
[B] ERROR 1226 (42000): User 'app_user' has exceeded the 'max_user_connections' resource (current value: 1)
```

After the fix:

```
[A] +--------------------+
| who                |
+--------------------+
| app_user@127.0.0.1 |
+--------------------+
1 row in set (0.00 sec)
[B] +--------------------+
| who                |
+--------------------+
| app_user@127.0.0.1 |
+--------------------+
1 row in set (0.00 sec)
```

## 5. MAX_CONNECTIONS_PER_HOUR: a new login for every request
<a id="5-new-connection-for-every-request"></a>

Three page requests each logged in, ran one SELECT and disconnected. The fourth login failed on max_connections_per_hour, although no earlier connection was still open.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1226 · MAX_CONNECTIONS_PER_HOUR: a new login for every request
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER app_user IDENTIFIED BY 'App#2026' WITH MAX_CONNECTIONS_PER_HOUR 3;

-- [2] Setup · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT 'request 1' AS page;

-- [3] Setup · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT 'request 2' AS page;

-- [4] Setup · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT 'request 3' AS page;

-- [5] Reproduce · run as app_user · expect ERROR 1226
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT 'request 4' AS page;

-- [6] Check the cause · run as root
SELECT user, max_questions, max_connections, max_user_connections
FROM mysql.user
WHERE user = 'app_user';

-- [7] Fix · run as root
FLUSH USER_RESOURCES;

-- [8] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT 'request 4' AS page;
SELECT 'request 5' AS page;
SELECT 'request 6' AS page;
SELECT 'request 7' AS page;
```

Actual error output:

```
ERROR 1226 (42000): User 'app_user' has exceeded the 'max_connections_per_hour' resource (current value: 3)
```

After the fix:

```
+-----------+
| page      |
+-----------+
| request 4 |
+-----------+
1 row in set (0.00 sec)

+-----------+
| page      |
+-----------+
| request 5 |
+-----------+
1 row in set (0.00 sec)

+-----------+
| page      |
+-----------+
| request 6 |
+-----------+
1 row in set (0.00 sec)

+-----------+
| page      |
+-----------+
| request 7 |
+-----------+
1 row in set (0.00 sec)
```

## 6. MAX_UPDATES_PER_HOUR: a load that inserts one row per statement
<a id="6-row-by-row-inserts"></a>

Five INSERTs were sent with a limit of 3. Orders 1 to 3 were saved, 4 and 5 failed on max_updates, and the SELECT at the end still worked. The account can look healthy because reads go through while writes fail.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1226 · MAX_UPDATES_PER_HOUR: a load that inserts one row per statement
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount INT);
CREATE USER app_user IDENTIFIED BY 'App#2026' WITH MAX_UPDATES_PER_HOUR 3;
GRANT SELECT, INSERT ON shop.* TO app_user;

-- [2] Reproduce · run as app_user · expect ERROR 1226
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026' shop
INSERT INTO orders VALUES (1, 100);
INSERT INTO orders VALUES (2, 200);
INSERT INTO orders VALUES (3, 300);
INSERT INTO orders VALUES (4, 400);
INSERT INTO orders VALUES (5, 500);
SELECT COUNT(*) FROM orders;

-- [3] Check the cause · run as root
SELECT user, max_questions, max_updates
FROM mysql.user
WHERE user = 'app_user';
SELECT id FROM shop.orders;

-- [4] Fix · run as root
FLUSH USER_RESOURCES;

-- [5] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026' shop
INSERT INTO orders VALUES (4, 400), (5, 500), (6, 600), (7, 700), (8, 800);
SELECT COUNT(*) FROM orders;
```

Actual error output:

```
Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.01 sec)

ERROR 1226 (42000): User 'app_user' has exceeded the 'max_updates' resource (current value: 3)
ERROR 1226 (42000): User 'app_user' has exceeded the 'max_updates' resource (current value: 3)
+----------+
| COUNT(*) |
+----------+
|        3 |
+----------+
1 row in set (0.00 sec)
```

After the fix:

```
Query OK, 5 rows affected (0.01 sec)
Records: 5  Duplicates: 0  Warnings: 0

+----------+
| COUNT(*) |
+----------+
|        8 |
+----------+
1 row in set (0.00 sec)
```

## 7. The limit was hit inside a transaction and COMMIT saved half of it
<a id="7-commit-after-the-limit-saves-half"></a>

The second transfer took 100 from account 1, and the UPDATE that adds 100 to account 2 failed on max_updates. The script went on to COMMIT, and COMMIT succeeded. ERROR 1226 did not roll the transaction back.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1226 · The limit was hit inside a transaction and COMMIT saved half of it
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.accounts (id INT PRIMARY KEY, balance INT);
INSERT INTO shop.accounts VALUES (1, 1000), (2, 1000);
CREATE USER app_user IDENTIFIED BY 'App#2026' WITH MAX_UPDATES_PER_HOUR 3;
GRANT SELECT, UPDATE ON shop.* TO app_user;

-- [2] Setup · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026' shop
START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;

-- [3] Reproduce · run as app_user · expect ERROR 1226
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026' shop
START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;

-- [4] Check the cause · run as root
SELECT id, balance FROM shop.accounts;
SELECT SUM(balance) FROM shop.accounts;

-- [5] Fix · run as root
ALTER USER app_user WITH MAX_UPDATES_PER_HOUR 0;
UPDATE shop.accounts SET balance = balance + 100 WHERE id = 2;

-- [6] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026' shop
START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
SELECT id, balance FROM accounts;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

ERROR 1226 (42000): User 'app_user' has exceeded the 'max_updates' resource (current value: 3)
Query OK, 0 rows affected (0.00 sec)
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

Query OK, 0 rows affected (0.00 sec)

+----+---------+
| id | balance |
+----+---------+
|  1 |     700 |
|  2 |    1300 |
+----+---------+
2 rows in set (0.01 sec)
```

## 8. A report job used up the queries of the account the web app uses
<a id="8-report-job-shares-the-account"></a>

A report ran five SUM queries as app_user, whose limit is 6 per hour. The client's own query made it six. The web app then logged in with the same account and its very first SELECT failed on max_questions.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1226 · A report job used up the queries of the account the web app uses
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 100), (2, 200);
CREATE USER app_user IDENTIFIED BY 'App#2026' WITH MAX_QUERIES_PER_HOUR 6;
GRANT SELECT ON shop.* TO app_user;
TRUNCATE TABLE performance_schema.events_statements_summary_by_digest;

-- [2] Setup · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026' shop
SELECT SUM(amount) FROM orders WHERE id = 1;
SELECT SUM(amount) FROM orders WHERE id = 2;
SELECT SUM(amount) FROM orders WHERE id = 3;
SELECT SUM(amount) FROM orders WHERE id = 4;
SELECT SUM(amount) FROM orders WHERE id = 5;

-- [3] Reproduce · run as app_user · expect ERROR 1226
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026' shop
SELECT amount FROM orders WHERE id = 1;

-- [4] Check the cause · run as root
SELECT digest_text, count_star
FROM performance_schema.events_statements_summary_by_digest
WHERE schema_name = 'shop' AND digest_text LIKE 'SELECT SUM%';

-- [5] Fix · run as root
CREATE USER report_user IDENTIFIED BY 'Report#2026';
GRANT SELECT ON shop.* TO report_user;
FLUSH USER_RESOURCES;

-- [6] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as report_user
-- $ mysql -h 127.0.0.1 -u report_user -p'Report#2026' shop
SELECT SUM(amount) FROM orders WHERE id = 1;
SELECT SUM(amount) FROM orders WHERE id = 2;
SELECT SUM(amount) FROM orders WHERE id = 3;
SELECT SUM(amount) FROM orders WHERE id = 4;
SELECT SUM(amount) FROM orders WHERE id = 5;
-- Session B · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026' shop
SELECT amount FROM orders WHERE id = 1;
```

Actual error output:

```
ERROR 1226 (42000): User 'app_user' has exceeded the 'max_questions' resource (current value: 6)
```

After the fix:

```
[A] +-------------+
| SUM(amount) |
+-------------+
|         100 |
+-------------+
1 row in set (0.00 sec)

+-------------+
| SUM(amount) |
+-------------+
|         200 |
+-------------+
1 row in set (0.00 sec)

+-------------+
| SUM(amount) |
+-------------+
|        NULL |
+-------------+
1 row in set (0.00 sec)

+-------------+
| SUM(amount) |
+-------------+
|        NULL |
+-------------+
1 row in set (0.00 sec)

+-------------+
| SUM(amount) |
+-------------+
|        NULL |
+-------------+
1 row in set (0.00 sec)
[B] +--------+
| amount |
+--------+
|    100 |
+--------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1226](https://errorfixlab.96ssg.com/en/mysql-1226/). Outputs are copied from the verification run, not written by hand.
