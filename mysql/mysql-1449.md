# MySQL ERROR 1449 (HY000): The user specified as a definer does not exist

A view, trigger or stored routine is set to run as its DEFINER account, and that account is not on this server.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2027-01-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1449/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1449/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1449/)

## Causes

1. [The view's DEFINER account does not exist](#1-view-definer-missing)
2. [An INSERT fails because of a trigger](#2-trigger-definer-missing)
3. [A stored procedure belongs to an account that was never created here](#3-procedure-definer-missing)
4. [A dump was restored on a server without the original account](#4-dump-restored-on-a-new-server)
5. [mysqldump: Got error: 1449 ... when using LOCK TABLES](#5-mysqldump-stops-at-lock-tables)
6. [The message names 'mysql.infoschema'@'localhost'](#6-mysql-infoschema-account-missing)
7. [The message names 'mysql.sys'@'localhost'](#7-mysql-sys-account-missing)
8. [The account exists, but with another host](#8-same-name-but-another-host)
9. [DEFINER = 'app@localhost' instead of 'app'@'localhost'](#9-whole-account-in-one-pair-of-quotes)
10. [Report and report are two different users](#10-user-name-in-other-case)
11. [Someone's account was dropped after they left](#11-dropped-a-leavers-account)
12. [RENAME USER does not update the DEFINER](#12-account-renamed)
13. [It worked until FLUSH PRIVILEGES](#13-works-until-flush-privileges)
14. [Many views have the same missing definer](#14-many-views-with-the-same-definer)
15. [The view you query is fine, but it reads another view](#15-view-inside-a-view)
16. [The broken trigger is on a different table](#16-trigger-on-another-table)
17. [INSERT works, and only some UPDATEs fail](#17-only-some-updates-fail)
18. [The view does not need a definer: SQL SECURITY INVOKER](#18-switch-the-view-to-invoker)

## 1. The view's DEFINER account does not exist
<a id="1-view-definer-missing"></a>

order_summary was created with DEFINER = 'old_dev'@'%', and there is no old_dev here. CREATE VIEW only gave a warning, so the problem shows up at the first SELECT.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1449 · The view's DEFINER account does not exist
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount DECIMAL(10,2));
INSERT INTO orders VALUES (1, 100.00), (2, 70.00);

-- [2] Setup · run as root
CREATE DEFINER = 'old_dev'@'%' SQL SECURITY DEFINER VIEW lab_a.order_summary AS SELECT COUNT(*) AS cnt, SUM(amount) AS total FROM lab_a.orders;

-- [3] Reproduce · run as root · expect ERROR 1449
SELECT * FROM lab_a.order_summary;

-- [4] Check the cause · run as root
SELECT table_name, definer, security_type FROM information_schema.views WHERE table_schema = 'lab_a';

-- [5] Fix · run as root
ALTER DEFINER = 'lab_a'@'%' SQL SECURITY DEFINER VIEW lab_a.order_summary AS SELECT COUNT(*) AS cnt, SUM(amount) AS total FROM lab_a.orders;

-- [6] After the fix · run as lab_a · expect no error
SELECT * FROM order_summary;
```

Actual error output:

```
ERROR 1449 (HY000): The user specified as a definer ('old_dev'@'%') does not exist
```

After the fix:

```
+-----+--------+
| cnt | total  |
+-----+--------+
|   2 | 170.00 |
+-----+--------+
1 row in set (0.00 sec)
```

## 2. An INSERT fails because of a trigger
<a id="2-trigger-definer-missing"></a>

The INSERT itself is fine. The table has a BEFORE INSERT trigger owned by old_dev@%, and it has to run for every new row.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1449 · An INSERT fails because of a trigger
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount DECIMAL(10,2), created_at DATETIME);

-- [2] Setup · run as root
CREATE DEFINER = 'old_dev'@'%' TRIGGER lab_a.orders_bi BEFORE INSERT ON lab_a.orders FOR EACH ROW SET NEW.created_at = '2026-01-01 00:00:00';

-- [3] Reproduce · run as lab_a · expect ERROR 1449
INSERT INTO orders (id, amount) VALUES (1, 100.00);

-- [4] Check the cause · run as root
SELECT trigger_name, definer FROM information_schema.triggers WHERE trigger_schema = 'lab_a';

-- [5] Fix · run as root
DROP TRIGGER lab_a.orders_bi;
CREATE DEFINER = 'lab_a'@'%' TRIGGER lab_a.orders_bi BEFORE INSERT ON lab_a.orders FOR EACH ROW SET NEW.created_at = '2026-01-01 00:00:00';

-- [6] After the fix · run as lab_a · expect no error
INSERT INTO orders (id, amount) VALUES (1, 100.00);
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1449 (HY000): The user specified as a definer ('old_dev'@'%') does not exist
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+--------+---------------------+
| id | amount | created_at          |
+----+--------+---------------------+
|  1 | 100.00 | 2026-01-01 00:00:00 |
+----+--------+---------------------+
1 row in set (0.00 sec)
```

## 3. A stored procedure belongs to an account that was never created here
<a id="3-procedure-definer-missing"></a>

order_total runs as batch_user@%. Every CALL fails, whoever makes it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1449 · A stored procedure belongs to an account that was never created here
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount DECIMAL(10,2));
INSERT INTO orders VALUES (1, 100.00), (2, 70.00);

-- [2] Setup · run as root
CREATE DEFINER = 'batch_user'@'%' PROCEDURE lab_a.order_total() SQL SECURITY DEFINER SELECT SUM(amount) AS total FROM lab_a.orders;

-- [3] Reproduce · run as lab_a · expect ERROR 1449
CALL order_total();

-- [4] Check the cause · run as root
SELECT routine_name, definer FROM information_schema.routines WHERE routine_schema = 'lab_a';

-- [5] Fix · run as root
CREATE USER 'batch_user'@'%' IDENTIFIED BY 'Batch#2026' ACCOUNT LOCK;
GRANT SELECT, EXECUTE ON lab_a.* TO 'batch_user'@'%';

-- [6] After the fix · run as lab_a · expect no error
CALL order_total();
```

Actual error output:

```
ERROR 1449 (HY000): The user specified as a definer ('batch_user'@'%') does not exist
```

After the fix:

```
+--------+
| total  |
+--------+
| 170.00 |
+--------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 4. A dump was restored on a server without the original account
<a id="4-dump-restored-on-a-new-server"></a>

mysqldump writes the DEFINER of every view and trigger into the file, but not the accounts. We dumped shop, removed the database and old_dev, and imported the file. The import showed no error. The first SELECT on the view did.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1449 · A dump was restored on a server without the original account
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount DECIMAL(10,2));
INSERT INTO shop.orders VALUES (1, 100.00), (2, 70.00);
CREATE USER 'old_dev'@'%' IDENTIFIED BY 'Dev_2026';
GRANT ALL ON shop.* TO 'old_dev'@'%';
CREATE DEFINER = 'old_dev'@'%' VIEW shop.order_summary AS SELECT COUNT(*) AS cnt, SUM(amount) AS total FROM shop.orders;
CREATE DEFINER = 'old_dev'@'%' TRIGGER shop.orders_bi BEFORE INSERT ON shop.orders FOR EACH ROW SET NEW.amount = ROUND(NEW.amount, 0);
\! mysqldump --routines --triggers shop > /tmp/shop_dump.sql

-- [2] Setup · run as root
-- the new server: no old_dev, empty shop
DROP DATABASE shop;
DROP USER 'old_dev'@'%';
CREATE DATABASE shop;
\! mysql shop < /tmp/shop_dump.sql

-- [3] Reproduce · run as root · expect ERROR 1449
SELECT * FROM shop.order_summary;

-- [4] Check the cause · run as root
\! grep -n -o "DEFINER=[^ *]*" /tmp/shop_dump.sql

-- [5] Fix · run as root
\! sed -E 's/DEFINER=`[^`]+`@`[^`]+`//g' /tmp/shop_dump.sql > /tmp/shop_clean.sql
\! mysql shop < /tmp/shop_clean.sql
SELECT 'view' AS kind, table_name AS name, definer FROM information_schema.views WHERE table_schema = 'shop'
UNION ALL
SELECT 'trigger', trigger_name, definer FROM information_schema.triggers WHERE trigger_schema = 'shop';

-- [6] After the fix · run as root · expect no error
SELECT * FROM shop.order_summary;
INSERT INTO shop.orders VALUES (3, 29.60);
SELECT * FROM shop.orders WHERE id = 3;
```

Actual error output:

```
ERROR 1449 (HY000): The user specified as a definer ('old_dev'@'%') does not exist
```

After the fix:

```
+-----+--------+
| cnt | total  |
+-----+--------+
|   2 | 170.00 |
+-----+--------+
1 row in set (0.00 sec)

Query OK, 1 row affected (0.00 sec)

+----+--------+
| id | amount |
+----+--------+
|  3 |  30.00 |
+----+--------+
1 row in set (0.00 sec)
```

## 5. mysqldump: Got error: 1449 ... when using LOCK TABLES
<a id="5-mysqldump-stops-at-lock-tables"></a>

mysqldump locks all tables and views before it reads them. One broken view, order_summary, stops the whole backup. Locking that view by hand gives the same error.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1449 · mysqldump: Got error: 1449 ... when using LOCK TABLES
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount DECIMAL(10,2));
INSERT INTO shop.orders VALUES (1, 100.00), (2, 70.00);
CREATE VIEW shop.big_orders AS SELECT * FROM shop.orders WHERE amount > 90;
CREATE DEFINER = 'old_dev'@'%' VIEW shop.order_summary AS SELECT COUNT(*) AS cnt, SUM(amount) AS total FROM shop.orders;

-- [2] Reproduce · run as root · expect ERROR 1449
\! mysqldump shop > /tmp/shop_backup.sql
-- the same lock by hand
LOCK TABLES shop.order_summary READ;

-- [3] Check the cause · run as root
\! grep -c "INSERT INTO" /tmp/shop_backup.sql
SELECT table_name, definer FROM information_schema.views WHERE table_schema = 'shop';

-- [4] Fix · run as root
ALTER DEFINER = CURRENT_USER VIEW shop.order_summary AS SELECT COUNT(*) AS cnt, SUM(amount) AS total FROM shop.orders;
SELECT table_name, definer FROM information_schema.views WHERE table_schema = 'shop';

-- [5] After the fix · run as root · expect no error
\! mysqldump shop > /tmp/shop_backup.sql
\! grep -c "INSERT INTO" /tmp/shop_backup.sql
\! tail -n 1 /tmp/shop_backup.sql | cut -c 1-17
```

Actual error output:

```
mysqldump: Got error: 1449: The user specified as a definer ('old_dev'@'%') does not exist when using LOCK TABLES
Query OK, 0 rows affected (0.00 sec)

ERROR 1449 (HY000): The user specified as a definer ('old_dev'@'%') does not exist
```

After the fix:

```
1
-- Dump completed
```

## 6. The message names 'mysql.infoschema'@'localhost'
<a id="6-mysql-infoschema-account-missing"></a>

The views in information_schema belong to this system account. Without it SHOW TABLES and SHOW DATABASES fail on every database, and DESC fails with 1356. It can look like the data is gone.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1449 · The message names 'mysql.infoschema'@'localhost'
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount DECIMAL(10,2));
INSERT INTO orders VALUES (1, 100.00), (2, 70.00);

-- [2] Setup · run as root
DROP USER 'mysql.infoschema'@'localhost';

-- [3] Reproduce · run as root · expect ERROR 1449
SHOW TABLES FROM lab_a;

-- [4] Check the cause · run as root
SELECT user, host, account_locked FROM mysql.user WHERE user LIKE 'mysql.%';
SELECT COUNT(*) FROM lab_a.orders;

-- [5] Fix · run as root
CREATE USER 'mysql.infoschema'@'localhost' IDENTIFIED WITH caching_sha2_password
  AS '$A$005$THISISACOMBINATIONOFINVALIDSALTANDPASSWORDTHATMUSTNEVERBRBEUSED' ACCOUNT LOCK;
GRANT SELECT ON *.* TO 'mysql.infoschema'@'localhost';
GRANT SYSTEM_USER, AUDIT_ABORT_EXEMPT, FIREWALL_EXEMPT ON *.* TO 'mysql.infoschema'@'localhost';

-- [6] After the fix · run as root · expect no error
SHOW TABLES FROM lab_a;
DESC lab_a.orders;
```

Actual error output:

```
ERROR 1449 (HY000): The user specified as a definer ('mysql.infoschema'@'localhost') does not exist
```

After the fix:

```
+-----------------+
| Tables_in_lab_a |
+-----------------+
| orders          |
+-----------------+
1 row in set (0.00 sec)

+--------+---------------+------+-----+---------+-------+
| Field  | Type          | Null | Key | Default | Extra |
+--------+---------------+------+-----+---------+-------+
| id     | int           | NO   | PRI | NULL    |       |
| amount | decimal(10,2) | YES  |     | NULL    |       |
+--------+---------------+------+-----+---------+-------+
2 rows in set (0.00 sec)
```

## 7. The message names 'mysql.sys'@'localhost'
<a id="7-mysql-sys-account-missing"></a>

In 8.4 all views and routines in sys run with the rights of the caller, so reading sys still worked without this account. Changing a setting in sys.sys_config did not, because that table has two triggers owned by mysql.sys.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1449 · The message names 'mysql.sys'@'localhost'
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
DROP USER 'mysql.sys'@'localhost';

-- [2] Reproduce · run as root · expect ERROR 1449
UPDATE sys.sys_config SET value = '128' WHERE variable = 'statement_truncate_len';

-- [3] Check the cause · run as root
SELECT trigger_schema, trigger_name, definer FROM information_schema.triggers WHERE definer = 'mysql.sys@localhost';
SELECT user, host FROM mysql.user WHERE user LIKE 'mysql.%';

-- [4] Fix · run as root
CREATE USER 'mysql.sys'@'localhost' IDENTIFIED WITH caching_sha2_password
  AS '$A$005$THISISACOMBINATIONOFINVALIDSALTANDPASSWORDTHATMUSTNEVERBRBEUSED' ACCOUNT LOCK;
GRANT SYSTEM_USER, AUDIT_ABORT_EXEMPT, FIREWALL_EXEMPT ON *.* TO 'mysql.sys'@'localhost';
GRANT SELECT ON sys.sys_config TO 'mysql.sys'@'localhost';
GRANT TRIGGER ON sys.* TO 'mysql.sys'@'localhost';

-- [5] After the fix · run as root · expect no error
UPDATE sys.sys_config SET value = '128' WHERE variable = 'statement_truncate_len';
SELECT variable, value FROM sys.sys_config WHERE variable = 'statement_truncate_len';
```

Actual error output:

```
ERROR 1449 (HY000): The user specified as a definer ('mysql.sys'@'localhost') does not exist
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+------------------------+-------+
| variable               | value |
+------------------------+-------+
| statement_truncate_len | 128   |
+------------------------+-------+
1 row in set (0.00 sec)
```

## 8. The account exists, but with another host
<a id="8-same-name-but-another-host"></a>

report exists as 'report'@'localhost'. The view was created with DEFINER = report. Without a host, MySQL reads that as 'report'@'%', which is a different account.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1449 · The account exists, but with another host
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount DECIMAL(10,2));
INSERT INTO orders VALUES (1, 100.00), (2, 70.00);

-- [2] Setup · run as root
CREATE USER 'report'@'localhost' IDENTIFIED BY 'Report_2026';
GRANT SELECT ON lab_a.* TO 'report'@'localhost';
CREATE DEFINER = report VIEW lab_a.order_summary AS SELECT COUNT(*) AS cnt, SUM(amount) AS total FROM lab_a.orders;

-- [3] Reproduce · run as root · expect ERROR 1449
SELECT * FROM lab_a.order_summary;

-- [4] Check the cause · run as root
SELECT definer FROM information_schema.views WHERE table_schema = 'lab_a';
SELECT user, host FROM mysql.user WHERE user = 'report';

-- [5] Fix · run as root
ALTER DEFINER = 'report'@'localhost' VIEW lab_a.order_summary AS SELECT COUNT(*) AS cnt, SUM(amount) AS total FROM lab_a.orders;

-- [6] After the fix · run as root · expect no error
SELECT * FROM lab_a.order_summary;
```

Actual error output:

```
ERROR 1449 (HY000): The user specified as a definer ('report'@'%') does not exist
```

After the fix:

```
+-----+--------+
| cnt | total  |
+-----+--------+
|   2 | 170.00 |
+-----+--------+
1 row in set (0.00 sec)
```

## 9. DEFINER = 'app@localhost' instead of 'app'@'localhost'
<a id="9-whole-account-in-one-pair-of-quotes"></a>

With one pair of quotes, MySQL takes all of app@localhost as the user name and adds % as the host. The message shows it: ('app@localhost'@'%').

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1449 · DEFINER = 'app@localhost' instead of 'app'@'localhost'
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount DECIMAL(10,2));
INSERT INTO orders VALUES (1, 100.00), (2, 70.00);

-- [2] Setup · run as root
CREATE USER 'app'@'localhost' IDENTIFIED BY 'App_2026';
GRANT SELECT, EXECUTE ON lab_a.* TO 'app'@'localhost';
CREATE DEFINER = 'app@localhost' PROCEDURE lab_a.order_total() SELECT SUM(amount) AS total FROM lab_a.orders;

-- [3] Reproduce · run as lab_a · expect ERROR 1449
CALL order_total();

-- [4] Check the cause · run as root
SELECT routine_name, definer FROM information_schema.routines WHERE routine_schema = 'lab_a';
SELECT user, host FROM mysql.user WHERE user LIKE 'app%';

-- [5] Fix · run as root
DROP PROCEDURE lab_a.order_total;
CREATE DEFINER = 'app'@'localhost' PROCEDURE lab_a.order_total() SELECT SUM(amount) AS total FROM lab_a.orders;

-- [6] After the fix · run as lab_a · expect no error
CALL order_total();
```

Actual error output:

```
ERROR 1449 (HY000): The user specified as a definer ('app@localhost'@'%') does not exist
```

After the fix:

```
+--------+
| total  |
+--------+
| 170.00 |
+--------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 10. Report and report are two different users
<a id="10-user-name-in-other-case"></a>

User names are case-sensitive in MySQL. The account is report, the view says Report.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1449 · Report and report are two different users
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount DECIMAL(10,2));
INSERT INTO orders VALUES (1, 100.00), (2, 70.00);

-- [2] Setup · run as root
CREATE USER 'report'@'%' IDENTIFIED BY 'Report_2026';
GRANT SELECT ON lab_a.* TO 'report'@'%';
CREATE DEFINER = 'Report'@'%' VIEW lab_a.order_summary AS SELECT COUNT(*) AS cnt, SUM(amount) AS total FROM lab_a.orders;

-- [3] Reproduce · run as root · expect ERROR 1449
SELECT * FROM lab_a.order_summary;

-- [4] Check the cause · run as root
SELECT v.table_name, v.definer, CONCAT(u.user, '@', u.host) AS real_account
  FROM information_schema.views v
  JOIN mysql.user u ON LOWER(CONCAT(u.user, '@', u.host)) = LOWER(v.definer)
 WHERE v.table_schema = 'lab_a';

-- [5] Fix · run as root
ALTER DEFINER = 'report'@'%' VIEW lab_a.order_summary AS SELECT COUNT(*) AS cnt, SUM(amount) AS total FROM lab_a.orders;

-- [6] After the fix · run as root · expect no error
SELECT * FROM lab_a.order_summary;
```

Actual error output:

```
ERROR 1449 (HY000): The user specified as a definer ('Report'@'%') does not exist
```

After the fix:

```
+-----+--------+
| cnt | total  |
+-----+--------+
|   2 | 170.00 |
+-----+--------+
1 row in set (0.00 sec)
```

## 11. Someone's account was dropped after they left
<a id="11-dropped-a-leavers-account"></a>

DROP USER worked and showed only warnings: old_dev is still the definer of a view and a stored routine. Nobody read them, and the next CALL failed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1449 · Someone's account was dropped after they left
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount DECIMAL(10,2));
INSERT INTO orders VALUES (1, 100.00), (2, 70.00);

-- [2] Setup · run as root
CREATE USER 'old_dev'@'%' IDENTIFIED BY 'Dev_2026';
GRANT ALL ON lab_a.* TO 'old_dev'@'%';
CREATE DEFINER = 'old_dev'@'%' VIEW lab_a.order_summary AS SELECT COUNT(*) AS cnt, SUM(amount) AS total FROM lab_a.orders;
CREATE DEFINER = 'old_dev'@'%' PROCEDURE lab_a.order_total() SELECT SUM(amount) AS total FROM lab_a.orders;

-- [3] Setup · run as root
DROP USER 'old_dev'@'%';
SHOW WARNINGS;

-- [4] Reproduce · run as lab_a · expect ERROR 1449
CALL order_total();

-- [5] Check the cause · run as root
SELECT 'view' AS kind, table_schema AS db, table_name AS name FROM information_schema.views WHERE definer = 'old_dev@%'
UNION ALL
SELECT routine_type, routine_schema, routine_name FROM information_schema.routines WHERE definer = 'old_dev@%'
UNION ALL
SELECT 'trigger', trigger_schema, trigger_name FROM information_schema.triggers WHERE definer = 'old_dev@%'
UNION ALL
SELECT 'event', event_schema, event_name FROM information_schema.events WHERE definer = 'old_dev@%';

-- [6] Fix · run as root
CREATE USER 'app_owner'@'localhost' IDENTIFIED BY 'Owner_2026' ACCOUNT LOCK;
GRANT SELECT, EXECUTE ON lab_a.* TO 'app_owner'@'localhost';
ALTER DEFINER = 'app_owner'@'localhost' VIEW lab_a.order_summary AS SELECT COUNT(*) AS cnt, SUM(amount) AS total FROM lab_a.orders;
DROP PROCEDURE lab_a.order_total;
CREATE DEFINER = 'app_owner'@'localhost' PROCEDURE lab_a.order_total() SELECT SUM(amount) AS total FROM lab_a.orders;

-- [7] After the fix · run as lab_a · expect no error
CALL order_total();
SELECT * FROM order_summary;
```

Actual error output:

```
ERROR 1449 (HY000): The user specified as a definer ('old_dev'@'%') does not exist
```

After the fix:

```
+--------+
| total  |
+--------+
| 170.00 |
+--------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+-----+--------+
| cnt | total  |
+-----+--------+
|   2 | 170.00 |
+-----+--------+
1 row in set (0.00 sec)
```

## 12. RENAME USER does not update the DEFINER
<a id="12-account-renamed"></a>

batch was renamed to batch_v2. Its privileges moved along, but the function still names the old account. MySQL said so in a warning.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1449 · RENAME USER does not update the DEFINER
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount DECIMAL(10,2));
INSERT INTO orders VALUES (1, 100.00), (2, 70.00);

-- [2] Setup · run as root
CREATE USER 'batch'@'%' IDENTIFIED BY 'Batch_2026';
GRANT SELECT, EXECUTE ON lab_a.* TO 'batch'@'%';
CREATE DEFINER = 'batch'@'%' FUNCTION lab_a.order_count() RETURNS INT READS SQL DATA RETURN (SELECT COUNT(*) FROM lab_a.orders);

-- [3] Setup · run as root
RENAME USER 'batch'@'%' TO 'batch_v2'@'%';
SHOW WARNINGS;

-- [4] Reproduce · run as lab_a · expect ERROR 1449
SELECT order_count();

-- [5] Check the cause · run as root
SELECT routine_name, definer FROM information_schema.routines WHERE routine_schema = 'lab_a';
SELECT user, host FROM mysql.user WHERE user LIKE 'batch%';

-- [6] Fix · run as root
DROP FUNCTION lab_a.order_count;
CREATE DEFINER = 'batch_v2'@'%' FUNCTION lab_a.order_count() RETURNS INT READS SQL DATA RETURN (SELECT COUNT(*) FROM lab_a.orders);

-- [7] After the fix · run as lab_a · expect no error
SELECT order_count();
```

Actual error output:

```
ERROR 1449 (HY000): The user specified as a definer ('batch'@'%') does not exist
```

After the fix:

```
+---------------+
| order_count() |
+---------------+
|             2 |
+---------------+
1 row in set (0.00 sec)
```

## 13. It worked until FLUSH PRIVILEGES
<a id="13-works-until-flush-privileges"></a>

The user was removed with DELETE FROM mysql.user instead of DROP USER. MySQL kept the account in memory, so the view still worked. After FLUSH PRIVILEGES it was gone. So the error can appear long after the real change.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1449 · It worked until FLUSH PRIVILEGES
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount DECIMAL(10,2));
INSERT INTO orders VALUES (1, 100.00), (2, 70.00);

-- [2] Setup · run as root
CREATE USER 'old_dev'@'%' IDENTIFIED BY 'Dev_2026';
GRANT SELECT ON lab_a.* TO 'old_dev'@'%';
CREATE DEFINER = 'old_dev'@'%' VIEW lab_a.order_summary AS SELECT COUNT(*) AS cnt, SUM(amount) AS total FROM lab_a.orders;

-- [3] Setup · run as root
DELETE FROM mysql.user WHERE user = 'old_dev';
-- still works
SELECT * FROM lab_a.order_summary;
FLUSH PRIVILEGES;

-- [4] Reproduce · run as root · expect ERROR 1449
SELECT * FROM lab_a.order_summary;

-- [5] Check the cause · run as root
SELECT COUNT(*) AS in_user FROM mysql.user WHERE user = 'old_dev';
SELECT user, host, db, select_priv FROM mysql.db WHERE user = 'old_dev';

-- [6] Fix · run as root
DROP USER 'old_dev'@'%';
ALTER DEFINER = 'lab_a'@'%' VIEW lab_a.order_summary AS SELECT COUNT(*) AS cnt, SUM(amount) AS total FROM lab_a.orders;
SELECT COUNT(*) AS left_in_db FROM mysql.db WHERE user = 'old_dev';

-- [7] After the fix · run as root · expect no error
SELECT * FROM lab_a.order_summary;
```

Actual error output:

```
ERROR 1449 (HY000): The user specified as a definer ('old_dev'@'%') does not exist
```

After the fix:

```
+-----+--------+
| cnt | total  |
+-----+--------+
|   2 | 170.00 |
+-----+--------+
1 row in set (0.00 sec)
```

## 14. Many views have the same missing definer
<a id="14-many-views-with-the-same-definer"></a>

Changing views one by one takes long after a migration. information_schema.views has everything needed to write the ALTER statements for you.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1449 · Many views have the same missing definer
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount DECIMAL(10,2));
INSERT INTO orders VALUES (1, 100.00), (2, 70.00);

-- [2] Setup · run as root
CREATE DEFINER = 'old_dev'@'%' VIEW lab_a.v_big AS SELECT id, amount FROM lab_a.orders WHERE amount > 90;
CREATE DEFINER = 'old_dev'@'%' VIEW lab_a.v_count AS SELECT COUNT(*) AS cnt FROM lab_a.orders;
CREATE DEFINER = 'old_dev'@'%' VIEW lab_a.v_total AS SELECT SUM(amount) AS total FROM lab_a.orders;

-- [3] Reproduce · run as root · expect ERROR 1449
SELECT * FROM lab_a.v_total;

-- [4] Check the cause · run as root
SELECT definer, COUNT(*) AS views FROM information_schema.views
 WHERE table_schema = 'lab_a' GROUP BY definer;

-- [5] Fix · run as root
\! mysql -N -B -r -e "SELECT CONCAT('ALTER DEFINER = \`lab_a\`@\`%\` SQL SECURITY ', security_type, ' VIEW \`', table_schema, '\`.\`', table_name, '\` AS ', view_definition, CHAR(59)) FROM information_schema.views WHERE definer = 'old_dev@%'" > /tmp/shop_alter.sql
\! cat /tmp/shop_alter.sql
\! mysql < /tmp/shop_alter.sql

-- [6] After the fix · run as lab_a · expect no error
SELECT * FROM v_total;
SELECT * FROM v_count;
SELECT table_name, definer FROM information_schema.views WHERE table_schema = 'lab_a';
```

Actual error output:

```
ERROR 1449 (HY000): The user specified as a definer ('old_dev'@'%') does not exist
```

After the fix:

```
+--------+
| total  |
+--------+
| 170.00 |
+--------+
1 row in set (0.00 sec)

+-----+
| cnt |
+-----+
|   2 |
+-----+
1 row in set (0.00 sec)

+------------+---------+
| TABLE_NAME | DEFINER |
+------------+---------+
| v_big      | lab_a@% |
| v_count    | lab_a@% |
| v_total    | lab_a@% |
+------------+---------+
3 rows in set (0.00 sec)
```

## 15. The view you query is fine, but it reads another view
<a id="15-view-inside-a-view"></a>

monthly_report belongs to lab_a, which exists. It reads paid_orders, and the definer of that view was dropped. The message does not say which view is meant.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1449 · The view you query is fine, but it reads another view
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount DECIMAL(10,2));
INSERT INTO orders VALUES (1, 100.00), (2, 70.00);

-- [2] Setup · run as root
CREATE USER 'old_dev'@'%' IDENTIFIED BY 'Dev_2026';
GRANT SELECT ON lab_a.* TO 'old_dev'@'%';
CREATE DEFINER = 'old_dev'@'%' VIEW lab_a.paid_orders AS SELECT id, amount FROM lab_a.orders WHERE amount > 0;
CREATE DEFINER = 'lab_a'@'%' VIEW lab_a.monthly_report AS SELECT COUNT(*) AS cnt, SUM(amount) AS total FROM lab_a.paid_orders;
DROP USER 'old_dev'@'%';

-- [3] Reproduce · run as root · expect ERROR 1449
SELECT * FROM lab_a.monthly_report;

-- [4] Check the cause · run as root
SELECT v.table_name, v.definer, u.user IS NOT NULL AS account_exists
  FROM information_schema.views v
  LEFT JOIN mysql.user u ON CONCAT(u.user, '@', u.host) = v.definer
 WHERE v.table_schema = 'lab_a';

-- [5] Fix · run as root
ALTER DEFINER = 'lab_a'@'%' VIEW lab_a.paid_orders AS SELECT id, amount FROM lab_a.orders WHERE amount > 0;

-- [6] After the fix · run as lab_a · expect no error
SELECT * FROM monthly_report;
```

Actual error output:

```
ERROR 1449 (HY000): The user specified as a definer ('old_dev'@'%') does not exist
```

After the fix:

```
+-----+--------+
| cnt | total  |
+-----+--------+
|   2 | 170.00 |
+-----+--------+
1 row in set (0.00 sec)
```

## 16. The broken trigger is on a different table
<a id="16-trigger-on-another-table"></a>

The INSERT goes into orders, whose trigger is fine. That trigger updates stock, and stock has a trigger of its own with a missing definer.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1449 · The broken trigger is on a different table
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount DECIMAL(10,2));
INSERT INTO orders VALUES (1, 100.00), (2, 70.00);
CREATE TABLE stock (item_id INT PRIMARY KEY, qty INT);
CREATE TABLE stock_log (item_id INT, qty INT);
INSERT INTO stock VALUES (1, 10);

-- [2] Setup · run as root
CREATE DEFINER = 'lab_a'@'%' TRIGGER lab_a.orders_ai AFTER INSERT ON lab_a.orders FOR EACH ROW UPDATE lab_a.stock SET qty = qty - 1 WHERE item_id = 1;
CREATE DEFINER = 'old_dev'@'%' TRIGGER lab_a.stock_au AFTER UPDATE ON lab_a.stock FOR EACH ROW INSERT INTO lab_a.stock_log VALUES (NEW.item_id, NEW.qty);

-- [3] Reproduce · run as lab_a · expect ERROR 1449
INSERT INTO orders VALUES (3, 50.00);

-- [4] Check the cause · run as root
SELECT event_object_table AS on_table, trigger_name, definer, action_statement
  FROM information_schema.triggers WHERE trigger_schema = 'lab_a';

-- [5] Fix · run as root
DROP TRIGGER lab_a.stock_au;
CREATE DEFINER = 'lab_a'@'%' TRIGGER lab_a.stock_au AFTER UPDATE ON lab_a.stock FOR EACH ROW INSERT INTO lab_a.stock_log VALUES (NEW.item_id, NEW.qty);

-- [6] After the fix · run as lab_a · expect no error
INSERT INTO orders VALUES (3, 50.00);
SELECT * FROM stock_log;
```

Actual error output:

```
ERROR 1449 (HY000): The user specified as a definer ('old_dev'@'%') does not exist
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+---------+------+
| item_id | qty  |
+---------+------+
|       1 |    9 |
+---------+------+
1 row in set (0.00 sec)
```

## 17. INSERT works, and only some UPDATEs fail
<a id="17-only-some-updates-fail"></a>

The trigger fires after UPDATE, once per changed row. So the INSERT worked, and so did an UPDATE that matched no row. Only the UPDATE that hit a row failed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1449 · INSERT works, and only some UPDATEs fail
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount DECIMAL(10,2));
INSERT INTO orders VALUES (1, 100.00), (2, 70.00);
CREATE TABLE price_log (order_id INT, old_amount DECIMAL(10,2), new_amount DECIMAL(10,2));

-- [2] Setup · run as root
CREATE DEFINER = 'old_dev'@'%' TRIGGER lab_a.orders_au AFTER UPDATE ON lab_a.orders FOR EACH ROW INSERT INTO lab_a.price_log VALUES (NEW.id, OLD.amount, NEW.amount);

-- [3] Reproduce · run as lab_a · expect ERROR 1449
DELETE FROM orders WHERE id = 3;
INSERT INTO orders VALUES (3, 50.00);
UPDATE orders SET amount = 60 WHERE id = 99;
UPDATE orders SET amount = 60 WHERE id = 3;

-- [4] Check the cause · run as root
SELECT trigger_name, action_timing, event_manipulation, definer
  FROM information_schema.triggers WHERE trigger_schema = 'lab_a' AND event_object_table = 'orders';

-- [5] Fix · run as root
DROP TRIGGER lab_a.orders_au;
CREATE DEFINER = 'lab_a'@'%' TRIGGER lab_a.orders_au AFTER UPDATE ON lab_a.orders FOR EACH ROW INSERT INTO lab_a.price_log VALUES (NEW.id, OLD.amount, NEW.amount);

-- [6] After the fix · run as lab_a · expect no error
UPDATE orders SET amount = 60 WHERE id = 3;
SELECT * FROM price_log;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.01 sec)

Query OK, 0 rows affected (0.00 sec)
Rows matched: 0  Changed: 0  Warnings: 0

ERROR 1449 (HY000): The user specified as a definer ('old_dev'@'%') does not exist
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----------+------------+------------+
| order_id | old_amount | new_amount |
+----------+------------+------------+
|        3 |      50.00 |      60.00 |
+----------+------------+------------+
1 row in set (0.00 sec)
```

## 18. The view does not need a definer: SQL SECURITY INVOKER
<a id="18-switch-the-view-to-invoker"></a>

The view came from a developer's laptop. Everyone who reads it has rights on the table anyway, so it does not need to borrow another account's rights.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1449 · The view does not need a definer: SQL SECURITY INVOKER
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount DECIMAL(10,2));
INSERT INTO orders VALUES (1, 100.00), (2, 70.00);

-- [2] Setup · run as root
CREATE DEFINER = 'dev_laptop'@'localhost' VIEW lab_a.order_summary AS SELECT COUNT(*) AS cnt, SUM(amount) AS total FROM lab_a.orders;

-- [3] Reproduce · run as root · expect ERROR 1449
SELECT * FROM lab_a.order_summary;

-- [4] Check the cause · run as root
SELECT table_name, definer, security_type FROM information_schema.views WHERE table_schema = 'lab_a';
SHOW GRANTS FOR 'lab_a'@'%';

-- [5] Fix · run as root
ALTER SQL SECURITY INVOKER VIEW lab_a.order_summary AS SELECT COUNT(*) AS cnt, SUM(amount) AS total FROM lab_a.orders;
SHOW WARNINGS;
SELECT table_name, definer, security_type FROM information_schema.views WHERE table_schema = 'lab_a';

-- [6] After the fix · run as lab_a · expect no error
SELECT * FROM order_summary;
```

Actual error output:

```
ERROR 1449 (HY000): The user specified as a definer ('dev_laptop'@'localhost') does not exist
```

After the fix:

```
+-----+--------+
| cnt | total  |
+-----+--------+
|   2 | 170.00 |
+-----+--------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1449](https://errorfixlab.96ssg.com/en/mysql-1449/). Outputs are copied from the verification run, not written by hand.
