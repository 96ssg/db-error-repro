# MySQL ERROR 3024 (HY000): Query execution was interrupted, maximum statement execution time exceeded

The SELECT ran longer than the max_execution_time limit (session variable or optimizer hint) and was stopped.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-3024/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-3024/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-3024/)

## Causes

1. [Session limit 1 second + correlated subquery on a column with no index](#1-session-limit-no-index)
2. [MAX_EXECUTION_TIME hint in the query + DEPENDENT SUBQUERY](#2-hint-limit-correlated-subquery)

## 1. Session limit 1 second + correlated subquery on a column with no index
<a id="1-session-limit-no-index"></a>

With SET SESSION max_execution_time = 1000, a query summing each customer's orders in a subquery (WHERE o.customer_id = c.id) failed with ERROR 3024. information_schema.STATISTICS showed only PRIMARY, so every customer scanned all orders.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3024 · Session limit 1 second + correlated subquery on a column with no index
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SET SESSION cte_max_recursion_depth = 100000;
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount INT);
INSERT INTO customers WITH RECURSIVE r(v) AS (SELECT 1 UNION ALL SELECT v + 1 FROM r WHERE v < 2000) SELECT v, CONCAT('cust', v) FROM r;
INSERT INTO orders WITH RECURSIVE r(v) AS (SELECT 1 UNION ALL SELECT v + 1 FROM r WHERE v < 100000) SELECT v, v % 2000 + 1, v % 100 FROM r;

-- [2] Reproduce · run as lab_a · expect ERROR 3024
SET SESSION max_execution_time = 1000;
SELECT c.id, c.name,
  (SELECT SUM(o.amount) FROM orders o WHERE o.customer_id = c.id) AS total
FROM customers c ORDER BY total DESC, c.id LIMIT 3;

-- [3] Check · run as lab_a
SELECT INDEX_NAME, COLUMN_NAME FROM information_schema.STATISTICS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'orders' ORDER BY INDEX_NAME;

-- [4] Fix · run as lab_a
CREATE INDEX idx_orders_customer ON orders (customer_id);

-- [5] After the fix · run as lab_a · expect no error
SET SESSION max_execution_time = 1000;
SELECT c.id, c.name,
  (SELECT SUM(o.amount) FROM orders o WHERE o.customer_id = c.id) AS total
FROM customers c ORDER BY total DESC, c.id LIMIT 3;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 3024 (HY000): Query execution was interrupted, maximum statement execution time exceeded
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+------+---------+-------+
| id   | name    | total |
+------+---------+-------+
|  100 | cust100 |  4950 |
|  200 | cust200 |  4950 |
|  300 | cust300 |  4950 |
+------+---------+-------+
3 rows in set (0.21 sec)
```

## 2. MAX_EXECUTION_TIME hint in the query + DEPENDENT SUBQUERY
<a id="2-hint-limit-correlated-subquery"></a>

The query itself had /*+ MAX_EXECUTION_TIME(1000) */, so the session setting did not matter; it failed with ERROR 3024. EXPLAIN showed DEPENDENT SUBQUERY on orders with type ALL and 100000 rows, run once per customer.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3024 · MAX_EXECUTION_TIME hint in the query + DEPENDENT SUBQUERY
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SET SESSION cte_max_recursion_depth = 100000;
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount INT);
INSERT INTO customers WITH RECURSIVE r(v) AS (SELECT 1 UNION ALL SELECT v + 1 FROM r WHERE v < 2000) SELECT v, CONCAT('cust', v) FROM r;
INSERT INTO orders WITH RECURSIVE r(v) AS (SELECT 1 UNION ALL SELECT v + 1 FROM r WHERE v < 100000) SELECT v, v % 2000 + 1, v % 100 FROM r;

-- [2] Reproduce · run as lab_a · expect ERROR 3024
SELECT /*+ MAX_EXECUTION_TIME(1000) */ c.id, c.name,
  (SELECT SUM(o.amount) FROM orders o WHERE o.customer_id = c.id) AS total
FROM customers c ORDER BY total DESC, c.id LIMIT 3;

-- [3] Check · run as lab_a
EXPLAIN SELECT /*+ MAX_EXECUTION_TIME(1000) */ c.id, c.name,
  (SELECT SUM(o.amount) FROM orders o WHERE o.customer_id = c.id) AS total
FROM customers c ORDER BY total DESC, c.id LIMIT 3;

-- [4] After the fix · run as lab_a · expect no error
SELECT /*+ MAX_EXECUTION_TIME(1000) */ c.id, c.name, SUM(o.amount) AS total
FROM customers c LEFT JOIN orders o ON o.customer_id = c.id
GROUP BY c.id, c.name ORDER BY total DESC, c.id LIMIT 3;
```

Actual error output:

```
ERROR 3024 (HY000): Query execution was interrupted, maximum statement execution time exceeded
```

After the fix:

```
+-----+---------+-------+
| id  | name    | total |
+-----+---------+-------+
| 100 | cust100 |  4950 |
| 200 | cust200 |  4950 |
| 300 | cust300 |  4950 |
+-----+---------+-------+
3 rows in set (0.06 sec)
```

---
Source: [ErrorFixLab — 3024](https://errorfixlab.96ssg.com/en/mysql-3024/). Outputs are copied from the verification run, not written by hand.
