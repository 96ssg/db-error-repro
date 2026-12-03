# MySQL ERROR 1052 (23000): Column 'id' in field list is ambiguous

In a JOIN, a column name exists in more than one table and the query does not say which one.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1052/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1052/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1052/)

## Causes

1. [SELECT id with a JOIN where both tables have id](#1-ambiguous-in-field-list)
2. [WHERE status = ... when both tables have status](#2-ambiguous-in-where)
3. [ORDER BY created_at when both tables have created_at](#3-ambiguous-in-order-by)

## 1. SELECT id with a JOIN where both tables have id
<a id="1-ambiguous-in-field-list"></a>

SELECT id, name, amount FROM orders JOIN customers ON ... failed with Column 'id' in field list is ambiguous.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1052 · SELECT id with a JOIN where both tables have id
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO orders VALUES (10, 1, 100.00), (11, 2, 70.00);

-- [2] Reproduce · run as lab_a · expect ERROR 1052
SELECT id, name, amount FROM orders JOIN customers ON orders.customer_id = customers.id;

-- [3] Check · run as lab_a
SELECT table_name, column_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND column_name = 'id' ORDER BY table_name;

-- [4] After the fix · run as lab_a · expect no error
SELECT o.id AS order_id, c.name, o.amount FROM orders o JOIN customers c ON o.customer_id = c.id ORDER BY o.id;
```

Actual error output:

```
ERROR 1052 (23000): Column 'id' in field list is ambiguous
```

After the fix:

```
+----------+------+--------+
| order_id | name | amount |
+----------+------+--------+
|       10 | Kim  | 100.00 |
|       11 | Lee  |  70.00 |
+----------+------+--------+
2 rows in set (0.00 sec)
```

## 2. WHERE status = ... when both tables have status
<a id="2-ambiguous-in-where"></a>

customers and orders both had a status column. ... WHERE status = 'paid' failed with Column 'status' in where clause is ambiguous.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1052 · WHERE status = ... when both tables have status
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50), status VARCHAR(10));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, status VARCHAR(10));
INSERT INTO customers VALUES (1, 'Kim', 'active'), (2, 'Lee', 'closed');
INSERT INTO orders VALUES (10, 1, 'paid'), (11, 2, 'paid'), (12, 1, 'canceled');

-- [2] Reproduce · run as lab_a · expect ERROR 1052
SELECT o.id, c.name FROM orders o JOIN customers c ON o.customer_id = c.id WHERE status = 'paid';

-- [3] Check · run as lab_a
SELECT table_name, column_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND column_name = 'status' ORDER BY table_name;

-- [4] After the fix · run as lab_a · expect no error
SELECT o.id, c.name FROM orders o JOIN customers c ON o.customer_id = c.id WHERE o.status = 'paid' ORDER BY o.id;
```

Actual error output:

```
ERROR 1052 (23000): Column 'status' in where clause is ambiguous
```

After the fix:

```
+----+------+
| id | name |
+----+------+
| 10 | Kim  |
| 11 | Lee  |
+----+------+
2 rows in set (0.00 sec)
```

## 3. ORDER BY created_at when both tables have created_at
<a id="3-ambiguous-in-order-by"></a>

Both employees and departments had created_at. ORDER BY created_at failed with Column 'created_at' in order clause is ambiguous, even though the SELECT list itself used aliases.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1052 · ORDER BY created_at when both tables have created_at
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE departments (id INT PRIMARY KEY, name VARCHAR(50), created_at DATE);
CREATE TABLE employees (id INT PRIMARY KEY, dept_id INT, name VARCHAR(50), created_at DATE);
INSERT INTO departments VALUES (1, 'Sales', '2020-01-01'), (2, 'IT', '2021-01-01');
INSERT INTO employees VALUES (100, 1, 'Park', '2024-03-01'), (101, 2, 'Choi', '2023-05-01');

-- [2] Reproduce · run as lab_a · expect ERROR 1052
SELECT e.name AS employee, d.name AS department FROM employees e JOIN departments d ON e.dept_id = d.id ORDER BY created_at;

-- [3] Check · run as lab_a
SELECT table_name, column_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND column_name = 'created_at' ORDER BY table_name;

-- [4] After the fix · run as lab_a · expect no error
SELECT e.name AS employee, d.name AS department, e.created_at FROM employees e JOIN departments d ON e.dept_id = d.id ORDER BY e.created_at;
```

Actual error output:

```
ERROR 1052 (23000): Column 'created_at' in order clause is ambiguous
```

After the fix:

```
+----------+------------+------------+
| employee | department | created_at |
+----------+------------+------------+
| Choi     | IT         | 2023-05-01 |
| Park     | Sales      | 2024-03-01 |
+----------+------------+------------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1052](https://errorfixlab.96ssg.com/en/mysql-1052/). Outputs are copied from the verification run, not written by hand.
