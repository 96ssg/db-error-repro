# MySQL ERROR 3024 (HY000): Query execution was interrupted, maximum statement execution time exceeded

A SELECT ran longer than the max_execution_time limit, so MySQL stopped it and returned no rows.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2027-01-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-3024/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-3024/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-3024/)

## Causes

1. [No index on the column used in the subquery](#1-session-limit-no-index)
2. [MAX_EXECUTION_TIME(5) was meant as 5 seconds](#2-limit-is-in-milliseconds)
3. [The limit comes from the server setting](#3-global-limit-set-by-the-dba)
4. [A limit set for an earlier query is still active](#4-limit-left-in-the-session)
5. [A subquery runs once per customer](#5-hint-limit-correlated-subquery)
6. [The join condition was forgotten](#6-missing-join-condition)
7. [An indexed text column is compared with a number](#7-number-compared-with-text-column)
8. [DATE(ordered_at) is calculated again for every day](#8-function-on-the-date-column)
9. [The index exists, but the table has no statistics yet](#9-no-statistics-after-bulk-load)
10. [OR inside the join condition](#10-or-in-join-condition)
11. [Running total with a subquery over all earlier rows](#11-running-total-with-self-join)
12. [A recursive query never ends](#12-recursive-query-in-a-loop)
13. [The SELECT ... FOR UPDATE is waiting for another transaction](#13-waiting-for-a-row-lock)
14. [A simple SELECT waits behind an ALTER TABLE](#14-waiting-behind-alter-table)

## 1. No index on the column used in the subquery
<a id="1-session-limit-no-index"></a>

The query adds up each customer's orders with WHERE o.customer_id = c.id. Without an index on customer_id, all 100,000 orders are read again for each of the 2,000 customers, and the 1-second limit is reached.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3024 · No index on the column used in the subquery
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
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

-- [3] Check the cause · run as lab_a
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

## 2. MAX_EXECUTION_TIME(5) was meant as 5 seconds
<a id="2-limit-is-in-milliseconds"></a>

The hint takes milliseconds, so this query got 5 thousandths of a second.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3024 · MAX_EXECUTION_TIME(5) was meant as 5 seconds
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SET SESSION cte_max_recursion_depth = 100000;
CREATE TABLE orders (id INT PRIMARY KEY, memo VARCHAR(200));
INSERT INTO orders WITH RECURSIVE r(v) AS (SELECT 1 UNION ALL SELECT v + 1 FROM r WHERE v < 100000) SELECT v, CONCAT('memo ', v, REPEAT('x', 100)) FROM r;

-- [2] Reproduce · run as lab_a · expect ERROR 3024
SELECT /*+ MAX_EXECUTION_TIME(5) */ COUNT(*) FROM orders WHERE memo LIKE '%99999%';

-- [3] Check the cause · run as lab_a
SET profiling = 1;
SELECT COUNT(*) FROM orders WHERE memo LIKE '%99999%';
SHOW PROFILES;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT /*+ MAX_EXECUTION_TIME(5000) */ COUNT(*) FROM orders WHERE memo LIKE '%99999%';
```

Actual error output:

```
ERROR 3024 (HY000): Query execution was interrupted, maximum statement execution time exceeded
```

After the fix:

```
+----------+
| COUNT(*) |
+----------+
|        1 |
+----------+
1 row in set (0.05 sec)
```

## 3. The limit comes from the server setting
<a id="3-global-limit-set-by-the-dba"></a>

Nothing in the query or the program sets a limit. The DBA set max_execution_time for the whole server, and every new connection takes it over. (10 ms in the lab, so that a small query shows it.)

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3024 · The limit comes from the server setting
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SET SESSION cte_max_recursion_depth = 100000;
CREATE TABLE orders (id INT PRIMARY KEY, memo VARCHAR(200));
INSERT INTO orders WITH RECURSIVE r(v) AS (SELECT 1 UNION ALL SELECT v + 1 FROM r WHERE v < 100000) SELECT v, CONCAT('memo ', v, REPEAT('x', 100)) FROM r;

-- [2] Setup · run as root
SET GLOBAL max_execution_time = 10;

-- [3] Reproduce · run as lab_a · expect ERROR 3024
SELECT COUNT(*) FROM orders WHERE memo LIKE '%99999%';

-- [4] Check the cause · run as lab_a
SELECT @@GLOBAL.max_execution_time AS global_ms, @@SESSION.max_execution_time AS session_ms;

-- [5] Fix: run the corrected statement · run as lab_a · expect no error
SET SESSION max_execution_time = 60000;
SELECT COUNT(*) FROM orders WHERE memo LIKE '%99999%';
```

Actual error output:

```
ERROR 3024 (HY000): Query execution was interrupted, maximum statement execution time exceeded
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+----------+
| COUNT(*) |
+----------+
|        1 |
+----------+
1 row in set (0.05 sec)
```

## 4. A limit set for an earlier query is still active
<a id="4-limit-left-in-the-session"></a>

A screen sets a short limit for its lookup and never resets it. The report that runs later in the same session stops. With a connection pool, this looks random, because it depends on which connection the report gets.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3024 · A limit set for an earlier query is still active
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SET SESSION cte_max_recursion_depth = 100000;
CREATE TABLE orders (id INT PRIMARY KEY, memo VARCHAR(200));
INSERT INTO orders WITH RECURSIVE r(v) AS (SELECT 1 UNION ALL SELECT v + 1 FROM r WHERE v < 100000) SELECT v, CONCAT('memo ', v, REPEAT('x', 100)) FROM r;

-- [2] Reproduce · run as lab_a · expect ERROR 3024
-- screen: quick lookup with a short limit
SET SESSION max_execution_time = 10;
SELECT id FROM orders WHERE id = 7;
-- report: runs later in the same session
SELECT COUNT(*) FROM orders WHERE memo LIKE '%99999%';

-- [3] Check the cause · run as root
SELECT @@GLOBAL.max_execution_time;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
-- screen: the limit belongs to this statement only
SELECT /*+ MAX_EXECUTION_TIME(10) */ id FROM orders WHERE id = 7;
-- report
SELECT COUNT(*) FROM orders WHERE memo LIKE '%99999%';
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+----+
| id |
+----+
|  7 |
+----+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

ERROR 3024 (HY000): Query execution was interrupted, maximum statement execution time exceeded
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+----+
| id |
+----+
|  7 |
+----+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+----------+
| COUNT(*) |
+----------+
|        1 |
+----------+
1 row in set (0.06 sec)
```

## 5. A subquery runs once per customer
<a id="5-hint-limit-correlated-subquery"></a>

The same 2,000 customers and 100,000 orders, with a 1-second hint. The total is calculated in a subquery in the SELECT list.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3024 · A subquery runs once per customer
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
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

-- [3] Check the cause · run as lab_a
EXPLAIN SELECT /*+ MAX_EXECUTION_TIME(1000) */ c.id, c.name,
  (SELECT SUM(o.amount) FROM orders o WHERE o.customer_id = c.id) AS total
FROM customers c ORDER BY total DESC, c.id LIMIT 3;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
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

## 6. The join condition was forgotten
<a id="6-missing-join-condition"></a>

FROM customers c, orders o without o.customer_id = c.id pairs every customer with every order: 2,000 x 100,000 = 200 million combinations.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3024 · The join condition was forgotten
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SET SESSION cte_max_recursion_depth = 100000;
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
INSERT INTO customers WITH RECURSIVE r(v) AS (SELECT 1 UNION ALL SELECT v + 1 FROM r WHERE v < 2000) SELECT v, CONCAT('cust', v) FROM r;
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount INT);
INSERT INTO orders WITH RECURSIVE r(v) AS (SELECT 1 UNION ALL SELECT v + 1 FROM r WHERE v < 100000) SELECT v, v % 2000 + 1, v % 100 FROM r;

-- [2] Reproduce · run as lab_a · expect ERROR 3024
SET SESSION max_execution_time = 1000;
SELECT SUM(o.amount) AS total FROM customers c, orders o WHERE c.name LIKE 'cust%';

-- [3] Check the cause · run as lab_a
EXPLAIN FORMAT=TREE SELECT SUM(o.amount) AS total FROM customers c, orders o WHERE c.name LIKE 'cust%';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET SESSION max_execution_time = 1000;
SELECT SUM(o.amount) AS total FROM customers c JOIN orders o ON o.customer_id = c.id WHERE c.name LIKE 'cust%';
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 3024 (HY000): Query execution was interrupted, maximum statement execution time exceeded
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+---------+
| total   |
+---------+
| 4950000 |
+---------+
1 row in set (0.07 sec)
```

## 7. An indexed text column is compared with a number
<a id="7-number-compared-with-text-column"></a>

customer_no is a VARCHAR with an index, but it is compared with the integer c.id. MySQL has to convert every stored value, so it cannot use the index.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3024 · An indexed text column is compared with a number
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SET SESSION cte_max_recursion_depth = 100000;
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
INSERT INTO customers WITH RECURSIVE r(v) AS (SELECT 1 UNION ALL SELECT v + 1 FROM r WHERE v < 2000) SELECT v, CONCAT('cust', v) FROM r;
CREATE TABLE orders (id INT PRIMARY KEY, customer_no VARCHAR(20), amount INT, KEY idx_customer_no (customer_no));
INSERT INTO orders WITH RECURSIVE r(v) AS (SELECT 1 UNION ALL SELECT v + 1 FROM r WHERE v < 100000) SELECT v, v % 2000 + 1, v % 100 FROM r;
ANALYZE TABLE orders;

-- [2] Reproduce · run as lab_a · expect ERROR 3024
SET SESSION max_execution_time = 1000;
SELECT c.id, (SELECT SUM(o.amount) FROM orders o WHERE o.customer_no = c.id) AS total
FROM customers c ORDER BY total DESC, c.id LIMIT 3;

-- [3] Check the cause · run as lab_a
EXPLAIN SELECT c.id, (SELECT SUM(o.amount) FROM orders o WHERE o.customer_no = c.id) AS total
FROM customers c;
SHOW WARNINGS;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET SESSION max_execution_time = 1000;
SELECT c.id, (SELECT SUM(o.amount) FROM orders o WHERE o.customer_no = CAST(c.id AS CHAR)) AS total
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

+------+-------+
| id   | total |
+------+-------+
|  100 |  4950 |
|  200 |  4950 |
|  300 |  4950 |
+------+-------+
3 rows in set (0.08 sec)
```

## 8. DATE(ordered_at) is calculated again for every day
<a id="8-function-on-the-date-column"></a>

The report counts orders per day with a subquery for each of 365 days. Because of DATE(...) on the column, each subquery goes through all 100,000 rows.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3024 · DATE(ordered_at) is calculated again for every day
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SET SESSION cte_max_recursion_depth = 100000;
CREATE TABLE days (d DATE PRIMARY KEY);
INSERT INTO days WITH RECURSIVE r(v) AS (SELECT 1 UNION ALL SELECT v + 1 FROM r WHERE v < 365) SELECT '2025-12-31' + INTERVAL v DAY FROM r;
CREATE TABLE orders (id INT PRIMARY KEY, ordered_at DATETIME, amount INT, KEY idx_ordered_at (ordered_at));
INSERT INTO orders WITH RECURSIVE r(v) AS (SELECT 1 UNION ALL SELECT v + 1 FROM r WHERE v < 100000) SELECT v, '2026-01-01' + INTERVAL v * 5 MINUTE, v % 100 FROM r;

-- [2] Reproduce · run as lab_a · expect ERROR 3024
SET SESSION max_execution_time = 1000;
SELECT d.d, (SELECT COUNT(*) FROM orders o WHERE DATE(o.ordered_at) = d.d) AS cnt
FROM days d ORDER BY cnt DESC, d.d LIMIT 3;

-- [3] Check the cause · run as lab_a
EXPLAIN SELECT d.d, (SELECT COUNT(*) FROM orders o WHERE DATE(o.ordered_at) = d.d) AS cnt
FROM days d;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET SESSION max_execution_time = 1000;
SELECT d.d, COUNT(o.od) AS cnt
FROM days d LEFT JOIN (SELECT DATE(ordered_at) AS od FROM orders) o ON o.od = d.d
GROUP BY d.d ORDER BY cnt DESC, d.d LIMIT 3;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 3024 (HY000): Query execution was interrupted, maximum statement execution time exceeded
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+------------+-----+
| d          | cnt |
+------------+-----+
| 2026-01-02 | 288 |
| 2026-01-03 | 288 |
| 2026-01-04 | 288 |
+------------+-----+
3 rows in set (0.04 sec)
```

## 9. The index exists, but the table has no statistics yet
<a id="9-no-statistics-after-bulk-load"></a>

100,000 rows were just loaded and the table was never analyzed. MySQL knows the index but chooses a full scan. In the lab, STATS_AUTO_RECALC = 0 keeps the automatic update from fixing this in the background.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3024 · The index exists, but the table has no statistics yet
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SET SESSION cte_max_recursion_depth = 100000;
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
INSERT INTO customers WITH RECURSIVE r(v) AS (SELECT 1 UNION ALL SELECT v + 1 FROM r WHERE v < 2000) SELECT v, CONCAT('cust', v) FROM r;
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount INT, KEY idx_customer (customer_id)) STATS_AUTO_RECALC = 0;
INSERT INTO orders WITH RECURSIVE r(v) AS (SELECT 1 UNION ALL SELECT v + 1 FROM r WHERE v < 100000) SELECT v, v % 2000 + 1, v % 100 FROM r;

-- [2] Reproduce · run as lab_a · expect ERROR 3024
SET SESSION max_execution_time = 1000;
SELECT c.id, (SELECT SUM(o.amount) FROM orders o WHERE o.customer_id = c.id) AS total
FROM customers c ORDER BY total DESC, c.id LIMIT 3;

-- [3] Check the cause · run as lab_a
EXPLAIN SELECT c.id, (SELECT SUM(o.amount) FROM orders o WHERE o.customer_id = c.id) AS total
FROM customers c;

-- [4] Fix · run as lab_a
ANALYZE TABLE orders;
EXPLAIN SELECT c.id, (SELECT SUM(o.amount) FROM orders o WHERE o.customer_id = c.id) AS total
FROM customers c;

-- [5] After the fix · run as lab_a · expect no error
SET SESSION max_execution_time = 1000;
SELECT c.id, (SELECT SUM(o.amount) FROM orders o WHERE o.customer_id = c.id) AS total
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

+------+-------+
| id   | total |
+------+-------+
|  100 |  4950 |
|  200 |  4950 |
|  300 |  4950 |
+------+-------+
3 rows in set (0.07 sec)
```

## 10. OR inside the join condition
<a id="10-or-in-join-condition"></a>

Inquiries are matched to customers by phone or by e-mail. With OR, MySQL cannot join on either column and compares all 50,000 x 5,000 pairs.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3024 · OR inside the join condition
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SET SESSION cte_max_recursion_depth = 100000;
CREATE TABLE customers (id INT PRIMARY KEY, phone VARCHAR(20), email VARCHAR(40));
INSERT INTO customers WITH RECURSIVE r(v) AS (SELECT 1 UNION ALL SELECT v + 1 FROM r WHERE v < 5000) SELECT v, CONCAT('010', LPAD(v, 8, '0')), CONCAT('user', v, '@example.com') FROM r;
CREATE TABLE inquiries (id INT PRIMARY KEY, phone VARCHAR(20), email VARCHAR(40));
INSERT INTO inquiries WITH RECURSIVE r(v) AS (SELECT 1 UNION ALL SELECT v + 1 FROM r WHERE v < 50000) SELECT v, CONCAT('010', LPAD(v, 8, '0')), CONCAT('user', v + 1, '@example.com') FROM r;

-- [2] Reproduce · run as lab_a · expect ERROR 3024
SET SESSION max_execution_time = 1000;
SELECT COUNT(*) FROM inquiries q JOIN customers c ON q.phone = c.phone OR q.email = c.email;

-- [3] Check the cause · run as lab_a
EXPLAIN FORMAT=TREE SELECT COUNT(*) FROM inquiries q JOIN customers c ON q.phone = c.phone OR q.email = c.email;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET SESSION max_execution_time = 1000;
SELECT COUNT(*) FROM (
  SELECT q.id AS inquiry_id, c.id AS customer_id FROM inquiries q JOIN customers c ON q.phone = c.phone
  UNION
  SELECT q.id, c.id FROM inquiries q JOIN customers c ON q.email = c.email) m;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 3024 (HY000): Query execution was interrupted, maximum statement execution time exceeded
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+----------+
| COUNT(*) |
+----------+
|     9999 |
+----------+
1 row in set (0.05 sec)
```

## 11. Running total with a subquery over all earlier rows
<a id="11-running-total-with-self-join"></a>

For each of 30,000 payments the subquery adds up every payment before it. Twice as many rows means four times the work.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3024 · Running total with a subquery over all earlier rows
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SET SESSION cte_max_recursion_depth = 100000;
CREATE TABLE payments (id INT PRIMARY KEY, amount INT);
INSERT INTO payments WITH RECURSIVE r(v) AS (SELECT 1 UNION ALL SELECT v + 1 FROM r WHERE v < 30000) SELECT v, v % 100 FROM r;

-- [2] Reproduce · run as lab_a · expect ERROR 3024
SET SESSION max_execution_time = 1000;
SELECT p.id, (SELECT SUM(x.amount) FROM payments x WHERE x.id <= p.id) AS running_total
FROM payments p ORDER BY running_total DESC, p.id DESC LIMIT 3;

-- [3] Check the cause · run as lab_a
EXPLAIN SELECT p.id, (SELECT SUM(x.amount) FROM payments x WHERE x.id <= p.id) AS running_total
FROM payments p;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET SESSION max_execution_time = 1000;
SELECT id, SUM(amount) OVER (ORDER BY id) AS running_total
FROM payments ORDER BY running_total DESC, id DESC LIMIT 3;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 3024 (HY000): Query execution was interrupted, maximum statement execution time exceeded
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+-------+---------------+
| id    | running_total |
+-------+---------------+
| 30000 |       1485000 |
| 29999 |       1485000 |
| 29998 |       1484901 |
+-------+---------------+
3 rows in set (0.02 sec)
```

## 12. A recursive query never ends
<a id="12-recursive-query-in-a-loop"></a>

The department data has a loop: 1 is under 3, 3 is under 2, 2 is under 1. UNION ALL follows it forever. Normally MySQL stops at 1,000 rounds, but here cte_max_recursion_depth had been raised.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3024 · A recursive query never ends
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE dept (id INT PRIMARY KEY, parent_id INT, name VARCHAR(20));
INSERT INTO dept VALUES (1, 3, 'Head office'), (2, 1, 'Sales'), (3, 2, 'Seoul team');

-- [2] Reproduce · run as lab_a · expect ERROR 3024
SET SESSION cte_max_recursion_depth = 4294967295;
SET SESSION max_execution_time = 1000;
WITH RECURSIVE t AS (
  SELECT id, parent_id FROM dept WHERE id = 1
  UNION ALL
  SELECT d.id, d.parent_id FROM dept d JOIN t ON d.parent_id = t.id)
SELECT COUNT(*) FROM t;

-- [3] Check the cause · run as lab_a
SELECT id, parent_id, name FROM dept;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET SESSION cte_max_recursion_depth = 4294967295;
SET SESSION max_execution_time = 1000;
WITH RECURSIVE t AS (
  SELECT id, parent_id FROM dept WHERE id = 1
  UNION
  SELECT d.id, d.parent_id FROM dept d JOIN t ON d.parent_id = t.id)
SELECT COUNT(*) FROM t;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

ERROR 3024 (HY000): Query execution was interrupted, maximum statement execution time exceeded
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+----------+
| COUNT(*) |
+----------+
|        3 |
+----------+
1 row in set (0.00 sec)
```

## 13. The SELECT ... FOR UPDATE is waiting for another transaction
<a id="13-waiting-for-a-row-lock"></a>

The query itself is trivial. Session A changed the row and has not committed. The waiting time counts too, so after 1 second B gets 3024 and not 1205, because the lock wait limit is 50 seconds.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3024 · The SELECT ... FOR UPDATE is waiting for another transaction
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock (item_id INT PRIMARY KEY, qty INT);
INSERT INTO stock VALUES (1, 100), (2, 50);

-- [2] Reproduce · expect ERROR 3024 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
START TRANSACTION;
UPDATE stock SET qty = qty - 1 WHERE item_id = 1;
-- Session B · run as lab_a
SELECT @@innodb_lock_wait_timeout;
SET SESSION max_execution_time = 1000;
-- Session B · run as lab_a
SELECT qty FROM stock WHERE item_id = 1 FOR UPDATE;

-- [3] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
START TRANSACTION;
UPDATE stock SET qty = qty - 1 WHERE item_id = 1;
-- Session A · Fix · run as lab_a
COMMIT;
-- Session B · run as lab_a
SET SESSION max_execution_time = 1000;
SELECT qty FROM stock WHERE item_id = 1 FOR UPDATE;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[B] +----------------------------+
| @@innodb_lock_wait_timeout |
+----------------------------+
|                         50 |
+----------------------------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
[B] ERROR 3024 (HY000): Query execution was interrupted, maximum statement execution time exceeded
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[A] Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)

+------+
| qty  |
+------+
|   99 |
+------+
1 row in set (0.00 sec)
```

## 14. A simple SELECT waits behind an ALTER TABLE
<a id="14-waiting-behind-alter-table"></a>

A has an open transaction that read the table. B's ALTER TABLE waits for A, and every new query on the table queues up behind B. C only wants one row and runs into its limit. (In the lab, B gives up after 6 seconds with 1205, so that the test ends.)

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3024 · A simple SELECT waits behind an ALTER TABLE
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock (item_id INT PRIMARY KEY, qty INT);
INSERT INTO stock VALUES (1, 100), (2, 50);

-- [2] Reproduce · expect ERROR 3024 · 4 sessions open at the same time (A, B, C, D), run in this order
-- Session A · run as lab_a
START TRANSACTION;
SELECT qty FROM stock WHERE item_id = 1;
-- Session B · run as lab_a
SET SESSION lock_wait_timeout = 6;
-- Session B · run as lab_a · waits (lock / still running)
ALTER TABLE stock ADD COLUMN note VARCHAR(20);
-- Session C · run as lab_a
SET SESSION max_execution_time = 1000;
SELECT qty FROM stock WHERE item_id = 2;
-- Session D · Check · run as root
SELECT id, state, info FROM information_schema.processlist WHERE state = 'Waiting for table metadata lock';

-- [3] After the fix · expect no error · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
START TRANSACTION;
SELECT qty FROM stock WHERE item_id = 1;
-- Session B · run as lab_a · waits (lock / still running)
ALTER TABLE stock ADD COLUMN note VARCHAR(20);
-- Session A · Fix · run as lab_a
COMMIT;
-- Session C · run as lab_a
SET SESSION max_execution_time = 1000;
SELECT qty FROM stock WHERE item_id = 2;
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

+------+
| qty  |
+------+
|  100 |
+------+
1 row in set (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)
[C] Query OK, 0 rows affected (0.00 sec)

ERROR 3024 (HY000): Query execution was interrupted, maximum statement execution time exceeded
[D] +-----+---------------------------------+-----------------------------------------------+
| id  | state                           | info                                          |
+-----+---------------------------------+-----------------------------------------------+
| 628 | Waiting for table metadata lock | ALTER TABLE stock ADD COLUMN note VARCHAR(20) |
+-----+---------------------------------+-----------------------------------------------+
1 row in set, 1 warning (0.00 sec)
[B] ERROR 1205 (HY000): Lock wait timeout exceeded; try restarting transaction
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

+------+
| qty  |
+------+
|  100 |
+------+
1 row in set (0.00 sec)
[A] Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 0 rows affected (1.31 sec)
Records: 0  Duplicates: 0  Warnings: 0
[C] Query OK, 0 rows affected (0.00 sec)

+------+
| qty  |
+------+
|   50 |
+------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 3024](https://errorfixlab.96ssg.com/en/mysql-3024/). Outputs are copied from the verification run, not written by hand.
