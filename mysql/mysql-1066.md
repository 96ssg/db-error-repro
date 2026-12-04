# MySQL ERROR 1066 (42000): Not unique table/alias

The same table name or alias appears more than once in one FROM clause.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1066/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1066/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1066/)

## Causes

1. [Self join without aliases](#1-self-join-without-alias)
2. [Lookup table joined twice (from/to codes)](#2-same-table-joined-twice)
3. [Two different tables given the same alias](#3-same-alias-twice)

## 1. Self join without aliases
<a id="1-self-join-without-alias"></a>

To show each employee with their manager, employees was joined to itself as FROM employees JOIN employees ON .... MySQL failed with Not unique table/alias: 'employees'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1066 · Self join without aliases
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE employees (emp_id INT PRIMARY KEY, name VARCHAR(20), manager_id INT);
INSERT INTO employees VALUES (1, 'Kim', NULL), (2, 'Lee', 1), (3, 'Park', 1);

-- [2] Reproduce · run as lab_a · expect ERROR 1066
SELECT employees.name, employees.name FROM employees JOIN employees ON employees.manager_id = employees.emp_id;

-- [3] Check · run as lab_a
SELECT emp_id, name, manager_id FROM employees ORDER BY emp_id;

-- [4] After the fix · run as lab_a · expect no error
SELECT e.name AS employee, m.name AS manager FROM employees e JOIN employees m ON e.manager_id = m.emp_id ORDER BY e.emp_id;
```

Actual error output:

```
ERROR 1066 (42000): Not unique table/alias: 'employees'
```

After the fix:

```
+----------+---------+
| employee | manager |
+----------+---------+
| Lee      | Kim     |
| Park     | Kim     |
+----------+---------+
2 rows in set (0.00 sec)
```

## 2. Lookup table joined twice (from/to codes)
<a id="2-same-table-joined-twice"></a>

shipments has from_code and to_code, both pointing to codes. Joining codes twice without aliases failed with Not unique table/alias: 'codes'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1066 · Lookup table joined twice (from/to codes)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE codes (code VARCHAR(5) PRIMARY KEY, label VARCHAR(20));
INSERT INTO codes VALUES ('SEL', 'Seoul'), ('BSN', 'Busan');
CREATE TABLE shipments (ship_id INT PRIMARY KEY, from_code VARCHAR(5), to_code VARCHAR(5));
INSERT INTO shipments VALUES (1, 'SEL', 'BSN');

-- [2] Reproduce · run as lab_a · expect ERROR 1066
SELECT s.ship_id, codes.label, codes.label FROM shipments s JOIN codes ON codes.code = s.from_code JOIN codes ON codes.code = s.to_code;

-- [3] Check · run as lab_a
SELECT ship_id, from_code, to_code FROM shipments;

-- [4] After the fix · run as lab_a · expect no error
SELECT s.ship_id, f.label AS from_label, t.label AS to_label FROM shipments s JOIN codes f ON f.code = s.from_code JOIN codes t ON t.code = s.to_code;
```

Actual error output:

```
ERROR 1066 (42000): Not unique table/alias: 'codes'
```

After the fix:

```
+---------+------------+----------+
| ship_id | from_label | to_label |
+---------+------------+----------+
|       1 | Seoul      | Busan    |
+---------+------------+----------+
1 row in set (0.00 sec)
```

## 3. Two different tables given the same alias
<a id="3-same-alias-twice"></a>

FROM orders o JOIN customers o gives both tables the alias o. It failed with Not unique table/alias: 'o', usually a copy-paste slip.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1066 · Two different tables given the same alias
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (order_id INT PRIMARY KEY, cust_id INT);
CREATE TABLE customers (cust_id INT PRIMARY KEY, name VARCHAR(20));
INSERT INTO customers VALUES (10, 'Han');
INSERT INTO orders VALUES (100, 10);

-- [2] Reproduce · run as lab_a · expect ERROR 1066
SELECT o.order_id, o.name FROM orders o JOIN customers o ON o.cust_id = o.cust_id;

-- [3] Check · run as lab_a
SELECT table_name, column_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name IN ('orders', 'customers') ORDER BY table_name, ordinal_position;

-- [4] After the fix · run as lab_a · expect no error
SELECT o.order_id, c.name FROM orders o JOIN customers c ON c.cust_id = o.cust_id;
```

Actual error output:

```
ERROR 1066 (42000): Not unique table/alias: 'o'
```

After the fix:

```
+----------+------+
| order_id | name |
+----------+------+
|      100 | Han  |
+----------+------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1066](https://errorfixlab.96ssg.com/en/mysql-1066/). Outputs are copied from the verification run, not written by hand.
