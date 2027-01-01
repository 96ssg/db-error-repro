# MySQL ERROR 1008 (HY000): Can't drop database; database doesn't exist

There is no database with exactly that name on the server.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2027-01-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1008/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1008/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1008/)

## Causes

1. [The database was already dropped (or never created)](#1-already-dropped)
2. [The name's case differs (Linux, lower_case_table_names = 0)](#2-name-case-differs)
3. [The name has a hyphen, not an underscore](#3-hyphen-not-underscore)
4. [orders is a table, not a database](#4-table-name-instead-of-database)
5. [Database and table inside one pair of backticks](#5-database-and-table-in-one-pair-of-backticks)
6. [A wildcard in DROP DATABASE](#6-wildcard-for-many-databases)
7. [Dropping a user as if it were a schema](#7-user-name-instead-of-database)
8. [A dated name built without leading zeros](#8-date-format-without-leading-zero)
9. [A cleanup procedure stops at the first missing database](#9-cleanup-procedure-stops-halfway)
10. [Two sessions drop the same database](#10-two-sessions-drop-at-once)
11. [Letter O typed instead of zero](#11-letter-o-typed-for-zero)
12. [A space in front of the stored name](#12-space-in-front-of-the-name)
13. [Same-looking name, different Unicode characters](#13-name-with-decomposed-characters)

## 1. The database was already dropped (or never created)
<a id="1-already-dropped"></a>

shop_test was dropped earlier, so the second DROP DATABASE shop_test fails. SHOW DATABASES LIKE 'shop%' returns Empty set. Typical in cleanup scripts that run more than once.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1008 · The database was already dropped (or never created)
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop_test;
DROP DATABASE shop_test;

-- [2] Reproduce · run as root · expect ERROR 1008
DROP DATABASE shop_test;

-- [3] Check the cause · run as root
SHOW DATABASES LIKE 'shop%';

-- [4] Fix: run the corrected statement · run as root · expect no error
DROP DATABASE IF EXISTS shop_test;
SHOW DATABASES LIKE 'shop%';
```

Actual error output:

```
ERROR 1008 (HY000): Can't drop database 'shop_test'; database doesn't exist
```

After the fix:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

Empty set (0.00 sec)
```

## 2. The name's case differs (Linux, lower_case_table_names = 0)
<a id="2-name-case-differs"></a>

The database was created as ShopTest, but DROP DATABASE shoptest was run. @@lower_case_table_names is 0, so names are compared exactly. Searching information_schema.schemata with LOWER(schema_name) finds the real name ShopTest.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1008 · The name's case differs (Linux, lower_case_table_names = 0)
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE ShopTest;

-- [2] Reproduce · run as root · expect ERROR 1008
DROP DATABASE shoptest;

-- [3] Check the cause · run as root
SELECT @@lower_case_table_names;
SELECT schema_name FROM information_schema.schemata WHERE LOWER(schema_name) = 'shoptest';

-- [4] Fix: run the corrected statement · run as root · expect no error
DROP DATABASE ShopTest;
SHOW DATABASES LIKE 'Shop%';
```

Actual error output:

```
ERROR 1008 (HY000): Can't drop database 'shoptest'; database doesn't exist
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

Empty set (0.00 sec)
```

## 3. The name has a hyphen, not an underscore
<a id="3-hyphen-not-underscore"></a>

The database is shop-dev and the command says shop_dev. Without backticks DROP DATABASE shop-dev is syntax error 1064, which is how people end up trying an underscore.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1008 · The name has a hyphen, not an underscore
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE `shop-dev`;

-- [2] Reproduce · run as root · expect ERROR 1008
DROP DATABASE shop_dev;

-- [3] Check the cause · run as root
SELECT schema_name FROM information_schema.schemata WHERE schema_name LIKE 'shop_dev';

-- [4] Fix: run the corrected statement · run as root · expect no error
DROP DATABASE `shop-dev`;
SHOW DATABASES LIKE 'shop%';
```

Actual error output:

```
ERROR 1008 (HY000): Can't drop database 'shop_dev'; database doesn't exist
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

Empty set (0.00 sec)
```

## 4. orders is a table, not a database
<a id="4-table-name-instead-of-database"></a>

Only the orders table had to go, but the command was DROP DATABASE. Here it failed harmlessly. If a database named orders had existed, all of it would have been deleted.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1008 · orders is a table, not a database
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY);
CREATE TABLE shop.products (id INT PRIMARY KEY);

-- [2] Reproduce · run as root · expect ERROR 1008
DROP DATABASE orders;

-- [3] Check the cause · run as root
SELECT table_schema, table_name FROM information_schema.tables WHERE table_name = 'orders';

-- [4] Fix: run the corrected statement · run as root · expect no error
DROP TABLE shop.orders;
SHOW TABLES FROM shop;
```

Actual error output:

```
ERROR 1008 (HY000): Can't drop database 'orders'; database doesn't exist
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+----------------+
| Tables_in_shop |
+----------------+
| products       |
+----------------+
1 row in set (0.00 sec)
```

## 5. Database and table inside one pair of backticks
<a id="5-database-and-table-in-one-pair-of-backticks"></a>

One pair of backticks around shop.orders_old makes it a single name with a dot in it, so MySQL looked for a database called shop.orders_old. The quoted name in the error contains the dot too.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1008 · Database and table inside one pair of backticks
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders_old (id INT PRIMARY KEY);
CREATE TABLE shop.orders (id INT PRIMARY KEY);

-- [2] Reproduce · run as root · expect ERROR 1008
DROP DATABASE `shop.orders_old`;

-- [3] Check the cause · run as root
SELECT schema_name FROM information_schema.schemata WHERE schema_name IN ('shop', 'shop.orders_old');

-- [4] Fix: run the corrected statement · run as root · expect no error
DROP TABLE `shop`.`orders_old`;
SHOW TABLES FROM shop;
```

Actual error output:

```
ERROR 1008 (HY000): Can't drop database 'shop.orders_old'; database doesn't exist
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+----------------+
| Tables_in_shop |
+----------------+
| orders         |
+----------------+
1 row in set (0.00 sec)
```

## 6. A wildcard in DROP DATABASE
<a id="6-wildcard-for-many-databases"></a>

DROP DATABASE takes one exact name. test_% was searched for as it is written, percent sign included. A list such as DROP DATABASE a, b does not work either: it is syntax error 1064.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1008 · A wildcard in DROP DATABASE
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE test_1;
CREATE DATABASE test_2;

-- [2] Reproduce · run as root · expect ERROR 1008
DROP DATABASE `test_%`;

-- [3] Check the cause · run as root
SELECT CONCAT('DROP DATABASE `', schema_name, '`;') AS stmt FROM information_schema.schemata WHERE schema_name LIKE 'test\_%' ORDER BY schema_name;

-- [4] Fix: run the corrected statement · run as root · expect no error
DROP DATABASE `test_1`;
DROP DATABASE `test_2`;
SHOW DATABASES LIKE 'test%';
```

Actual error output:

```
ERROR 1008 (HY000): Can't drop database 'test_%'; database doesn't exist
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.01 sec)

Empty set (0.00 sec)
```

## 7. Dropping a user as if it were a schema
<a id="7-user-name-instead-of-database"></a>

In Oracle a user and its schema are the same thing. In MySQL they are separate: app_user is an account, and DROP SCHEMA only means DROP DATABASE.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1008 · Dropping a user as if it were a schema
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App#2027';
GRANT ALL ON shop.* TO 'app_user'@'%';

-- [2] Reproduce · run as root · expect ERROR 1008
DROP SCHEMA app_user;

-- [3] Check the cause · run as root
SELECT user, host FROM mysql.user WHERE user = 'app_user';
SHOW GRANTS FOR 'app_user'@'%';

-- [4] Fix: run the corrected statement · run as root · expect no error
DROP USER 'app_user'@'%';
DROP DATABASE shop;
SHOW DATABASES LIKE 'shop';
```

Actual error output:

```
ERROR 1008 (HY000): Can't drop database 'app_user'; database doesn't exist
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.01 sec)

Empty set (0.00 sec)
```

## 8. A dated name built without leading zeros
<a id="8-date-format-without-leading-zero"></a>

The backup is shop_20270101, but the script built shop_202711. %c and %e give month and day as 1 and 1. The script works in late December and breaks on January 1.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1008 · A dated name built without leading zeros
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop_20270101;

-- [2] Reproduce · run as root · expect ERROR 1008
SET @s = CONCAT('DROP DATABASE shop_', DATE_FORMAT('2027-01-01', '%Y%c%e'));
PREPARE st FROM @s;
EXECUTE st;

-- [3] Check the cause · run as root
SELECT DATE_FORMAT('2027-01-01', '%Y%c%e') AS in_script, DATE_FORMAT('2027-01-01', '%Y%m%d') AS padded;
SHOW DATABASES LIKE 'shop%';

-- [4] Fix: run the corrected statement · run as root · expect no error
SET @s = CONCAT('DROP DATABASE shop_', DATE_FORMAT('2027-01-01', '%Y%m%d'));
PREPARE st FROM @s;
EXECUTE st;
SHOW DATABASES LIKE 'shop%';
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
Statement prepared

ERROR 1008 (HY000): Can't drop database 'shop_202711'; database doesn't exist
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
Statement prepared

Query OK, 0 rows affected (0.00 sec)

Empty set (0.00 sec)
```

## 9. A cleanup procedure stops at the first missing database
<a id="9-cleanup-procedure-stops-halfway"></a>

The procedure drops every name in ops.drop_list. tenant_1 was already gone, so the procedure ended there and never reached tenant_2.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1008 · A cleanup procedure stops at the first missing database
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE ops;
CREATE TABLE ops.drop_list (id INT PRIMARY KEY, db_name VARCHAR(64));
INSERT INTO ops.drop_list VALUES (1, 'tenant_1'), (2, 'tenant_2');
CREATE DATABASE tenant_2;
DELIMITER //
CREATE PROCEDURE ops.drop_tenants()
BEGIN
  DECLARE i INT DEFAULT 1;
  WHILE i <= 2 DO
    SELECT CONCAT('DROP DATABASE `', db_name, '`') INTO @s FROM ops.drop_list WHERE id = i;
    PREPARE st FROM @s;
    EXECUTE st;
    SET i = i + 1;
  END WHILE;
END//
DELIMITER ;

-- [2] Reproduce · run as root · expect ERROR 1008
CALL ops.drop_tenants();

-- [3] Check the cause · run as root
SELECT d.id, d.db_name, s.schema_name IS NOT NULL AS still_there
FROM ops.drop_list d LEFT JOIN information_schema.schemata s ON s.schema_name = d.db_name
ORDER BY d.id;

-- [4] Fix · run as root
DROP PROCEDURE ops.drop_tenants;
DELIMITER //
CREATE PROCEDURE ops.drop_tenants()
BEGIN
  DECLARE i INT DEFAULT 1;
  WHILE i <= 2 DO
    SELECT CONCAT('DROP DATABASE IF EXISTS `', db_name, '`') INTO @s FROM ops.drop_list WHERE id = i;
    PREPARE st FROM @s;
    EXECUTE st;
    SET i = i + 1;
  END WHILE;
END//
DELIMITER ;

-- [5] After the fix · run as root · expect no error
CALL ops.drop_tenants();
SHOW DATABASES LIKE 'tenant%';
```

Actual error output:

```
ERROR 1008 (HY000): Can't drop database 'tenant_1'; database doesn't exist
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Empty set (0.00 sec)
```

## 10. Two sessions drop the same database
<a id="10-two-sessions-drop-at-once"></a>

Session A had read a table in shop_test and not committed, so both DROPs had to wait. When A committed, B dropped the database, and C then found nothing. The database existed when C started, so checking first would not have helped.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1008 · Two sessions drop the same database
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · expect ERROR 1008 · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as root
CREATE DATABASE IF NOT EXISTS shop_test;
CREATE TABLE IF NOT EXISTS shop_test.orders (id INT PRIMARY KEY);
START TRANSACTION;
SELECT COUNT(*) FROM shop_test.orders;
-- Session B · run as root · waits (lock / still running)
DROP DATABASE shop_test;
-- Session C · run as root · waits (lock / still running)
DROP DATABASE shop_test;
-- Session A · run as root
COMMIT;

-- [2] After the fix · expect no error · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as root
CREATE DATABASE IF NOT EXISTS shop_test;
CREATE TABLE IF NOT EXISTS shop_test.orders (id INT PRIMARY KEY);
START TRANSACTION;
SELECT COUNT(*) FROM shop_test.orders;
-- Session B · Fix · run as root · waits (lock / still running)
DROP DATABASE IF EXISTS shop_test;
-- Session C · Fix · run as root · waits (lock / still running)
DROP DATABASE IF EXISTS shop_test;
-- Session A · run as root
COMMIT;
-- Session A · Check · run as root
SHOW DATABASES LIKE 'shop%';
```

Actual error output:

```
[A] Query OK, 1 row affected (0.01 sec)

Query OK, 0 rows affected (0.01 sec)

Query OK, 0 rows affected (0.00 sec)

+----------+
| COUNT(*) |
+----------+
|        0 |
+----------+
1 row in set (0.00 sec)
[A] Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 1 row affected (3.72 sec)
[C] ERROR 1008 (HY000): Can't drop database 'shop_test'; database doesn't exist
```

After the fix:

```
[A] Query OK, 1 row affected (0.01 sec)

Query OK, 0 rows affected (0.01 sec)

Query OK, 0 rows affected (0.00 sec)

+----------+
| COUNT(*) |
+----------+
|        0 |
+----------+
1 row in set (0.00 sec)
[A] Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 1 row affected (3.72 sec)
[C] Query OK, 0 rows affected, 1 warning (1.81 sec)
[A] Empty set (0.00 sec)
```

## 11. Letter O typed instead of zero
<a id="11-letter-o-typed-for-zero"></a>

shop_O1 and shop_01 look almost the same in many fonts. The first has a capital O.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1008 · Letter O typed instead of zero
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop_01;

-- [2] Reproduce · run as root · expect ERROR 1008
DROP DATABASE shop_O1;

-- [3] Check the cause · run as root
SELECT schema_name, HEX(schema_name), HEX('shop_O1') FROM information_schema.schemata WHERE schema_name LIKE 'shop%';

-- [4] Fix: run the corrected statement · run as root · expect no error
DROP DATABASE shop_01;
SHOW DATABASES LIKE 'shop%';
```

Actual error output:

```
ERROR 1008 (HY000): Can't drop database 'shop_O1'; database doesn't exist
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

Empty set (0.00 sec)
```

## 12. A space in front of the stored name
<a id="12-space-in-front-of-the-name"></a>

The database was created with a space right after the opening backtick. In SHOW DATABASES it looks like a slightly shifted shop_test. MySQL 8.4 accepted the space at the front; at the end it was refused with 1102.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1008 · A space in front of the stored name
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE ` shop_test`;

-- [2] Reproduce · run as root · expect ERROR 1008
DROP DATABASE shop_test;

-- [3] Check the cause · run as root
SELECT CONCAT('[', schema_name, ']') AS name, CHAR_LENGTH(schema_name) AS len FROM information_schema.schemata WHERE schema_name LIKE '%shop_test%';

-- [4] Fix: run the corrected statement · run as root · expect no error
DROP DATABASE ` shop_test`;
SHOW DATABASES LIKE '%shop%';
```

Actual error output:

```
ERROR 1008 (HY000): Can't drop database 'shop_test'; database doesn't exist
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Empty set (0.00 sec)
```

## 13. Same-looking name, different Unicode characters
<a id="13-name-with-decomposed-characters"></a>

The error shows the name you can see in the list. The server has 상점 as 2 characters, while the script has it split into 6 smaller ones (NFD). Names taken from macOS file names are a known source. Accented letters such as é can be split the same way.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1008 · Same-looking name, different Unicode characters
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE `상점`;

-- [2] Reproduce · run as root · expect ERROR 1008
DROP DATABASE `상점`;

-- [3] Check the cause · run as root
SELECT schema_name, CHAR_LENGTH(schema_name) AS in_server, CHAR_LENGTH('상점') AS in_script FROM information_schema.schemata WHERE schema_name = '상점';

-- [4] Fix: run the corrected statement · run as root · expect no error
DROP DATABASE `상점`;
SHOW DATABASES LIKE '상점';
```

Actual error output:

```
ERROR 1008 (HY000): Can't drop database '상점'; database doesn't exist
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Empty set (0.00 sec)
```

---
Source: [ErrorFixLab — 1008](https://errorfixlab.96ssg.com/en/mysql-1008/). Outputs are copied from the verification run, not written by hand.
