# MySQL ERROR 1241 (21000): Operand should contain 1 column(s)

A subquery or value list returns a different number of columns than the place it is used expects.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1241/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1241/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1241/)

## Causes

1. [IN (SELECT id, name ...) returns two columns](#1-in-subquery-two-columns)
2. [Subquery in the SELECT list returns two columns](#2-scalar-subquery-two-columns)
3. [(a, b) IN (subquery with one column)](#3-row-comparison-column-count)

## 1. IN (SELECT id, name ...) returns two columns
<a id="1-in-subquery-two-columns"></a>

WHERE customer_id IN (SELECT id, name FROM customers WHERE grade = 'A') failed with ERROR 1241 (21000): Operand should contain 1 column(s). customer_id is one column, but the subquery returned two.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1241 · IN (SELECT id, name ...) returns two columns
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20), grade CHAR(1));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount INT);
INSERT INTO customers VALUES (1, 'Kim', 'A'), (2, 'Lee', 'B');
INSERT INTO orders VALUES (10, 1, 500), (11, 2, 300), (12, 1, 200);

-- [2] Reproduce · run as lab_a · expect ERROR 1241
SELECT id, amount FROM orders
WHERE customer_id IN (SELECT id, name FROM customers WHERE grade = 'A');

-- [3] Check · run as lab_a
SELECT id FROM customers WHERE grade = 'A';

-- [4] After the fix · run as lab_a · expect no error
SELECT id, amount FROM orders
WHERE customer_id IN (SELECT id FROM customers WHERE grade = 'A')
ORDER BY id;
```

Actual error output:

```
ERROR 1241 (21000): Operand should contain 1 column(s)
```

After the fix:

```
+----+--------+
| id | amount |
+----+--------+
| 10 |    500 |
| 12 |    200 |
+----+--------+
2 rows in set (0.00 sec)
```

## 2. Subquery in the SELECT list returns two columns
<a id="2-scalar-subquery-two-columns"></a>

A subquery used as a column value must return one column. (SELECT c.name, c.grade FROM customers c WHERE c.id = o.customer_id) AS customer raised ERROR 1241.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1241 · Subquery in the SELECT list returns two columns
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20), grade CHAR(1));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount INT);
INSERT INTO customers VALUES (1, 'Kim', 'A'), (2, 'Lee', 'B');
INSERT INTO orders VALUES (10, 1, 500), (11, 2, 300), (12, 1, 200);

-- [2] Reproduce · run as lab_a · expect ERROR 1241
SELECT o.id,
       (SELECT c.name, c.grade FROM customers c WHERE c.id = o.customer_id) AS customer
FROM orders o;

-- [3] Check · run as lab_a
SELECT o.id, c.name, c.grade
FROM orders o JOIN customers c ON c.id = o.customer_id
ORDER BY o.id;

-- [4] After the fix · run as lab_a · expect no error
SELECT o.id,
       (SELECT c.name FROM customers c WHERE c.id = o.customer_id) AS name,
       (SELECT c.grade FROM customers c WHERE c.id = o.customer_id) AS grade
FROM orders o
ORDER BY o.id;
```

Actual error output:

```
ERROR 1241 (21000): Operand should contain 1 column(s)
```

After the fix:

```
+----+------+-------+
| id | name | grade |
+----+------+-------+
| 10 | Kim  | A     |
| 11 | Lee  | B     |
| 12 | Kim  | A     |
+----+------+-------+
3 rows in set (0.00 sec)
```

## 3. (a, b) IN (subquery with one column)
<a id="3-row-comparison-column-count"></a>

WHERE (item, valid_from) IN (SELECT MAX(valid_from) FROM prices GROUP BY item) failed with Operand should contain 2 column(s). The left side has two columns, so the subquery must also return two.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1241 · (a, b) IN (subquery with one column)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE prices (item VARCHAR(10), valid_from DATE, price INT, PRIMARY KEY (item, valid_from));
INSERT INTO prices VALUES ('A1', '2024-01-01', 100), ('A1', '2024-03-01', 120), ('B7', '2024-01-01', 300);

-- [2] Reproduce · run as lab_a · expect ERROR 1241
SELECT item, valid_from, price FROM prices
WHERE (item, valid_from) IN (SELECT MAX(valid_from) FROM prices GROUP BY item);

-- [3] Check · run as lab_a
SELECT item, MAX(valid_from) FROM prices GROUP BY item ORDER BY item;

-- [4] After the fix · run as lab_a · expect no error
SELECT item, valid_from, price FROM prices
WHERE (item, valid_from) IN (SELECT item, MAX(valid_from) FROM prices GROUP BY item)
ORDER BY item;
```

Actual error output:

```
ERROR 1241 (21000): Operand should contain 2 column(s)
```

After the fix:

```
+------+------------+-------+
| item | valid_from | price |
+------+------------+-------+
| A1   | 2024-03-01 |   120 |
| B7   | 2024-01-01 |   300 |
+------+------------+-------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1241](https://errorfixlab.96ssg.com/en/mysql-1241/). Outputs are copied from the verification run, not written by hand.
