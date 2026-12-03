# MySQL ERROR 1049 (42000): Unknown database

No database with exactly that name exists on this server.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1049/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1049/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1049/)

## Causes

1. [Typo in the database name](#1-database-name-typo)
2. [App connects to a database that does not exist on this server yet (new server, not restored)](#2-connect-database-not-created)
3. [Different upper/lower case on Linux](#3-case-sensitive-name)
4. [The database does not exist on this server yet](#4-database-not-created)

## 1. Typo in the database name
<a id="1-database-name-typo"></a>

USE shpo; failed with ERROR 1049: Unknown database 'shpo'. SHOW DATABASES listed shop, not shpo.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1049 · Typo in the database name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;

-- [2] Reproduce · run as root · expect ERROR 1049
USE shpo;

-- [3] Check · run as root
SHOW DATABASES;

-- [4] After the fix · run as root · expect no error
USE shop;
SELECT DATABASE();
```

Actual error output:

```
ERROR 1049 (42000): Unknown database 'shpo'
```

After the fix:

```
+------------+
| DATABASE() |
+------------+
| shop       |
+------------+
1 row in set (0.00 sec)
```

## 2. App connects to a database that does not exist on this server yet (new server, not restored)
<a id="2-connect-database-not-created"></a>

app_user had ALL ON shop.* and its connection settings named the database shop, but shop had not been created on this server (think of a new server where accounts were set up before the data was restored). The login itself failed with Unknown database 'shop'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1049 · App connects to a database that does not exist on this server yet (new server, not restored)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';

-- [2] Reproduce · run as app_user · expect ERROR 1049
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT DATABASE();

-- [3] Check · run as root
SHOW DATABASES;
SHOW GRANTS FOR 'app_user'@'%';

-- [4] Fix · run as root
CREATE DATABASE shop;

-- [5] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT DATABASE();
```

Actual error output:

```
ERROR 1049 (42000): Unknown database 'shop'
```

After the fix:

```
+------------+
| DATABASE() |
+------------+
| shop       |
+------------+
1 row in set (0.00 sec)
```

## 3. Different upper/lower case on Linux
<a id="3-case-sensitive-name"></a>

The database was created as shop, and USE Shop; failed with Unknown database 'Shop'. On this server @@lower_case_table_names was 0 and @@version_compile_os was Linux, so database names are case-sensitive.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1049 · Different upper/lower case on Linux
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;

-- [2] Reproduce · run as root · expect ERROR 1049
USE Shop;

-- [3] Check · run as root
SELECT @@lower_case_table_names, @@version_compile_os;
SHOW DATABASES LIKE 'shop';

-- [4] After the fix · run as root · expect no error
USE shop;
SELECT DATABASE();
```

Actual error output:

```
ERROR 1049 (42000): Unknown database 'Shop'
```

After the fix:

```
+------------+
| DATABASE() |
+------------+
| shop       |
+------------+
1 row in set (0.00 sec)
```

## 4. The database does not exist on this server yet
<a id="4-database-not-created"></a>

CREATE TABLE shop_dev.orders (...) failed with Unknown database 'shop_dev'. Only shop existed; CREATE TABLE does not create the database for you.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1049 · The database does not exist on this server yet
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;

-- [2] Reproduce · run as root · expect ERROR 1049
CREATE TABLE shop_dev.orders (id INT PRIMARY KEY, amount DECIMAL(10,2));

-- [3] Fix · run as root
CREATE DATABASE IF NOT EXISTS shop_dev;

-- [4] After the fix · run as root · expect no error
CREATE TABLE shop_dev.orders (id INT PRIMARY KEY, amount DECIMAL(10,2));
```

Actual error output:

```
ERROR 1049 (42000): Unknown database 'shop_dev'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
```

---
Source: [ErrorFixLab — 1049](https://errorfixlab.96ssg.com/en/mysql-1049/). Outputs are copied from the verification run, not written by hand.
