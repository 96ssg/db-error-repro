# MySQL ERROR 1048 (23000): Column cannot be null

A NULL value is being written into a NOT NULL column.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1048/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1048/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1048/)

## Causes

1. [The INSERT passes NULL for a NOT NULL column](#1-insert-explicit-null)
2. [INSERT ... SELECT copies NULLs from the source](#2-insert-select-null-source)
3. [An UPDATE subquery finds no row and returns NULL](#3-update-subquery-no-match)
4. [SUM() for a customer with no orders is NULL, not 0](#4-sum-empty-set-null)
5. [A LEFT JOIN in INSERT ... SELECT finds no matching code](#5-insert-select-left-join-no-match)

## 1. The INSERT passes NULL for a NOT NULL column
<a id="1-insert-explicit-null"></a>

email is NOT NULL and the INSERT gives NULL for it. This often happens when the application sends an empty value as NULL.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · The INSERT passes NULL for a NOT NULL column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(50) NOT NULL, email VARCHAR(100) NOT NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1048
INSERT INTO customers (name, email) VALUES ('Kim', NULL);

-- [3] Check · run as lab_a
SELECT column_name, is_nullable FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'customers' ORDER BY ordinal_position;

-- [4] After the fix · run as lab_a · expect no error
INSERT INTO customers (name, email) VALUES ('Kim', 'kim@example.com');
SELECT * FROM customers;
```

Actual error output:

```
ERROR 1048 (23000): Column 'email' cannot be null
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+------+-----------------+
| id | name | email           |
+----+------+-----------------+
|  1 | Kim  | kim@example.com |
+----+------+-----------------+
1 row in set (0.01 sec)
```

## 2. INSERT ... SELECT copies NULLs from the source
<a id="2-insert-select-null-source"></a>

The import table has dept = NULL for 'Lee'. Copying into employees, where dept is NOT NULL, fails for the whole statement.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · INSERT ... SELECT copies NULLs from the source
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE import_rows (id INT, name VARCHAR(50), dept VARCHAR(20));
INSERT INTO import_rows VALUES (1, 'Kim', 'Sales'), (2, 'Lee', NULL);
CREATE TABLE employees (id INT PRIMARY KEY, name VARCHAR(50) NOT NULL, dept VARCHAR(20) NOT NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1048
INSERT INTO employees (id, name, dept) SELECT id, name, dept FROM import_rows;

-- [3] Check · run as lab_a
SELECT * FROM import_rows WHERE dept IS NULL;

-- [4] After the fix · run as lab_a · expect no error
INSERT INTO employees (id, name, dept) SELECT id, name, COALESCE(dept, 'UNASSIGNED') FROM import_rows;
SELECT * FROM employees ORDER BY id;
```

Actual error output:

```
ERROR 1048 (23000): Column 'dept' cannot be null
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+------+------------+
| id | name | dept       |
+----+------+------------+
|  1 | Kim  | Sales      |
|  2 | Lee  | UNASSIGNED |
+----+------+------------+
2 rows in set (0.00 sec)
```

## 3. An UPDATE subquery finds no row and returns NULL
<a id="3-update-subquery-no-match"></a>

SET price = (SELECT p.price FROM price_list p WHERE p.sku = oi.sku) returns NULL for sku B9, which is not in the price list. price is NOT NULL, so the UPDATE fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · An UPDATE subquery finds no row and returns NULL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE price_list (sku VARCHAR(10) PRIMARY KEY, price INT NOT NULL);
INSERT INTO price_list VALUES ('A1', 100);
CREATE TABLE order_items (id INT PRIMARY KEY, sku VARCHAR(10), price INT NOT NULL);
INSERT INTO order_items VALUES (1, 'A1', 0), (2, 'B9', 0);

-- [2] Reproduce · run as lab_a · expect ERROR 1048
UPDATE order_items oi SET price = (SELECT p.price FROM price_list p WHERE p.sku = oi.sku);

-- [3] Check · run as lab_a
SELECT oi.id, oi.sku, p.price FROM order_items oi LEFT JOIN price_list p ON p.sku = oi.sku ORDER BY oi.id;

-- [4] After the fix · run as lab_a · expect no error
UPDATE order_items oi JOIN price_list p ON p.sku = oi.sku SET oi.price = p.price;
SELECT * FROM order_items ORDER BY id;
```

Actual error output:

```
ERROR 1048 (23000): Column 'price' cannot be null
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+------+-------+
| id | sku  | price |
+----+------+-------+
|  1 | A1   |   100 |
|  2 | B9   |     0 |
+----+------+-------+
2 rows in set (0.00 sec)
```

## 4. SUM() for a customer with no orders is NULL, not 0
<a id="4-sum-empty-set-null"></a>

The UPDATE writes each customer's order total into total_amount (NOT NULL). Customer 1 has orders, customer 2 has none. Over zero rows SUM() returns NULL, not 0, so customer 2's row raised 1048 and the whole UPDATE failed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · SUM() for a customer with no orders is NULL, not 0
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, total_amount INT NOT NULL DEFAULT 0);
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount INT);
INSERT INTO customers VALUES (1, 0), (2, 0);
INSERT INTO orders VALUES (1, 1, 100), (2, 1, 250);

-- [2] Reproduce · run as lab_a · expect ERROR 1048
UPDATE customers c
SET total_amount = (SELECT SUM(o.amount) FROM orders o WHERE o.customer_id = c.id);

-- [3] Check the cause · run as lab_a
SELECT c.id, (SELECT SUM(o.amount) FROM orders o WHERE o.customer_id = c.id) AS sum_amount
FROM customers c ORDER BY c.id;

-- [4] Check · run as lab_a
SELECT SUM(amount) AS sum_none, COALESCE(SUM(amount), 0) AS coalesced FROM orders WHERE customer_id = 2;

-- [5] After the fix · run as lab_a · expect no error
UPDATE customers c
SET total_amount = (SELECT COALESCE(SUM(o.amount), 0) FROM orders o WHERE o.customer_id = c.id);
SELECT * FROM customers ORDER BY id;
```

Actual error output:

```
ERROR 1048 (23000): Column 'total_amount' cannot be null
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
Rows matched: 2  Changed: 1  Warnings: 0

+----+--------------+
| id | total_amount |
+----+--------------+
|  1 |          350 |
|  2 |            0 |
+----+--------------+
2 rows in set (0.00 sec)
```

## 5. A LEFT JOIN in INSERT ... SELECT finds no matching code
<a id="5-insert-select-left-join-no-match"></a>

Staging rows were LEFT JOINed to the department code table to fill in the department name, but employee 2 had code D30, which is not in depts. A LEFT JOIN fills the right side with NULL when there is no match, so dept_name (NOT NULL) raised 1048, and employee 1 was not inserted either.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · A LEFT JOIN in INSERT ... SELECT finds no matching code
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE depts (code VARCHAR(10) PRIMARY KEY, name VARCHAR(30));
INSERT INTO depts VALUES ('D10', 'Sales'), ('D20', 'IT');
CREATE TABLE stg_emps (id INT, name VARCHAR(30), dept_code VARCHAR(10));
INSERT INTO stg_emps VALUES (1, 'Kim', 'D10'), (2, 'Lee', 'D30');
CREATE TABLE emps (id INT PRIMARY KEY, name VARCHAR(30), dept_name VARCHAR(30) NOT NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1048
INSERT INTO emps (id, name, dept_name)
SELECT s.id, s.name, d.name
FROM stg_emps s LEFT JOIN depts d ON d.code = s.dept_code;

-- [3] Check the cause · run as lab_a
SELECT s.id, s.dept_code, d.name AS dept_name
FROM stg_emps s LEFT JOIN depts d ON d.code = s.dept_code
WHERE d.code IS NULL;

-- [4] Fix · run as lab_a
INSERT INTO depts VALUES ('D30', 'Logistics');

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO emps (id, name, dept_name)
SELECT s.id, s.name, d.name
FROM stg_emps s LEFT JOIN depts d ON d.code = s.dept_code;
SELECT * FROM emps ORDER BY id;
```

Actual error output:

```
ERROR 1048 (23000): Column 'dept_name' cannot be null
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+------+-----------+
| id | name | dept_name |
+----+------+-----------+
|  1 | Kim  | Sales     |
|  2 | Lee  | Logistics |
+----+------+-----------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1048](https://errorfixlab.96ssg.com/en/mysql-1048/). Outputs are copied from the verification run, not written by hand.
