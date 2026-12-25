# MySQL ERROR 1055 (42000): Expression is not in GROUP BY clause and contains nonaggregated column

The query shows a column that is neither in GROUP BY nor inside an aggregate, so MySQL cannot tell which row's value to use.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-25

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1055/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1055/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1055/)

## Causes

1. [An extra column in SELECT that is not in GROUP BY](#1-nonaggregated-column)
2. [SELECT * with GROUP BY to remove duplicates](#2-select-star-group-by)
3. [Trying to get the latest row per group with MAX() plus other columns](#3-latest-row-per-group)
4. [A row condition written in HAVING, with the column added to SELECT](#4-having-row-filter)
5. [ORDER BY a column that is not grouped](#5-order-by-nonaggregated)
6. [Pivot with CASE WHEN but no SUM() around it](#6-case-pivot-without-sum)
7. [GROUP BY expression differs from the SELECT expression (DATE() vs DATE_FORMAT())](#7-group-by-expression-mismatch)
8. [The joined code table has no PRIMARY KEY or UNIQUE key](#8-join-code-table-without-key)
9. [The GROUP BY column has a UNIQUE key but allows NULL](#9-unique-key-allows-null)
10. [RANK() OVER (ORDER BY amount) in a grouped query](#10-rank-window-raw-column)
11. [WITH ROLLUP added to a query that worked](#11-rollup-with-name)
12. [GROUP BY id on a UNION ALL subquery](#12-union-derived-table)
13. [The same expression with ? placeholders in SELECT and GROUP BY](#13-placeholder-in-group-by)
14. [sql_mode was changed, but a stored procedure still fails](#14-procedure-keeps-old-sql-mode)

## 1. An extra column in SELECT that is not in GROUP BY
<a id="1-nonaggregated-column"></a>

GROUP BY customer_id with customer_name in SELECT fails: customer_name is a plain column of orders, and MySQL cannot assume it is the same for every row of a customer.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1055 · An extra column in SELECT that is not in GROUP BY
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, customer_name VARCHAR(30), amount INT);
INSERT INTO orders VALUES (1,10,'Kim',100),(2,10,'Kim',200),(3,20,'Lee',50);

-- [2] Reproduce · run as lab_a · expect ERROR 1055
SELECT customer_id, customer_name, SUM(amount) AS total
FROM orders GROUP BY customer_id;

-- [3] Check the cause · run as lab_a
SELECT @@sql_mode;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT customer_id, customer_name, SUM(amount) AS total
FROM orders GROUP BY customer_id, customer_name;
SELECT customer_id, ANY_VALUE(customer_name) AS customer_name, SUM(amount) AS total
FROM orders GROUP BY customer_id;
```

Actual error output:

```
ERROR 1055 (42000): Expression #2 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'lab_a.orders.customer_name' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
+-------------+---------------+-------+
| customer_id | customer_name | total |
+-------------+---------------+-------+
|          10 | Kim           |   300 |
|          20 | Lee           |    50 |
+-------------+---------------+-------+
2 rows in set (0.00 sec)

+-------------+---------------+-------+
| customer_id | customer_name | total |
+-------------+---------------+-------+
|          10 | Kim           |   300 |
|          20 | Lee           |    50 |
+-------------+---------------+-------+
2 rows in set (0.00 sec)
```

## 2. SELECT * with GROUP BY to remove duplicates
<a id="2-select-star-group-by"></a>

SELECT * FROM members GROUP BY email was meant to keep one member per email. * expands to every column, so the first one, id, already fails as Expression #1.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1055 · SELECT * with GROUP BY to remove duplicates
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, email VARCHAR(50), name VARCHAR(20));
INSERT INTO members VALUES (1,'kim@example.com','Kim'),(2,'kim@example.com','Kim J.'),(3,'lee@example.com','Lee');

-- [2] Reproduce · run as lab_a · expect ERROR 1055
SELECT * FROM members GROUP BY email;

-- [3] Check the cause · run as lab_a
SELECT email, COUNT(*) AS cnt, MIN(id) AS first_id, MAX(id) AS last_id
FROM members GROUP BY email;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT * FROM members
WHERE id IN (SELECT MIN(id) FROM members GROUP BY email);
```

Actual error output:

```
ERROR 1055 (42000): Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'lab_a.members.id' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
+----+-----------------+------+
| id | email           | name |
+----+-----------------+------+
|  1 | kim@example.com | Kim  |
|  3 | lee@example.com | Lee  |
+----+-----------------+------+
2 rows in set (0.00 sec)
```

## 3. Trying to get the latest row per group with MAX() plus other columns
<a id="3-latest-row-per-group"></a>

SELECT customer_id, MAX(order_date), amount ... GROUP BY customer_id looks like it returns the amount of the latest order, but amount is not tied to the MAX row, so MySQL rejects it (Expression #3).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1055 · Trying to get the latest row per group with MAX() plus other columns
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, order_date DATE, amount INT);
INSERT INTO orders VALUES (1,10,'2026-11-01',100),(2,10,'2026-11-20',200),(3,20,'2026-11-05',50),(4,20,'2026-11-03',70);

-- [2] Reproduce · run as lab_a · expect ERROR 1055
SELECT customer_id, MAX(order_date) AS last_date, amount
FROM orders GROUP BY customer_id;

-- [3] Check the cause · run as lab_a
SELECT customer_id, MAX(order_date) AS last_date FROM orders GROUP BY customer_id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT customer_id, order_date AS last_date, amount FROM (
  SELECT customer_id, order_date, amount,
         ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY order_date DESC) AS rn
  FROM orders) t
WHERE rn = 1;
```

Actual error output:

```
ERROR 1055 (42000): Expression #3 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'lab_a.orders.amount' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
+-------------+------------+--------+
| customer_id | last_date  | amount |
+-------------+------------+--------+
|          10 | 2026-11-20 |    200 |
|          20 | 2026-11-05 |     50 |
+-------------+------------+--------+
2 rows in set (0.00 sec)
```

## 4. A row condition written in HAVING, with the column added to SELECT
<a id="4-having-row-filter"></a>

The total should cover paid orders only, but the condition is HAVING status = 'PAID' and status was put in SELECT for it. HAVING filters groups after the rows are combined, and a group can hold several statuses.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1055 · A row condition written in HAVING, with the column added to SELECT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, status VARCHAR(10), amount INT);
INSERT INTO orders VALUES (1,10,'PAID',100),(2,10,'CANCEL',200),(3,20,'PAID',50),(4,20,'PAID',70);

-- [2] Reproduce · run as lab_a · expect ERROR 1055
SELECT customer_id, status, SUM(amount) AS total
FROM orders GROUP BY customer_id
HAVING status = 'PAID';

-- [3] Check the cause · run as lab_a
SELECT customer_id, COUNT(DISTINCT status) AS statuses, SUM(amount) AS all_total
FROM orders GROUP BY customer_id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT customer_id, SUM(amount) AS total
FROM orders
WHERE status = 'PAID'
GROUP BY customer_id;
```

Actual error output:

```
ERROR 1055 (42000): Expression #2 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'lab_a.orders.status' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
+-------------+-------+
| customer_id | total |
+-------------+-------+
|          10 |   100 |
|          20 |   120 |
+-------------+-------+
2 rows in set (0.00 sec)
```

## 5. ORDER BY a column that is not grouped
<a id="5-order-by-nonaggregated"></a>

The SELECT list is fine, but ORDER BY order_date sorts by a column with several values per customer. The error says Expression #1 of ORDER BY clause.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1055 · ORDER BY a column that is not grouped
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, order_date DATE, amount INT);
INSERT INTO orders VALUES (1,10,'2026-11-01',100),(2,10,'2026-11-20',200),(3,20,'2026-11-05',50);

-- [2] Reproduce · run as lab_a · expect ERROR 1055
SELECT customer_id, SUM(amount) AS total
FROM orders GROUP BY customer_id
ORDER BY order_date DESC;

-- [3] Check the cause · run as lab_a
SELECT customer_id, MAX(order_date) AS last_date, SUM(amount) AS total FROM orders GROUP BY customer_id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT customer_id, SUM(amount) AS total
FROM orders GROUP BY customer_id
ORDER BY MAX(order_date) DESC;
```

Actual error output:

```
ERROR 1055 (42000): Expression #1 of ORDER BY clause is not in GROUP BY clause and contains nonaggregated column 'lab_a.orders.order_date' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
+-------------+-------+
| customer_id | total |
+-------------+-------+
|          10 |   300 |
|          20 |    50 |
+-------------+-------+
2 rows in set (0.00 sec)
```

## 6. Pivot with CASE WHEN but no SUM() around it
<a id="6-case-pivot-without-sum"></a>

Monthly columns were built with CASE WHEN sale_month = 11 THEN amount END and grouped by region. A bare CASE is evaluated per row, so the message complains about sale_month, a column that is only used inside the CASE.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1055 · Pivot with CASE WHEN but no SUM() around it
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE sales (id INT PRIMARY KEY, region VARCHAR(10), sale_month INT, amount INT);
INSERT INTO sales VALUES (1,'Seoul',11,100),(2,'Seoul',12,300),(3,'Busan',11,50),(4,'Busan',12,80),(5,'Busan',12,20);

-- [2] Reproduce · run as lab_a · expect ERROR 1055
SELECT region,
       CASE WHEN sale_month = 11 THEN amount END AS nov,
       CASE WHEN sale_month = 12 THEN amount END AS dec_
FROM sales GROUP BY region;

-- [3] Check the cause · run as lab_a
SELECT region,
       CASE WHEN sale_month = 11 THEN amount END AS nov,
       CASE WHEN sale_month = 12 THEN amount END AS dec_
FROM sales WHERE region = 'Busan' ORDER BY id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT region,
       SUM(CASE WHEN sale_month = 11 THEN amount END) AS nov,
       SUM(CASE WHEN sale_month = 12 THEN amount END) AS dec_
FROM sales GROUP BY region;
```

Actual error output:

```
ERROR 1055 (42000): Expression #2 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'lab_a.sales.sale_month' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
+--------+------+------+
| region | nov  | dec_ |
+--------+------+------+
| Seoul  |  100 |  300 |
| Busan  |   50 |  100 |
+--------+------+------+
2 rows in set (0.00 sec)
```

## 7. GROUP BY expression differs from the SELECT expression (DATE() vs DATE_FORMAT())
<a id="7-group-by-expression-mismatch"></a>

Daily sales were grouped with GROUP BY DATE(created_at) but displayed with DATE_FORMAT(created_at, '%Y-%m-%d'). They look like the same day, but MySQL sees two different expressions, so it reported that created_at is not in GROUP BY.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1055 · GROUP BY expression differs from the SELECT expression (DATE() vs DATE_FORMAT())
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, created_at DATETIME, amount INT);
INSERT INTO orders VALUES (1,'2026-12-01 09:10:00',100),(2,'2026-12-01 15:30:00',200),(3,'2026-12-02 11:00:00',50);

-- [2] Reproduce · run as lab_a · expect ERROR 1055
SELECT DATE_FORMAT(created_at, '%Y-%m-%d') AS day, SUM(amount) AS total
FROM orders
GROUP BY DATE(created_at);

-- [3] Check the cause · run as lab_a
SELECT DATE(created_at) AS grouped_by, DATE_FORMAT(created_at, '%Y-%m-%d') AS selected FROM orders;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT DATE_FORMAT(created_at, '%Y-%m-%d') AS day, SUM(amount) AS total
FROM orders
GROUP BY day;
```

Actual error output:

```
ERROR 1055 (42000): Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'lab_a.orders.created_at' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
+------------+-------+
| day        | total |
+------------+-------+
| 2026-12-01 |   300 |
| 2026-12-02 |    50 |
+------------+-------+
2 rows in set (0.00 sec)
```

## 8. The joined code table has no PRIMARY KEY or UNIQUE key
<a id="8-join-code-table-without-key"></a>

A common report query: group by department code and show the department name. Even with GROUP BY d.dept_code, MySQL said d.dept_name was not in GROUP BY.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1055 · The joined code table has no PRIMARY KEY or UNIQUE key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE depts (dept_code VARCHAR(10), dept_name VARCHAR(30));
INSERT INTO depts VALUES ('D10','Sales'),('D20','IT');
CREATE TABLE emps (id INT PRIMARY KEY, dept_code VARCHAR(10), salary INT);
INSERT INTO emps VALUES (1,'D10',300),(2,'D10',400),(3,'D20',500);

-- [2] Reproduce · run as lab_a · expect ERROR 1055
SELECT d.dept_code, d.dept_name, SUM(e.salary) AS total
FROM emps e JOIN depts d ON d.dept_code = e.dept_code
GROUP BY d.dept_code;

-- [3] Check the cause · run as lab_a
SELECT index_name, column_name, non_unique
FROM information_schema.statistics
WHERE table_schema = DATABASE() AND table_name = 'depts';
SELECT dept_code, COUNT(*) AS cnt FROM depts GROUP BY dept_code HAVING COUNT(*) > 1;

-- [4] Fix · run as lab_a
ALTER TABLE depts ADD PRIMARY KEY (dept_code);

-- [5] After the fix · run as lab_a · expect no error
SELECT d.dept_code, d.dept_name, SUM(e.salary) AS total
FROM emps e JOIN depts d ON d.dept_code = e.dept_code
GROUP BY d.dept_code;
```

Actual error output:

```
ERROR 1055 (42000): Expression #2 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'lab_a.d.dept_name' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
+-----------+-----------+-------+
| dept_code | dept_name | total |
+-----------+-----------+-------+
| D10       | Sales     |   700 |
| D20       | IT        |   500 |
+-----------+-----------+-------+
2 rows in set (0.00 sec)
```

## 9. The GROUP BY column has a UNIQUE key but allows NULL
<a id="9-unique-key-allows-null"></a>

sku has a UNIQUE key, so name looks fully determined by it. But a UNIQUE key accepts several NULLs, and all of them would fall into one group, so MySQL does not count a nullable key.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1055 · The GROUP BY column has a UNIQUE key but allows NULL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, sku VARCHAR(10), name VARCHAR(20), UNIQUE KEY uk_sku (sku));
INSERT INTO products VALUES (1,'P-1','Pen'),(2,'P-2','Ink');

-- [2] Reproduce · run as lab_a · expect ERROR 1055
SELECT sku, name, COUNT(*) AS cnt
FROM products GROUP BY sku;

-- [3] Check the cause · run as lab_a
SELECT index_name, column_name, non_unique, nullable
FROM information_schema.statistics
WHERE table_schema = DATABASE() AND table_name = 'products';
SELECT COUNT(*) AS null_sku FROM products WHERE sku IS NULL;

-- [4] Fix · run as lab_a
ALTER TABLE products MODIFY sku VARCHAR(10) NOT NULL;

-- [5] After the fix · run as lab_a · expect no error
SELECT sku, name, COUNT(*) AS cnt
FROM products GROUP BY sku;
```

Actual error output:

```
ERROR 1055 (42000): Expression #2 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'lab_a.products.name' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
+-----+------+-----+
| sku | name | cnt |
+-----+------+-----+
| P-1 | Pen  |   1 |
| P-2 | Ink  |   1 |
+-----+------+-----+
2 rows in set (0.00 sec)
```

## 10. RANK() OVER (ORDER BY amount) in a grouped query
<a id="10-rank-window-raw-column"></a>

The ranking should follow each customer's total, but the window sorts by the raw amount. Window functions run after GROUP BY, when single order amounts no longer exist. The message names the place: ORDER BY clause of window '<unnamed window>'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1055 · RANK() OVER (ORDER BY amount) in a grouped query
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount INT);
INSERT INTO orders VALUES (1,10,100),(2,10,200),(3,20,250),(4,30,40);

-- [2] Reproduce · run as lab_a · expect ERROR 1055
SELECT customer_id, SUM(amount) AS total,
       RANK() OVER (ORDER BY amount DESC) AS rnk
FROM orders GROUP BY customer_id;

-- [3] Check the cause · run as lab_a
SELECT customer_id, MAX(amount) AS largest_order, SUM(amount) AS total
FROM orders GROUP BY customer_id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT customer_id, SUM(amount) AS total,
       RANK() OVER (ORDER BY SUM(amount) DESC) AS rnk
FROM orders GROUP BY customer_id;
```

Actual error output:

```
ERROR 1055 (42000): Expression #1 of PARTITION BY or ORDER BY clause of window '<unnamed window>' is not in GROUP BY clause and contains nonaggregated column 'lab_a.orders.amount' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
+-------------+-------+-----+
| customer_id | total | rnk |
+-------------+-------+-----+
|          10 |   300 |   1 |
|          20 |   250 |   2 |
|          30 |    40 |   3 |
+-------------+-------+-----+
3 rows in set (0.00 sec)
```

## 11. WITH ROLLUP added to a query that worked
<a id="11-rollup-with-name"></a>

Grouping by the primary key c.id lets you select c.name. Adding WITH ROLLUP to the same query brings 1055, because the total row has no single customer and so no single name.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1055 · WITH ROLLUP added to a query that worked
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
INSERT INTO customers VALUES (10,'Kim'),(20,'Lee');
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount INT);
INSERT INTO orders VALUES (1,10,100),(2,10,200),(3,20,50);

-- [2] Reproduce · run as lab_a · expect ERROR 1055
SELECT c.id, c.name, SUM(o.amount) AS total
FROM customers c JOIN orders o ON o.customer_id = c.id
GROUP BY c.id WITH ROLLUP;

-- [3] Check the cause · run as lab_a
SELECT c.id, c.name, SUM(o.amount) AS total
FROM customers c JOIN orders o ON o.customer_id = c.id
GROUP BY c.id;
SELECT c.id, IF(GROUPING(c.id), 'Total', ANY_VALUE(c.name)) AS name, SUM(o.amount) AS total
FROM customers c JOIN orders o ON o.customer_id = c.id
GROUP BY c.id WITH ROLLUP;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT c.id, IF(GROUPING(c.id), 'Total', MAX(c.name)) AS name, SUM(o.amount) AS total
FROM customers c JOIN orders o ON o.customer_id = c.id
GROUP BY c.id WITH ROLLUP;
```

Actual error output:

```
ERROR 1055 (42000): Expression #2 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'lab_a.c.name' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
+------+-------+-------+
| id   | name  | total |
+------+-------+-------+
|   10 | Kim   |   300 |
|   20 | Lee   |    50 |
| NULL | Total |   350 |
+------+-------+-------+
3 rows in set (0.00 sec)
```

## 12. GROUP BY id on a UNION ALL subquery
<a id="12-union-derived-table"></a>

id is the primary key in both customers_kr and customers_jp, but the UNION ALL result t has no key. The message shows it as t.name, without a database name.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1055 · GROUP BY id on a UNION ALL subquery
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers_kr (id INT PRIMARY KEY, name VARCHAR(20));
INSERT INTO customers_kr VALUES (10,'Kim'),(20,'Lee');
CREATE TABLE customers_jp (id INT PRIMARY KEY, name VARCHAR(20));
INSERT INTO customers_jp VALUES (20,'Sato'),(30,'Mori');

-- [2] Reproduce · run as lab_a · expect ERROR 1055
SELECT id, name, COUNT(*) AS cnt
FROM (SELECT id, name FROM customers_kr
      UNION ALL
      SELECT id, name FROM customers_jp) t
GROUP BY id;

-- [3] Check the cause · run as lab_a
SELECT id, COUNT(*) AS cnt, GROUP_CONCAT(name ORDER BY name) AS names
FROM (SELECT id, name FROM customers_kr
      UNION ALL
      SELECT id, name FROM customers_jp) t
GROUP BY id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT country, id, name, COUNT(*) AS cnt
FROM (SELECT 'KR' AS country, id, name FROM customers_kr
      UNION ALL
      SELECT 'JP', id, name FROM customers_jp) t
GROUP BY country, id, name;
```

Actual error output:

```
ERROR 1055 (42000): Expression #2 of SELECT list is not in GROUP BY clause and contains nonaggregated column 't.name' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
+---------+----+------+-----+
| country | id | name | cnt |
+---------+----+------+-----+
| KR      | 10 | Kim  |   1 |
| KR      | 20 | Lee  |   1 |
| JP      | 20 | Sato |   1 |
| JP      | 30 | Mori |   1 |
+---------+----+------+-----+
4 rows in set (0.00 sec)
```

## 13. The same expression with ? placeholders in SELECT and GROUP BY
<a id="13-placeholder-in-group-by"></a>

Both places say DATE_FORMAT(order_date, ?), yet preparing the statement fails with 1055. The two ? are separate parameters that could get different values, so MySQL does not treat the expressions as equal.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1055 · The same expression with ? placeholders in SELECT and GROUP BY
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, order_date DATE, amount INT);
INSERT INTO orders VALUES (1,'2026-11-01',100),(2,'2026-11-20',200),(3,'2026-12-03',50);

-- [2] Reproduce · run as lab_a · expect ERROR 1055
PREPARE stmt FROM 'SELECT DATE_FORMAT(order_date, ?) AS ym, SUM(amount) AS total FROM orders GROUP BY DATE_FORMAT(order_date, ?)';

-- [3] Check the cause · run as lab_a
SELECT DATE_FORMAT(order_date, '%Y-%m') AS ym, SUM(amount) AS total
FROM orders GROUP BY DATE_FORMAT(order_date, '%Y-%m');

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
PREPARE stmt FROM 'SELECT DATE_FORMAT(order_date, ?) AS ym, SUM(amount) AS total FROM orders GROUP BY ym';
SET @fmt = '%Y-%m';
EXECUTE stmt USING @fmt;
```

Actual error output:

```
ERROR 1055 (42000): Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'lab_a.orders.order_date' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)
Statement prepared

Query OK, 0 rows affected (0.00 sec)

+---------+-------+
| ym      | total |
+---------+-------+
| 2026-11 |   300 |
| 2026-12 |    50 |
+---------+-------+
2 rows in set (0.00 sec)
```

## 14. sql_mode was changed, but a stored procedure still fails
<a id="14-procedure-keeps-old-sql-mode"></a>

After ONLY_FULL_GROUP_BY was removed from the session, the query itself ran. CALL customer_totals() with the same query inside still gave 1055. A stored procedure runs with the sql_mode that was in effect when it was created.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1055 · sql_mode was changed, but a stored procedure still fails
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, customer_name VARCHAR(30), amount INT);
INSERT INTO orders VALUES (1,10,'Kim',100),(2,10,'Kim',200),(3,20,'Lee',50);
DELIMITER //
CREATE PROCEDURE customer_totals()
BEGIN
  SELECT customer_id, customer_name, SUM(amount) AS total
  FROM orders GROUP BY customer_id;
END//
DELIMITER ;

-- [2] Reproduce · run as lab_a · expect ERROR 1055
SET SESSION sql_mode = REPLACE(@@sql_mode, 'ONLY_FULL_GROUP_BY,', '');
SELECT customer_id, customer_name, SUM(amount) AS total
FROM orders GROUP BY customer_id;
CALL customer_totals();

-- [3] Check the cause · run as lab_a
SELECT routine_name, sql_mode LIKE '%ONLY_FULL_GROUP_BY%' AS saved_with_only_full_group_by
FROM information_schema.routines
WHERE routine_schema = DATABASE();

-- [4] Fix · run as lab_a
DROP PROCEDURE customer_totals;
DELIMITER //
CREATE PROCEDURE customer_totals()
BEGIN
  SELECT customer_id, customer_name, SUM(amount) AS total
  FROM orders GROUP BY customer_id, customer_name;
END//
DELIMITER ;

-- [5] After the fix · run as lab_a · expect no error
CALL customer_totals();
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

+-------------+---------------+-------+
| customer_id | customer_name | total |
+-------------+---------------+-------+
|          10 | Kim           |   300 |
|          20 | Lee           |    50 |
+-------------+---------------+-------+
2 rows in set (0.00 sec)

ERROR 1055 (42000): Expression #2 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'lab_a.orders.customer_name' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
+-------------+---------------+-------+
| customer_id | customer_name | total |
+-------------+---------------+-------+
|          10 | Kim           |   300 |
|          20 | Lee           |    50 |
+-------------+---------------+-------+
2 rows in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

---
Source: [ErrorFixLab — 1055](https://errorfixlab.96ssg.com/en/mysql-1055/). Outputs are copied from the verification run, not written by hand.
