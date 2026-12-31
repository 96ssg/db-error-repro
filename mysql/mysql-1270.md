# MySQL ERROR 1270 (HY000): Illegal mix of collations for operation ' IN '

An operation with three or more operands (IN, BETWEEN, LIKE ESCAPE, CASE) compares columns with different collations.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-31

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1270/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1270/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1270/)

## Causes

1. [IN (col1, col2) where all three columns have different collations](#1-in-three-collations)
2. [BETWEEN with a range table that has its own collations](#2-between-three-collations)
3. [An IN list mixing a column with another collation and a string literal](#3-in-with-literal)
4. [ALTER TABLE ... COLLATE looked like a fix, but the columns didn't change](#4-alter-table-collate-only)
5. [Only the database default was changed with ALTER DATABASE](#5-alter-database-only)
6. [LIKE ... ESCAPE with a search-term column in another collation](#6-like-escape)
7. [CASE column WHEN column, with a mapping table in another collation](#7-case-when-columns)
8. [An old latin1 table ends up in an IN comparison](#8-latin1-legacy-table)
9. [Comparing a stored procedure parameter and a column in another collation with IN](#9-procedure-parameter)
10. [A user variable read from a table carries that table's collation](#10-user-variable)

## 1. IN (col1, col2) where all three columns have different collations
<a id="1-in-three-collations"></a>

o.cust_code IN (v.cust_code, p.cust_code) compares orders (utf8mb4_0900_ai_ci), vip (utf8mb4_general_ci) and partner (utf8mb4_unicode_ci). The message shows all three.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1270 · IN (col1, col2) where all three columns have different collations
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, cust_code VARCHAR(10)) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
CREATE TABLE vip (cust_code VARCHAR(10)) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
CREATE TABLE partner (cust_code VARCHAR(10)) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
INSERT INTO orders VALUES (1, 'C01'), (2, 'C02'), (3, 'C03');
INSERT INTO vip VALUES ('C01');
INSERT INTO partner VALUES ('C03');

-- [2] Reproduce · run as lab_a · expect ERROR 1270
SELECT o.id, o.cust_code FROM orders o, vip v, partner p
 WHERE o.cust_code IN (v.cust_code, p.cust_code);

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, collation_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND column_name = 'cust_code' ORDER BY table_name;

-- [4] Fix · run as lab_a
ALTER TABLE vip CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
ALTER TABLE partner CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;

-- [5] After the fix · run as lab_a · expect no error
SELECT o.id, o.cust_code FROM orders o, vip v, partner p
 WHERE o.cust_code IN (v.cust_code, p.cust_code);
```

Actual error output:

```
ERROR 1270 (HY000): Illegal mix of collations (utf8mb4_0900_ai_ci,IMPLICIT), (utf8mb4_general_ci,IMPLICIT), (utf8mb4_unicode_ci,IMPLICIT) for operation ' IN '
```

After the fix:

```
+----+-----------+
| id | cust_code |
+----+-----------+
|  1 | C01       |
|  3 | C03       |
+----+-----------+
2 rows in set (0.00 sec)
```

## 2. BETWEEN with a range table that has its own collations
<a id="2-between-three-collations"></a>

items.item_code is utf8mb4_0900_ai_ci, while erp.code_range has from_code in the database default utf8mb4_unicode_ci and to_code declared as utf8mb4_general_ci. BETWEEN r.from_code AND r.to_code fails for operation 'between'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1270 · BETWEEN with a range table that has its own collations
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE erp CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE TABLE erp.code_range (from_code VARCHAR(10), to_code VARCHAR(10) COLLATE utf8mb4_general_ci);
INSERT INTO erp.code_range VALUES ('A100', 'A199');
GRANT SELECT ON erp.* TO lab_a;

-- [2] Setup · run as lab_a
CREATE TABLE items (item_code VARCHAR(10) PRIMARY KEY) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
INSERT INTO items VALUES ('A100'), ('A150'), ('B200');

-- [3] Reproduce · run as lab_a · expect ERROR 1270
SELECT i.item_code FROM items i, erp.code_range r
 WHERE i.item_code BETWEEN r.from_code AND r.to_code;

-- [4] Check the cause · run as lab_a
SELECT table_schema, table_name, column_name, collation_name FROM information_schema.columns WHERE column_name IN ('item_code', 'from_code', 'to_code') ORDER BY table_schema, column_name;

-- [5] Check · run as lab_a
SELECT from_code, to_code FROM erp.code_range;

-- [6] After the fix · run as lab_a · expect no error
SELECT i.item_code FROM items i, erp.code_range r
 WHERE i.item_code BETWEEN r.from_code COLLATE utf8mb4_0900_ai_ci
                       AND r.to_code COLLATE utf8mb4_0900_ai_ci;
```

Actual error output:

```
ERROR 1270 (HY000): Illegal mix of collations (utf8mb4_0900_ai_ci,IMPLICIT), (utf8mb4_unicode_ci,IMPLICIT), (utf8mb4_general_ci,IMPLICIT) for operation 'between'
```

After the fix:

```
+-----------+
| item_code |
+-----------+
| A100      |
| A150      |
+-----------+
2 rows in set (0.00 sec)
```

## 3. An IN list mixing a column with another collation and a string literal
<a id="3-in-with-literal"></a>

o.cust_code IN (v.cust_code, 'C03') has two columns and one literal, so it's 1270. The third entry, (utf8mb4_0900_ai_ci,COERCIBLE), is the literal 'C03'. The literal isn't the problem.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1270 · An IN list mixing a column with another collation and a string literal
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, cust_code VARCHAR(10)) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
CREATE TABLE vip (cust_code VARCHAR(10)) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
INSERT INTO orders VALUES (1, 'C01'), (2, 'C02'), (3, 'C03');
INSERT INTO vip VALUES ('C01');

-- [2] Reproduce · run as lab_a · expect ERROR 1270
SELECT o.id, o.cust_code FROM orders o, vip v
 WHERE o.cust_code IN (v.cust_code, 'C03');

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, collation_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND column_name = 'cust_code' ORDER BY table_name;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT o.id, o.cust_code FROM orders o, vip v
 WHERE o.cust_code IN (v.cust_code COLLATE utf8mb4_0900_ai_ci, 'C03');
```

Actual error output:

```
ERROR 1270 (HY000): Illegal mix of collations (utf8mb4_0900_ai_ci,IMPLICIT), (utf8mb4_general_ci,IMPLICIT), (utf8mb4_0900_ai_ci,COERCIBLE) for operation ' IN '
```

After the fix:

```
+----+-----------+
| id | cust_code |
+----+-----------+
|  1 | C01       |
|  3 | C03       |
+----+-----------+
2 rows in set (0.01 sec)
```

## 4. ALTER TABLE ... COLLATE looked like a fix, but the columns didn't change
<a id="4-alter-table-collate-only"></a>

ALTER TABLE vip COLLATE utf8mb4_0900_ai_ci only changes the table default. Existing columns keep the old collation, so the same query fails again with 1270.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1270 · ALTER TABLE ... COLLATE looked like a fix, but the columns didn't change
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, cust_code VARCHAR(10)) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
CREATE TABLE vip (cust_code VARCHAR(10)) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
CREATE TABLE partner (cust_code VARCHAR(10)) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
INSERT INTO orders VALUES (1, 'C01'), (2, 'C02'), (3, 'C03');
INSERT INTO vip VALUES ('C01');
INSERT INTO partner VALUES ('C03');
ALTER TABLE vip COLLATE utf8mb4_0900_ai_ci;
ALTER TABLE partner COLLATE utf8mb4_0900_ai_ci;

-- [2] Reproduce · run as lab_a · expect ERROR 1270
SELECT o.id, o.cust_code FROM orders o, vip v, partner p
 WHERE o.cust_code IN (v.cust_code, p.cust_code);

-- [3] Check the cause · run as lab_a
SELECT table_name, table_collation FROM information_schema.tables WHERE table_schema = 'lab_a' ORDER BY table_name;
SELECT table_name, column_name, collation_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND column_name = 'cust_code' ORDER BY table_name;

-- [4] Fix · run as lab_a
ALTER TABLE vip CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
ALTER TABLE partner CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;

-- [5] After the fix · run as lab_a · expect no error
SELECT o.id, o.cust_code FROM orders o, vip v, partner p
 WHERE o.cust_code IN (v.cust_code, p.cust_code);
```

Actual error output:

```
ERROR 1270 (HY000): Illegal mix of collations (utf8mb4_0900_ai_ci,IMPLICIT), (utf8mb4_general_ci,IMPLICIT), (utf8mb4_unicode_ci,IMPLICIT) for operation ' IN '
```

After the fix:

```
+----+-----------+
| id | cust_code |
+----+-----------+
|  1 | C01       |
|  3 | C03       |
+----+-----------+
2 rows in set (0.00 sec)
```

## 5. Only the database default was changed with ALTER DATABASE
<a id="5-alter-database-only"></a>

ALTER DATABASE erp ... COLLATE utf8mb4_0900_ai_ci is the default for tables created later. Existing orders and vip stay as they were.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1270 · Only the database default was changed with ALTER DATABASE
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE erp CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
CREATE TABLE erp.orders (id INT PRIMARY KEY, cust_code VARCHAR(10));
CREATE TABLE erp.vip (cust_code VARCHAR(10)) COLLATE utf8mb4_unicode_ci;
CREATE TABLE erp.partner (cust_code VARCHAR(10)) COLLATE utf8mb4_0900_ai_ci;
INSERT INTO erp.orders VALUES (1, 'C01'), (2, 'C02'), (3, 'C03');
INSERT INTO erp.vip VALUES ('C01');
INSERT INTO erp.partner VALUES ('C03');
ALTER DATABASE erp CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;

-- [2] Reproduce · run as root · expect ERROR 1270
SELECT o.id, o.cust_code FROM erp.orders o, erp.vip v, erp.partner p
 WHERE o.cust_code IN (v.cust_code, p.cust_code);

-- [3] Check the cause · run as root
SELECT default_collation_name FROM information_schema.schemata WHERE schema_name = 'erp';
SELECT table_name, collation_name FROM information_schema.columns WHERE table_schema = 'erp' AND column_name = 'cust_code' ORDER BY table_name;

-- [4] Fix · run as root
ALTER TABLE erp.orders CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
ALTER TABLE erp.vip CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;

-- [5] After the fix · run as root · expect no error
SELECT o.id, o.cust_code FROM erp.orders o, erp.vip v, erp.partner p
 WHERE o.cust_code IN (v.cust_code, p.cust_code);
```

Actual error output:

```
ERROR 1270 (HY000): Illegal mix of collations (utf8mb4_general_ci,IMPLICIT), (utf8mb4_unicode_ci,IMPLICIT), (utf8mb4_0900_ai_ci,IMPLICIT) for operation ' IN '
```

After the fix:

```
+----+-----------+
| id | cust_code |
+----+-----------+
|  1 | C01       |
|  3 | C03       |
+----+-----------+
2 rows in set (0.00 sec)
```

## 6. LIKE ... ESCAPE with a search-term column in another collation
<a id="6-like-escape"></a>

Adding ESCAPE gives LIKE three operands, so the error is 1270 ('like'), not 1267. ESCAPE '!' is a literal (COERCIBLE); the clash is between products.name and keywords.kw.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1270 · LIKE ... ESCAPE with a search-term column in another collation
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, name VARCHAR(50)) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
CREATE TABLE keywords (kw VARCHAR(20)) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
INSERT INTO products VALUES (1, 'USB-C cable'), (2, 'HDMI cable'), (3, 'USB hub');
INSERT INTO keywords VALUES ('USB');

-- [2] Reproduce · run as lab_a · expect ERROR 1270
SELECT p.id, p.name FROM products p, keywords k
 WHERE p.name LIKE CONCAT('%', k.kw, '%') ESCAPE '!';

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, collation_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND column_name IN ('name', 'kw') ORDER BY table_name;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT p.id, p.name FROM products p, keywords k
 WHERE p.name LIKE CONCAT('%', k.kw COLLATE utf8mb4_0900_ai_ci, '%') ESCAPE '!';
```

Actual error output:

```
ERROR 1270 (HY000): Illegal mix of collations (utf8mb4_0900_ai_ci,IMPLICIT), (utf8mb4_general_ci,IMPLICIT), (utf8mb4_0900_ai_ci,COERCIBLE) for operation 'like'
```

After the fix:

```
+----+-------------+
| id | name        |
+----+-------------+
|  1 | USB-C cable |
|  3 | USB hub     |
+----+-------------+
2 rows in set (0.00 sec)
```

## 7. CASE column WHEN column, with a mapping table in another collation
<a id="7-case-when-columns"></a>

CASE o.status WHEN m.done_code ... WHEN m.cancel_code compares o.status with two columns, so it fails for operation 'case', even though both status_map columns share one collation.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1270 · CASE column WHEN column, with a mapping table in another collation
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, status VARCHAR(10)) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
CREATE TABLE status_map (done_code VARCHAR(10), cancel_code VARCHAR(10)) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
INSERT INTO orders VALUES (1, 'D'), (2, 'X'), (3, 'N');
INSERT INTO status_map VALUES ('D', 'X');

-- [2] Reproduce · run as lab_a · expect ERROR 1270
SELECT o.id,
       CASE o.status WHEN m.done_code THEN 'done' WHEN m.cancel_code THEN 'cancel' ELSE 'open' END AS label
  FROM orders o, status_map m;

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, collation_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND column_name IN ('status', 'done_code', 'cancel_code') ORDER BY table_name, column_name;

-- [4] Fix · run as lab_a
ALTER TABLE status_map CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;

-- [5] After the fix · run as lab_a · expect no error
SELECT o.id,
       CASE o.status WHEN m.done_code THEN 'done' WHEN m.cancel_code THEN 'cancel' ELSE 'open' END AS label
  FROM orders o, status_map m;
```

Actual error output:

```
ERROR 1270 (HY000): Illegal mix of collations (utf8mb4_0900_ai_ci,IMPLICIT), (utf8mb4_general_ci,IMPLICIT), (utf8mb4_general_ci,IMPLICIT) for operation 'case'
```

After the fix:

```
+----+--------+
| id | label  |
+----+--------+
|  1 | done   |
|  2 | cancel |
|  3 | open   |
+----+--------+
3 rows in set (0.00 sec)
```

## 8. An old latin1 table ends up in an IN comparison
<a id="8-latin1-legacy-table"></a>

An old latin1 table brings latin1_swedish_ci into the mix. As the diagnose step shows, a single = against it works because it is converted to utf8mb4, but adding one more column with another collation gives 1270.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1270 · An old latin1 table ends up in an IN comparison
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, cust_code VARCHAR(10)) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
CREATE TABLE vip (cust_code VARCHAR(10)) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
CREATE TABLE old_cust (cust_code VARCHAR(10)) CHARACTER SET latin1;
INSERT INTO orders VALUES (1, 'C01'), (2, 'C02'), (3, 'C03');
INSERT INTO vip VALUES ('C01');
INSERT INTO old_cust VALUES ('C02');

-- [2] Reproduce · run as lab_a · expect ERROR 1270
SELECT o.id, o.cust_code FROM orders o, vip v, old_cust c
 WHERE o.cust_code IN (v.cust_code, c.cust_code);

-- [3] Check the cause · run as lab_a
SELECT table_name, character_set_name, collation_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND column_name = 'cust_code' ORDER BY table_name;
SELECT o.id FROM orders o, old_cust c WHERE o.cust_code = c.cust_code;

-- [4] Fix · run as lab_a
ALTER TABLE old_cust CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
ALTER TABLE vip CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;

-- [5] After the fix · run as lab_a · expect no error
SELECT o.id, o.cust_code FROM orders o, vip v, old_cust c
 WHERE o.cust_code IN (v.cust_code, c.cust_code);
```

Actual error output:

```
ERROR 1270 (HY000): Illegal mix of collations (utf8mb4_0900_ai_ci,IMPLICIT), (utf8mb4_general_ci,IMPLICIT), (latin1_swedish_ci,IMPLICIT) for operation ' IN '
```

After the fix:

```
+----+-----------+
| id | cust_code |
+----+-----------+
|  1 | C01       |
|  2 | C02       |
+----+-----------+
2 rows in set (0.00 sec)
```

## 9. Comparing a stored procedure parameter and a column in another collation with IN
<a id="9-procedure-parameter"></a>

CALL find_orders('C03') fails at IN (v.cust_code, p_code) inside the procedure. utf8mb4_0900_ai_ci appears twice in the message: once for orders.cust_code and once for the parameter p_code.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1270 · Comparing a stored procedure parameter and a column in another collation with IN
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, cust_code VARCHAR(10)) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
CREATE TABLE vip (cust_code VARCHAR(10)) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
INSERT INTO orders VALUES (1, 'C01'), (2, 'C02'), (3, 'C03');
INSERT INTO vip VALUES ('C01');
DELIMITER //
CREATE PROCEDURE find_orders(IN p_code VARCHAR(10))
BEGIN
  SELECT o.id, o.cust_code FROM orders o, vip v WHERE o.cust_code IN (v.cust_code, p_code);
END//
DELIMITER ;

-- [2] Reproduce · run as lab_a · expect ERROR 1270
CALL find_orders('C03');

-- [3] Check the cause · run as lab_a
SELECT parameter_name, collation_name FROM information_schema.parameters WHERE specific_schema = 'lab_a' AND specific_name = 'find_orders';
SELECT table_name, collation_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND column_name = 'cust_code' ORDER BY table_name;

-- [4] Fix · run as lab_a
ALTER TABLE vip CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;

-- [5] After the fix · run as lab_a · expect no error
CALL find_orders('C03');
```

Actual error output:

```
ERROR 1270 (HY000): Illegal mix of collations (utf8mb4_0900_ai_ci,IMPLICIT), (utf8mb4_general_ci,IMPLICIT), (utf8mb4_0900_ai_ci,IMPLICIT) for operation ' IN '
```

After the fix:

```
+----+-----------+
| id | cust_code |
+----+-----------+
|  1 | C01       |
|  3 | C03       |
+----+-----------+
2 rows in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 10. A user variable read from a table carries that table's collation
<a id="10-user-variable"></a>

A value assigned with SET @partner_code = (SELECT cust_code FROM partner ...) keeps partner's collation, so IN (v.cust_code, @partner_code) ends up with three collations.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1270 · A user variable read from a table carries that table's collation
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, cust_code VARCHAR(10)) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
CREATE TABLE vip (cust_code VARCHAR(10)) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
CREATE TABLE partner (cust_code VARCHAR(10)) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
INSERT INTO orders VALUES (1, 'C01'), (2, 'C02'), (3, 'C03');
INSERT INTO vip VALUES ('C01');
INSERT INTO partner VALUES ('C03');

-- [2] Reproduce · run as lab_a · expect ERROR 1270
SET @partner_code = (SELECT cust_code FROM partner LIMIT 1);
SELECT o.id, o.cust_code FROM orders o, vip v
 WHERE o.cust_code IN (v.cust_code, @partner_code);

-- [3] Check the cause · run as lab_a
SET @partner_code = (SELECT cust_code FROM partner LIMIT 1);
SELECT @partner_code, COLLATION(@partner_code), COERCIBILITY(@partner_code);

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET @partner_code = (SELECT cust_code FROM partner LIMIT 1);
SELECT o.id, o.cust_code FROM orders o, vip v
 WHERE o.cust_code IN (v.cust_code COLLATE utf8mb4_0900_ai_ci, @partner_code COLLATE utf8mb4_0900_ai_ci);
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1270 (HY000): Illegal mix of collations (utf8mb4_0900_ai_ci,IMPLICIT), (utf8mb4_general_ci,IMPLICIT), (utf8mb4_unicode_ci,IMPLICIT) for operation ' IN '
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+----+-----------+
| id | cust_code |
+----+-----------+
|  1 | C01       |
|  3 | C03       |
+----+-----------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1270](https://errorfixlab.96ssg.com/en/mysql-1270/). Outputs are copied from the verification run, not written by hand.
