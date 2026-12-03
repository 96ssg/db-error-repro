# MySQL ERROR 1172 (42000): Result consisted of more than one row

A SELECT ... INTO statement returned more than one row, but the target variable can hold only one.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1172/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1172/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1172/)

## Causes

1. [SELECT INTO inside a procedure matches several rows](#1-select-into-in-procedure)
2. [SELECT INTO @variable returns several rows](#2-select-into-user-variable)
3. [Duplicate data in a column that should be unique](#3-duplicate-lookup-key)

## 1. SELECT INTO inside a procedure matches several rows
<a id="1-select-into-in-procedure"></a>

Procedure get_price runs SELECT price INTO p_price FROM products WHERE category = p_cat;. Category 'A' has two rows (id 1 = 100, id 2 = 150), so CALL get_price('A', @price); fails with ERROR 1172.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1172 · SELECT INTO inside a procedure matches several rows
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, category VARCHAR(10), price INT);
INSERT INTO products VALUES (1, 'A', 100), (2, 'A', 150), (3, 'B', 300);
CREATE PROCEDURE get_price(IN p_cat VARCHAR(10), OUT p_price INT)
SELECT price INTO p_price FROM products WHERE category = p_cat;

-- [2] Reproduce · run as lab_a · expect ERROR 1172
CALL get_price('A', @price);

-- [3] Check · run as lab_a
SELECT id, category, price FROM products WHERE category = 'A';

-- [4] Fix · run as lab_a
DROP PROCEDURE get_price;
CREATE PROCEDURE get_price(IN p_cat VARCHAR(10), OUT p_price INT)
SELECT price INTO p_price FROM products WHERE category = p_cat ORDER BY id DESC LIMIT 1;

-- [5] After the fix · run as lab_a · expect no error
CALL get_price('A', @price);
SELECT @price AS price;
```

Actual error output:

```
ERROR 1172 (42000): Result consisted of more than one row
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+-------+
| price |
+-------+
|   150 |
+-------+
1 row in set (0.00 sec)
```

## 2. SELECT INTO @variable returns several rows
<a id="2-select-into-user-variable"></a>

No procedure is needed. SELECT price INTO @price FROM products WHERE category = 'A'; gives the same ERROR 1172, and COUNT(*) showed 2 matching rows.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1172 · SELECT INTO @variable returns several rows
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, category VARCHAR(10), price INT);
INSERT INTO products VALUES (1, 'A', 100), (2, 'A', 150), (3, 'B', 300);

-- [2] Reproduce · run as lab_a · expect ERROR 1172
SELECT price INTO @price FROM products WHERE category = 'A';

-- [3] Check · run as lab_a
SELECT COUNT(*) AS cnt FROM products WHERE category = 'A';

-- [4] After the fix · run as lab_a · expect no error
SELECT MAX(price) INTO @price FROM products WHERE category = 'A';
SELECT @price AS max_price;
```

Actual error output:

```
ERROR 1172 (42000): Result consisted of more than one row
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+-----------+
| max_price |
+-----------+
|       150 |
+-----------+
1 row in set (0.00 sec)
```

## 3. Duplicate data in a column that should be unique
<a id="3-duplicate-lookup-key"></a>

SELECT name INTO @name FROM customers WHERE code = 'C001'; assumes customer codes are unique, but the table had no constraint and C001 was inserted twice. The GROUP BY ... HAVING COUNT(*) > 1 check found C001 with 2 rows.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1172 · Duplicate data in a column that should be unique
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT AUTO_INCREMENT PRIMARY KEY, code VARCHAR(10), name VARCHAR(20));
INSERT INTO customers (code, name) VALUES ('C001', 'Kim'), ('C002', 'Lee'), ('C001', 'Kim');

-- [2] Reproduce · run as lab_a · expect ERROR 1172
SELECT name INTO @name FROM customers WHERE code = 'C001';

-- [3] Check · run as lab_a
SELECT code, COUNT(*) AS cnt FROM customers GROUP BY code HAVING COUNT(*) > 1;

-- [4] Fix · run as lab_a
DELETE FROM customers WHERE id = 3;
ALTER TABLE customers ADD UNIQUE KEY customers_code_uk (code);

-- [5] After the fix · run as lab_a · expect no error
SELECT name INTO @name FROM customers WHERE code = 'C001';
SELECT @name AS name;
```

Actual error output:

```
ERROR 1172 (42000): Result consisted of more than one row
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+------+
| name |
+------+
| Kim  |
+------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1172](https://errorfixlab.96ssg.com/en/mysql-1172/). Outputs are copied from the verification run, not written by hand.
