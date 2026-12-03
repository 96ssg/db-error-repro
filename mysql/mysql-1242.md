# MySQL ERROR 1242 (21000): Subquery returns more than 1 row

A subquery used where one value is expected (SELECT list, =, SET) returned two or more rows.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1242/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1242/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1242/)

## Causes

1. [Subquery in the SELECT list returns several rows for one customer](#1-scalar-subquery-in-select)
2. [WHERE col = (SELECT ...) when the subquery returns a list](#2-where-equals-subquery)
3. [UPDATE ... SET col = (SELECT ...) from a table with duplicate keys](#3-update-set-subquery)

## 1. Subquery in the SELECT list returns several rows for one customer
<a id="1-scalar-subquery-in-select"></a>

(SELECT a.city FROM addresses a WHERE a.customer_id = c.id) works while every customer has one address. Customer 1 has two (Seoul, Busan), so the query fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1242 · Subquery in the SELECT list returns several rows for one customer
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE addresses (id INT PRIMARY KEY, customer_id INT, city VARCHAR(20));
INSERT INTO customers VALUES (1, 'kim'), (2, 'lee');
INSERT INTO addresses VALUES (1, 1, 'Seoul'), (2, 1, 'Busan'), (3, 2, 'Incheon');

-- [2] Reproduce · run as lab_a · expect ERROR 1242
SELECT c.name,
  (SELECT a.city FROM addresses a WHERE a.customer_id = c.id) AS city
FROM customers c;

-- [3] Check · run as lab_a
SELECT customer_id, COUNT(*) FROM addresses GROUP BY customer_id HAVING COUNT(*) > 1;

-- [4] After the fix · run as lab_a · expect no error
SELECT c.name,
  (SELECT a.city FROM addresses a WHERE a.customer_id = c.id ORDER BY a.id LIMIT 1) AS city
FROM customers c ORDER BY c.id;
```

Actual error output:

```
ERROR 1242 (21000): Subquery returns more than 1 row
```

After the fix:

```
+------+---------+
| name | city    |
+------+---------+
| kim  | Seoul   |
| lee  | Incheon |
+------+---------+
2 rows in set (0.00 sec)
```

## 2. WHERE col = (SELECT ...) when the subquery returns a list
<a id="2-where-equals-subquery"></a>

dept_id = (SELECT id FROM depts WHERE region = 'EAST') expects one department, but EAST has two (10 Sales, 20 Support).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1242 · WHERE col = (SELECT ...) when the subquery returns a list
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE depts (id INT PRIMARY KEY, name VARCHAR(20), region VARCHAR(10));
CREATE TABLE employees (id INT PRIMARY KEY, name VARCHAR(20), dept_id INT);
INSERT INTO depts VALUES (10, 'Sales', 'EAST'), (20, 'Support', 'EAST'), (30, 'Dev', 'WEST');
INSERT INTO employees VALUES (1, 'kim', 10), (2, 'lee', 20), (3, 'park', 30);

-- [2] Reproduce · run as lab_a · expect ERROR 1242
SELECT name FROM employees
WHERE dept_id = (SELECT id FROM depts WHERE region = 'EAST');

-- [3] Check · run as lab_a
SELECT id, name FROM depts WHERE region = 'EAST';

-- [4] After the fix · run as lab_a · expect no error
SELECT name FROM employees
WHERE dept_id IN (SELECT id FROM depts WHERE region = 'EAST')
ORDER BY id;
```

Actual error output:

```
ERROR 1242 (21000): Subquery returns more than 1 row
```

After the fix:

```
+------+
| name |
+------+
| kim  |
| lee  |
+------+
2 rows in set (0.00 sec)
```

## 3. UPDATE ... SET col = (SELECT ...) from a table with duplicate keys
<a id="3-update-set-subquery"></a>

The upload table has two prices for P1 (uploaded on 11-01 and 11-02). SET price = (SELECT u.price ... WHERE u.code = p.code) gets two values for P1 and the whole UPDATE fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1242 · UPDATE ... SET col = (SELECT ...) from a table with duplicate keys
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (code VARCHAR(10) PRIMARY KEY, price INT);
CREATE TABLE price_upload (code VARCHAR(10), price INT, uploaded_at DATETIME);
INSERT INTO products VALUES ('P1', 1000), ('P2', 2000);
INSERT INTO price_upload VALUES ('P1', 1100, '2026-11-01 09:00:00'), ('P1', 1200, '2026-11-02 09:00:00'), ('P2', 2100, '2026-11-01 09:00:00');

-- [2] Reproduce · run as lab_a · expect ERROR 1242
UPDATE products p
SET price = (SELECT u.price FROM price_upload u WHERE u.code = p.code);

-- [3] Check · run as lab_a
SELECT code, COUNT(*) FROM price_upload GROUP BY code HAVING COUNT(*) > 1;

-- [4] After the fix · run as lab_a · expect no error
UPDATE products p
SET price = (SELECT u.price FROM price_upload u WHERE u.code = p.code
             ORDER BY u.uploaded_at DESC LIMIT 1);
SELECT * FROM products ORDER BY code;
```

Actual error output:

```
ERROR 1242 (21000): Subquery returns more than 1 row
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Rows matched: 2  Changed: 2  Warnings: 0

+------+-------+
| code | price |
+------+-------+
| P1   |  1200 |
| P2   |  2100 |
+------+-------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1242](https://errorfixlab.96ssg.com/en/mysql-1242/). Outputs are copied from the verification run, not written by hand.
