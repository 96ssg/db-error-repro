# MySQL ERROR 1267 (HY000): Illegal mix of collations for operation '='

Two strings with different collations were compared with '=', and MySQL could not pick one.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-31

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1267/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1267/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1267/)

## Causes

1. [JOIN columns with different collations](#1-join-different-collation)
2. [Joining a table in another database with a different default collation](#2-collate-in-query)
3. [Procedure parameter declared with a different collation than the column](#3-procedure-parameter)
4. [A user variable set with SET @var has a different collation from the column](#4-user-variable-connection)
5. [The column in an IN (subquery) has a different collation](#5-in-subquery)
6. [A LIKE pattern comes from a column with another collation](#6-like-pattern-column)
7. [Wrapping the column in TRIM does not change its collation](#7-trim-keeps-collation)
8. [CONVERT(… USING utf8mb4) attaches the default collation](#8-convert-using-default-collation)
9. [Different COLLATE clauses on both sides (EXPLICIT)](#9-collate-both-sides)
10. [A DECLAREd procedure variable uses the database default collation](#10-procedure-local-variable)

## 1. JOIN columns with different collations
<a id="1-join-different-collation"></a>

customers.code is utf8mb4_0900_ai_ci and legacy_orders.cust_code is utf8mb4_general_ci. JOIN … ON o.cust_code = c.code fails with Illegal mix of collations (utf8mb4_general_ci,IMPLICIT) and (utf8mb4_0900_ai_ci,IMPLICIT) for operation '='.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1267 · JOIN columns with different collations
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (code VARCHAR(10) COLLATE utf8mb4_0900_ai_ci PRIMARY KEY, name VARCHAR(20));
CREATE TABLE legacy_orders (id INT PRIMARY KEY, cust_code VARCHAR(10) COLLATE utf8mb4_general_ci);
INSERT INTO customers VALUES ('C01', 'Kim'), ('C02', 'Lee');
INSERT INTO legacy_orders VALUES (1, 'C01'), (2, 'C02');

-- [2] Reproduce · run as lab_a · expect ERROR 1267
SELECT o.id, c.name FROM legacy_orders o JOIN customers c ON o.cust_code = c.code;

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, collation_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND column_name IN ('code', 'cust_code');

-- [4] Fix · run as lab_a
ALTER TABLE legacy_orders CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;

-- [5] After the fix · run as lab_a · expect no error
SELECT o.id, c.name FROM legacy_orders o JOIN customers c ON o.cust_code = c.code;
```

Actual error output:

```
ERROR 1267 (HY000): Illegal mix of collations (utf8mb4_general_ci,IMPLICIT) and (utf8mb4_0900_ai_ci,IMPLICIT) for operation '='
```

After the fix:

```
+----+------+
| id | name |
+----+------+
|  1 | Kim  |
|  2 | Lee  |
+----+------+
2 rows in set (0.00 sec)
```

## 2. Joining a table in another database with a different default collation
<a id="2-collate-in-query"></a>

The erp database was created with utf8mb4_unicode_ci, so erp.items uses it. lab_a.stock was created without a collation and got utf8mb4_0900_ai_ci. Joining them on item_code fails with ERROR 1267.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1267 · Joining a table in another database with a different default collation
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE erp CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE TABLE erp.items (item_code VARCHAR(10) PRIMARY KEY, item_name VARCHAR(20));
INSERT INTO erp.items VALUES ('I01', 'Bolt'), ('I02', 'Nut');
GRANT SELECT ON erp.* TO lab_a;

-- [2] Setup · run as lab_a
CREATE TABLE stock (item_code VARCHAR(10) PRIMARY KEY, qty INT);
INSERT INTO stock VALUES ('I01', 50), ('I02', 30);

-- [3] Reproduce · run as lab_a · expect ERROR 1267
SELECT s.item_code, i.item_name, s.qty FROM stock s JOIN erp.items i ON i.item_code = s.item_code;

-- [4] Check the cause · run as lab_a
SELECT table_schema, table_name, table_collation FROM information_schema.tables WHERE table_name IN ('stock', 'items');

-- [5] Fix: run the corrected statement · run as lab_a · expect no error
SELECT s.item_code, i.item_name, s.qty FROM stock s JOIN erp.items i ON i.item_code = s.item_code COLLATE utf8mb4_unicode_ci;
```

Actual error output:

```
ERROR 1267 (HY000): Illegal mix of collations (utf8mb4_unicode_ci,IMPLICIT) and (utf8mb4_0900_ai_ci,IMPLICIT) for operation '='
```

After the fix:

```
+-----------+-----------+------+
| item_code | item_name | qty  |
+-----------+-----------+------+
| I01       | Bolt      |   50 |
| I02       | Nut       |   30 |
+-----------+-----------+------+
2 rows in set (0.00 sec)
```

## 3. Procedure parameter declared with a different collation than the column
<a id="3-procedure-parameter"></a>

find_member(IN p_id VARCHAR(20) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci) compares p_id with members.login_id, which is utf8mb4_unicode_ci. CALL find_member('kim01') fails with ERROR 1267. The parameter also counts as IMPLICIT, just like a column.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1267 · Procedure parameter declared with a different collation than the column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (login_id VARCHAR(20) COLLATE utf8mb4_unicode_ci PRIMARY KEY, name VARCHAR(20));
INSERT INTO members VALUES ('kim01', 'Kim');
CREATE PROCEDURE find_member(IN p_id VARCHAR(20) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci)
SELECT name FROM members WHERE login_id = p_id;

-- [2] Reproduce · run as lab_a · expect ERROR 1267
CALL find_member('kim01');

-- [3] Check the cause · run as lab_a
SELECT column_name, collation_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'members';

-- [4] Fix · run as lab_a
DROP PROCEDURE find_member;
CREATE PROCEDURE find_member(IN p_id VARCHAR(20) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci)
SELECT name FROM members WHERE login_id = p_id;

-- [5] After the fix · run as lab_a · expect no error
CALL find_member('kim01');
```

Actual error output:

```
ERROR 1267 (HY000): Illegal mix of collations (utf8mb4_unicode_ci,IMPLICIT) and (utf8mb4_0900_ai_ci,IMPLICIT) for operation '='
```

After the fix:

```
+------+
| name |
+------+
| Kim  |
+------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 4. A user variable set with SET @var has a different collation from the column
<a id="4-user-variable-connection"></a>

A user variable created with SET @cust = 'C01' takes the connection collation. The diagnosis showed COLLATION(@cust) = utf8mb4_0900_ai_ci and COERCIBILITY(@cust) = 2 (IMPLICIT), while orders.cust_code is utf8mb4_general_ci, so WHERE cust_code = @cust failed with ERROR 1267. The bare literal 'C01' has lower coercibility and would follow the column; once it is in a variable it competes with the column on equal terms.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1267 · A user variable set with SET @var has a different collation from the column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, cust_code VARCHAR(10) COLLATE utf8mb4_general_ci);
INSERT INTO orders VALUES (1, 'C01'), (2, 'C02');

-- [2] Reproduce · run as lab_a · expect ERROR 1267
SET @cust = 'C01';
SELECT id, cust_code FROM orders WHERE cust_code = @cust;

-- [3] Check the cause · run as lab_a
SET @cust = 'C01';
SELECT COLLATION(@cust), COERCIBILITY(@cust), @@collation_connection;
SELECT column_name, collation_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'orders' AND column_name = 'cust_code';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET NAMES utf8mb4 COLLATE utf8mb4_general_ci;
SET @cust = 'C01';
SELECT id, cust_code FROM orders WHERE cust_code = @cust;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1267 (HY000): Illegal mix of collations (utf8mb4_general_ci,IMPLICIT) and (utf8mb4_0900_ai_ci,IMPLICIT) for operation '='
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+----+-----------+
| id | cust_code |
+----+-----------+
|  1 | C01       |
+----+-----------+
1 row in set (0.00 sec)
```

## 5. The column in an IN (subquery) has a different collation
<a id="5-in-subquery"></a>

It does not have to be a JOIN. WHERE cust_code IN (SELECT code FROM customers WHERE grade = 'A') also reports operation '=', because legacy_orders.cust_code (utf8mb4_general_ci) and customers.code (utf8mb4_0900_ai_ci) differ.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1267 · The column in an IN (subquery) has a different collation
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (code VARCHAR(10) COLLATE utf8mb4_0900_ai_ci PRIMARY KEY, grade CHAR(1));
CREATE TABLE legacy_orders (id INT PRIMARY KEY, cust_code VARCHAR(10) COLLATE utf8mb4_general_ci);
INSERT INTO customers VALUES ('C01', 'A'), ('C02', 'B');
INSERT INTO legacy_orders VALUES (1, 'C01'), (2, 'C02');

-- [2] Reproduce · run as lab_a · expect ERROR 1267
SELECT id, cust_code FROM legacy_orders WHERE cust_code IN (SELECT code FROM customers WHERE grade = 'A');

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, collation_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND column_name IN ('code', 'cust_code');

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, cust_code FROM legacy_orders WHERE cust_code IN (SELECT code COLLATE utf8mb4_general_ci FROM customers WHERE grade = 'A');
```

Actual error output:

```
ERROR 1267 (HY000): Illegal mix of collations (utf8mb4_general_ci,IMPLICIT) and (utf8mb4_0900_ai_ci,IMPLICIT) for operation '='
```

After the fix:

```
+----+-----------+
| id | cust_code |
+----+-----------+
|  1 | C01       |
+----+-----------+
1 row in set (0.00 sec)
```

## 6. A LIKE pattern comes from a column with another collation
<a id="6-like-pattern-column"></a>

Filtering products.name (utf8mb4_general_ci) with patterns such as '%Free%' from banned_words.pattern (utf8mb4_0900_ai_ci) ended with for operation 'like'. Same rule, different operator.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1267 · A LIKE pattern comes from a column with another collation
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, name VARCHAR(30) COLLATE utf8mb4_general_ci);
CREATE TABLE banned_words (pattern VARCHAR(30) COLLATE utf8mb4_0900_ai_ci);
INSERT INTO products VALUES (1, 'Free Sample Bolt'), (2, 'Steel Nut');
INSERT INTO banned_words VALUES ('%Free%');

-- [2] Reproduce · run as lab_a · expect ERROR 1267
SELECT p.id, p.name FROM products p JOIN banned_words b ON p.name LIKE b.pattern;

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, collation_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND column_name IN ('name', 'pattern');

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT p.id, p.name FROM products p JOIN banned_words b ON p.name LIKE b.pattern COLLATE utf8mb4_general_ci;
```

Actual error output:

```
ERROR 1267 (HY000): Illegal mix of collations (utf8mb4_general_ci,IMPLICIT) and (utf8mb4_0900_ai_ci,IMPLICIT) for operation 'like'
```

After the fix:

```
+----+------------------+
| id | name             |
+----+------------------+
|  1 | Free Sample Bolt |
+----+------------------+
1 row in set (0.00 sec)
```

## 7. Wrapping the column in TRIM does not change its collation
<a id="7-trim-keeps-collation"></a>

Matching imported codes with TRIM(r.raw_code) = c.code still gave ERROR 1267. The diagnosis showed COLLATION(TRIM(raw_code)) = utf8mb4_general_ci with coercibility 2, exactly like the raw column. A function wrapper keeps the collation.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1267 · Wrapping the column in TRIM does not change its collation
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (code VARCHAR(10) COLLATE utf8mb4_0900_ai_ci PRIMARY KEY, name VARCHAR(20));
CREATE TABLE import_rows (line_no INT PRIMARY KEY, raw_code VARCHAR(20) COLLATE utf8mb4_general_ci);
INSERT INTO customers VALUES ('C01', 'Kim');
INSERT INTO import_rows VALUES (1, ' C01 ');

-- [2] Reproduce · run as lab_a · expect ERROR 1267
SELECT r.line_no, c.name FROM import_rows r JOIN customers c ON TRIM(r.raw_code) = c.code;

-- [3] Check the cause · run as lab_a
SELECT COLLATION(TRIM(raw_code)), COERCIBILITY(TRIM(raw_code)), COLLATION(raw_code) FROM import_rows;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT r.line_no, c.name FROM import_rows r JOIN customers c ON TRIM(r.raw_code) COLLATE utf8mb4_0900_ai_ci = c.code;
```

Actual error output:

```
ERROR 1267 (HY000): Illegal mix of collations (utf8mb4_general_ci,IMPLICIT) and (utf8mb4_0900_ai_ci,IMPLICIT) for operation '='
```

After the fix:

```
+---------+------+
| line_no | name |
+---------+------+
|       1 | Kim  |
+---------+------+
1 row in set (0.00 sec)
```

## 8. CONVERT(… USING utf8mb4) attaches the default collation
<a id="8-convert-using-default-collation"></a>

To compare the latin1 column old_codes.code with a utf8mb4_general_ci column, CONVERT(l.code USING utf8mb4) was added — and that is what caused ERROR 1267. The first value in the message is utf8mb4_0900_ai_ci,IMPLICIT.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1267 · CONVERT(… USING utf8mb4) attaches the default collation
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE old_codes (code VARCHAR(10) CHARACTER SET latin1);
CREATE TABLE orders (id INT PRIMARY KEY, cust_code VARCHAR(10) COLLATE utf8mb4_general_ci);
INSERT INTO old_codes VALUES ('C01');
INSERT INTO orders VALUES (1, 'C01');

-- [2] Reproduce · run as lab_a · expect ERROR 1267
SELECT o.id FROM old_codes l JOIN orders o ON CONVERT(l.code USING utf8mb4) = o.cust_code;

-- [3] Check the cause · run as lab_a
SELECT COLLATION(CONVERT(code USING utf8mb4)), COERCIBILITY(CONVERT(code USING utf8mb4)), COLLATION(code) FROM old_codes;
SELECT o.id FROM old_codes l JOIN orders o ON l.code = o.cust_code;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT o.id FROM old_codes l JOIN orders o ON CONVERT(l.code USING utf8mb4) COLLATE utf8mb4_general_ci = o.cust_code;
```

Actual error output:

```
ERROR 1267 (HY000): Illegal mix of collations (utf8mb4_0900_ai_ci,IMPLICIT) and (utf8mb4_general_ci,IMPLICIT) for operation '='
```

After the fix:

```
+----+
| id |
+----+
|  1 |
+----+
1 row in set (0.00 sec)
```

## 9. Different COLLATE clauses on both sides (EXPLICIT)
<a id="9-collate-both-sides"></a>

Trying to fix 1267 with o.cust_code COLLATE utf8mb4_general_ci = c.code COLLATE utf8mb4_0900_ai_ci changes the message to (utf8mb4_general_ci,EXPLICIT) and (utf8mb4_0900_ai_ci,EXPLICIT). Both are explicit, so neither wins.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1267 · Different COLLATE clauses on both sides (EXPLICIT)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (code VARCHAR(10) COLLATE utf8mb4_0900_ai_ci PRIMARY KEY, name VARCHAR(20));
CREATE TABLE legacy_orders (id INT PRIMARY KEY, cust_code VARCHAR(10) COLLATE utf8mb4_general_ci);
INSERT INTO customers VALUES ('C01', 'Kim');
INSERT INTO legacy_orders VALUES (1, 'C01');

-- [2] Reproduce · run as lab_a · expect ERROR 1267
SELECT o.id, c.name FROM legacy_orders o JOIN customers c ON o.cust_code COLLATE utf8mb4_general_ci = c.code COLLATE utf8mb4_0900_ai_ci;

-- [3] Check the cause · run as lab_a
SELECT o.cust_code = c.code COLLATE utf8mb4_general_ci AS one_side FROM legacy_orders o, customers c;
SELECT COERCIBILITY(c.code COLLATE utf8mb4_0900_ai_ci), COERCIBILITY(c.code) FROM customers c;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT o.id, c.name FROM legacy_orders o JOIN customers c ON o.cust_code = c.code COLLATE utf8mb4_general_ci;
```

Actual error output:

```
ERROR 1267 (HY000): Illegal mix of collations (utf8mb4_general_ci,EXPLICIT) and (utf8mb4_0900_ai_ci,EXPLICIT) for operation '='
```

After the fix:

```
+----+------+
| id | name |
+----+------+
|  1 | Kim  |
+----+------+
1 row in set (0.00 sec)
```

## 10. A DECLAREd procedure variable uses the database default collation
<a id="10-procedure-local-variable"></a>

The crm database defaults to utf8mb4_unicode_ci, but crm.members.login_id is utf8mb4_0900_ai_ci. A variable declared with DECLARE v_id VARCHAR(20) DEFAULT 'kim01' inherits the database default, so WHERE login_id = v_id raised ERROR 1267; the second value, utf8mb4_unicode_ci, is the variable.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1267 · A DECLAREd procedure variable uses the database default collation
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE crm CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE TABLE crm.members (login_id VARCHAR(20) COLLATE utf8mb4_0900_ai_ci PRIMARY KEY, name VARCHAR(20));
INSERT INTO crm.members VALUES ('kim01', 'Kim');
DELIMITER //
CREATE PROCEDURE crm.find_kim()
BEGIN
  DECLARE v_id VARCHAR(20) DEFAULT 'kim01';
  SELECT name FROM crm.members WHERE login_id = v_id;
END//
DELIMITER ;
GRANT EXECUTE, SELECT ON crm.* TO lab_a;

-- [2] Reproduce · run as lab_a · expect ERROR 1267
CALL crm.find_kim();

-- [3] Check the cause · run as root
SELECT schema_name, default_collation_name FROM information_schema.schemata WHERE schema_name = 'crm';
SELECT column_name, collation_name FROM information_schema.columns WHERE table_schema = 'crm' AND table_name = 'members' AND column_name = 'login_id';

-- [4] Fix · run as root
DROP PROCEDURE crm.find_kim;
DELIMITER //
CREATE PROCEDURE crm.find_kim()
BEGIN
  DECLARE v_id VARCHAR(20) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci DEFAULT 'kim01';
  SELECT name FROM crm.members WHERE login_id = v_id;
END//
DELIMITER ;

-- [5] After the fix · run as lab_a · expect no error
CALL crm.find_kim();
```

Actual error output:

```
ERROR 1267 (HY000): Illegal mix of collations (utf8mb4_0900_ai_ci,IMPLICIT) and (utf8mb4_unicode_ci,IMPLICIT) for operation '='
```

After the fix:

```
+------+
| name |
+------+
| Kim  |
+------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

---
Source: [ErrorFixLab — 1267](https://errorfixlab.96ssg.com/en/mysql-1267/). Outputs are copied from the verification run, not written by hand.
