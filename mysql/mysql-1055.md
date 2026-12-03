# MySQL ERROR 1055 (42000): Expression is not in GROUP BY clause and contains nonaggregated column

The query shows a column that is neither in GROUP BY nor inside an aggregate, so MySQL cannot tell which row's value to use.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1055/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1055/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1055/)

## Causes

1. [An extra column in SELECT that is not in GROUP BY](#1-nonaggregated-column)
2. [Trying to get the latest row per group with MAX() plus other columns](#2-latest-row-per-group)
3. [ORDER BY a column that is not grouped](#3-order-by-nonaggregated)
4. [The joined code table has no PRIMARY KEY or UNIQUE key](#4-join-code-table-without-key)
5. [GROUP BY expression differs from the SELECT expression (DATE() vs DATE_FORMAT())](#5-group-by-expression-mismatch)

## 1. An extra column in SELECT that is not in GROUP BY
<a id="1-nonaggregated-column"></a>

GROUP BY customer_id with customer_name in SELECT fails: customer_name is a plain column of orders, and MySQL cannot assume it is the same for every row of a customer.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1055 · An extra column in SELECT that is not in GROUP BY
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, customer_name VARCHAR(30), amount INT);
INSERT INTO orders VALUES (1,10,'Kim',100),(2,10,'Kim',200),(3,20,'Lee',50);

-- [2] Reproduce · run as lab_a · expect ERROR 1055
SELECT customer_id, customer_name, SUM(amount) AS total
FROM orders GROUP BY customer_id;

-- [3] Check · run as lab_a
SELECT @@sql_mode;

-- [4] After the fix · run as lab_a · expect no error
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

## 2. Trying to get the latest row per group with MAX() plus other columns
<a id="2-latest-row-per-group"></a>

SELECT customer_id, MAX(order_date), amount ... GROUP BY customer_id looks like it returns the amount of the latest order, but amount is not tied to the MAX row, so MySQL rejects it (Expression #3).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1055 · Trying to get the latest row per group with MAX() plus other columns
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, order_date DATE, amount INT);
INSERT INTO orders VALUES (1,10,'2026-11-01',100),(2,10,'2026-11-20',200),(3,20,'2026-11-05',50),(4,20,'2026-11-03',70);

-- [2] Reproduce · run as lab_a · expect ERROR 1055
SELECT customer_id, MAX(order_date) AS last_date, amount
FROM orders GROUP BY customer_id;

-- [3] Check · run as lab_a
SELECT customer_id, MAX(order_date) AS last_date FROM orders GROUP BY customer_id;

-- [4] After the fix · run as lab_a · expect no error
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

## 3. ORDER BY a column that is not grouped
<a id="3-order-by-nonaggregated"></a>

The SELECT list is fine, but ORDER BY order_date sorts by a column with several values per customer. The error says Expression #1 of ORDER BY clause.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1055 · ORDER BY a column that is not grouped
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, order_date DATE, amount INT);
INSERT INTO orders VALUES (1,10,'2026-11-01',100),(2,10,'2026-11-20',200),(3,20,'2026-11-05',50);

-- [2] Reproduce · run as lab_a · expect ERROR 1055
SELECT customer_id, SUM(amount) AS total
FROM orders GROUP BY customer_id
ORDER BY order_date DESC;

-- [3] Check · run as lab_a
SELECT customer_id, MAX(order_date) AS last_date, SUM(amount) AS total FROM orders GROUP BY customer_id;

-- [4] After the fix · run as lab_a · expect no error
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

## 4. The joined code table has no PRIMARY KEY or UNIQUE key
<a id="4-join-code-table-without-key"></a>

A common report query: group by department code and show the department name. Even with GROUP BY d.dept_code, MySQL said d.dept_name was not in GROUP BY.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1055 · The joined code table has no PRIMARY KEY or UNIQUE key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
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

## 5. GROUP BY expression differs from the SELECT expression (DATE() vs DATE_FORMAT())
<a id="5-group-by-expression-mismatch"></a>

Daily sales were grouped with GROUP BY DATE(created_at) but displayed with DATE_FORMAT(created_at, '%Y-%m-%d'). They look like the same day, but MySQL sees two different expressions, so it reported that created_at is not in GROUP BY.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1055 · GROUP BY expression differs from the SELECT expression (DATE() vs DATE_FORMAT())
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, created_at DATETIME, amount INT);
INSERT INTO orders VALUES (1,'2026-12-01 09:10:00',100),(2,'2026-12-01 15:30:00',200),(3,'2026-12-02 11:00:00',50);

-- [2] Reproduce · run as lab_a · expect ERROR 1055
SELECT DATE_FORMAT(created_at, '%Y-%m-%d') AS day, SUM(amount) AS total
FROM orders
GROUP BY DATE(created_at);

-- [3] Check · run as lab_a
SELECT DATE(created_at) AS grouped_by, DATE_FORMAT(created_at, '%Y-%m-%d') AS selected FROM orders;

-- [4] After the fix · run as lab_a · expect no error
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

---
Source: [ErrorFixLab — 1055](https://errorfixlab.96ssg.com/en/mysql-1055/). Outputs are copied from the verification run, not written by hand.
