# MySQL ERROR 1142 (42000): command denied to user for table

The user is missing the privilege that this statement needs on the named table.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1142/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1142/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1142/)

## Causes

1. [No privilege at all on a table in another database](#1-no-select-grant)
2. [The user has SELECT but not INSERT](#2-select-only-insert-denied)
3. [A JOIN reads a table that was not granted](#3-join-table-not-granted)
4. [TRUNCATE needs the DROP privilege](#4-truncate-needs-drop)

## 1. No privilege at all on a table in another database
<a id="1-no-select-grant"></a>

lab_b ran SELECT * FROM shop.orders and got ERROR 1142: SELECT command denied to user 'lab_b'@'127.0.0.1' for table 'orders'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1142 · No privilege at all on a table in another database
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));
CREATE TABLE shop.customers (id INT PRIMARY KEY, name VARCHAR(50));
INSERT INTO shop.customers VALUES (1, 'Kim');
INSERT INTO shop.orders VALUES (1, 1, 100.00);

-- [2] Reproduce · run as lab_b · expect ERROR 1142
SELECT * FROM shop.orders;

-- [3] Check · run as root
SHOW GRANTS FOR lab_b;

-- [4] Fix · run as root
GRANT SELECT ON shop.orders TO lab_b;

-- [5] After the fix · run as lab_b · expect no error
SELECT * FROM shop.orders;
```

Actual error output:

```
ERROR 1142 (42000): SELECT command denied to user 'lab_b'@'127.0.0.1' for table 'orders'
```

After the fix:

```
+----+-------------+--------+
| id | customer_id | amount |
+----+-------------+--------+
|  1 |           1 | 100.00 |
+----+-------------+--------+
1 row in set (0.00 sec)
```

## 2. The user has SELECT but not INSERT
<a id="2-select-only-insert-denied"></a>

lab_b had GRANT SELECT ON shop.*, so reading worked, but INSERT INTO shop.orders failed with INSERT command denied to user … for table 'orders'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1142 · The user has SELECT but not INSERT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));
CREATE TABLE shop.customers (id INT PRIMARY KEY, name VARCHAR(50));
INSERT INTO shop.customers VALUES (1, 'Kim');
INSERT INTO shop.orders VALUES (1, 1, 100.00);
GRANT SELECT ON shop.* TO lab_b;

-- [2] Reproduce · run as lab_b · expect ERROR 1142
INSERT INTO shop.orders VALUES (2, 1, 50.00);

-- [3] Check · run as root
SHOW GRANTS FOR lab_b;

-- [4] Fix · run as root
GRANT INSERT ON shop.orders TO lab_b;

-- [5] After the fix · run as lab_b · expect no error
INSERT INTO shop.orders VALUES (2, 1, 50.00);
SELECT * FROM shop.orders;
```

Actual error output:

```
ERROR 1142 (42000): INSERT command denied to user 'lab_b'@'127.0.0.1' for table 'orders'
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+-------------+--------+
| id | customer_id | amount |
+----+-------------+--------+
|  1 |           1 | 100.00 |
|  2 |           1 |  50.00 |
+----+-------------+--------+
2 rows in set (0.00 sec)
```

## 3. A JOIN reads a table that was not granted
<a id="3-join-table-not-granted"></a>

lab_b had SELECT on shop.orders only. A query joining shop.orders with shop.customers failed with SELECT command denied … for table 'customers'. The message names the table without the privilege, not the first table in the query.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1142 · A JOIN reads a table that was not granted
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));
CREATE TABLE shop.customers (id INT PRIMARY KEY, name VARCHAR(50));
INSERT INTO shop.customers VALUES (1, 'Kim');
INSERT INTO shop.orders VALUES (1, 1, 100.00);
GRANT SELECT ON shop.orders TO lab_b;

-- [2] Reproduce · run as lab_b · expect ERROR 1142
SELECT o.id, c.name, o.amount FROM shop.orders o JOIN shop.customers c ON c.id = o.customer_id;

-- [3] Fix · run as root
GRANT SELECT ON shop.customers TO lab_b;

-- [4] After the fix · run as lab_b · expect no error
SELECT o.id, c.name, o.amount FROM shop.orders o JOIN shop.customers c ON c.id = o.customer_id;
```

Actual error output:

```
ERROR 1142 (42000): SELECT command denied to user 'lab_b'@'127.0.0.1' for table 'customers'
```

After the fix:

```
+----+------+--------+
| id | name | amount |
+----+------+--------+
|  1 | Kim  | 100.00 |
+----+------+--------+
1 row in set (0.00 sec)
```

## 4. TRUNCATE needs the DROP privilege
<a id="4-truncate-needs-drop"></a>

lab_b had SELECT, INSERT and DELETE on shop.orders. TRUNCATE TABLE shop.orders still failed, and the message said DROP command denied … for table 'orders', not TRUNCATE.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1142 · TRUNCATE needs the DROP privilege
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));
CREATE TABLE shop.customers (id INT PRIMARY KEY, name VARCHAR(50));
INSERT INTO shop.customers VALUES (1, 'Kim');
INSERT INTO shop.orders VALUES (1, 1, 100.00);
GRANT SELECT, INSERT, DELETE ON shop.orders TO lab_b;

-- [2] Reproduce · run as lab_b · expect ERROR 1142
TRUNCATE TABLE shop.orders;

-- [3] Fix · run as root
GRANT DROP ON shop.orders TO lab_b;

-- [4] After the fix · run as lab_b · expect no error
TRUNCATE TABLE shop.orders;
SELECT COUNT(*) FROM shop.orders;
```

Actual error output:

```
ERROR 1142 (42000): DROP command denied to user 'lab_b'@'127.0.0.1' for table 'orders'
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

+----------+
| COUNT(*) |
+----------+
|        0 |
+----------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1142](https://errorfixlab.96ssg.com/en/mysql-1142/). Outputs are copied from the verification run, not written by hand.
