# MySQL ERROR 1226 (42000): User has exceeded the 'max_user_connections' resource

The account hit a resource limit set on that user (connections or queries per hour).

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1226/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1226/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1226/)

## Causes

1. [MAX_USER_CONNECTIONS: too many simultaneous connections for the account](#1-max-user-connections)
2. [MAX_QUERIES_PER_HOUR: the hourly query limit was used up](#2-max-queries-per-hour)

## 1. MAX_USER_CONNECTIONS: too many simultaneous connections for the account
<a id="1-max-user-connections"></a>

app_user was created WITH MAX_USER_CONNECTIONS 1. Session A connected; session B, with the same correct password, was refused with has exceeded the 'max_user_connections' resource (current value: 1).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1226 · MAX_USER_CONNECTIONS: too many simultaneous connections for the account
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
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

## 2. MAX_QUERIES_PER_HOUR: the hourly query limit was used up
<a id="2-max-queries-per-hour"></a>

app_user has MAX_QUERIES_PER_HOUR 3. In this run only the first two SELECTs returned rows; the third and fourth failed with has exceeded the 'max_questions' resource (current value: 3). So the limit can run out earlier than the number of statements you typed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1226 · MAX_QUERIES_PER_HOUR: the hourly query limit was used up
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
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

---
Source: [ErrorFixLab — 1226](https://errorfixlab.96ssg.com/en/mysql-1226/). Outputs are copied from the verification run, not written by hand.
