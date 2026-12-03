# MySQL ERROR 1248 (42000): Every derived table must have its own alias

A subquery in FROM or JOIN (a derived table) has no alias.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1248/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1248/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1248/)

## Causes

1. [SELECT ... FROM (subquery) with no alias](#1-subquery-in-from-without-alias)
2. [JOIN to a subquery with no alias](#2-join-derived-table-without-alias)
3. [UPDATE ... WHERE IN (SELECT FROM (subquery)) — the ERROR 1093 workaround](#3-update-workaround-without-alias)

## 1. SELECT ... FROM (subquery) with no alias
<a id="1-subquery-in-from-without-alias"></a>

SELECT COUNT(*) FROM (SELECT customer_id FROM orders GROUP BY customer_id) failed with ERROR 1248.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1248 · SELECT ... FROM (subquery) with no alias
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));
INSERT INTO orders VALUES (1, 1, 100.00), (2, 1, 50.00), (3, 2, 70.00);

-- [2] Reproduce · run as lab_a · expect ERROR 1248
SELECT COUNT(*) FROM (SELECT customer_id FROM orders GROUP BY customer_id);

-- [3] Check · run as lab_a
SELECT customer_id FROM orders GROUP BY customer_id;

-- [4] After the fix · run as lab_a · expect no error
SELECT COUNT(*) AS customers FROM (SELECT customer_id FROM orders GROUP BY customer_id) AS t;
```

Actual error output:

```
ERROR 1248 (42000): Every derived table must have its own alias
```

After the fix:

```
+-----------+
| customers |
+-----------+
|         2 |
+-----------+
1 row in set (0.00 sec)
```

## 2. JOIN to a subquery with no alias
<a id="2-join-derived-table-without-alias"></a>

Joining customers to (SELECT customer_id, SUM(amount) AS total FROM orders GROUP BY customer_id) without a name failed with ERROR 1248.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1248 · JOIN to a subquery with no alias
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO orders VALUES (1, 1, 100.00), (2, 1, 50.00), (3, 2, 70.00);

-- [2] Reproduce · run as lab_a · expect ERROR 1248
SELECT c.name, total
FROM customers c
JOIN (SELECT customer_id, SUM(amount) AS total FROM orders GROUP BY customer_id) ON customer_id = c.id;

-- [3] Check · run as lab_a
SELECT customer_id, SUM(amount) AS total FROM orders GROUP BY customer_id;

-- [4] After the fix · run as lab_a · expect no error
SELECT c.name, s.total
FROM customers c
JOIN (SELECT customer_id, SUM(amount) AS total FROM orders GROUP BY customer_id) AS s ON s.customer_id = c.id
ORDER BY c.name;
```

Actual error output:

```
ERROR 1248 (42000): Every derived table must have its own alias
```

After the fix:

```
+------+--------+
| name | total  |
+------+--------+
| Kim  | 150.00 |
| Lee  |  70.00 |
+------+--------+
2 rows in set (0.00 sec)
```

## 3. UPDATE ... WHERE IN (SELECT FROM (subquery)) — the ERROR 1093 workaround
<a id="3-update-workaround-without-alias"></a>

To update a table based on itself, the inner query is wrapped in another subquery (the usual workaround for ERROR 1093). That wrapper is a derived table, and without an alias the UPDATE failed with ERROR 1248.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1248 · UPDATE ... WHERE IN (SELECT FROM (subquery)) — the ERROR 1093 workaround
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2), status VARCHAR(10));
INSERT INTO orders VALUES (1, 1, 100.00, 'new'), (2, 1, 50.00, 'new'), (3, 2, 70.00, 'new');

-- [2] Reproduce · run as lab_a · expect ERROR 1248
UPDATE orders SET status = 'vip'
WHERE customer_id IN (SELECT customer_id FROM (SELECT customer_id FROM orders GROUP BY customer_id HAVING SUM(amount) >= 100));

-- [3] Check · run as lab_a
SELECT customer_id FROM orders GROUP BY customer_id HAVING SUM(amount) >= 100;

-- [4] After the fix · run as lab_a · expect no error
UPDATE orders SET status = 'vip'
WHERE customer_id IN (SELECT customer_id FROM (SELECT customer_id FROM orders GROUP BY customer_id HAVING SUM(amount) >= 100) AS big);
SELECT id, customer_id, status FROM orders ORDER BY id;
```

Actual error output:

```
ERROR 1248 (42000): Every derived table must have its own alias
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Rows matched: 2  Changed: 2  Warnings: 0

+----+-------------+--------+
| id | customer_id | status |
+----+-------------+--------+
|  1 |           1 | vip    |
|  2 |           1 | vip    |
|  3 |           2 | new    |
+----+-------------+--------+
3 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1248](https://errorfixlab.96ssg.com/en/mysql-1248/). Outputs are copied from the verification run, not written by hand.
