# MySQL ERROR 1046 (3D000): No database selected

This connection has no current database, and at least one name in the statement has no database in front of it.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-31

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1046/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1046/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1046/)

## Causes

1. [Running a script or dump that has no USE line](#1-script-without-use)
2. [The app connects without naming a database](#2-app-connects-without-a-database)
3. [SELECT with only the table name](#3-select-without-db)
4. [USE ran on a different connection (pool, new tab)](#4-use-ran-on-another-connection)
5. [USE failed earlier and the script kept going](#5-use-failed-and-the-script-went-on)
6. [Dropping and recreating the database you are in](#6-database-dropped-and-recreated)
7. [SHOW TABLES right after logging in](#7-show-tables)
8. [One joined table is missing the database name](#8-joined-table-without-database-name)
9. [Calling a function MySQL does not have (Oracle NVL)](#9-function-that-mysql-does-not-have)
10. [A space between SUM and the parenthesis](#10-space-before-the-parenthesis)
11. [A mistyped WITH name](#11-cte-name-typo)
12. [Querying a system view without information_schema](#12-system-view-without-schema)
13. [DELETE … JOIN through an alias, with every table qualified](#13-delete-join-with-an-alias)
14. [DROP TABLE IF EXISTS fails too](#14-drop-table-if-exists)
15. [The new name of a backup table has no database](#15-backup-copy-of-a-table)
16. [RENAME TABLE with an unqualified new name](#16-rename-table-target)
17. [Creating a temporary table](#17-temporary-table)
18. [CREATE VIEW without a database, even when the table is qualified](#18-create-view-qualified-table)
19. [The trigger name has no database](#19-create-trigger-name)
20. [CALL with only the procedure name](#20-call-procedure)
21. [GRANT … ON * without a database name](#21-grant-on-star)
22. [ALTER DATABASE without a name](#22-alter-database-without-a-name)

## 1. Running a script or dump that has no USE line
<a id="1-script-without-use"></a>

The script starts with CREATE TABLE orders (...). The database shop exists, but this connection never selected it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1046 · Running a script or dump that has no USE line
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;

-- [2] Reproduce · run as root · expect ERROR 1046
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));

-- [3] Check the cause · run as root
SELECT DATABASE();
SHOW DATABASES LIKE 'shop';

-- [4] Fix: run the corrected statement · run as root · expect no error
USE shop;
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));
SELECT DATABASE();
```

Actual error output:

```
ERROR 1046 (3D000): No database selected
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

+------------+
| DATABASE() |
+------------+
| shop       |
+------------+
1 row in set (0.00 sec)
```

## 2. The app connects without naming a database
<a id="2-app-connects-without-a-database"></a>

app_user has the right password and ALL privileges on shop.*. The connection did not name a database, so its first query, SELECT id, amount FROM orders, failed. Having privileges on a database does not select it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1046 · The app connects without naming a database
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));
INSERT INTO shop.orders VALUES (1, 1, 100.00), (2, 1, 50.00);
CREATE USER app_user IDENTIFIED BY 'app_pw';
GRANT ALL ON shop.* TO app_user;

-- [2] Reproduce · run as app_user · expect ERROR 1046
-- $ mysql -h 127.0.0.1 -u app_user -p'app_pw'
SELECT id, amount FROM orders;

-- [3] Check the cause · run as root
SHOW GRANTS FOR app_user;
SELECT table_schema, table_name FROM information_schema.tables WHERE table_name = 'orders';

-- [4] Fix: run the corrected statement · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'app_pw' shop
SELECT DATABASE();
SELECT id, amount FROM orders;
```

Actual error output:

```
ERROR 1046 (3D000): No database selected
```

After the fix:

```
+------------+
| DATABASE() |
+------------+
| shop       |
+------------+
1 row in set (0.00 sec)

+----+--------+
| id | amount |
+----+--------+
|  1 | 100.00 |
|  2 |  50.00 |
+----+--------+
2 rows in set (0.00 sec)
```

## 3. SELECT with only the table name
<a id="3-select-without-db"></a>

SELECT * FROM orders failed even though shop.orders has rows.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1046 · SELECT with only the table name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));
INSERT INTO shop.orders VALUES (1, 1, 100.00), (2, 1, 50.00);

-- [2] Reproduce · run as root · expect ERROR 1046
SELECT * FROM orders;

-- [3] Check the cause · run as root
SELECT DATABASE();
SELECT table_schema, table_name FROM information_schema.tables WHERE table_name = 'orders';

-- [4] Fix: run the corrected statement · run as root · expect no error
SELECT * FROM shop.orders;
```

Actual error output:

```
ERROR 1046 (3D000): No database selected
```

After the fix:

```
+----+-------------+--------+
| id | customer_id | amount |
+----+-------------+--------+
|  1 |           1 | 100.00 |
|  2 |           1 |  50.00 |
+----+-------------+--------+
2 rows in set (0.00 sec)
```

## 4. USE ran on a different connection (pool, new tab)
<a id="4-use-ran-on-another-connection"></a>

Connection A ran USE shop, and its DATABASE() is shop. Connection B still had NULL, and the SELECT on B failed with 1046. USE only affects the connection that runs it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1046 · USE ran on a different connection (pool, new tab)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));
INSERT INTO shop.orders VALUES (1, 1, 100.00), (2, 1, 50.00);

-- [2] Reproduce · expect ERROR 1046 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as root
USE shop;
SELECT DATABASE();
-- Session B · run as root
SELECT DATABASE();
-- Session B · run as root
SELECT id, amount FROM orders;

-- [3] Check the cause · run as root
SELECT DATABASE();

-- [4] Fix: run the corrected statement · run as root · expect no error
SELECT id, amount FROM shop.orders;
```

Actual error output:

```
[A] +------------+
| DATABASE() |
+------------+
| shop       |
+------------+
1 row in set (0.00 sec)
[B] +------------+
| DATABASE() |
+------------+
| NULL       |
+------------+
1 row in set (0.00 sec)
[B] ERROR 1046 (3D000): No database selected
```

After the fix:

```
+----+--------+
| id | amount |
+----+--------+
|  1 | 100.00 |
|  2 |  50.00 |
+----+--------+
2 rows in set (0.01 sec)
```

## 5. USE failed earlier and the script kept going
<a id="5-use-failed-and-the-script-went-on"></a>

USE shpo; is a typo and failed first with 1049 (Unknown database). The CREATE TABLE after it then failed with 1046. This run used --force, which continues after errors.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1046 · USE failed earlier and the script kept going
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;

-- [2] Reproduce · run as root · expect ERROR 1046
USE shpo;
CREATE TABLE orders (id INT PRIMARY KEY, amount DECIMAL(10,2));

-- [3] Check the cause · run as root
SELECT DATABASE();
SHOW DATABASES LIKE 'sh%';

-- [4] Fix: run the corrected statement · run as root · expect no error
USE shop;
CREATE TABLE orders (id INT PRIMARY KEY, amount DECIMAL(10,2));
SHOW TABLES;
```

Actual error output:

```
ERROR 1049 (42000): Unknown database 'shpo'
ERROR 1046 (3D000): No database selected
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

## 6. Dropping and recreating the database you are in
<a id="6-database-dropped-and-recreated"></a>

The script did run USE shop, but CREATE TABLE failed after DROP DATABASE shop; CREATE DATABASE shop;. Dropping the selected database clears the selection, and creating it again under the same name does not bring it back.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1046 · Dropping and recreating the database you are in
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;

-- [2] Reproduce · run as root · expect ERROR 1046
USE shop;
DROP DATABASE shop;
CREATE DATABASE shop;
CREATE TABLE orders (id INT PRIMARY KEY, amount DECIMAL(10,2));

-- [3] Check the cause · run as root
USE shop;
SELECT DATABASE();
DROP DATABASE shop;
SELECT DATABASE();
CREATE DATABASE shop;
SELECT DATABASE();

-- [4] Fix: run the corrected statement · run as root · expect no error
DROP DATABASE shop;
CREATE DATABASE shop;
USE shop;
CREATE TABLE orders (id INT PRIMARY KEY, amount DECIMAL(10,2));
SHOW TABLES;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

ERROR 1046 (3D000): No database selected
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 0 rows affected (0.02 sec)

+----------------+
| Tables_in_shop |
+----------------+
| orders         |
+----------------+
1 row in set (0.00 sec)
```

## 7. SHOW TABLES right after logging in
<a id="7-show-tables"></a>

SHOW TABLES; failed because MySQL does not know which database to list.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1046 · SHOW TABLES right after logging in
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));
INSERT INTO shop.orders VALUES (1, 1, 100.00), (2, 1, 50.00);
CREATE TABLE shop.customers (id INT PRIMARY KEY, name VARCHAR(20));
INSERT INTO shop.customers VALUES (1, 'Kim');

-- [2] Reproduce · run as root · expect ERROR 1046
SHOW TABLES;

-- [3] Check the cause · run as root
SHOW DATABASES;

-- [4] Fix: run the corrected statement · run as root · expect no error
SHOW TABLES FROM shop;
```

Actual error output:

```
ERROR 1046 (3D000): No database selected
```

After the fix:

```
+----------------+
| Tables_in_shop |
+----------------+
| customers      |
| orders         |
+----------------+
2 rows in set (0.00 sec)
```

## 8. One joined table is missing the database name
<a id="8-joined-table-without-database-name"></a>

shop.orders has the prefix, customers does not. MySQL does not look for the second table in the database of the first.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1046 · One joined table is missing the database name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));
INSERT INTO shop.orders VALUES (1, 1, 100.00), (2, 1, 50.00);
CREATE TABLE shop.customers (id INT PRIMARY KEY, name VARCHAR(20));
INSERT INTO shop.customers VALUES (1, 'Kim');

-- [2] Reproduce · run as root · expect ERROR 1046
SELECT o.id, c.name, o.amount
FROM shop.orders o
JOIN customers c ON c.id = o.customer_id;

-- [3] Check the cause · run as root
SELECT table_schema, table_name FROM information_schema.tables
WHERE table_name IN ('orders', 'customers') ORDER BY table_name;

-- [4] Fix: run the corrected statement · run as root · expect no error
SELECT o.id, c.name, o.amount
FROM shop.orders o
JOIN shop.customers c ON c.id = o.customer_id
ORDER BY o.id;
```

Actual error output:

```
ERROR 1046 (3D000): No database selected
```

After the fix:

```
+----+------+--------+
| id | name | amount |
+----+------+--------+
|  1 | Kim  | 100.00 |
|  2 | Kim  |  50.00 |
+----+------+--------+
2 rows in set (0.00 sec)
```

## 9. Calling a function MySQL does not have (Oracle NVL)
<a id="9-function-that-mysql-does-not-have"></a>

The table is correctly written as shop.orders; the error comes from NVL(amount, 0). A name that is not a built-in function is looked up as a stored function in the current database, and there is none. In a separate run after USE shop, the same call gave 1305 FUNCTION shop.NVL does not exist.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1046 · Calling a function MySQL does not have (Oracle NVL)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));
INSERT INTO shop.orders VALUES (1, 1, 100.00), (2, 1, NULL);

-- [2] Reproduce · run as root · expect ERROR 1046
SELECT id, NVL(amount, 0) AS amount FROM shop.orders;

-- [3] Check the cause · run as root
SELECT COUNT(*) AS nvl_functions FROM information_schema.routines WHERE routine_name = 'NVL';

-- [4] Fix: run the corrected statement · run as root · expect no error
SELECT id, IFNULL(amount, 0) AS amount FROM shop.orders;
```

Actual error output:

```
ERROR 1046 (3D000): No database selected
```

After the fix:

```
+----+--------+
| id | amount |
+----+--------+
|  1 | 100.00 |
|  2 |   0.00 |
+----+--------+
2 rows in set (0.00 sec)
```

## 10. A space between SUM and the parenthesis
<a id="10-space-before-the-parenthesis"></a>

SUM (amount) is read as a call to a stored function instead of the built-in, so it failed with 1046. In a separate run after USE shop, it became 1630 FUNCTION shop.SUM does not exist.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1046 · A space between SUM and the parenthesis
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));
INSERT INTO shop.orders VALUES (1, 1, 100.00), (2, 1, 50.00);

-- [2] Reproduce · run as root · expect ERROR 1046
SELECT SUM (amount) AS total FROM shop.orders;

-- [3] Check the cause · run as root
SELECT @@sql_mode LIKE '%IGNORE_SPACE%' AS ignore_space;

-- [4] Fix: run the corrected statement · run as root · expect no error
SELECT SUM(amount) AS total FROM shop.orders;
```

Actual error output:

```
ERROR 1046 (3D000): No database selected
```

After the fix:

```
+--------+
| total  |
+--------+
| 150.00 |
+--------+
1 row in set (0.00 sec)
```

## 11. A mistyped WITH name
<a id="11-cte-name-typo"></a>

The query defines WITH totals AS (...) but reads FROM total. That name is not in the WITH clause, so MySQL treats it as a table, and with no database selected the result is 1046.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1046 · A mistyped WITH name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));
INSERT INTO shop.orders VALUES (1, 1, 100.00), (2, 1, 50.00);

-- [2] Reproduce · run as root · expect ERROR 1046
WITH totals AS (
  SELECT customer_id, SUM(amount) AS total FROM shop.orders GROUP BY customer_id
)
SELECT * FROM total;

-- [3] Check the cause · run as root
SELECT table_schema, table_name FROM information_schema.tables WHERE table_name IN ('total', 'totals');
SELECT DATABASE();

-- [4] Fix: run the corrected statement · run as root · expect no error
WITH totals AS (
  SELECT customer_id, SUM(amount) AS total FROM shop.orders GROUP BY customer_id
)
SELECT * FROM totals;
```

Actual error output:

```
ERROR 1046 (3D000): No database selected
```

After the fix:

```
+-------------+--------+
| customer_id | total  |
+-------------+--------+
|           1 | 150.00 |
+-------------+--------+
1 row in set (0.00 sec)
```

## 12. Querying a system view without information_schema
<a id="12-system-view-without-schema"></a>

FROM tables fails even for a system view, because those views live in a database of their own, information_schema.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1046 · Querying a system view without information_schema
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));
INSERT INTO shop.orders VALUES (1, 1, 100.00), (2, 1, 50.00);

-- [2] Reproduce · run as root · expect ERROR 1046
SELECT table_name, engine FROM tables WHERE table_schema = 'shop';

-- [3] Check the cause · run as root
SELECT table_schema, table_name FROM information_schema.tables WHERE table_name = 'TABLES';

-- [4] Fix: run the corrected statement · run as root · expect no error
SELECT table_name, engine FROM information_schema.tables WHERE table_schema = 'shop';
```

Actual error output:

```
ERROR 1046 (3D000): No database selected
```

After the fix:

```
+------------+--------+
| TABLE_NAME | ENGINE |
+------------+--------+
| orders     | InnoDB |
+------------+--------+
1 row in set (0.00 sec)
```

## 13. DELETE … JOIN through an alias, with every table qualified
<a id="13-delete-join-with-an-alias"></a>

Both tables have shop. in front, yet DELETE o FROM shop.orders o LEFT JOIN ... failed with 1046. A SELECT with the same FROM and JOIN worked.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1046 · DELETE … JOIN through an alias, with every table qualified
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));
INSERT INTO shop.orders VALUES (1, 1, 100.00), (2, 1, 50.00);
CREATE TABLE shop.customers (id INT PRIMARY KEY, name VARCHAR(20));
INSERT INTO shop.customers VALUES (1, 'Kim');
INSERT INTO shop.orders VALUES (3, 9, 70.00);

-- [2] Reproduce · run as root · expect ERROR 1046
DELETE o
FROM shop.orders o
LEFT JOIN shop.customers c ON c.id = o.customer_id
WHERE c.id IS NULL;

-- [3] Check the cause · run as root
SELECT DATABASE();
SELECT o.id, o.customer_id FROM shop.orders o
LEFT JOIN shop.customers c ON c.id = o.customer_id
WHERE c.id IS NULL;

-- [4] Fix: run the corrected statement · run as root · expect no error
DELETE shop.orders
FROM shop.orders
LEFT JOIN shop.customers c ON c.id = shop.orders.customer_id
WHERE c.id IS NULL;
SELECT id, customer_id FROM shop.orders;
```

Actual error output:

```
ERROR 1046 (3D000): No database selected
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+-------------+
| id | customer_id |
+----+-------------+
|  1 |           1 |
|  2 |           1 |
+----+-------------+
2 rows in set (0.00 sec)
```

## 14. DROP TABLE IF EXISTS fails too
<a id="14-drop-table-if-exists"></a>

IF EXISTS only covers a table that is not there. MySQL still has to know which database to look in. Dumps usually begin with this statement, so an import can fail from its first line.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1046 · DROP TABLE IF EXISTS fails too
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));
INSERT INTO shop.orders VALUES (1, 1, 100.00), (2, 1, 50.00);

-- [2] Reproduce · run as root · expect ERROR 1046
DROP TABLE IF EXISTS orders;

-- [3] Check the cause · run as root
SELECT DATABASE();
SELECT table_schema, table_name FROM information_schema.tables WHERE table_name = 'orders';

-- [4] Fix: run the corrected statement · run as root · expect no error
DROP TABLE IF EXISTS shop.orders;
SHOW TABLES FROM shop;
```

Actual error output:

```
ERROR 1046 (3D000): No database selected
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

Empty set (0.00 sec)
```

## 15. The new name of a backup table has no database
<a id="15-backup-copy-of-a-table"></a>

In CREATE TABLE orders_backup AS SELECT * FROM shop.orders, the source is qualified and the new table is not. MySQL does not put the copy next to its source.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1046 · The new name of a backup table has no database
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));
INSERT INTO shop.orders VALUES (1, 1, 100.00), (2, 1, 50.00);

-- [2] Reproduce · run as root · expect ERROR 1046
CREATE TABLE orders_backup AS SELECT * FROM shop.orders;

-- [3] Check the cause · run as root
SELECT DATABASE();

-- [4] Fix: run the corrected statement · run as root · expect no error
CREATE TABLE shop.orders_backup AS SELECT * FROM shop.orders;
SELECT COUNT(*) FROM shop.orders_backup;
```

Actual error output:

```
ERROR 1046 (3D000): No database selected
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----------+
| COUNT(*) |
+----------+
|        2 |
+----------+
1 row in set (0.00 sec)
```

## 16. RENAME TABLE with an unqualified new name
<a id="16-rename-table-target"></a>

RENAME TABLE shop.orders TO orders_old failed because of the name after TO, which needs its own database.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1046 · RENAME TABLE with an unqualified new name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));
INSERT INTO shop.orders VALUES (1, 1, 100.00), (2, 1, 50.00);

-- [2] Reproduce · run as root · expect ERROR 1046
RENAME TABLE shop.orders TO orders_old;

-- [3] Check the cause · run as root
SELECT DATABASE();
SHOW TABLES FROM shop;

-- [4] Fix: run the corrected statement · run as root · expect no error
RENAME TABLE shop.orders TO shop.orders_old;
SHOW TABLES FROM shop;
```

Actual error output:

```
ERROR 1046 (3D000): No database selected
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+----------------+
| Tables_in_shop |
+----------------+
| orders_old     |
+----------------+
1 row in set (0.00 sec)
```

## 17. Creating a temporary table
<a id="17-temporary-table"></a>

Temporary tables belong to a database as well, so CREATE TEMPORARY TABLE big_orders failed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1046 · Creating a temporary table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));
INSERT INTO shop.orders VALUES (1, 1, 100.00), (2, 1, 50.00);

-- [2] Reproduce · run as root · expect ERROR 1046
CREATE TEMPORARY TABLE big_orders AS
SELECT id, amount FROM shop.orders WHERE amount >= 100;

-- [3] Check the cause · run as root
SELECT DATABASE();

-- [4] Fix: run the corrected statement · run as root · expect no error
CREATE TEMPORARY TABLE shop.big_orders AS
SELECT id, amount FROM shop.orders WHERE amount >= 100;
SELECT * FROM shop.big_orders;
```

Actual error output:

```
ERROR 1046 (3D000): No database selected
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)
Records: 1  Duplicates: 0  Warnings: 0

+----+--------+
| id | amount |
+----+--------+
|  1 | 100.00 |
+----+--------+
1 row in set (0.00 sec)
```

## 18. CREATE VIEW without a database, even when the table is qualified
<a id="18-create-view-qualified-table"></a>

The SELECT inside the view uses shop.orders, but CREATE VIEW order_summary failed. The view itself needs a database to live in.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1046 · CREATE VIEW without a database, even when the table is qualified
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));
INSERT INTO shop.orders VALUES (1, 1, 100.00), (2, 1, 50.00);

-- [2] Reproduce · run as root · expect ERROR 1046
CREATE VIEW order_summary AS
SELECT customer_id, SUM(amount) AS total FROM shop.orders GROUP BY customer_id;

-- [3] Check the cause · run as root
SELECT DATABASE();
SELECT table_schema, table_name FROM information_schema.views WHERE table_name = 'order_summary';

-- [4] Fix: run the corrected statement · run as root · expect no error
CREATE VIEW shop.order_summary AS
SELECT customer_id, SUM(amount) AS total FROM shop.orders GROUP BY customer_id;
SELECT * FROM shop.order_summary;
```

Actual error output:

```
ERROR 1046 (3D000): No database selected
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+-------------+--------+
| customer_id | total  |
+-------------+--------+
|           1 | 150.00 |
+-------------+--------+
1 row in set (0.00 sec)
```

## 19. The trigger name has no database
<a id="19-create-trigger-name"></a>

The statement says ON shop.orders, but the trigger name orders_no_negative has no database.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1046 · The trigger name has no database
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));
INSERT INTO shop.orders VALUES (1, 1, 100.00), (2, 1, 50.00);

-- [2] Reproduce · run as root · expect ERROR 1046
CREATE TRIGGER orders_no_negative BEFORE INSERT ON shop.orders
FOR EACH ROW SET NEW.amount = GREATEST(NEW.amount, 0);

-- [3] Check the cause · run as root
SELECT DATABASE();
SHOW TRIGGERS FROM shop;

-- [4] Fix: run the corrected statement · run as root · expect no error
CREATE TRIGGER shop.orders_no_negative BEFORE INSERT ON shop.orders
FOR EACH ROW SET NEW.amount = GREATEST(NEW.amount, 0);
SELECT trigger_schema, trigger_name, event_object_table
FROM information_schema.triggers WHERE trigger_schema = 'shop';
```

Actual error output:

```
ERROR 1046 (3D000): No database selected
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+----------------+--------------------+--------------------+
| TRIGGER_SCHEMA | TRIGGER_NAME       | EVENT_OBJECT_TABLE |
+----------------+--------------------+--------------------+
| shop           | orders_no_negative | orders             |
+----------------+--------------------+--------------------+
1 row in set (0.00 sec)
```

## 20. CALL with only the procedure name
<a id="20-call-procedure"></a>

CALL order_count() failed because a procedure belongs to a database too.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1046 · CALL with only the procedure name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));
INSERT INTO shop.orders VALUES (1, 1, 100.00), (2, 1, 50.00);
CREATE PROCEDURE shop.order_count()
  SELECT COUNT(*) AS cnt FROM orders;

-- [2] Reproduce · run as root · expect ERROR 1046
CALL order_count();

-- [3] Check the cause · run as root
SELECT routine_schema, routine_name, routine_type
FROM information_schema.routines WHERE routine_name = 'order_count';

-- [4] Fix: run the corrected statement · run as root · expect no error
CALL shop.order_count();
SELECT DATABASE();
```

Actual error output:

```
ERROR 1046 (3D000): No database selected
```

After the fix:

```
+-----+
| cnt |
+-----+
|   2 |
+-----+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+------------+
| DATABASE() |
+------------+
| NULL       |
+------------+
1 row in set (0.00 sec)
```

## 21. GRANT … ON * without a database name
<a id="21-grant-on-star"></a>

ON * does not mean every database. It means the currently selected one, and here there was none.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1046 · GRANT … ON * without a database name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));
INSERT INTO shop.orders VALUES (1, 1, 100.00), (2, 1, 50.00);
CREATE USER app_user IDENTIFIED BY 'app_pw';

-- [2] Reproduce · run as root · expect ERROR 1046
GRANT SELECT, INSERT ON * TO app_user;

-- [3] Check the cause · run as root
SELECT DATABASE();
SHOW GRANTS FOR app_user;

-- [4] Fix: run the corrected statement · run as root · expect no error
GRANT SELECT, INSERT ON shop.* TO app_user;
SHOW GRANTS FOR app_user;
```

Actual error output:

```
ERROR 1046 (3D000): No database selected
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+----------------------------------------------------+
| Grants for app_user@%                              |
+----------------------------------------------------+
| GRANT USAGE ON *.* TO `app_user`@`%`               |
| GRANT SELECT, INSERT ON `shop`.* TO `app_user`@`%` |
+----------------------------------------------------+
2 rows in set (0.00 sec)
```

## 22. ALTER DATABASE without a name
<a id="22-alter-database-without-a-name"></a>

Without a name, ALTER DATABASE CHARACTER SET utf8mb4 changes the selected database, and none was selected.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1046 · ALTER DATABASE without a name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop CHARACTER SET latin1;

-- [2] Reproduce · run as root · expect ERROR 1046
ALTER DATABASE CHARACTER SET utf8mb4;

-- [3] Check the cause · run as root
SELECT DATABASE();
SELECT schema_name, default_character_set_name
FROM information_schema.schemata WHERE schema_name = 'shop';

-- [4] Fix: run the corrected statement · run as root · expect no error
ALTER DATABASE shop CHARACTER SET utf8mb4;
SELECT schema_name, default_character_set_name
FROM information_schema.schemata WHERE schema_name = 'shop';
```

Actual error output:

```
ERROR 1046 (3D000): No database selected
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+-------------+----------------------------+
| SCHEMA_NAME | DEFAULT_CHARACTER_SET_NAME |
+-------------+----------------------------+
| shop        | utf8mb4                    |
+-------------+----------------------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1046](https://errorfixlab.96ssg.com/en/mysql-1046/). Outputs are copied from the verification run, not written by hand.
