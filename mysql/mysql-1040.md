# MySQL ERROR 1040 (08004): Too many connections

Every slot allowed by max_connections is taken, so the server refuses the next login. What matters is who is holding the slots.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1040/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1040/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1040/)

## Causes

1. [The application opens connections and never closes them](#1-idle-connections-never-closed)
2. [max_connections is lower than the number of sessions really needed](#2-max-connections-too-low)
3. [One batch or reporting account takes every slot](#3-one-account-uses-every-slot)
4. [Sessions waiting for a row lock fill the slots](#4-row-lock-waiters-fill-the-slots)
5. [ALTER TABLE is waiting, and every later query queues behind it](#5-alter-table-waits-and-selects-queue)
6. [The administrator is refused too, because the application account has admin rights](#6-app-account-takes-the-admin-slot)

## 1. The application opens connections and never closes them
<a id="1-idle-connections-never-closed"></a>

Sessions A and B ran one short query and then did nothing. The process list shows both app_user rows as Sleep with no statement in info, yet they keep their slots. Together with the administrator session D that runs the check, that makes 3, the limit, and session C is refused.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1040 · The application opens connections and never closes them
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER app_user IDENTIFIED BY 'App#2026';
SET GLOBAL max_connections = 3;
FLUSH STATUS;

-- [2] Reproduce · expect ERROR 1040 · 4 sessions open at the same time (A, B, D, C), run in this order
-- Session A · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session B · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session D · Check · run as root
DO SLEEP(2);
SELECT user, command, time, state, info
FROM performance_schema.processlist
WHERE user NOT IN ('root', 'event_scheduler', 'system user')
ORDER BY id;
-- Session C · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;

-- [3] Check the cause · run as root
SHOW GLOBAL VARIABLES WHERE Variable_name IN ('max_connections', 'wait_timeout', 'interactive_timeout');
SHOW GLOBAL STATUS LIKE 'Connection_errors_max_connections';

-- [4] Fix · run as root
SET GLOBAL wait_timeout = 2;

-- [5] After the fix · expect no error · 4 sessions open at the same time (A, B, D, C), run in this order
-- Session A · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session B · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session D · Check · run as root
DO SLEEP(3);
SELECT user, command, time, state, info
FROM performance_schema.processlist
WHERE user NOT IN ('root', 'event_scheduler', 'system user')
ORDER BY id;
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
[D] Query OK, 0 rows affected (2.00 sec)

+----------+---------+------+-------+------+
| user     | command | time | state | info |
+----------+---------+------+-------+------+
| app_user | Sleep   |    4 |       | NULL |
| app_user | Sleep   |    3 |       | NULL |
+----------+---------+------+-------+------+
2 rows in set (0.00 sec)
[C] ERROR 1040 (08004): Too many connections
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
[D] Query OK, 0 rows affected (3.00 sec)

Empty set (0.00 sec)
[C] +------------+
| who        |
+------------+
| app_user@% |
+------------+
1 row in set (0.00 sec)
```

## 2. max_connections is lower than the number of sessions really needed
<a id="2-max-connections-too-low"></a>

Here nothing is leaking. lab_a and lab_b are both legitimate users, the limit is 2, and the third login fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1040 · max_connections is lower than the number of sessions really needed
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER app_user IDENTIFIED BY 'App#2026';
SET GLOBAL max_connections = 2;
FLUSH STATUS;

-- [2] Reproduce · expect ERROR 1040 · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
SELECT CURRENT_USER() AS who;
-- Session B · run as lab_b
SELECT CURRENT_USER() AS who;
-- Session C · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;

-- [3] Check the cause · run as root
SHOW GLOBAL VARIABLES LIKE 'max_connections';
SHOW GLOBAL STATUS LIKE 'Max_used_connections%';

-- [4] Fix · run as root
SET GLOBAL max_connections = 200;

-- [5] After the fix · expect no error · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
SELECT CURRENT_USER() AS who;
-- Session B · run as lab_b
SELECT CURRENT_USER() AS who;
-- Session C · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
```

Actual error output:

```
[A] +---------+
| who     |
+---------+
| lab_a@% |
+---------+
1 row in set (0.00 sec)
[B] +---------+
| who     |
+---------+
| lab_b@% |
+---------+
1 row in set (0.00 sec)
[C] ERROR 1040 (08004): Too many connections
```

After the fix:

```
[A] +---------+
| who     |
+---------+
| lab_a@% |
+---------+
1 row in set (0.00 sec)
[B] +---------+
| who     |
+---------+
| lab_b@% |
+---------+
1 row in set (0.00 sec)
[C] +------------+
| who        |
+------------+
| app_user@% |
+------------+
1 row in set (0.00 sec)
```

## 3. One batch or reporting account takes every slot
<a id="3-one-account-uses-every-slot"></a>

batch_user opened three connections and the limit is 3, so app_user could not log in although it had no connection at all. Counting sessions per user shows it at once: batch_user has 3 and app_user is not in the list. The root row is the session running the check.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1040 · One batch or reporting account takes every slot
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER app_user IDENTIFIED BY 'App#2026';
CREATE USER batch_user IDENTIFIED BY 'Batch#2026';
SET GLOBAL max_connections = 3;

-- [2] Reproduce · expect ERROR 1040 · 5 sessions open at the same time (A, B, C, D, E), run in this order
-- Session A · run as batch_user
-- $ mysql -h 127.0.0.1 -u batch_user -p'Batch#2026'
SELECT CURRENT_USER() AS who;
-- Session B · run as batch_user
-- $ mysql -h 127.0.0.1 -u batch_user -p'Batch#2026'
SELECT CURRENT_USER() AS who;
-- Session C · run as batch_user
-- $ mysql -h 127.0.0.1 -u batch_user -p'Batch#2026'
SELECT CURRENT_USER() AS who;
-- Session D · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session E · Check · run as root
SELECT user, COUNT(*) AS connections
FROM performance_schema.processlist
WHERE user NOT IN ('event_scheduler', 'system user')
GROUP BY user;

-- [3] Check the cause · run as root
SELECT user, host, max_user_connections
FROM mysql.user
WHERE user IN ('app_user', 'batch_user');

-- [4] Fix · run as root
ALTER USER batch_user WITH MAX_USER_CONNECTIONS 2;

-- [5] After the fix · expect no error · 3 sessions open at the same time (A, B, D), run in this order
-- Session A · run as batch_user
-- $ mysql -h 127.0.0.1 -u batch_user -p'Batch#2026'
SELECT CURRENT_USER() AS who;
-- Session B · run as batch_user
-- $ mysql -h 127.0.0.1 -u batch_user -p'Batch#2026'
SELECT CURRENT_USER() AS who;
-- Session D · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
```

Actual error output:

```
[A] +--------------+
| who          |
+--------------+
| batch_user@% |
+--------------+
1 row in set (0.00 sec)
[B] +--------------+
| who          |
+--------------+
| batch_user@% |
+--------------+
1 row in set (0.00 sec)
[C] +--------------+
| who          |
+--------------+
| batch_user@% |
+--------------+
1 row in set (0.00 sec)
[D] ERROR 1040 (08004): Too many connections
[E] +------------+-------------+
| user       | connections |
+------------+-------------+
| batch_user |           3 |
| root       |           1 |
+------------+-------------+
2 rows in set (0.00 sec)
```

After the fix:

```
[A] +--------------+
| who          |
+--------------+
| batch_user@% |
+--------------+
1 row in set (0.00 sec)
[B] +--------------+
| who          |
+--------------+
| batch_user@% |
+--------------+
1 row in set (0.00 sec)
[D] +------------+
| who        |
+------------+
| app_user@% |
+------------+
1 row in set (0.00 sec)
```

## 4. Sessions waiting for a row lock fill the slots
<a id="4-row-lock-waiters-fill-the-slots"></a>

Session A updated item 1 and did not commit. B and C update the same row, so they wait, and each waiting session keeps its connection. With A, B, C and the administrator session E connected, the limit of 4 is reached and D is refused.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1040 · Sessions waiting for a row lock fill the slots
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER app_user IDENTIFIED BY 'App#2026';
CREATE DATABASE shop;
GRANT ALL ON shop.* TO app_user;
CREATE TABLE shop.stock (item_id INT PRIMARY KEY, qty INT, memo VARCHAR(100));
INSERT INTO shop.stock VALUES (1, 100, NULL);
SET GLOBAL max_connections = 4;

-- [2] Reproduce · expect ERROR 1040 · 5 sessions open at the same time (A, B, C, E, D), run in this order
-- Session A · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026' shop
START TRANSACTION;
UPDATE stock SET qty = qty - 1 WHERE item_id = 1;
-- Session B · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026' shop
SELECT CURRENT_USER() AS who;
-- Session C · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026' shop
SELECT CURRENT_USER() AS who;
-- Session B · run as app_user · waits (lock / still running)
UPDATE stock SET qty = qty - 1 WHERE item_id = 1;
-- Session C · run as app_user · waits (lock / still running)
UPDATE stock SET qty = qty - 1 WHERE item_id = 1;
-- Session E · Check · run as root
SELECT user, command, time, state, info
FROM performance_schema.processlist
WHERE user NOT IN ('root', 'event_scheduler', 'system user')
ORDER BY id;
SELECT waiting_pid, blocking_pid, blocking_query, sql_kill_blocking_connection
FROM sys.innodb_lock_waits;
-- Session D · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session A · run as app_user
ROLLBACK;

-- [3] After the fix · expect no error · 5 sessions open at the same time (A, B, C, E, D), run in this order
-- Session A · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026' shop
START TRANSACTION;
UPDATE stock SET qty = qty - 1 WHERE item_id = 1;
-- Session B · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026' shop
SELECT CURRENT_USER() AS who;
-- Session C · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026' shop
SELECT CURRENT_USER() AS who;
-- Session B · run as app_user · waits (lock / still running)
UPDATE stock SET qty = qty - 1 WHERE item_id = 1;
-- Session C · run as app_user · waits (lock / still running)
UPDATE stock SET qty = qty - 1 WHERE item_id = 1;
-- Session E · Fix · run as root
SELECT DISTINCT blocking_pid INTO @pid
FROM sys.innodb_lock_waits
WHERE blocking_query IS NULL;
KILL @pid;
-- Session D · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.01 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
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
[E] +----------+---------+------+----------+--------------------------------------------------+
| user     | command | time | state    | info                                             |
+----------+---------+------+----------+--------------------------------------------------+
| app_user | Sleep   |    5 |          | NULL                                             |
| app_user | Query   |    3 | updating | UPDATE stock SET qty = qty - 1 WHERE item_id = 1 |
| app_user | Query   |    1 | updating | UPDATE stock SET qty = qty - 1 WHERE item_id = 1 |
+----------+---------+------+----------+--------------------------------------------------+
3 rows in set (0.00 sec)

+-------------+--------------+--------------------------------------------------+------------------------------+
| waiting_pid | blocking_pid | blocking_query                                   | sql_kill_blocking_connection |
+-------------+--------------+--------------------------------------------------+------------------------------+
|         717 |          716 | NULL                                             | KILL 716                     |
|         718 |          716 | NULL                                             | KILL 716                     |
|         718 |          717 | UPDATE stock SET qty = qty - 1 WHERE item_id = 1 | KILL 717                     |
+-------------+--------------+--------------------------------------------------+------------------------------+
3 rows in set (0.00 sec)
[D] ERROR 1040 (08004): Too many connections
[A] Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 1 row affected (3.52 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[C] Query OK, 1 row affected (2.22 sec)
Rows matched: 1  Changed: 1  Warnings: 0
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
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
[E] Query OK, 1 row affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 1 row affected (2.71 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[C] Query OK, 1 row affected (1.42 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[D] +------------+
| who        |
+------------+
| app_user@% |
+------------+
1 row in set (0.00 sec)
```

## 5. ALTER TABLE is waiting, and every later query queues behind it
<a id="5-alter-table-waits-and-selects-queue"></a>

Session A only ran a SELECT, but inside a transaction it left open. The ALTER TABLE in B has to wait for A, and the plain SELECT in C has to wait behind the ALTER. Both show Waiting for table metadata lock. On a busy table every new query joins this queue and keeps its connection, until logins fail.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1040 · ALTER TABLE is waiting, and every later query queues behind it
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER app_user IDENTIFIED BY 'App#2026';
CREATE DATABASE shop;
GRANT ALL ON shop.* TO app_user;
CREATE TABLE shop.stock (item_id INT PRIMARY KEY, qty INT, memo VARCHAR(100));
INSERT INTO shop.stock VALUES (1, 100, NULL);
SET GLOBAL max_connections = 4;

-- [2] Reproduce · expect ERROR 1040 · 5 sessions open at the same time (A, B, C, E, D), run in this order
-- Session A · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026' shop
START TRANSACTION;
SELECT qty FROM stock WHERE item_id = 1;
-- Session B · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026' shop
SELECT CURRENT_USER() AS who;
-- Session C · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026' shop
SELECT CURRENT_USER() AS who;
-- Session B · run as app_user · waits (lock / still running)
ALTER TABLE stock MODIFY memo VARCHAR(200), ALGORITHM = COPY;
-- Session C · run as app_user · waits (lock / still running)
SELECT qty FROM stock WHERE item_id = 1;
-- Session E · Check · run as root
SELECT user, command, time, state, info
FROM performance_schema.processlist
WHERE user NOT IN ('root', 'event_scheduler', 'system user')
ORDER BY id;
SELECT DISTINCT waiting_query, blocking_pid, sql_kill_blocking_connection
FROM sys.schema_table_lock_waits
WHERE blocking_lock_type = 'SHARED_READ';
-- Session D · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session A · run as app_user
COMMIT;

-- [3] After the fix · expect no error · 5 sessions open at the same time (A, B, C, E, D), run in this order
-- Session A · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026' shop
START TRANSACTION;
SELECT qty FROM stock WHERE item_id = 1;
-- Session B · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026' shop
SELECT CURRENT_USER() AS who;
-- Session C · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026' shop
SELECT CURRENT_USER() AS who;
-- Session B · run as app_user · waits (lock / still running)
ALTER TABLE stock MODIFY memo VARCHAR(200), ALGORITHM = COPY;
-- Session C · run as app_user · waits (lock / still running)
SELECT qty FROM stock WHERE item_id = 1;
-- Session E · Fix · run as root
SELECT DISTINCT blocking_pid INTO @pid
FROM sys.schema_table_lock_waits
WHERE blocking_lock_type = 'SHARED_READ';
KILL @pid;
-- Session D · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

+------+
| qty  |
+------+
|  100 |
+------+
1 row in set (0.00 sec)
[B] +------------+
| who        |
+------------+
| app_user@% |
+------------+
1 row in set (0.01 sec)
[C] +------------+
| who        |
+------------+
| app_user@% |
+------------+
1 row in set (0.00 sec)
[E] +----------+---------+------+---------------------------------+--------------------------------------------------------------+
| user     | command | time | state                           | info                                                         |
+----------+---------+------+---------------------------------+--------------------------------------------------------------+
| app_user | Sleep   |    5 |                                 | NULL                                                         |
| app_user | Query   |    3 | Waiting for table metadata lock | ALTER TABLE stock MODIFY memo VARCHAR(200), ALGORITHM = COPY |
| app_user | Query   |    1 | Waiting for table metadata lock | SELECT qty FROM stock WHERE item_id = 1                      |
+----------+---------+------+---------------------------------+--------------------------------------------------------------+
3 rows in set (0.00 sec)

+--------------------------------------------------------------+--------------+------------------------------+
| waiting_query                                                | blocking_pid | sql_kill_blocking_connection |
+--------------------------------------------------------------+--------------+------------------------------+
| ALTER TABLE stock MODIFY memo VARCHAR(200), ALGORITHM = COPY |          751 | KILL 751                     |
| SELECT qty FROM stock WHERE item_id = 1                      |          751 | KILL 751                     |
+--------------------------------------------------------------+--------------+------------------------------+
2 rows in set (0.01 sec)
[D] ERROR 1040 (08004): Too many connections
[A] Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 1 row affected (3.54 sec)
Records: 1  Duplicates: 0  Warnings: 0
[C] +------+
| qty  |
+------+
|  100 |
+------+
1 row in set (2.24 sec)
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

+------+
| qty  |
+------+
|  100 |
+------+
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
[E] Query OK, 1 row affected (0.01 sec)

Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 1 row affected (2.73 sec)
Records: 1  Duplicates: 0  Warnings: 0
[C] +------+
| qty  |
+------+
|  100 |
+------+
1 row in set (1.43 sec)
[D] +------------+
| who        |
+------------+
| app_user@% |
+------------+
1 row in set (0.00 sec)
```

## 6. The administrator is refused too, because the application account has admin rights
<a id="6-app-account-takes-the-admin-slot"></a>

MySQL accepts one connection above max_connections, but only for an account with CONNECTION_ADMIN or SUPER. Here app_user had been given GRANT ALL ON *.*, so its third connection took that extra slot. When dba_user tried to log in to look into the problem, it got ERROR 1040 as well.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1040 · The administrator is refused too, because the application account has admin rights
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER app_user IDENTIFIED BY 'App#2026';
GRANT ALL ON *.* TO app_user;
CREATE USER dba_user IDENTIFIED BY 'Dba#2026';
GRANT ALL ON *.* TO dba_user;
SET GLOBAL max_connections = 2;

-- [2] Reproduce · expect ERROR 1040 · 4 sessions open at the same time (A, B, C, D), run in this order
-- Session A · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session B · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session C · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session D · run as dba_user
-- $ mysql -h 127.0.0.1 -u dba_user -p'Dba#2026'
SELECT CURRENT_USER() AS who;

-- [3] Check the cause · run as root
SELECT grantee, privilege_type
FROM information_schema.user_privileges
WHERE privilege_type IN ('SUPER', 'CONNECTION_ADMIN')
  AND grantee LIKE '%\_user%'
ORDER BY grantee, privilege_type;

-- [4] Fix · run as root
REVOKE SUPER, CONNECTION_ADMIN ON *.* FROM app_user;

-- [5] After the fix · expect no error · 3 sessions open at the same time (A, B, D), run in this order
-- Session A · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session B · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
-- Session D · run as dba_user
-- $ mysql -h 127.0.0.1 -u dba_user -p'Dba#2026'
SELECT CURRENT_USER() AS who;
SELECT user, COUNT(*) AS connections
FROM performance_schema.processlist
WHERE user NOT IN ('event_scheduler', 'system user')
GROUP BY user;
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
[C] +------------+
| who        |
+------------+
| app_user@% |
+------------+
1 row in set (0.00 sec)
[D] ERROR 1040 (HY000): Too many connections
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
[D] +------------+
| who        |
+------------+
| dba_user@% |
+------------+
1 row in set (0.00 sec)

+----------+-------------+
| user     | connections |
+----------+-------------+
| app_user |           2 |
| dba_user |           1 |
+----------+-------------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1040](https://errorfixlab.96ssg.com/en/mysql-1040/). Outputs are copied from the verification run, not written by hand.
