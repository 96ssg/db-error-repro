# MySQL ERROR 1046 (3D000): No database selected

The session has no current database, and the statement names a table or view without a database prefix.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1046/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1046/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1046/)

## Causes

1. [Running a script or dump that has no USE line](#1-script-without-use)
2. [SELECT with only the table name](#2-select-without-db)
3. [CREATE VIEW without a database, even when the table is qualified](#3-create-view-qualified-table)

## 1. Running a script or dump that has no USE line
<a id="1-script-without-use"></a>

The script starts with CREATE TABLE orders (...). The database shop exists, but the session never selected it, so the CREATE failed with ERROR 1046. SELECT DATABASE() showed NULL.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1046 · Running a script or dump that has no USE line
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;

-- [2] Reproduce · run as root · expect ERROR 1046
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));

-- [3] Check · run as root
SELECT DATABASE();

-- [4] After the fix · run as root · expect no error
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

## 2. SELECT with only the table name
<a id="2-select-without-db"></a>

SELECT * FROM orders failed with ERROR 1046 even though shop.orders has rows, because no database was selected.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1046 · SELECT with only the table name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));
INSERT INTO shop.orders VALUES (1, 1, 100.00), (2, 1, 50.00);

-- [2] Reproduce · run as root · expect ERROR 1046
SELECT * FROM orders;

-- [3] Check · run as root
SELECT DATABASE();

-- [4] After the fix · run as root · expect no error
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

## 3. CREATE VIEW without a database, even when the table is qualified
<a id="3-create-view-qualified-table"></a>

The SELECT inside the view already used shop.orders, but CREATE VIEW order_summary AS ... still failed with ERROR 1046. The view itself needs a database to live in.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1046 · CREATE VIEW without a database, even when the table is qualified
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));
INSERT INTO shop.orders VALUES (1, 1, 100.00), (2, 1, 50.00);

-- [2] Reproduce · run as root · expect ERROR 1046
CREATE VIEW order_summary AS
SELECT customer_id, SUM(amount) AS total FROM shop.orders GROUP BY customer_id;

-- [3] Check · run as root
SELECT DATABASE();

-- [4] After the fix · run as root · expect no error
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

---
Source: [ErrorFixLab — 1046](https://errorfixlab.96ssg.com/en/mysql-1046/). Outputs are copied from the verification run, not written by hand.
