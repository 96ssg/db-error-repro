# MySQL ERROR 3118 (HY000): Access denied for user 'app_user'@'127.0.0.1'. Account is locked.

The password was right, but the account is marked as locked, so MySQL refuses the login.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2027-01-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-3118/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-3118/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-3118/)

## Causes

1. [An admin locked the account](#1-account-locked)
2. [You logged in with the name of a role](#2-login-with-role-name)
3. ['app_user'@'%' is open, but a second entry for this host is locked](#3-another-host-entry-is-locked)
4. [The password was reset, but the lock stayed](#4-new-password-does-not-unlock)
5. [You unlocked 'app_user'@'localhost', which does not exist](#5-unlocked-the-wrong-host)
6. [ACCOUNT LOCK came along from the old server](#6-account-lock-copied-from-the-old-server)
7. [CREATE USER IF NOT EXISTS ... ACCOUNT UNLOCK did nothing](#7-create-if-not-exists-does-not-unlock)
8. [account_locked says N, but the login still fails](#8-mysql-user-updated-without-flush)
9. [The lock was rolled back, or so it seemed](#9-rollback-does-not-undo-the-lock)
10. [One statement locked more accounts than intended](#10-one-statement-locked-the-whole-list)
11. [The account was renamed while locked](#11-renamed-account-stays-locked)
12. [A batch job was using a leaver's account](#12-batch-used-a-leavers-account)
13. [Some connections work and others get 3118](#13-old-connections-work-new-ones-fail)

## 1. An admin locked the account
<a id="1-account-locked"></a>

Someone ran ACCOUNT LOCK on app_user. The password still matches, but the login is refused.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3118 · An admin locked the account
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';
ALTER USER 'app_user'@'%' ACCOUNT LOCK;

-- [2] Reproduce · run as app_user · expect ERROR 3118
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();

-- [3] Check the cause · run as root
SELECT user, host, account_locked FROM mysql.user WHERE user = 'app_user';

-- [4] Fix · run as root
ALTER USER 'app_user'@'%' ACCOUNT UNLOCK;
SELECT user, host, account_locked FROM mysql.user WHERE user = 'app_user';

-- [5] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 3118 (HY000): Access denied for user 'app_user'@'127.0.0.1'. Account is locked.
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

## 2. You logged in with the name of a role
<a id="2-login-with-role-name"></a>

report_role was made with CREATE ROLE. MySQL stores a role as a locked account without a password, so nobody can log in with it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3118 · You logged in with the name of a role
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 100);
CREATE ROLE report_role;
GRANT SELECT ON shop.* TO report_role;

-- [2] Reproduce · run as report_role · expect ERROR 3118
-- $ mysql -h 127.0.0.1 -u report_role shop
SELECT * FROM orders;

-- [3] Check the cause · run as root
SELECT user, host, account_locked, authentication_string = '' AS no_password
  FROM mysql.user WHERE user = 'report_role';

-- [4] Fix · run as root
CREATE USER 'report_user'@'%' IDENTIFIED BY 'Report_Pw_2026';
GRANT report_role TO 'report_user'@'%';
SET DEFAULT ROLE report_role TO 'report_user'@'%';

-- [5] After the fix · run as report_user · expect no error
-- $ mysql -h 127.0.0.1 -u report_user -p'Report_Pw_2026' shop
SELECT CURRENT_ROLE();
SELECT * FROM orders;
```

Actual error output:

```
ERROR 3118 (HY000): Access denied for user 'report_role'@'127.0.0.1'. Account is locked.
```

After the fix:

```
+-------------------+
| CURRENT_ROLE()    |
+-------------------+
| `report_role`@`%` |
+-------------------+
1 row in set (0.00 sec)

+----+--------+
| id | amount |
+----+--------+
|  1 |    100 |
+----+--------+
1 row in set (0.00 sec)
```

## 3. 'app_user'@'%' is open, but a second entry for this host is locked
<a id="3-another-host-entry-is-locked"></a>

There are two entries named app_user. From 127.0.0.1 MySQL picks the more exact one, and that one is locked.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3118 · 'app_user'@'%' is open, but a second entry for this host is locked
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';
CREATE USER 'app_user'@'127.0.0.1' IDENTIFIED BY 'App_Pw_2026' ACCOUNT LOCK;
GRANT ALL ON shop.* TO 'app_user'@'127.0.0.1';

-- [2] Reproduce · run as app_user · expect ERROR 3118
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();

-- [3] Check the cause · run as root
SELECT user, host, account_locked FROM mysql.user WHERE user = 'app_user';

-- [4] Fix · run as root
ALTER USER 'app_user'@'127.0.0.1' ACCOUNT UNLOCK;
SELECT user, host, account_locked FROM mysql.user WHERE user = 'app_user';

-- [5] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 3118 (HY000): Access denied for user 'app_user'@'127.0.0.1'. Account is locked.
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

## 4. The password was reset, but the lock stayed
<a id="4-new-password-does-not-unlock"></a>

A new password was set to get the user back in. That does not touch the lock, so the new password gets 3118 too.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3118 · The password was reset, but the lock stayed
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';
ALTER USER 'app_user'@'%' ACCOUNT LOCK;
ALTER USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2027';

-- [2] Reproduce · run as app_user · expect ERROR 3118
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2027' shop
SELECT CURRENT_USER();

-- [3] Check the cause · run as root
SELECT user, host, account_locked, password_last_changed > NOW() - INTERVAL 1 HOUR AS just_changed
  FROM mysql.user WHERE user = 'app_user';

-- [4] Fix · run as root
ALTER USER 'app_user'@'%' ACCOUNT UNLOCK;

-- [5] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2027' shop
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 3118 (HY000): Access denied for user 'app_user'@'127.0.0.1'. Account is locked.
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

## 5. You unlocked 'app_user'@'localhost', which does not exist
<a id="5-unlocked-the-wrong-host"></a>

The error shows 'app_user'@'127.0.0.1', so it is tempting to type localhost. The ALTER USER failed with ERROR 1396 and the lock stayed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3118 · You unlocked 'app_user'@'localhost', which does not exist
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';
ALTER USER 'app_user'@'%' ACCOUNT LOCK;

-- [2] Reproduce · run as root · expect ERROR 3118
ALTER USER 'app_user'@'localhost' ACCOUNT UNLOCK;
\! MYSQL_PWD=App_Pw_2026 mysql -h 127.0.0.1 -u app_user -t shop -e 'SELECT CURRENT_USER()'

-- [3] Check the cause · run as root
SELECT user, host, account_locked FROM mysql.user WHERE user = 'app_user';

-- [4] Fix: run the corrected statement · run as root · expect no error
ALTER USER 'app_user'@'%' ACCOUNT UNLOCK;
\! MYSQL_PWD=App_Pw_2026 mysql -h 127.0.0.1 -u app_user -t shop -e 'SELECT CURRENT_USER()'
```

Actual error output:

```
ERROR 1396 (HY000): Operation ALTER USER failed for 'app_user'@'localhost'
ERROR 3118 (HY000): Access denied for user 'app_user'@'127.0.0.1'. Account is locked.
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+----------------+
| CURRENT_USER() |
+----------------+
| app_user@%     |
+----------------+
```

## 6. ACCOUNT LOCK came along from the old server
<a id="6-account-lock-copied-from-the-old-server"></a>

The statement was pasted from SHOW CREATE USER. That output includes ACCOUNT LOCK near the end when the account is locked on the old server.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3118 · ACCOUNT LOCK came along from the old server
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
-- pasted from SHOW CREATE USER on the old server
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026'
  REQUIRE NONE PASSWORD EXPIRE DEFAULT ACCOUNT LOCK;
GRANT ALL ON shop.* TO 'app_user'@'%';

-- [2] Reproduce · run as app_user · expect ERROR 3118
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();

-- [3] Check the cause · run as root
SELECT user, host, account_locked FROM mysql.user
 WHERE account_locked = 'Y' AND user NOT LIKE 'mysql.%';

-- [4] Fix · run as root
ALTER USER 'app_user'@'%' ACCOUNT UNLOCK;

-- [5] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 3118 (HY000): Access denied for user 'app_user'@'127.0.0.1'. Account is locked.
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

## 7. CREATE USER IF NOT EXISTS ... ACCOUNT UNLOCK did nothing
<a id="7-create-if-not-exists-does-not-unlock"></a>

The setup script says ACCOUNT UNLOCK and ends without an error. But the account already exists, so the whole statement is skipped. The only trace is note 3163 in SHOW WARNINGS.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3118 · CREATE USER IF NOT EXISTS ... ACCOUNT UNLOCK did nothing
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';
ALTER USER 'app_user'@'%' ACCOUNT LOCK;

-- [2] Setup · run as root
CREATE USER IF NOT EXISTS 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026' ACCOUNT UNLOCK;
SHOW WARNINGS;

-- [3] Reproduce · run as app_user · expect ERROR 3118
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();

-- [4] Check the cause · run as root
SELECT user, host, account_locked FROM mysql.user WHERE user = 'app_user';

-- [5] Fix · run as root
ALTER USER 'app_user'@'%' ACCOUNT UNLOCK;
SELECT user, host, account_locked FROM mysql.user WHERE user = 'app_user';

-- [6] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 3118 (HY000): Access denied for user 'app_user'@'127.0.0.1'. Account is locked.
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

## 8. account_locked says N, but the login still fails
<a id="8-mysql-user-updated-without-flush"></a>

Someone updated the mysql.user table directly. The server keeps its own copy of the accounts in memory and did not see the change.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3118 · account_locked says N, but the login still fails
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';
ALTER USER 'app_user'@'%' ACCOUNT LOCK;
UPDATE mysql.user SET account_locked = 'N' WHERE user = 'app_user';

-- [2] Reproduce · run as app_user · expect ERROR 3118
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();

-- [3] Check the cause · run as root
SELECT user, host, account_locked FROM mysql.user WHERE user = 'app_user';

-- [4] Fix · run as root
ALTER USER 'app_user'@'%' ACCOUNT UNLOCK;

-- [5] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 3118 (HY000): Access denied for user 'app_user'@'127.0.0.1'. Account is locked.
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

## 9. The lock was rolled back, or so it seemed
<a id="9-rollback-does-not-undo-the-lock"></a>

ACCOUNT LOCK was run inside a transaction and then ROLLBACK. ALTER USER commits on its own, so there was nothing left to undo.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3118 · The lock was rolled back, or so it seemed
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';
START TRANSACTION;
ALTER USER 'app_user'@'%' ACCOUNT LOCK;
ROLLBACK;

-- [2] Reproduce · run as app_user · expect ERROR 3118
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();

-- [3] Check the cause · run as root
SELECT user, host, account_locked FROM mysql.user WHERE user = 'app_user';

-- [4] Fix · run as root
ALTER USER 'app_user'@'%' ACCOUNT UNLOCK;
SELECT user, host, account_locked FROM mysql.user WHERE user = 'app_user';

-- [5] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 3118 (HY000): Access denied for user 'app_user'@'127.0.0.1'. Account is locked.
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

## 10. One statement locked more accounts than intended
<a id="10-one-statement-locked-the-whole-list"></a>

ALTER USER 'old_staff'@'%', 'app_user'@'%' ACCOUNT LOCK was meant for the first account only. The lock applies to every name in the list.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3118 · One statement locked more accounts than intended
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';
CREATE USER 'old_staff'@'%' IDENTIFIED BY 'Old_Pw_2026';
ALTER USER 'old_staff'@'%', 'app_user'@'%' ACCOUNT LOCK;

-- [2] Reproduce · run as app_user · expect ERROR 3118
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();

-- [3] Check the cause · run as root
SELECT user, host, account_locked FROM mysql.user WHERE user IN ('old_staff', 'app_user');

-- [4] Fix · run as root
ALTER USER 'app_user'@'%' ACCOUNT UNLOCK;
SELECT user, host, account_locked FROM mysql.user WHERE user IN ('old_staff', 'app_user');

-- [5] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 3118 (HY000): Access denied for user 'app_user'@'127.0.0.1'. Account is locked.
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

## 11. The account was renamed while locked
<a id="11-renamed-account-stays-locked"></a>

kim was locked, then renamed to app_user to be used again. RENAME USER keeps the lock.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3118 · The account was renamed while locked
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'kim'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'kim'@'%';
ALTER USER 'kim'@'%' ACCOUNT LOCK;
RENAME USER 'kim'@'%' TO 'app_user'@'%';

-- [2] Reproduce · run as app_user · expect ERROR 3118
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();

-- [3] Check the cause · run as root
SELECT user, host, account_locked FROM mysql.user WHERE user IN ('kim', 'app_user');

-- [4] Fix · run as root
ALTER USER 'app_user'@'%' ACCOUNT UNLOCK;

-- [5] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 3118 (HY000): Access denied for user 'app_user'@'127.0.0.1'. Account is locked.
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

## 12. A batch job was using a leaver's account
<a id="12-batch-used-a-leavers-account"></a>

kim left and the account was locked, as it should be. That night the batch failed, because it logged in as kim.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3118 · A batch job was using a leaver's account
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 100), (2, 250);
CREATE USER 'kim'@'%' IDENTIFIED BY 'Kim_Pw_2026';
GRANT ALL ON shop.* TO 'kim'@'%';
ALTER USER 'kim'@'%' ACCOUNT LOCK;

-- [2] Reproduce · run as kim · expect ERROR 3118
-- $ mysql -h 127.0.0.1 -u kim -p'Kim_Pw_2026' shop
SELECT SUM(amount) FROM orders;

-- [3] Check the cause · run as root
SELECT user, host, account_locked FROM mysql.user WHERE user = 'kim';
SHOW GRANTS FOR 'kim'@'%';

-- [4] Fix · run as root
CREATE USER 'night_batch'@'%' IDENTIFIED BY 'Batch_Pw_2026';
GRANT SELECT ON shop.* TO 'night_batch'@'%';

-- [5] After the fix · run as night_batch · expect no error
-- $ mysql -h 127.0.0.1 -u night_batch -p'Batch_Pw_2026' shop
SELECT SUM(amount) FROM orders;
```

Actual error output:

```
ERROR 3118 (HY000): Access denied for user 'kim'@'127.0.0.1'. Account is locked.
```

After the fix:

```
+-------------+
| SUM(amount) |
+-------------+
|         350 |
+-------------+
1 row in set (0.00 sec)
```

## 13. Some connections work and others get 3118
<a id="13-old-connections-work-new-ones-fail"></a>

Session A connected while the account was open. After the lock, A can still run queries, but the new session C is refused. With a connection pool this looks like a random failure.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3118 · Some connections work and others get 3118
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';
ALTER USER 'app_user'@'%' ACCOUNT LOCK;

-- [2] Reproduce · expect ERROR 3118 · 3 sessions open at the same time (B, A, C), run in this order
-- Session B · run as root
ALTER USER 'app_user'@'%' ACCOUNT UNLOCK;
-- Session A · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CONNECTION_ID() > 0 AS connected, CURRENT_USER();
-- Session B · run as root
ALTER USER 'app_user'@'%' ACCOUNT LOCK;
-- Session A · run as app_user
SELECT CONNECTION_ID() > 0 AS connected, CURRENT_USER();
-- Session C · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CONNECTION_ID() > 0 AS connected, CURRENT_USER();

-- [3] Check the cause · run as root
SELECT user, host, account_locked FROM mysql.user WHERE user = 'app_user';

-- [4] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · Fix · run as root
ALTER USER 'app_user'@'%' ACCOUNT UNLOCK;
-- Session B · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CONNECTION_ID() > 0 AS connected, CURRENT_USER();
```

Actual error output:

```
[B] Query OK, 0 rows affected (0.00 sec)
[A] +-----------+----------------+
| connected | CURRENT_USER() |
+-----------+----------------+
|         1 | app_user@%     |
+-----------+----------------+
1 row in set (0.00 sec)
[B] Query OK, 0 rows affected (0.01 sec)
[A] +-----------+----------------+
| connected | CURRENT_USER() |
+-----------+----------------+
|         1 | app_user@%     |
+-----------+----------------+
1 row in set (0.00 sec)
[C] ERROR 3118 (HY000): Access denied for user 'app_user'@'127.0.0.1'. Account is locked.
```

After the fix:

```
[A] Query OK, 0 rows affected (0.01 sec)
[B] +-----------+----------------+
| connected | CURRENT_USER() |
+-----------+----------------+
|         1 | app_user@%     |
+-----------+----------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 3118](https://errorfixlab.96ssg.com/en/mysql-3118/). Outputs are copied from the verification run, not written by hand.
