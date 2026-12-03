# MySQL ERROR 1044 (42000): Access denied for user 'lab_b'@'%' to database 'shop'

The account is valid, but it has no privilege on that database (including the one named in the connection settings) for what it tried to do.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1044/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1044/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1044/)

## Causes

1. [USE on a database the account has no grant for](#1-use-database-no-grant)
2. [Wrong database name when connecting (JDBC URL, -D, DB_NAME)](#2-connect-wrong-database-name)
3. [CREATE DATABASE without the global CREATE privilege](#3-create-database-no-privilege)
4. [LOCK TABLES with only SELECT (mysqldump error)](#4-lock-tables-no-privilege)

## 1. USE on a database the account has no grant for
<a id="1-use-database-no-grant"></a>

lab_b only had privileges on its own database. USE shop failed with ERROR 1044 (42000): Access denied for user 'lab_b'@'%' to database 'shop'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1044 · USE on a database the account has no grant for
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount DECIMAL(10,2));
INSERT INTO shop.orders VALUES (1, 100.00);

-- [2] Reproduce · run as lab_b · expect ERROR 1044
USE shop;

-- [3] Check · run as root
SHOW GRANTS FOR lab_b;

-- [4] Fix · run as root
GRANT SELECT ON shop.* TO lab_b;

-- [5] After the fix · run as lab_b · expect no error
USE shop;
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1044 (42000): Access denied for user 'lab_b'@'%' to database 'shop'
```

After the fix:

```
+----+--------+
| id | amount |
+----+--------+
|  1 | 100.00 |
+----+--------+
1 row in set (0.00 sec)
```

## 2. Wrong database name when connecting (JDBC URL, -D, DB_NAME)
<a id="2-connect-wrong-database-name"></a>

app_user had ALL ON shop.*, but the connection asked for database shop_db. The login was refused with Access denied for user 'app_user'@'%' to database 'shop_db', which is what an app sees when the database name in its connection settings is wrong.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1044 · Wrong database name when connecting (JDBC URL, -D, DB_NAME)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount DECIMAL(10,2));
INSERT INTO shop.orders VALUES (1, 100.00);
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';

-- [2] Reproduce · run as app_user · expect ERROR 1044
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop_db
SELECT * FROM orders;

-- [3] Check · run as root
SHOW DATABASES LIKE 'shop%';
SHOW GRANTS FOR 'app_user'@'%';

-- [4] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1044 (42000): Access denied for user 'app_user'@'%' to database 'shop_db'
```

After the fix:

```
+----+--------+
| id | amount |
+----+--------+
|  1 | 100.00 |
+----+--------+
1 row in set (0.00 sec)
```

## 3. CREATE DATABASE without the global CREATE privilege
<a id="3-create-database-no-privilege"></a>

CREATE DATABASE report as lab_b failed with ERROR 1044 for database 'report'. Creating a new database needs CREATE on that database name, which lab_b did not have.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1044 · CREATE DATABASE without the global CREATE privilege
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_b · expect ERROR 1044
CREATE DATABASE report;

-- [2] Fix · run as root
CREATE DATABASE report;
GRANT ALL ON report.* TO lab_b;

-- [3] After the fix · run as lab_b · expect no error
CREATE TABLE report.daily (d DATE PRIMARY KEY, total INT);
SHOW TABLES FROM report;
```

Actual error output:

```
ERROR 1044 (42000): Access denied for user 'lab_b'@'%' to database 'report'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+------------------+
| Tables_in_report |
+------------------+
| daily            |
+------------------+
1 row in set (0.00 sec)
```

## 4. LOCK TABLES with only SELECT (mysqldump error)
<a id="4-lock-tables-no-privilege"></a>

lab_b had SELECT on shop.*, but LOCK TABLES shop.orders READ failed with ERROR 1044. This is the same check that makes mysqldump stop with when using LOCK TABLES, because mysqldump locks tables by default.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1044 · LOCK TABLES with only SELECT (mysqldump error)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount DECIMAL(10,2));
GRANT SELECT ON shop.* TO lab_b;

-- [2] Reproduce · run as lab_b · expect ERROR 1044
LOCK TABLES shop.orders READ;

-- [3] Check · run as root
SHOW GRANTS FOR lab_b;

-- [4] Fix · run as root
GRANT LOCK TABLES ON shop.* TO lab_b;

-- [5] After the fix · run as lab_b · expect no error
LOCK TABLES shop.orders READ;
UNLOCK TABLES;
```

Actual error output:

```
ERROR 1044 (42000): Access denied for user 'lab_b'@'%' to database 'shop'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

---
Source: [ErrorFixLab — 1044](https://errorfixlab.96ssg.com/en/mysql-1044/). Outputs are copied from the verification run, not written by hand.
