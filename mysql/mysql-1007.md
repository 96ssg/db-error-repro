# MySQL ERROR 1007 (HY000): Can't create database 'shop'; database exists

A database with that name already exists on the server.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2027-01-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1007/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1007/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1007/)

## Causes

1. [The setup script has already been run](#1-script-run-twice)
2. [Importing a SQL file into a database that was created for you](#2-account-limited-to-one-database)
3. [CREATE SCHEMA used to add a schema inside the database](#3-create-schema-means-create-database)
4. [Running CREATE DATABASE again to change the character set](#4-character-set-change)
5. [DROP DATABASE IF EXISTS with a slightly different name](#5-drop-if-exists-misspelled)
6. [The account may create the database but not drop it](#6-account-cannot-drop)
7. [A file that is not MySQL's own sits in the database folder](#7-extra-file-stops-the-drop)
8. [Expecting ROLLBACK to remove the database](#8-rollback-does-not-undo-it)
9. [A nightly copy uses the same database name every time](#9-backup-name-used-yesterday)
10. [Two app servers check first, then both create](#10-two-servers-start-together)
11. [Two customer names turn into the same database name](#11-one-database-per-customer)
12. [The name belongs to a database that comes with MySQL](#12-name-of-a-built-in-database)

## 1. The setup script has already been run
<a id="1-script-run-twice"></a>

shop was created earlier and its products table holds 1 row, so the second CREATE DATABASE shop fails. With IF NOT EXISTS the statement passes and the row is still there afterwards.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1007 · The setup script has already been run
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.products (id INT PRIMARY KEY, name VARCHAR(50));
INSERT INTO shop.products VALUES (1, 'Pen');

-- [2] Reproduce · run as root · expect ERROR 1007
CREATE DATABASE shop;

-- [3] Check the cause · run as root
SELECT schema_name, default_character_set_name AS charset FROM information_schema.schemata WHERE schema_name = 'shop';
SELECT COUNT(*) FROM shop.products;

-- [4] Fix: run the corrected statement · run as root · expect no error
CREATE DATABASE IF NOT EXISTS shop;
SHOW WARNINGS;
SELECT COUNT(*) FROM shop.products;
```

Actual error output:

```
ERROR 1007 (HY000): Can't create database 'shop'; database exists
```

After the fix:

```
Query OK, 1 row affected, 1 warning (0.00 sec)

+-------+------+-----------------------------------------------+
| Level | Code | Message                                       |
+-------+------+-----------------------------------------------+
| Note  | 1007 | Can't create database 'shop'; database exists |
+-------+------+-----------------------------------------------+
1 row in set (0.00 sec)

+----------+
| COUNT(*) |
+----------+
|        1 |
+----------+
1 row in set (0.00 sec)
```

## 2. Importing a SQL file into a database that was created for you
<a id="2-account-limited-to-one-database"></a>

app_user has rights on shop and nothing else, which is how hosting accounts are usually set up. The file begins with CREATE DATABASE shop, and shop is already there. Remove that line, connect to shop and run the rest: the orders table was created.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1007 · Importing a SQL file into a database that was created for you
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER app_user IDENTIFIED BY 'App#2027';
GRANT ALL ON shop.* TO app_user;

-- [2] Reproduce · run as app_user · expect ERROR 1007
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2027' shop
CREATE DATABASE shop;

-- [3] Check the cause · run as root
SHOW GRANTS FOR app_user;

-- [4] Fix: run the corrected statement · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2027' shop
SELECT DATABASE();
CREATE TABLE orders (id INT PRIMARY KEY);
SHOW TABLES;
```

Actual error output:

```
ERROR 1007 (HY000): Can't create database 'shop'; database exists
```

After the fix:

```
+------------+
| DATABASE() |
+------------+
| shop       |
+------------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.01 sec)

+----------------+
| Tables_in_shop |
+----------------+
| orders         |
+----------------+
1 row in set (0.00 sec)
```

## 3. CREATE SCHEMA used to add a schema inside the database
<a id="3-create-schema-means-create-database"></a>

In PostgreSQL or SQL Server a schema lives inside a database. In MySQL CREATE SCHEMA is just another way to write CREATE DATABASE, so CREATE SCHEMA shop tried to create shop a second time. To separate a group of tables, make another database such as shop_report.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1007 · CREATE SCHEMA used to add a schema inside the database
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.products (id INT PRIMARY KEY);

-- [2] Reproduce · run as root · expect ERROR 1007
USE shop;
CREATE SCHEMA shop;

-- [3] Check the cause · run as root
SELECT catalog_name, schema_name FROM information_schema.schemata WHERE schema_name LIKE 'shop%';
SHOW CREATE SCHEMA shop;

-- [4] Fix: run the corrected statement · run as root · expect no error
CREATE SCHEMA shop_report;
SHOW DATABASES LIKE 'shop%';
```

Actual error output:

```
ERROR 1007 (HY000): Can't create database 'shop'; database exists
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+------------------+
| Database (shop%) |
+------------------+
| shop             |
| shop_report      |
+------------------+
2 rows in set (0.00 sec)
```

## 4. Running CREATE DATABASE again to change the character set
<a id="4-character-set-change"></a>

shop was created as latin1 and the script now says utf8mb4. Adding IF NOT EXISTS hides the error but changes nothing: the charset was still latin1 afterwards. ALTER DATABASE is what changed it to utf8mb4.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1007 · Running CREATE DATABASE again to change the character set
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop CHARACTER SET latin1;
CREATE TABLE shop.products (name VARCHAR(50));

-- [2] Reproduce · run as root · expect ERROR 1007
CREATE DATABASE shop CHARACTER SET utf8mb4;

-- [3] Check the cause · run as root
SELECT schema_name, default_character_set_name AS charset FROM information_schema.schemata WHERE schema_name = 'shop';

-- [4] Fix: run the corrected statement · run as root · expect no error
CREATE DATABASE IF NOT EXISTS shop CHARACTER SET utf8mb4;
SELECT schema_name, default_character_set_name AS charset FROM information_schema.schemata WHERE schema_name = 'shop';
ALTER DATABASE shop CHARACTER SET utf8mb4;
SELECT schema_name, default_character_set_name AS charset FROM information_schema.schemata WHERE schema_name = 'shop';
SELECT table_name, table_collation FROM information_schema.tables WHERE table_schema = 'shop';
```

Actual error output:

```
ERROR 1007 (HY000): Can't create database 'shop'; database exists
```

After the fix:

```
Query OK, 1 row affected, 1 warning (0.00 sec)

+-------------+---------+
| SCHEMA_NAME | charset |
+-------------+---------+
| shop        | latin1  |
+-------------+---------+
1 row in set (0.00 sec)

Query OK, 1 row affected (0.01 sec)

+-------------+---------+
| SCHEMA_NAME | charset |
+-------------+---------+
| shop        | utf8mb4 |
+-------------+---------+
1 row in set (0.00 sec)

+------------+-------------------+
| TABLE_NAME | TABLE_COLLATION   |
+------------+-------------------+
| products   | latin1_swedish_ci |
+------------+-------------------+
1 row in set (0.00 sec)
```

## 5. DROP DATABASE IF EXISTS with a slightly different name
<a id="5-drop-if-exists-misspelled"></a>

The script drops shoptest but creates shop_test. IF EXISTS turned the wrong name into 1 warning, so the script went on and failed one statement later. With the same name in both lines it runs.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1007 · DROP DATABASE IF EXISTS with a slightly different name
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop_test;

-- [2] Reproduce · run as root · expect ERROR 1007
DROP DATABASE IF EXISTS shoptest;
SHOW WARNINGS;
CREATE DATABASE shop_test;

-- [3] Check the cause · run as root
SHOW DATABASES LIKE 'shop%';

-- [4] Fix: run the corrected statement · run as root · expect no error
DROP DATABASE IF EXISTS shop_test;
CREATE DATABASE shop_test;
```

Actual error output:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

Empty set (0.00 sec)

ERROR 1007 (HY000): Can't create database 'shop_test'; database exists
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

Query OK, 1 row affected (0.00 sec)
```

## 6. The account may create the database but not drop it
<a id="6-account-cannot-drop"></a>

DROP DATABASE shop_test was refused with 1044, so the database stayed and CREATE failed with 1007. After GRANT DROP both statements passed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1007 · The account may create the database but not drop it
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop_test;
CREATE USER app_user IDENTIFIED BY 'App#2027';
GRANT CREATE, SELECT, INSERT ON shop_test.* TO app_user;

-- [2] Reproduce · run as app_user · expect ERROR 1007
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2027'
DROP DATABASE shop_test;
CREATE DATABASE shop_test;

-- [3] Check the cause · run as root
SHOW GRANTS FOR app_user;

-- [4] Fix · run as root
GRANT DROP ON shop_test.* TO app_user;

-- [5] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2027'
DROP DATABASE shop_test;
CREATE DATABASE shop_test;
```

Actual error output:

```
ERROR 1044 (42000): Access denied for user 'app_user'@'%' to database 'shop_test'
ERROR 1007 (HY000): Can't create database 'shop_test'; database exists
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

Query OK, 1 row affected (0.00 sec)
```

## 7. A file that is not MySQL's own sits in the database folder
<a id="7-extra-file-stops-the-drop"></a>

Someone saved backup.sql in the shop_test data folder. MySQL will not delete a file it did not create, so DROP DATABASE stopped with 1010 and the database was still there for the CREATE. Once the file was moved out, the DROP worked.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1007 · A file that is not MySQL's own sits in the database folder
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop_test;
CREATE TABLE shop_test.orders (id INT PRIMARY KEY);
\! touch /var/lib/mysql/shop_test/backup.sql

-- [2] Reproduce · run as root · expect ERROR 1007
DROP DATABASE shop_test;
CREATE DATABASE shop_test;

-- [3] Check the cause · run as root
SELECT @@datadir;
\! ls /var/lib/mysql/shop_test
SELECT COUNT(*) AS tables_left FROM information_schema.tables WHERE table_schema = 'shop_test';

-- [4] Fix · run as root
\! mv /var/lib/mysql/shop_test/backup.sql /tmp/backup.sql
DROP DATABASE shop_test;

-- [5] After the fix · run as root · expect no error
CREATE DATABASE shop_test;
SHOW DATABASES LIKE 'shop%';
```

Actual error output:

```
ERROR 1010 (HY000): Error dropping database (can't rmdir './shop_test/', errno: 17 - File exists)
ERROR 1007 (HY000): Can't create database 'shop_test'; database exists
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+------------------+
| Database (shop%) |
+------------------+
| shop_test        |
+------------------+
1 row in set (0.00 sec)
```

## 8. Expecting ROLLBACK to remove the database
<a id="8-rollback-does-not-undo-it"></a>

CREATE DATABASE commits on its own, even after START TRANSACTION. The ROLLBACK said Query OK, but shop was still there and the next CREATE failed. A failed setup has to be cleaned up with DROP DATABASE.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1007 · Expecting ROLLBACK to remove the database
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as root · expect ERROR 1007
START TRANSACTION;
CREATE DATABASE shop;
ROLLBACK;
CREATE DATABASE shop;

-- [2] Check the cause · run as root
SELECT schema_name, default_character_set_name AS charset FROM information_schema.schemata WHERE schema_name = 'shop';

-- [3] Fix: run the corrected statement · run as root · expect no error
DROP DATABASE shop;
CREATE DATABASE shop;
SHOW DATABASES LIKE 'shop%';
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

ERROR 1007 (HY000): Can't create database 'shop'; database exists
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

Query OK, 1 row affected (0.00 sec)

+------------------+
| Database (shop%) |
+------------------+
| shop             |
+------------------+
1 row in set (0.00 sec)
```

## 9. A nightly copy uses the same database name every time
<a id="9-backup-name-used-yesterday"></a>

shop_backup was left over from the day before. Both statements failed, with 1007 and then 1050, so no new copy was made. Putting the date in the name gave a fresh copy with all 3 rows.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1007 · A nightly copy uses the same database name every time
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY);
INSERT INTO shop.orders VALUES (1);
CREATE DATABASE shop_backup;
CREATE TABLE shop_backup.orders AS SELECT * FROM shop.orders;
INSERT INTO shop.orders VALUES (2), (3);

-- [2] Reproduce · run as root · expect ERROR 1007
CREATE DATABASE shop_backup;
CREATE TABLE shop_backup.orders AS SELECT * FROM shop.orders;

-- [3] Check the cause · run as root
SELECT (SELECT COUNT(*) FROM shop.orders) AS live_rows, (SELECT COUNT(*) FROM shop_backup.orders) AS backup_rows;

-- [4] Fix: run the corrected statement · run as root · expect no error
CREATE DATABASE shop_backup_20270101;
CREATE TABLE shop_backup_20270101.orders AS SELECT * FROM shop.orders;
SELECT COUNT(*) FROM shop_backup_20270101.orders;
```

Actual error output:

```
ERROR 1007 (HY000): Can't create database 'shop_backup'; database exists
ERROR 1050 (42S01): Table 'orders' already exists
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

Query OK, 3 rows affected (0.01 sec)
Records: 3  Duplicates: 0  Warnings: 0

+----------+
| COUNT(*) |
+----------+
|        3 |
+----------+
1 row in set (0.00 sec)
```

## 10. Two app servers check first, then both create
<a id="10-two-servers-start-together"></a>

Sessions A and B both counted 0 databases called shop. A created it, and B's CREATE failed a moment later. Checking first does not help when two processes do it together. With IF NOT EXISTS in both, B only got a Note.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1007 · Two app servers check first, then both create
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · expect ERROR 1007 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as root
SELECT COUNT(*) FROM information_schema.schemata WHERE schema_name = 'shop';
-- Session B · run as root
SELECT COUNT(*) FROM information_schema.schemata WHERE schema_name = 'shop';
-- Session A · run as root
CREATE DATABASE shop;
-- Session B · run as root
CREATE DATABASE shop;

-- [2] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as root
DROP DATABASE shop;
-- Session A · Fix · run as root
CREATE DATABASE IF NOT EXISTS shop;
-- Session B · Fix · run as root
CREATE DATABASE IF NOT EXISTS shop;
SHOW WARNINGS;
```

Actual error output:

```
[A] +----------+
| COUNT(*) |
+----------+
|        0 |
+----------+
1 row in set (0.00 sec)
[B] +----------+
| COUNT(*) |
+----------+
|        0 |
+----------+
1 row in set (0.00 sec)
[A] Query OK, 1 row affected (0.01 sec)
[B] ERROR 1007 (HY000): Can't create database 'shop'; database exists
```

After the fix:

```
[A] Query OK, 0 rows affected (0.01 sec)
[A] Query OK, 1 row affected (0.00 sec)
[B] Query OK, 1 row affected, 1 warning (0.00 sec)

+-------+------+-----------------------------------------------+
| Level | Code | Message                                       |
+-------+------+-----------------------------------------------+
| Note  | 1007 | Can't create database 'shop'; database exists |
+-------+------+-----------------------------------------------+
1 row in set (0.00 sec)
```

## 11. Two customer names turn into the same database name
<a id="11-one-database-per-customer"></a>

The procedure lowercases the name and replaces other characters with _. Kim Shop and KIM-SHOP both become tenant_kim_shop. Using the customer number instead gave tenant_2.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1007 · Two customer names turn into the same database name
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE admin;
USE admin;
DELIMITER //
CREATE PROCEDURE create_tenant(IN p_name VARCHAR(50))
BEGIN
  SET @s = CONCAT('CREATE DATABASE tenant_', REGEXP_REPLACE(LOWER(p_name), '[^a-z0-9]+', '_'));
  PREPARE st FROM @s;
  EXECUTE st;
  DEALLOCATE PREPARE st;
END//
DELIMITER ;
CALL create_tenant('Kim Shop');

-- [2] Reproduce · run as root · expect ERROR 1007
CALL admin.create_tenant('KIM-SHOP');

-- [3] Check the cause · run as root
SELECT n AS customer, CONCAT('tenant_', REGEXP_REPLACE(LOWER(n), '[^a-z0-9]+', '_')) AS database_name
FROM (SELECT 'Kim Shop' AS n UNION ALL SELECT 'KIM-SHOP') AS t;
SHOW DATABASES LIKE 'tenant%';

-- [4] Fix · run as root
USE admin;
DROP PROCEDURE create_tenant;
DELIMITER //
CREATE PROCEDURE create_tenant(IN p_id INT)
BEGIN
  SET @s = CONCAT('CREATE DATABASE tenant_', p_id);
  PREPARE st FROM @s;
  EXECUTE st;
  DEALLOCATE PREPARE st;
END//
DELIMITER ;

-- [5] After the fix · run as root · expect no error
CALL admin.create_tenant(2);
SHOW DATABASES LIKE 'tenant%';
```

Actual error output:

```
ERROR 1007 (HY000): Can't create database 'tenant_kim_shop'; database exists
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+--------------------+
| Database (tenant%) |
+--------------------+
| tenant_2           |
| tenant_kim_shop    |
+--------------------+
2 rows in set (0.00 sec)
```

## 12. The name belongs to a database that comes with MySQL
<a id="12-name-of-a-built-in-database"></a>

CREATE DATABASE sys fails on a brand-new server too, because MySQL installs sys itself. Choose another name, such as erp_sys.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1007 · The name belongs to a database that comes with MySQL
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as root · expect ERROR 1007
CREATE DATABASE sys;

-- [2] Check the cause · run as root
SELECT schema_name FROM information_schema.schemata WHERE schema_name IN ('mysql', 'sys', 'performance_schema', 'information_schema');
SELECT sys_version FROM sys.version;

-- [3] Fix: run the corrected statement · run as root · expect no error
CREATE DATABASE erp_sys;
SHOW DATABASES LIKE '%sys';
```

Actual error output:

```
ERROR 1007 (HY000): Can't create database 'sys'; database exists
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+-----------------+
| Database (%sys) |
+-----------------+
| erp_sys         |
| sys             |
+-----------------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1007](https://errorfixlab.96ssg.com/en/mysql-1007/). Outputs are copied from the verification run, not written by hand.
