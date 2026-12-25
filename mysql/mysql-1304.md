# MySQL ERROR 1304 (42000): PROCEDURE already exists

A stored procedure or function with that name already exists in the database.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-25

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1304/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1304/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1304/)

## Causes

1. [Re-running CREATE PROCEDURE to deploy a changed body](#1-rerun-create-procedure)
2. [Install script run a second time](#2-install-script-rerun)
3. [DROP ran in the current database, CREATE targets another one (shop)](#3-drop-in-other-database)
4. [The same name exists with different case (GetOrderCount / getOrderCount)](#4-name-differs-only-in-case)
5. [It is a function, but the script runs DROP PROCEDURE (FUNCTION already exists)](#5-drop-procedure-for-function)

## 1. Re-running CREATE PROCEDURE to deploy a changed body
<a id="1-rerun-create-procedure"></a>

close_order already existed. The new version (which also sets closed_at) failed with ERROR 1304 (42000): PROCEDURE close_order already exists.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1304 · Re-running CREATE PROCEDURE to deploy a changed body
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT, status VARCHAR(10), closed_at DATE);
INSERT INTO orders VALUES (1, 100, 'OPEN', NULL), (2, 200, 'OPEN', NULL);
DELIMITER //
CREATE PROCEDURE close_order(IN p_id INT)
BEGIN
  UPDATE orders SET status = 'CLOSED' WHERE id = p_id;
END//
DELIMITER ;

-- [2] Reproduce · run as lab_a · expect ERROR 1304
DELIMITER //
CREATE PROCEDURE close_order(IN p_id INT)
BEGIN
  UPDATE orders SET status = 'CLOSED', closed_at = '2026-11-30' WHERE id = p_id;
END//
DELIMITER ;

-- [3] Check the cause · run as lab_a
SELECT routine_type, routine_name, routine_definition FROM information_schema.routines WHERE routine_schema = 'lab_a' AND routine_name = 'close_order';

-- [4] Fix · run as lab_a
DROP PROCEDURE IF EXISTS close_order;
DELIMITER //
CREATE PROCEDURE close_order(IN p_id INT)
BEGIN
  UPDATE orders SET status = 'CLOSED', closed_at = '2026-11-30' WHERE id = p_id;
END//
DELIMITER ;

-- [5] After the fix · run as lab_a · expect no error
CALL close_order(1);
SELECT id, status, closed_at FROM orders ORDER BY id;
```

Actual error output:

```
ERROR 1304 (42000): PROCEDURE close_order already exists
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+--------+------------+
| id | status | closed_at  |
+----+--------+------------+
|  1 | CLOSED | 2026-11-30 |
|  2 | OPEN   | NULL       |
+----+--------+------------+
2 rows in set (0.00 sec)
```

## 2. Install script run a second time
<a id="2-install-script-rerun"></a>

The script contains CREATE PROCEDURE order_count() .... On the second run it failed with ERROR 1304.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1304 · Install script run a second time
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT, status VARCHAR(10), closed_at DATE);
INSERT INTO orders VALUES (1, 100, 'OPEN', NULL), (2, 200, 'OPEN', NULL);
CREATE PROCEDURE order_count() SELECT COUNT(*) AS cnt FROM orders;

-- [2] Reproduce · run as lab_a · expect ERROR 1304
CREATE PROCEDURE order_count() SELECT COUNT(*) AS cnt FROM orders;

-- [3] Check the cause · run as lab_a
SELECT routine_type, routine_name, routine_definition FROM information_schema.routines WHERE routine_schema = 'lab_a' AND routine_name = 'order_count';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE PROCEDURE IF NOT EXISTS order_count() SELECT COUNT(*) AS cnt FROM orders;
SHOW WARNINGS;
CALL order_count();
```

Actual error output:

```
ERROR 1304 (42000): PROCEDURE order_count already exists
```

After the fix:

```
Query OK, 0 rows affected, 1 warning (0.01 sec)

+-------+------+--------------------------------------+
| Level | Code | Message                              |
+-------+------+--------------------------------------+
| Note  | 1304 | PROCEDURE order_count already exists |
+-------+------+--------------------------------------+
1 row in set (0.00 sec)

+-----+
| cnt |
+-----+
|   2 |
+-----+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 3. DROP ran in the current database, CREATE targets another one (shop)
<a id="3-drop-in-other-database"></a>

The session was in lab_a, and DROP PROCEDURE IF EXISTS order_total had no database name. The warning says PROCEDURE lab_a.order_total does not exist, and the next line, CREATE PROCEDURE shop.order_total, failed with 1304. Because of IF EXISTS, the missed DROP does not show up as an error.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1304 · DROP ran in the current database, CREATE targets another one (shop)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
GRANT ALL ON shop.* TO 'lab_a'@'%';

-- [2] Setup · run as lab_a
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (1, 100), (2, 200);
CREATE PROCEDURE shop.order_total() SELECT SUM(amount) AS total FROM orders;

-- [3] Reproduce · run as lab_a · expect ERROR 1304
DROP PROCEDURE IF EXISTS order_total;
SHOW WARNINGS;
CREATE PROCEDURE shop.order_total() SELECT SUM(amount) AS total, COUNT(*) AS cnt FROM orders;

-- [4] Check the cause · run as lab_a
SELECT DATABASE();
SELECT routine_schema, routine_type, routine_name FROM information_schema.routines WHERE routine_name = 'order_total';

-- [5] Fix: run the corrected statement · run as lab_a · expect no error
DROP PROCEDURE IF EXISTS shop.order_total;
CREATE PROCEDURE shop.order_total() SELECT SUM(amount) AS total, COUNT(*) AS cnt FROM orders;
CALL shop.order_total();
```

Actual error output:

```
Query OK, 0 rows affected, 1 warning (0.01 sec)

+-------+------+--------------------------------------------+
| Level | Code | Message                                    |
+-------+------+--------------------------------------------+
| Note  | 1305 | PROCEDURE lab_a.order_total does not exist |
+-------+------+--------------------------------------------+
1 row in set (0.00 sec)

ERROR 1304 (42000): PROCEDURE order_total already exists
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.01 sec)

+-------+-----+
| total | cnt |
+-------+-----+
|   300 |   2 |
+-------+-----+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 4. The same name exists with different case (GetOrderCount / getOrderCount)
<a id="4-name-differs-only-in-case"></a>

getOrderCount looks like a new name, but MySQL ignores case in procedure names. The error repeats what you just typed, getOrderCount, so it does not tell you the existing one is spelled differently.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1304 · The same name exists with different case (GetOrderCount / getOrderCount)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT);
INSERT INTO orders VALUES (1, 100), (2, 200);
CREATE PROCEDURE GetOrderCount() SELECT COUNT(*) AS cnt FROM orders;

-- [2] Reproduce · run as lab_a · expect ERROR 1304
CREATE PROCEDURE getOrderCount() SELECT COUNT(*) AS cnt, SUM(amount) AS total FROM orders;

-- [3] Check the cause · run as lab_a
SELECT routine_schema, routine_type, routine_name FROM information_schema.routines WHERE routine_name = 'getordercount';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
DROP PROCEDURE IF EXISTS getOrderCount;
CREATE PROCEDURE getOrderCount() SELECT COUNT(*) AS cnt, SUM(amount) AS total FROM orders;
CALL getOrderCount();
```

Actual error output:

```
ERROR 1304 (42000): PROCEDURE getOrderCount already exists
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

Query OK, 0 rows affected (0.00 sec)

+-----+-------+
| cnt | total |
+-----+-------+
|   2 |   300 |
+-----+-------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 5. It is a function, but the script runs DROP PROCEDURE (FUNCTION already exists)
<a id="5-drop-procedure-for-function"></a>

with_tax is a stored function. DROP PROCEDURE IF EXISTS with_tax only left the warning PROCEDURE lab_a.with_tax does not exist, and CREATE FUNCTION then failed with FUNCTION with_tax already exists. Procedures and functions have separate names.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1304 · It is a function, but the script runs DROP PROCEDURE (FUNCTION already exists)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT);
INSERT INTO orders VALUES (1, 101), (2, 200);

-- [2] Setup · run as root
CREATE FUNCTION lab_a.with_tax(p INT) RETURNS INT DETERMINISTIC RETURN p * 1.1;

-- [3] Reproduce · run as root · expect ERROR 1304
USE lab_a;
DROP PROCEDURE IF EXISTS with_tax;
SHOW WARNINGS;
CREATE FUNCTION with_tax(p INT) RETURNS DECIMAL(10,2) DETERMINISTIC RETURN p * 1.1;

-- [4] Check the cause · run as root
SELECT routine_schema, routine_type, routine_name FROM information_schema.routines WHERE routine_name = 'with_tax';

-- [5] Fix: run the corrected statement · run as root · expect no error
USE lab_a;
DROP FUNCTION IF EXISTS with_tax;
CREATE FUNCTION with_tax(p INT) RETURNS DECIMAL(10,2) DETERMINISTIC RETURN p * 1.1;
SELECT id, with_tax(amount) FROM orders;
```

Actual error output:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

+-------+------+-----------------------------------------+
| Level | Code | Message                                 |
+-------+------+-----------------------------------------+
| Note  | 1305 | PROCEDURE lab_a.with_tax does not exist |
+-------+------+-----------------------------------------+
1 row in set (0.00 sec)

ERROR 1304 (42000): FUNCTION with_tax already exists
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.01 sec)

+----+------------------+
| id | with_tax(amount) |
+----+------------------+
|  1 |           111.10 |
|  2 |           220.00 |
+----+------------------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1304](https://errorfixlab.96ssg.com/en/mysql-1304/). Outputs are copied from the verification run, not written by hand.
