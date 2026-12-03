# MySQL ERROR 1111 (HY000): Invalid use of group function

An aggregate function (SUM, MAX, COUNT...) is used where MySQL cannot evaluate it.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1111/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1111/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1111/)

## Causes

1. [SUM() in WHERE instead of HAVING](#1-aggregate-in-where)
2. [Nested aggregate: MAX(SUM(...))](#2-nested-aggregate)
3. [UPDATE ... WHERE price = MAX(price)](#3-aggregate-in-update)

## 1. SUM() in WHERE instead of HAVING
<a id="1-aggregate-in-where"></a>

... WHERE SUM(amount) >= 100 GROUP BY customer_id failed with ERROR 1111. WHERE filters single rows before grouping, so the sum does not exist yet.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1111 · SUM() in WHERE instead of HAVING
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));
INSERT INTO orders VALUES (1, 1, 100.00), (2, 1, 50.00), (3, 2, 70.00);

-- [2] Reproduce · run as lab_a · expect ERROR 1111
SELECT customer_id, SUM(amount) AS total FROM orders WHERE SUM(amount) >= 100 GROUP BY customer_id;

-- [3] Check · run as lab_a
SELECT customer_id, SUM(amount) AS total FROM orders GROUP BY customer_id;

-- [4] After the fix · run as lab_a · expect no error
SELECT customer_id, SUM(amount) AS total FROM orders GROUP BY customer_id HAVING SUM(amount) >= 100;
```

Actual error output:

```
ERROR 1111 (HY000): Invalid use of group function
```

After the fix:

```
+-------------+--------+
| customer_id | total  |
+-------------+--------+
|           1 | 150.00 |
+-------------+--------+
1 row in set (0.00 sec)
```

## 2. Nested aggregate: MAX(SUM(...))
<a id="2-nested-aggregate"></a>

SELECT MAX(SUM(amount)) FROM orders GROUP BY customer_id failed with ERROR 1111. MySQL does not allow an aggregate inside another aggregate.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1111 · Nested aggregate: MAX(SUM(...))
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));
INSERT INTO orders VALUES (1, 1, 100.00), (2, 1, 50.00), (3, 2, 70.00);

-- [2] Reproduce · run as lab_a · expect ERROR 1111
SELECT MAX(SUM(amount)) AS best FROM orders GROUP BY customer_id;

-- [3] Check · run as lab_a
SELECT customer_id, SUM(amount) AS total FROM orders GROUP BY customer_id;

-- [4] After the fix · run as lab_a · expect no error
SELECT MAX(total) AS best FROM (SELECT customer_id, SUM(amount) AS total FROM orders GROUP BY customer_id) AS t;
```

Actual error output:

```
ERROR 1111 (HY000): Invalid use of group function
```

After the fix:

```
+--------+
| best   |
+--------+
| 150.00 |
+--------+
1 row in set (0.00 sec)
```

## 3. UPDATE ... WHERE price = MAX(price)
<a id="3-aggregate-in-update"></a>

UPDATE products SET is_top = 1 WHERE price = MAX(price) failed with ERROR 1111.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1111 · UPDATE ... WHERE price = MAX(price)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, price DECIMAL(10,2), is_top TINYINT DEFAULT 0);
INSERT INTO products (id, price) VALUES (1, 500.00), (2, 900.00), (3, 300.00);

-- [2] Reproduce · run as lab_a · expect ERROR 1111
UPDATE products SET is_top = 1 WHERE price = MAX(price);

-- [3] Check · run as lab_a
SELECT MAX(price) AS max_price FROM products;

-- [4] After the fix · run as lab_a · expect no error
UPDATE products p JOIN (SELECT MAX(price) AS max_price FROM products) m ON p.price = m.max_price SET p.is_top = 1;
SELECT * FROM products ORDER BY id;
```

Actual error output:

```
ERROR 1111 (HY000): Invalid use of group function
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+--------+--------+
| id | price  | is_top |
+----+--------+--------+
|  1 | 500.00 |      0 |
|  2 | 900.00 |      1 |
|  3 | 300.00 |      0 |
+----+--------+--------+
3 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1111](https://errorfixlab.96ssg.com/en/mysql-1111/). Outputs are copied from the verification run, not written by hand.
