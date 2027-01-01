# MySQL ERROR 1227 (42000): Access denied; you need (at least one of) the SUPER or SET_ANY_DEFINER privilege(s) for this operation

The statement needs a server-wide privilege, and the account you are connected as does not have it.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2027-01-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1227/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1227/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1227/)

## Causes

1. [A view names another account as DEFINER](#1-dump-view-definer)
2. [A dump import stops halfway](#2-import-stops-halfway)
3. [A procedure names another account as DEFINER](#3-dump-procedure-definer)
4. [The dump has SQL_LOG_BIN and GTID_PURGED lines](#4-dump-sets-sql-log-bin)
5. [Right name, wrong host in the DEFINER](#5-own-name-other-host)
6. [SET_ANY_DEFINER is granted, but the DEFINER is root](#6-root-as-definer)
7. [The DEFINER account does not exist yet](#7-definer-account-not-created-yet)
8. [ALTER VIEW on a view another account created](#8-alter-view-of-another-owner)
9. [Dropping a procedure that root created](#9-drop-a-procedure-made-by-root)
10. [SET GLOBAL from an ordinary account](#10-set-global-variable)
11. [Turning on log_bin_trust_function_creators after error 1419](#11-following-the-1419-hint)
12. [The role is granted but not active](#12-role-granted-but-not-active)
13. [The privilege went to the localhost account](#13-granted-to-the-localhost-account)
14. [mysqldump: PROCESS privilege ... when trying to dump tablespaces](#14-mysqldump-tablespaces)
15. [mysqldump: Couldn't execute 'FLUSH TABLES' (1227)](#15-mysqldump-source-data)
16. [The account has SUPER, but BACKUP_ADMIN is required](#16-lock-instance-with-super)
17. [A monitoring account reads innodb_trx](#17-innodb-trx-without-process)
18. [SHOW REPLICA STATUS or SHOW BINARY LOG STATUS](#18-replica-status-for-monitoring)
19. [FLUSH PRIVILEGES at the end of a setup script](#19-flush-privileges-in-a-setup-script)
20. [CREATE USER from the application account](#20-create-user-from-the-app-account)
21. [ALTER USER is refused although you have CREATE USER](#21-password-reset-blocked-by-system-user)
22. [SELECT ... INTO OUTFILE](#22-select-into-outfile)

## 1. A view names another account as DEFINER
<a id="1-dump-view-definer"></a>

lab_a ran a CREATE VIEW with admin as the DEFINER. Creating a view in someone else's name needs SET_ANY_DEFINER. ALL on your own database does not include it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1227 · A view names another account as DEFINER
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT);
INSERT INTO orders VALUES (1, 1000), (2, 2500);

-- [2] Reproduce · run as lab_a · expect ERROR 1227
CREATE ALGORITHM=UNDEFINED DEFINER=`admin`@`%` SQL SECURITY DEFINER VIEW v_order_total AS
SELECT SUM(amount) AS total FROM orders;

-- [3] Check the cause · run as lab_a
SELECT CURRENT_USER();

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE ALGORITHM=UNDEFINED SQL SECURITY DEFINER VIEW v_order_total AS
SELECT SUM(amount) AS total FROM orders;
SELECT TABLE_NAME, DEFINER FROM information_schema.VIEWS WHERE TABLE_SCHEMA = DATABASE();
SELECT * FROM v_order_total;
```

Actual error output:

```
ERROR 1227 (42000): Access denied; you need (at least one of) the SUPER or SET_ANY_DEFINER privilege(s) for this operation
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+---------------+---------+
| TABLE_NAME    | DEFINER |
+---------------+---------+
| v_order_total | lab_a@% |
+---------------+---------+
1 row in set (0.00 sec)

+-------+
| total |
+-------+
|  3500 |
+-------+
1 row in set (0.00 sec)
```

## 2. A dump import stops halfway
<a id="2-import-stops-halfway"></a>

The mysql client ends the import at the first error. The tables above that point exist. The procedure that failed and everything after it are missing.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1227 · A dump import stops halfway
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER 'shop_admin'@'%' IDENTIFIED BY 'Admin!2027';
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 1000), (2, 2500);
CREATE DEFINER = 'shop_admin'@'%' VIEW shop.v_order_total AS SELECT SUM(amount) AS total FROM shop.orders;
CREATE DEFINER = 'shop_admin'@'%' PROCEDURE shop.order_count() SELECT COUNT(*) AS cnt FROM orders;
\! mysqldump -u root --routines shop > /tmp/shop_full.sql

-- [2] Reproduce · run as lab_a · expect ERROR 1227
\! mysql -h 127.0.0.1 -u lab_a lab_a < /tmp/shop_full.sql

-- [3] Check the cause · run as lab_a
SHOW FULL TABLES;
SELECT * FROM v_order_total;
SHOW PROCEDURE STATUS WHERE Db = 'lab_a';
\! grep -n -o 'DEFINER=`[^ ]*`' /tmp/shop_full.sql

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
\! sed -E 's/DEFINER=`[^`]+`@`[^`]+`//g' /tmp/shop_full.sql > /tmp/shop_clean.sql
\! mysql -h 127.0.0.1 -u lab_a lab_a < /tmp/shop_clean.sql
SELECT * FROM v_order_total;
CALL order_count();
```

Actual error output:

```
ERROR 1227 (42000): Access denied; you need (at least one of) the SUPER or SET_ANY_DEFINER privilege(s) for this operation
```

After the fix:

```
+-------+
| total |
+-------+
|  3500 |
+-------+
1 row in set (0.00 sec)

+-----+
| cnt |
+-----+
|   2 |
+-----+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 3. A procedure names another account as DEFINER
<a id="3-dump-procedure-definer"></a>

Procedures and functions get the same check as views. lab_a could not create order_count with admin as the DEFINER.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1227 · A procedure names another account as DEFINER
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT);
INSERT INTO orders VALUES (1, 1000), (2, 2500);

-- [2] Reproduce · run as lab_a · expect ERROR 1227
CREATE DEFINER=`admin`@`%` PROCEDURE order_count()
SELECT COUNT(*) AS cnt FROM orders;

-- [3] Check the cause · run as root
SHOW GRANTS FOR 'lab_a'@'%';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE DEFINER=CURRENT_USER PROCEDURE order_count()
SELECT COUNT(*) AS cnt FROM orders;
CALL order_count();
```

Actual error output:

```
ERROR 1227 (42000): Access denied; you need (at least one of) the SUPER or SET_ANY_DEFINER privilege(s) for this operation
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+-----+
| cnt |
+-----+
|   2 |
+-----+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 4. The dump has SQL_LOG_BIN and GTID_PURGED lines
<a id="4-dump-sets-sql-log-bin"></a>

On a server with GTID on, mysqldump puts SET @@SESSION.SQL_LOG_BIN= 0 near the top of the file. It is a session variable, but it still needs a privilege. The line comes before the first table, so the import stops at once.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1227 · The dump has SQL_LOG_BIN and GTID_PURGED lines
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SET GLOBAL enforce_gtid_consistency = ON;
SET GLOBAL gtid_mode = OFF_PERMISSIVE;
SET GLOBAL gtid_mode = ON_PERMISSIVE;
SET GLOBAL gtid_mode = ON;
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 1000), (2, 2500);
\! mysqldump -u root shop > /tmp/shop_gtid.sql 2> /dev/null

-- [2] Reproduce · run as lab_a · expect ERROR 1227
\! mysql -h 127.0.0.1 -u lab_a lab_a < /tmp/shop_gtid.sql

-- [3] Check the cause · run as lab_a
\! grep -n -E 'SQL_LOG_BIN|GTID_PURGED' /tmp/shop_gtid.sql
SHOW TABLES;

-- [4] Fix · run as root
\! mysqldump -u root --set-gtid-purged=OFF shop > /tmp/shop_nogtid.sql
\! grep -c -E 'SQL_LOG_BIN|GTID_PURGED' /tmp/shop_nogtid.sql

-- [5] After the fix · run as lab_a · expect no error
\! mysql -h 127.0.0.1 -u lab_a lab_a < /tmp/shop_nogtid.sql
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1227 (42000): Access denied; you need (at least one of) the SUPER, SYSTEM_VARIABLES_ADMIN or SESSION_VARIABLES_ADMIN privilege(s) for this operation
```

After the fix:

```
+----+--------+
| id | amount |
+----+--------+
|  1 |   1000 |
|  2 |   2500 |
+----+--------+
2 rows in set (0.00 sec)
```

## 5. Right name, wrong host in the DEFINER
<a id="5-own-name-other-host"></a>

The DEFINER was lab_a@localhost. It looks like your own account, but in MySQL the name and the host together make the account, so this is somebody else.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1227 · Right name, wrong host in the DEFINER
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT);
INSERT INTO orders VALUES (1, 1000), (2, 2500);

-- [2] Reproduce · run as lab_a · expect ERROR 1227
CREATE DEFINER=`lab_a`@`localhost` VIEW v_big_orders AS
SELECT id, amount FROM orders WHERE amount >= 2000;

-- [3] Check the cause · run as lab_a
SELECT USER(), CURRENT_USER();

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE DEFINER=`lab_a`@`%` VIEW v_big_orders AS
SELECT id, amount FROM orders WHERE amount >= 2000;
SELECT * FROM v_big_orders;
```

Actual error output:

```
ERROR 1227 (42000): Access denied; you need (at least one of) the SUPER or SET_ANY_DEFINER privilege(s) for this operation
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+----+--------+
| id | amount |
+----+--------+
|  2 |   2500 |
+----+--------+
1 row in set (0.00 sec)
```

## 6. SET_ANY_DEFINER is granted, but the DEFINER is root
<a id="6-root-as-definer"></a>

The deployment account deploy has SET_ANY_DEFINER and still gets 1227. This time the message asks for SYSTEM_USER. To use an account that has SYSTEM_USER as the definer, you need that privilege yourself.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1227 · SET_ANY_DEFINER is granted, but the DEFINER is root
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 1000), (2, 2500);
CREATE USER 'deploy'@'%' IDENTIFIED BY 'Deploy!27';
GRANT ALL ON shop.* TO 'deploy'@'%';
GRANT SET_ANY_DEFINER ON *.* TO 'deploy'@'%';
CREATE USER 'shop_owner'@'%' IDENTIFIED BY 'Owner!27';
GRANT SELECT ON shop.* TO 'shop_owner'@'%';

-- [2] Reproduce · run as deploy · expect ERROR 1227
-- $ mysql -h 127.0.0.1 -u deploy -p'Deploy!27' shop
CREATE DEFINER=`root`@`localhost` VIEW v_order_total AS
SELECT SUM(amount) AS total FROM orders;

-- [3] Check the cause · run as root
SELECT grantee, privilege_type FROM information_schema.user_privileges
WHERE privilege_type IN ('SYSTEM_USER', 'SET_ANY_DEFINER')
  AND (grantee LIKE '''root''%' OR grantee LIKE '''deploy''%' OR grantee LIKE '''shop_owner''%')
ORDER BY grantee, privilege_type;

-- [4] Fix: run the corrected statement · run as deploy · expect no error
-- $ mysql -h 127.0.0.1 -u deploy -p'Deploy!27' shop
CREATE DEFINER=`shop_owner`@`%` VIEW v_order_total AS
SELECT SUM(amount) AS total FROM orders;
SELECT * FROM v_order_total;
```

Actual error output:

```
ERROR 1227 (42000): Access denied; you need (at least one of) the SYSTEM_USER privilege(s) for this operation
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+-------+
| total |
+-------+
|  3500 |
+-------+
1 row in set (0.00 sec)
```

## 7. The DEFINER account does not exist yet
<a id="7-definer-account-not-created-yet"></a>

deploy has SET_ANY_DEFINER, but there is no shop_owner on this server. Naming a missing account needs one more privilege, ALLOW_NONEXISTENT_DEFINER.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1227 · The DEFINER account does not exist yet
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 1000), (2, 2500);
CREATE USER 'deploy'@'%' IDENTIFIED BY 'Deploy!27';
GRANT ALL ON shop.* TO 'deploy'@'%';
GRANT SET_ANY_DEFINER ON *.* TO 'deploy'@'%';

-- [2] Reproduce · run as deploy · expect ERROR 1227
-- $ mysql -h 127.0.0.1 -u deploy -p'Deploy!27' shop
CREATE DEFINER=`shop_owner`@`%` VIEW v_order_total AS
SELECT SUM(amount) AS total FROM orders;

-- [3] Check the cause · run as root
SELECT user, host FROM mysql.user WHERE user IN ('deploy', 'shop_owner');

-- [4] Fix · run as root
CREATE USER 'shop_owner'@'%' ACCOUNT LOCK;
GRANT SELECT ON shop.* TO 'shop_owner'@'%';

-- [5] After the fix · run as deploy · expect no error
-- $ mysql -h 127.0.0.1 -u deploy -p'Deploy!27' shop
CREATE DEFINER=`shop_owner`@`%` VIEW v_order_total AS
SELECT SUM(amount) AS total FROM orders;
SELECT * FROM v_order_total;
```

Actual error output:

```
ERROR 1227 (42000): Access denied; you need (at least one of) the SUPER or ALLOW_NONEXISTENT_DEFINER privilege(s) for this operation
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+-------+
| total |
+-------+
|  3500 |
+-------+
1 row in set (0.00 sec)
```

## 8. ALTER VIEW on a view another account created
<a id="8-alter-view-of-another-owner"></a>

lab_a wanted to add a column to v_order_total. The statement has no DEFINER clause, but the view already belongs to shop_admin, and that is enough to refuse it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1227 · ALTER VIEW on a view another account created
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER 'shop_admin'@'%' IDENTIFIED BY 'Admin!2027';
GRANT SELECT ON lab_a.* TO 'shop_admin'@'%';
CREATE TABLE lab_a.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO lab_a.orders VALUES (1, 1000), (2, 2500);
CREATE DEFINER = 'shop_admin'@'%' VIEW lab_a.v_order_total AS SELECT SUM(amount) AS total FROM lab_a.orders;

-- [2] Reproduce · run as lab_a · expect ERROR 1227
ALTER VIEW v_order_total AS
SELECT COUNT(*) AS cnt, SUM(amount) AS total FROM orders;

-- [3] Check the cause · run as lab_a
SELECT table_name, definer, security_type FROM information_schema.views WHERE table_schema = DATABASE();

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE OR REPLACE VIEW v_order_total AS
SELECT COUNT(*) AS cnt, SUM(amount) AS total FROM orders;
SELECT * FROM v_order_total;
SELECT table_name, definer FROM information_schema.views WHERE table_schema = DATABASE();
```

Actual error output:

```
ERROR 1227 (42000): Access denied; you need (at least one of) the SUPER or SET_ANY_DEFINER privilege(s) for this operation
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+-----+-------+
| cnt | total |
+-----+-------+
|   2 |  3500 |
+-----+-------+
1 row in set (0.01 sec)

+---------------+---------+
| TABLE_NAME    | DEFINER |
+---------------+---------+
| v_order_total | lab_a@% |
+---------------+---------+
1 row in set (0.00 sec)
```

## 9. Dropping a procedure that root created
<a id="9-drop-a-procedure-made-by-root"></a>

A deployment script failed on its first line, DROP PROCEDURE IF EXISTS. order_count is in the lab_a database, but root created it. An ordinary account cannot drop a routine whose definer has SYSTEM_USER.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1227 · Dropping a procedure that root created
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE TABLE lab_a.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO lab_a.orders VALUES (1, 1000), (2, 2500);
CREATE PROCEDURE lab_a.order_count() SELECT COUNT(*) AS cnt FROM orders;

-- [2] Reproduce · run as lab_a · expect ERROR 1227
DROP PROCEDURE IF EXISTS order_count;

-- [3] Check the cause · run as root
SELECT routine_name, definer FROM information_schema.routines WHERE routine_schema = 'lab_a';

-- [4] Fix · run as root
DROP PROCEDURE lab_a.order_count;

-- [5] After the fix · run as lab_a · expect no error
DROP PROCEDURE IF EXISTS order_count;
CREATE PROCEDURE order_count() SELECT COUNT(*) AS cnt, SUM(amount) AS total FROM orders;
CALL order_count();
```

Actual error output:

```
ERROR 1227 (42000): Access denied; you need (at least one of) the SYSTEM_USER privilege(s) for this operation
```

After the fix:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

Query OK, 0 rows affected (0.01 sec)

+-----+-------+
| cnt | total |
+-----+-------+
|   2 |  3500 |
+-----+-------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 10. SET GLOBAL from an ordinary account
<a id="10-set-global-variable"></a>

SET GLOBAL sql_mode affects every connection, so it needs SYSTEM_VARIABLES_ADMIN. SET PERSIST is refused the same way.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1227 · SET GLOBAL from an ordinary account
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1227
SET GLOBAL sql_mode = CONCAT(@@sql_mode, ',NO_UNSIGNED_SUBTRACTION');

-- [2] Check the cause · run as lab_a
SHOW GRANTS;

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
SET SESSION sql_mode = CONCAT(@@sql_mode, ',NO_UNSIGNED_SUBTRACTION');
SELECT @@SESSION.sql_mode LIKE '%NO_UNSIGNED_SUBTRACTION%' AS session_changed,
       @@GLOBAL.sql_mode LIKE '%NO_UNSIGNED_SUBTRACTION%' AS global_changed;
```

Actual error output:

```
ERROR 1227 (42000): Access denied; you need (at least one of) the SUPER or SYSTEM_VARIABLES_ADMIN privilege(s) for this operation
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+-----------------+----------------+
| session_changed | global_changed |
+-----------------+----------------+
|               1 |              0 |
+-----------------+----------------+
1 row in set (0.00 sec)
```

## 11. Turning on log_bin_trust_function_creators after error 1419
<a id="11-following-the-1419-hint"></a>

Creating a trigger gave 1419, and its text suggests this variable. But it is a global variable, so the same account gets 1227 when it tries.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1227 · Turning on log_bin_trust_function_creators after error 1419
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT, created_at DATETIME);

-- [2] Reproduce · run as lab_a · expect ERROR 1227
CREATE TRIGGER orders_bi BEFORE INSERT ON orders
FOR EACH ROW SET NEW.created_at = '2027-01-02 09:00:00';
SET GLOBAL log_bin_trust_function_creators = 1;

-- [3] Check the cause · run as lab_a
SELECT @@GLOBAL.log_bin AS log_bin, @@GLOBAL.log_bin_trust_function_creators AS trust_creators;

-- [4] Fix · run as root
SET GLOBAL log_bin_trust_function_creators = 1;

-- [5] After the fix · run as lab_a · expect no error
CREATE TRIGGER orders_bi BEFORE INSERT ON orders
FOR EACH ROW SET NEW.created_at = '2027-01-02 09:00:00';
INSERT INTO orders (id, amount) VALUES (1, 1000);
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1419 (HY000): You do not have the SUPER privilege and binary logging is enabled (you *might* want to use the less safe log_bin_trust_function_creators variable)
ERROR 1227 (42000): Access denied; you need (at least one of) the SUPER or SYSTEM_VARIABLES_ADMIN privilege(s) for this operation
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

+----+--------+---------------------+
| id | amount | created_at          |
+----+--------+---------------------+
|  1 |   1000 | 2027-01-02 09:00:00 |
+----+--------+---------------------+
1 row in set (0.00 sec)
```

## 12. The role is granted but not active
<a id="12-role-granted-but-not-active"></a>

ops was given the role ops_admin, which has SYSTEM_VARIABLES_ADMIN, and still gets 1227. In MySQL a granted role is not switched on at login by default.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1227 · The role is granted but not active
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE ROLE ops_admin;
GRANT SYSTEM_VARIABLES_ADMIN ON *.* TO ops_admin;
CREATE USER 'ops'@'%' IDENTIFIED BY 'Ops!2027';
GRANT ops_admin TO 'ops'@'%';

-- [2] Reproduce · run as ops · expect ERROR 1227
-- $ mysql -h 127.0.0.1 -u ops -p'Ops!2027'
SET GLOBAL slow_query_log = ON;

-- [3] Check the cause · run as ops
-- $ mysql -h 127.0.0.1 -u ops -p'Ops!2027'
SELECT CURRENT_ROLE();
SHOW GRANTS;

-- [4] Fix · run as root
SET DEFAULT ROLE ALL TO 'ops'@'%';

-- [5] After the fix · run as ops · expect no error
-- $ mysql -h 127.0.0.1 -u ops -p'Ops!2027'
SELECT CURRENT_ROLE();
SET GLOBAL slow_query_log = ON;
```

Actual error output:

```
ERROR 1227 (42000): Access denied; you need (at least one of) the SUPER or SYSTEM_VARIABLES_ADMIN privilege(s) for this operation
```

After the fix:

```
+-----------------+
| CURRENT_ROLE()  |
+-----------------+
| `ops_admin`@`%` |
+-----------------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.01 sec)
```

## 13. The privilege went to the localhost account
<a id="13-granted-to-the-localhost-account"></a>

The privilege was granted to batch@localhost, but the job connects as batch@%. They are two accounts, even with the same name and password.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1227 · The privilege went to the localhost account
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER 'batch'@'localhost' IDENTIFIED BY 'Batch!27';
CREATE USER 'batch'@'%' IDENTIFIED BY 'Batch!27';
GRANT SYSTEM_VARIABLES_ADMIN ON *.* TO 'batch'@'localhost';

-- [2] Reproduce · run as batch · expect ERROR 1227
-- $ mysql -h 127.0.0.1 -u batch -p'Batch!27'
SELECT CURRENT_USER();
SET GLOBAL long_query_time = 2;

-- [3] Check the cause · run as root
SELECT grantee, privilege_type FROM information_schema.user_privileges WHERE grantee LIKE '''batch''%';

-- [4] Fix · run as root
GRANT SYSTEM_VARIABLES_ADMIN ON *.* TO 'batch'@'%';

-- [5] After the fix · run as batch · expect no error
-- $ mysql -h 127.0.0.1 -u batch -p'Batch!27'
SET GLOBAL long_query_time = 2;
SELECT @@GLOBAL.long_query_time;
```

Actual error output:

```
+----------------+
| CURRENT_USER() |
+----------------+
| batch@%        |
+----------------+
1 row in set (0.00 sec)

ERROR 1227 (42000): Access denied; you need (at least one of) the SUPER or SYSTEM_VARIABLES_ADMIN privilege(s) for this operation
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+--------------------------+
| @@GLOBAL.long_query_time |
+--------------------------+
|                 2.000000 |
+--------------------------+
1 row in set (0.00 sec)
```

## 14. mysqldump: PROCESS privilege ... when trying to dump tablespaces
<a id="14-mysqldump-tablespaces"></a>

mysqldump reads information_schema.files to get tablespace details, and that needs PROCESS. Querying the table yourself gives 1227 too.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1227 · mysqldump: PROCESS privilege ... when trying to dump tablespaces
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 1000), (2, 2500);
CREATE USER 'backup'@'%' IDENTIFIED BY 'Backup!27';
GRANT SELECT, SHOW VIEW, TRIGGER, LOCK TABLES ON shop.* TO 'backup'@'%';

-- [2] Reproduce · run as backup · expect ERROR 1227
-- $ mysql -h 127.0.0.1 -u backup -p'Backup!27'
\! mysqldump -h 127.0.0.1 -u backup --single-transaction shop > /tmp/shop_backup.sql
SELECT COUNT(*) FROM information_schema.files;

-- [3] Check the cause · run as root
\! grep -c 'INSERT INTO' /tmp/shop_backup.sql
\! tail -n 1 /tmp/shop_backup.sql
SHOW GRANTS FOR 'backup'@'%';

-- [4] Fix: run the corrected statement · run as backup · expect no error
-- $ mysql -h 127.0.0.1 -u backup -p'Backup!27'
\! mysqldump -h 127.0.0.1 -u backup --single-transaction --no-tablespaces shop > /tmp/shop_backup.sql
\! grep 'INSERT INTO' /tmp/shop_backup.sql
```

Actual error output:

```
mysqldump: Error: 'Access denied; you need (at least one of) the PROCESS privilege(s) for this operation' when trying to dump tablespaces
ERROR 1227 (42000): Access denied; you need (at least one of) the PROCESS privilege(s) for this operation
```

After the fix:

```
INSERT INTO `orders` VALUES (1,1000),(2,2500);
```

## 15. mysqldump: Couldn't execute 'FLUSH TABLES' (1227)
<a id="15-mysqldump-source-data"></a>

--source-data runs FLUSH TABLES first so it can record an exact binary log position. The backup account has no RELOAD, so mysqldump stopped there.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1227 · mysqldump: Couldn't execute 'FLUSH TABLES' (1227)
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 1000), (2, 2500);
CREATE USER 'backup'@'%' IDENTIFIED BY 'Backup!27';
GRANT SELECT, SHOW VIEW, TRIGGER, LOCK TABLES ON shop.* TO 'backup'@'%';
GRANT PROCESS ON *.* TO 'backup'@'%';

-- [2] Reproduce · run as backup · expect ERROR 1227
-- $ mysql -h 127.0.0.1 -u backup -p'Backup!27'
\! mysqldump -h 127.0.0.1 -u backup --single-transaction --source-data=2 shop > /tmp/shop_replica.sql
FLUSH TABLES;

-- [3] Check the cause · run as root
\! grep -c 'INSERT INTO' /tmp/shop_replica.sql
SHOW GRANTS FOR 'backup'@'%';

-- [4] Fix · run as root
GRANT RELOAD, REPLICATION CLIENT ON *.* TO 'backup'@'%';

-- [5] After the fix · run as backup · expect no error
-- $ mysql -h 127.0.0.1 -u backup -p'Backup!27'
\! mysqldump -h 127.0.0.1 -u backup --single-transaction --source-data=2 shop > /tmp/shop_replica.sql
\! grep -E 'CHANGE REPLICATION|INSERT INTO' /tmp/shop_replica.sql
```

Actual error output:

```
mysqldump: Couldn't execute 'FLUSH /*!40101 LOCAL */ TABLES': Access denied; you need (at least one of) the RELOAD or FLUSH_TABLES privilege(s) for this operation (1227)
ERROR 1227 (42000): Access denied; you need (at least one of) the RELOAD or FLUSH_TABLES privilege(s) for this operation
```

After the fix:

```
-- CHANGE REPLICATION SOURCE TO SOURCE_LOG_FILE='binlog.000226', SOURCE_LOG_POS=37908;
INSERT INTO `orders` VALUES (1,1000),(2,2500);
```

## 16. The account has SUPER, but BACKUP_ADMIN is required
<a id="16-lock-instance-with-super"></a>

The backup account has SUPER, and LOCK INSTANCE FOR BACKUP is still refused. The message does not offer SUPER, only BACKUP_ADMIN.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1227 · The account has SUPER, but BACKUP_ADMIN is required
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER 'backup'@'%' IDENTIFIED BY 'Backup!27';
GRANT SUPER, RELOAD, PROCESS ON *.* TO 'backup'@'%';

-- [2] Reproduce · run as backup · expect ERROR 1227
-- $ mysql -h 127.0.0.1 -u backup -p'Backup!27'
LOCK INSTANCE FOR BACKUP;

-- [3] Check the cause · run as root
SELECT grantee, privilege_type FROM information_schema.user_privileges WHERE grantee LIKE '''backup''%';

-- [4] Fix · run as root
GRANT BACKUP_ADMIN ON *.* TO 'backup'@'%';

-- [5] After the fix · run as backup · expect no error
-- $ mysql -h 127.0.0.1 -u backup -p'Backup!27'
LOCK INSTANCE FOR BACKUP;
UNLOCK INSTANCE;
```

Actual error output:

```
ERROR 1227 (42000): Access denied; you need (at least one of) the BACKUP_ADMIN privilege(s) for this operation
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 17. A monitoring account reads innodb_trx
<a id="17-innodb-trx-without-process"></a>

monitor can SELECT from every table, but information_schema.innodb_trx and SHOW ENGINE INNODB STATUS were both refused. They show other people's transactions, so they need PROCESS.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1227 · A monitoring account reads innodb_trx
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 1000), (2, 2500);
CREATE USER 'monitor'@'%' IDENTIFIED BY 'Monitor!27';
GRANT SELECT ON *.* TO 'monitor'@'%';

-- [2] Reproduce · run as monitor · expect ERROR 1227
-- $ mysql -h 127.0.0.1 -u monitor -p'Monitor!27'
SELECT trx_id, trx_state, trx_started FROM information_schema.innodb_trx;
SHOW ENGINE INNODB STATUS;

-- [3] Check the cause · run as monitor
-- $ mysql -h 127.0.0.1 -u monitor -p'Monitor!27'
SHOW GRANTS;

-- [4] Fix · run as root
GRANT PROCESS ON *.* TO 'monitor'@'%';

-- [5] After the fix · run as monitor · expect no error
-- $ mysql -h 127.0.0.1 -u monitor -p'Monitor!27'
SELECT COUNT(*) AS open_trx FROM information_schema.innodb_trx;
```

Actual error output:

```
ERROR 1227 (42000): Access denied; you need (at least one of) the PROCESS privilege(s) for this operation
ERROR 1227 (42000): Access denied; you need (at least one of) the PROCESS privilege(s) for this operation
```

After the fix:

```
+----------+
| open_trx |
+----------+
|        0 |
+----------+
1 row in set (0.00 sec)
```

## 18. SHOW REPLICA STATUS or SHOW BINARY LOG STATUS
<a id="18-replica-status-for-monitoring"></a>

This monitoring account even has PROCESS, but the two replication status statements are refused.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1227 · SHOW REPLICA STATUS or SHOW BINARY LOG STATUS
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER 'monitor'@'%' IDENTIFIED BY 'Monitor!27';
GRANT SELECT, PROCESS ON *.* TO 'monitor'@'%';

-- [2] Reproduce · run as monitor · expect ERROR 1227
-- $ mysql -h 127.0.0.1 -u monitor -p'Monitor!27'
SHOW REPLICA STATUS;
SHOW BINARY LOG STATUS;

-- [3] Check the cause · run as monitor
-- $ mysql -h 127.0.0.1 -u monitor -p'Monitor!27'
SHOW GRANTS;

-- [4] Fix · run as root
GRANT REPLICATION CLIENT ON *.* TO 'monitor'@'%';

-- [5] After the fix · run as monitor · expect no error
-- $ mysql -h 127.0.0.1 -u monitor -p'Monitor!27'
SHOW REPLICA STATUS;
SHOW BINARY LOG STATUS;
```

Actual error output:

```
ERROR 1227 (42000): Access denied; you need (at least one of) the SUPER, REPLICATION CLIENT privilege(s) for this operation
ERROR 1227 (42000): Access denied; you need (at least one of) the SUPER, REPLICATION CLIENT privilege(s) for this operation
```

After the fix:

```
Empty set (0.00 sec)

+---------------+----------+--------------+------------------+-------------------------------------------+
| File          | Position | Binlog_Do_DB | Binlog_Ignore_DB | Executed_Gtid_Set                         |
+---------------+----------+--------------+------------------+-------------------------------------------+
| binlog.000226 |    47356 |              |                  | 1c676340-ebf9-11f1-8df4-1e68496c1c3e:1-16 |
+---------------+----------+--------------+------------------+-------------------------------------------+
1 row in set (0.00 sec)
```

## 19. FLUSH PRIVILEGES at the end of a setup script
<a id="19-flush-privileges-in-a-setup-script"></a>

The account and its grants were created. Only the last line, FLUSH PRIVILEGES, failed: installer has CREATE USER but not RELOAD.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1227 · FLUSH PRIVILEGES at the end of a setup script
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 1000), (2, 2500);
CREATE USER 'installer'@'%' IDENTIFIED BY 'Install!27';
GRANT CREATE USER ON *.* TO 'installer'@'%';
GRANT ALL ON shop.* TO 'installer'@'%' WITH GRANT OPTION;

-- [2] Reproduce · run as installer · expect ERROR 1227
-- $ mysql -h 127.0.0.1 -u installer -p'Install!27'
CREATE USER IF NOT EXISTS 'shop_app'@'%' IDENTIFIED BY 'App!2027';
GRANT SELECT, INSERT ON shop.* TO 'shop_app'@'%';
FLUSH PRIVILEGES;

-- [3] Check the cause · run as root
SHOW GRANTS FOR 'shop_app'@'%';

-- [4] Fix: run the corrected statement · run as installer · expect no error
-- $ mysql -h 127.0.0.1 -u installer -p'Install!27'
CREATE USER IF NOT EXISTS 'shop_app'@'%' IDENTIFIED BY 'App!2027';
GRANT SELECT, INSERT ON shop.* TO 'shop_app'@'%';
\! MYSQL_PWD='App!2027' mysql -h 127.0.0.1 -u shop_app --table shop -e 'SELECT * FROM orders'
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.01 sec)

ERROR 1227 (42000): Access denied; you need (at least one of) the RELOAD or FLUSH_PRIVILEGES privilege(s) for this operation
```

After the fix:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

Query OK, 0 rows affected (0.01 sec)

+----+--------+
| id | amount |
+----+--------+
|  1 |   1000 |
|  2 |   2500 |
+----+--------+
```

## 20. CREATE USER from the application account
<a id="20-create-user-from-the-app-account"></a>

lab_a has every privilege on its own database. Accounts belong to the whole server, so creating one needs the separate CREATE USER privilege.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1227 · CREATE USER from the application account
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT);
INSERT INTO orders VALUES (1, 1000), (2, 2500);

-- [2] Reproduce · run as lab_a · expect ERROR 1227
CREATE USER 'report'@'%' IDENTIFIED BY 'Report!27';

-- [3] Check the cause · run as lab_a
SHOW GRANTS;

-- [4] Fix · run as root
CREATE USER 'report'@'%' IDENTIFIED BY 'Report!27';
GRANT SELECT ON lab_a.* TO 'report'@'%';

-- [5] After the fix · run as report · expect no error
-- $ mysql -h 127.0.0.1 -u report -p'Report!27' lab_a
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1227 (42000): Access denied; you need (at least one of) the CREATE USER privilege(s) for this operation
```

After the fix:

```
+----+--------+
| id | amount |
+----+--------+
|  1 |   1000 |
|  2 |   2500 |
+----+--------+
2 rows in set (0.00 sec)
```

## 21. ALTER USER is refused although you have CREATE USER
<a id="21-password-reset-blocked-by-system-user"></a>

helpdesk resets passwords, but shop_app gives 1227. shop_app was set up with GRANT ALL ON *.*, which includes SYSTEM_USER. Only an account with the same privilege can change it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1227 · ALTER USER is refused although you have CREATE USER
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'helpdesk'@'%' IDENTIFIED BY 'Help!2027';
GRANT CREATE USER ON *.* TO 'helpdesk'@'%';
CREATE USER 'shop_app'@'%' IDENTIFIED BY 'App!2026';
GRANT ALL ON *.* TO 'shop_app'@'%';

-- [2] Reproduce · run as helpdesk · expect ERROR 1227
-- $ mysql -h 127.0.0.1 -u helpdesk -p'Help!2027'
ALTER USER 'shop_app'@'%' IDENTIFIED BY 'App!2027';

-- [3] Check the cause · run as root
SELECT grantee FROM information_schema.user_privileges WHERE privilege_type = 'SYSTEM_USER';

-- [4] Fix · run as root
REVOKE ALL PRIVILEGES, GRANT OPTION FROM 'shop_app'@'%';
GRANT ALL ON shop.* TO 'shop_app'@'%';
SHOW GRANTS FOR 'shop_app'@'%';

-- [5] After the fix · run as helpdesk · expect no error
-- $ mysql -h 127.0.0.1 -u helpdesk -p'Help!2027'
ALTER USER 'shop_app'@'%' IDENTIFIED BY 'App!2027';
```

Actual error output:

```
ERROR 1227 (42000): Access denied; you need (at least one of) the SYSTEM_USER privilege(s) for this operation
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)
```

## 22. SELECT ... INTO OUTFILE
<a id="22-select-into-outfile"></a>

INTO OUTFILE writes a file on the database server's disk, so it needs FILE. ALL on one database does not include it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1227 · SELECT ... INTO OUTFILE
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT);
INSERT INTO orders VALUES (1, 1000), (2, 2500);

-- [2] Reproduce · run as lab_a · expect ERROR 1227
SELECT id, amount FROM orders
INTO OUTFILE '/var/lib/mysql-files/orders.csv' FIELDS TERMINATED BY ',';

-- [3] Check the cause · run as lab_a
SHOW GRANTS;
SELECT @@secure_file_priv;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
\! mysql -h 127.0.0.1 -u lab_a --batch lab_a -e 'SELECT id, amount FROM orders' > /tmp/shop_orders.tsv
\! cat /tmp/shop_orders.tsv
```

Actual error output:

```
ERROR 1227 (42000): Access denied; you need (at least one of) the FILE privilege(s) for this operation
```

After the fix:

```
id	amount
1	1000
2	2500
```

---
Source: [ErrorFixLab — 1227](https://errorfixlab.96ssg.com/en/mysql-1227/). Outputs are copied from the verification run, not written by hand.
