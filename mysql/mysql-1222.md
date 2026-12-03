# MySQL ERROR 1222 (21000): The used SELECT statements have a different number of columns

The SELECTs joined by UNION or UNION ALL do not return the same number of columns.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1222/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1222/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1222/)

## Causes

1. [UNION of SELECTs with 3 and 2 columns](#1-union-different-column-count)
2. [SELECT * UNION ALL after a column was added to one table](#2-select-star-after-alter)

## 1. UNION of SELECTs with 3 and 2 columns
<a id="1-union-different-column-count"></a>

SELECT id, name, email FROM customers UNION SELECT id, name FROM suppliers failed with ERROR 1222 (21000): The used SELECT statements have a different number of columns. information_schema showed customers with 3 columns and suppliers with 2.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1222 · UNION of SELECTs with 3 and 2 columns
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20), email VARCHAR(40));
CREATE TABLE suppliers (id INT PRIMARY KEY, name VARCHAR(20));
INSERT INTO customers VALUES (1, 'Kim', 'kim@example.com');
INSERT INTO suppliers VALUES (7, 'Acme');

-- [2] Reproduce · run as lab_a · expect ERROR 1222
SELECT id, name, email FROM customers
UNION
SELECT id, name FROM suppliers;

-- [3] Check · run as lab_a
SELECT table_name, COUNT(*) AS columns FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name IN ('customers', 'suppliers')
GROUP BY table_name ORDER BY table_name;

-- [4] After the fix · run as lab_a · expect no error
SELECT id, name, email FROM customers
UNION
SELECT id, name, NULL FROM suppliers;
```

Actual error output:

```
ERROR 1222 (21000): The used SELECT statements have a different number of columns
```

After the fix:

```
+----+------+-----------------+
| id | name | email           |
+----+------+-----------------+
|  1 | Kim  | kim@example.com |
|  7 | Acme | NULL            |
+----+------+-----------------+
2 rows in set (0.01 sec)
```

## 2. SELECT * UNION ALL after a column was added to one table
<a id="2-select-star-after-alter"></a>

orders and orders_2023 started with the same columns, then ALTER TABLE orders ADD COLUMN status added a third. SELECT * FROM orders_2023 UNION ALL SELECT * FROM orders then failed with ERROR 1222.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1222 · SELECT * UNION ALL after a column was added to one table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT);
CREATE TABLE orders_2023 (id INT PRIMARY KEY, amount INT);
INSERT INTO orders VALUES (2, 300);
INSERT INTO orders_2023 VALUES (1, 100);
ALTER TABLE orders ADD COLUMN status VARCHAR(10) DEFAULT 'NEW';

-- [2] Reproduce · run as lab_a · expect ERROR 1222
SELECT * FROM orders_2023
UNION ALL
SELECT * FROM orders;

-- [3] Check · run as lab_a
SHOW COLUMNS FROM orders;

-- [4] After the fix · run as lab_a · expect no error
SELECT id, amount FROM orders_2023
UNION ALL
SELECT id, amount FROM orders
ORDER BY id;
```

Actual error output:

```
ERROR 1222 (21000): The used SELECT statements have a different number of columns
```

After the fix:

```
+----+--------+
| id | amount |
+----+--------+
|  1 |    100 |
|  2 |    300 |
+----+--------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1222](https://errorfixlab.96ssg.com/en/mysql-1222/). Outputs are copied from the verification run, not written by hand.
