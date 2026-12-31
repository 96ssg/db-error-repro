# MySQL ERROR 1140 (42000): In aggregated query without GROUP BY, expression contains nonaggregated column

The query has an aggregate such as COUNT or SUM and a plain column, but no GROUP BY, so MySQL cannot decide which row's value to show.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-31

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1140/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1140/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1140/)

## Causes

1. [A total per customer, but GROUP BY is missing](#1-sum-without-group-by)
2. [A page of rows plus the total count: SELECT o.*, COUNT(*)](#2-total-count-next-to-rows)
3. [MAX(amount) together with the id of that row](#3-max-with-other-column)
4. [The current status with MAX(logged_at)](#4-latest-status-with-max-date)
5. [Percentage of the total: amount / SUM(amount)](#5-share-of-the-total)
6. [HAVING amount >= AVG(amount)](#6-having-compares-with-the-average)
7. [Order count per customer with LEFT JOIN](#7-left-join-count-per-customer)
8. [COUNT(*) with WHERE customer LIKE 'K%'](#8-count-with-like-filter)
9. [One order number in WHERE, but item is also selected](#9-equals-filter-covers-only-one-column)
10. [Every row has the same value anyway](#10-same-value-in-every-row)
11. [IF(kind = 'in', SUM(qty), -SUM(qty))](#11-if-outside-the-sum)
12. [UPDATE with (SELECT SUM(o.amount) + o.shipping ...)](#12-update-subquery-adds-a-raw-column)
13. [INSERT ... SELECT for a daily summary table](#13-insert-select-daily-summary)
14. [JSON_OBJECT with JSON_ARRAYAGG inside](#14-json-object-with-arrayagg)
15. [ROW_NUMBER() OVER (...) next to a plain COUNT(*)](#15-row-number-with-plain-count)
16. [CREATE VIEW succeeded, but SELECT * FROM the view fails](#16-view-created-but-select-fails)
17. [A procedure runs SELECT name, COUNT(*) INTO ...](#17-procedure-select-into)
18. [The query worked on the old server](#18-query-from-a-server-without-the-mode)

## 1. A total per customer, but GROUP BY is missing
<a id="1-sum-without-group-by"></a>

SUM(amount) without GROUP BY adds up the whole table into one row. That row cannot show a customer, because there is more than one.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1140 · A total per customer, but GROUP BY is missing
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer VARCHAR(20), amount INT);
INSERT INTO orders VALUES (1, 'Kim', 100), (2, 'Lee', 200), (3, 'Kim', 150);

-- [2] Reproduce · run as lab_a · expect ERROR 1140
SELECT customer, SUM(amount) AS total FROM orders;

-- [3] Check the cause · run as lab_a
SELECT COUNT(DISTINCT customer) AS customers, SUM(amount) AS total FROM orders;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT customer, SUM(amount) AS total FROM orders GROUP BY customer ORDER BY customer;
```

Actual error output:

```
ERROR 1140 (42000): In aggregated query without GROUP BY, expression #1 of SELECT list contains nonaggregated column 'lab_a.orders.customer'; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
+----------+-------+
| customer | total |
+----------+-------+
| Kim      |   250 |
| Lee      |   200 |
+----------+-------+
2 rows in set (0.00 sec)
```

## 2. A page of rows plus the total count: SELECT o.*, COUNT(*)
<a id="2-total-count-next-to-rows"></a>

A list screen needs two rows and the total number of rows. COUNT(*) collapses everything into one row, so it cannot sit next to o.*. LIMIT does not help.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1140 · A page of rows plus the total count: SELECT o.*, COUNT(*)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer VARCHAR(20), amount INT);
INSERT INTO orders VALUES (1, 'Kim', 100), (2, 'Lee', 200), (3, 'Kim', 150);

-- [2] Reproduce · run as lab_a · expect ERROR 1140
SELECT o.*, COUNT(*) AS total_rows FROM orders o ORDER BY o.id LIMIT 2;

-- [3] Check the cause · run as lab_a
SELECT COUNT(*) AS total_rows FROM orders;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT o.*, COUNT(*) OVER () AS total_rows FROM orders o ORDER BY o.id LIMIT 2;
```

Actual error output:

```
ERROR 1140 (42000): In aggregated query without GROUP BY, expression #1 of SELECT list contains nonaggregated column 'lab_a.o.id'; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
+----+----------+--------+------------+
| id | customer | amount | total_rows |
+----+----------+--------+------------+
|  1 | Kim      |    100 |          3 |
|  2 | Lee      |    200 |          3 |
+----+----------+--------+------------+
2 rows in set (0.00 sec)
```

## 3. MAX(amount) together with the id of that row
<a id="3-max-with-other-column"></a>

The goal is the largest order. MAX(amount) returns only a value, not the row it came from, so id and customer have nothing to match.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1140 · MAX(amount) together with the id of that row
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer VARCHAR(20), amount INT);
INSERT INTO orders VALUES (1, 'Kim', 100), (2, 'Lee', 200), (3, 'Kim', 150);

-- [2] Reproduce · run as lab_a · expect ERROR 1140
SELECT id, customer, MAX(amount) AS max_amount FROM orders;

-- [3] Check the cause · run as lab_a
SELECT id, customer, amount FROM orders ORDER BY amount DESC;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, customer, amount FROM orders WHERE amount = (SELECT MAX(amount) FROM orders);
```

Actual error output:

```
ERROR 1140 (42000): In aggregated query without GROUP BY, expression #1 of SELECT list contains nonaggregated column 'lab_a.orders.id'; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
+----+----------+--------+
| id | customer | amount |
+----+----------+--------+
|  2 | Lee      |    200 |
+----+----------+--------+
1 row in set (0.00 sec)
```

## 4. The current status with MAX(logged_at)
<a id="4-latest-status-with-max-date"></a>

You want the latest status of order 77. MAX finds the latest time, but it does not choose the status logged at that time.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1140 · The current status with MAX(logged_at)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE delivery_log (id INT PRIMARY KEY, order_id INT, status VARCHAR(20), logged_at DATETIME);
INSERT INTO delivery_log VALUES (1, 77, 'packed', '2026-12-01 09:00:00'), (2, 77, 'shipped', '2026-12-02 10:00:00'), (3, 77, 'delivered', '2026-12-03 15:00:00');

-- [2] Reproduce · run as lab_a · expect ERROR 1140
SELECT status, MAX(logged_at) AS last_time FROM delivery_log WHERE order_id = 77;

-- [3] Check the cause · run as lab_a
SELECT status, logged_at FROM delivery_log WHERE order_id = 77 ORDER BY logged_at;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT status, logged_at AS last_time FROM delivery_log WHERE order_id = 77 ORDER BY logged_at DESC LIMIT 1;
```

Actual error output:

```
ERROR 1140 (42000): In aggregated query without GROUP BY, expression #1 of SELECT list contains nonaggregated column 'lab_a.delivery_log.status'; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
+-----------+---------------------+
| status    | last_time           |
+-----------+---------------------+
| delivered | 2026-12-03 15:00:00 |
+-----------+---------------------+
1 row in set (0.00 sec)
```

## 5. Percentage of the total: amount / SUM(amount)
<a id="5-share-of-the-total"></a>

Each order should show its share. amount is per row and SUM(amount) is for the whole table, and the two cannot be mixed without telling MySQL how.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1140 · Percentage of the total: amount / SUM(amount)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer VARCHAR(20), amount INT);
INSERT INTO orders VALUES (1, 'Kim', 100), (2, 'Lee', 200), (3, 'Kim', 150);

-- [2] Reproduce · run as lab_a · expect ERROR 1140
SELECT id, amount, ROUND(amount / SUM(amount) * 100, 1) AS pct FROM orders;

-- [3] Check the cause · run as lab_a
SELECT SUM(amount) AS total FROM orders;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, amount, ROUND(amount / SUM(amount) OVER () * 100, 1) AS pct FROM orders ORDER BY id;
```

Actual error output:

```
ERROR 1140 (42000): In aggregated query without GROUP BY, expression #1 of SELECT list contains nonaggregated column 'lab_a.orders.id'; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
+----+--------+------+
| id | amount | pct  |
+----+--------+------+
|  1 |    100 | 22.2 |
|  2 |    200 | 44.4 |
|  3 |    150 | 33.3 |
+----+--------+------+
3 rows in set (0.00 sec)
```

## 6. HAVING amount >= AVG(amount)
<a id="6-having-compares-with-the-average"></a>

There is no aggregate in the SELECT list, yet the message complains about it. The AVG in HAVING is enough to turn the query into an aggregated one.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1140 · HAVING amount >= AVG(amount)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer VARCHAR(20), amount INT);
INSERT INTO orders VALUES (1, 'Kim', 100), (2, 'Lee', 200), (3, 'Kim', 150);

-- [2] Reproduce · run as lab_a · expect ERROR 1140
SELECT id, amount FROM orders HAVING amount >= AVG(amount);

-- [3] Check the cause · run as lab_a
SELECT AVG(amount) AS average FROM orders;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, amount FROM orders WHERE amount >= (SELECT AVG(amount) FROM orders) ORDER BY id;
```

Actual error output:

```
ERROR 1140 (42000): In aggregated query without GROUP BY, expression #1 of SELECT list contains nonaggregated column 'lab_a.orders.id'; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
+----+--------+
| id | amount |
+----+--------+
|  2 |    200 |
|  3 |    150 |
+----+--------+
2 rows in set (0.00 sec)
```

## 7. Order count per customer with LEFT JOIN
<a id="7-left-join-count-per-customer"></a>

The join is correct, but nothing says that the count is per customer.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1140 · Order count per customer with LEFT JOIN
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT);
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee'), (3, 'Park');
INSERT INTO orders VALUES (10, 1), (11, 1), (12, 2);

-- [2] Reproduce · run as lab_a · expect ERROR 1140
SELECT c.name, COUNT(o.id) AS order_count
FROM customers c LEFT JOIN orders o ON o.customer_id = c.id;

-- [3] Check the cause · run as lab_a
SELECT c.id, c.name, o.id AS order_id
FROM customers c LEFT JOIN orders o ON o.customer_id = c.id ORDER BY c.id, o.id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT c.name, COUNT(o.id) AS order_count
FROM customers c LEFT JOIN orders o ON o.customer_id = c.id
GROUP BY c.id ORDER BY c.id;
```

Actual error output:

```
ERROR 1140 (42000): In aggregated query without GROUP BY, expression #1 of SELECT list contains nonaggregated column 'lab_a.c.name'; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
+------+-------------+
| name | order_count |
+------+-------------+
| Kim  |           2 |
| Lee  |           1 |
| Park |           0 |
+------+-------------+
3 rows in set (0.00 sec)
```

## 8. COUNT(*) with WHERE customer LIKE 'K%'
<a id="8-count-with-like-filter"></a>

The filter looks as if it picks one customer, but a LIKE pattern can match several, so MySQL will not show a single name.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1140 · COUNT(*) with WHERE customer LIKE 'K%'
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer VARCHAR(20), amount INT);
INSERT INTO orders VALUES (1, 'Kim', 100), (2, 'Lee', 200), (3, 'Kim', 150), (4, 'Kang', 80);

-- [2] Reproduce · run as lab_a · expect ERROR 1140
SELECT customer, COUNT(*) AS cnt FROM orders WHERE customer LIKE 'K%';

-- [3] Check the cause · run as lab_a
SELECT DISTINCT customer FROM orders WHERE customer LIKE 'K%';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT customer, COUNT(*) AS cnt FROM orders WHERE customer LIKE 'K%' GROUP BY customer ORDER BY customer;
```

Actual error output:

```
ERROR 1140 (42000): In aggregated query without GROUP BY, expression #1 of SELECT list contains nonaggregated column 'lab_a.orders.customer'; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
+----------+-----+
| customer | cnt |
+----------+-----+
| Kang     |   1 |
| Kim      |   2 |
+----------+-----+
2 rows in set (0.00 sec)
```

## 9. One order number in WHERE, but item is also selected
<a id="9-equals-filter-covers-only-one-column"></a>

WHERE order_no = 'A-1' fixes order_no, and MySQL accepts that column. The message says expression #2: the problem is item.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1140 · One order number in WHERE, but item is also selected
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE order_items (id INT PRIMARY KEY, order_no VARCHAR(10), item VARCHAR(20), qty INT);
INSERT INTO order_items VALUES (1, 'A-1', 'pen', 3), (2, 'A-1', 'bag', 1), (3, 'A-2', 'pen', 5);

-- [2] Reproduce · run as lab_a · expect ERROR 1140
SELECT order_no, item, SUM(qty) AS total_qty FROM order_items WHERE order_no = 'A-1';

-- [3] Check the cause · run as lab_a
SELECT COUNT(DISTINCT order_no) AS order_nos, COUNT(DISTINCT item) AS items FROM order_items WHERE order_no = 'A-1';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT order_no, GROUP_CONCAT(item ORDER BY id) AS items, SUM(qty) AS total_qty FROM order_items WHERE order_no = 'A-1';
```

Actual error output:

```
ERROR 1140 (42000): In aggregated query without GROUP BY, expression #2 of SELECT list contains nonaggregated column 'lab_a.order_items.item'; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
+----------+---------+-----------+
| order_no | items   | total_qty |
+----------+---------+-----------+
| A-1      | pen,bag |         4 |
+----------+---------+-----------+
1 row in set (0.00 sec)
```

## 10. Every row has the same value anyway
<a id="10-same-value-in-every-row"></a>

All sales are in KRW, so showing the currency next to the total is harmless. MySQL does not look at the data; it only sees that currency could differ.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1140 · Every row has the same value anyway
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE sales (id INT PRIMARY KEY, currency CHAR(3), amount INT);
INSERT INTO sales VALUES (1, 'KRW', 1000), (2, 'KRW', 2500), (3, 'KRW', 500);

-- [2] Reproduce · run as lab_a · expect ERROR 1140
SELECT currency, SUM(amount) AS total FROM sales;

-- [3] Check the cause · run as lab_a
SELECT currency, COUNT(*) AS row_count FROM sales GROUP BY currency;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT ANY_VALUE(currency) AS currency, SUM(amount) AS total FROM sales;
```

Actual error output:

```
ERROR 1140 (42000): In aggregated query without GROUP BY, expression #1 of SELECT list contains nonaggregated column 'lab_a.sales.currency'; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
+----------+-------+
| currency | total |
+----------+-------+
| KRW      |  4000 |
+----------+-------+
1 row in set (0.00 sec)
```

## 11. IF(kind = 'in', SUM(qty), -SUM(qty))
<a id="11-if-outside-the-sum"></a>

Stock should go up for in and down for out. Here IF is evaluated after the sum, when there is no single kind left to test.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1140 · IF(kind = 'in', SUM(qty), -SUM(qty))
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock_moves (id INT PRIMARY KEY, kind VARCHAR(5), qty INT);
INSERT INTO stock_moves VALUES (1, 'in', 100), (2, 'out', 30), (3, 'in', 20);

-- [2] Reproduce · run as lab_a · expect ERROR 1140
SELECT IF(kind = 'in', SUM(qty), -SUM(qty)) AS on_hand FROM stock_moves;

-- [3] Check the cause · run as lab_a
SELECT kind, SUM(qty) AS qty FROM stock_moves GROUP BY kind;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT SUM(IF(kind = 'in', qty, -qty)) AS on_hand FROM stock_moves;
```

Actual error output:

```
ERROR 1140 (42000): In aggregated query without GROUP BY, expression #1 of SELECT list contains nonaggregated column 'lab_a.stock_moves.kind'; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
+---------+
| on_hand |
+---------+
|      90 |
+---------+
1 row in set (0.00 sec)
```

## 12. UPDATE with (SELECT SUM(o.amount) + o.shipping ...)
<a id="12-update-subquery-adds-a-raw-column"></a>

The error comes from an UPDATE, but the SELECT list in the message is the one in the subquery. amount is summed and shipping is not.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1140 · UPDATE with (SELECT SUM(o.amount) + o.shipping ...)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, spent INT);
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount INT, shipping INT);
INSERT INTO customers VALUES (1, NULL);
INSERT INTO orders VALUES (10, 1, 5000, 300), (11, 1, 7000, 0);

-- [2] Reproduce · run as lab_a · expect ERROR 1140
UPDATE customers c SET c.spent = (
  SELECT SUM(o.amount) + o.shipping FROM orders o WHERE o.customer_id = c.id
);

-- [3] Check the cause · run as lab_a
SELECT id, amount, shipping FROM orders WHERE customer_id = 1;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
UPDATE customers c SET c.spent = (
  SELECT SUM(o.amount + o.shipping) FROM orders o WHERE o.customer_id = c.id
);
SELECT * FROM customers;
```

Actual error output:

```
ERROR 1140 (42000): In aggregated query without GROUP BY, expression #1 of SELECT list contains nonaggregated column 'lab_a.o.shipping'; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+-------+
| id | spent |
+----+-------+
|  1 | 12300 |
+----+-------+
1 row in set (0.00 sec)
```

## 13. INSERT ... SELECT for a daily summary table
<a id="13-insert-select-daily-summary"></a>

A batch fills daily_sales. The SELECT inside has sale_date and a SUM but no GROUP BY, so the whole INSERT fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1140 · INSERT ... SELECT for a daily summary table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE sales (id INT PRIMARY KEY, sale_date DATE, amount INT);
CREATE TABLE daily_sales (sale_date DATE PRIMARY KEY, total INT);
INSERT INTO sales VALUES (1, '2026-12-30', 100), (2, '2026-12-30', 200), (3, '2026-12-31', 400);

-- [2] Reproduce · run as lab_a · expect ERROR 1140
INSERT INTO daily_sales (sale_date, total)
SELECT sale_date, SUM(amount) FROM sales;

-- [3] Check the cause · run as lab_a
SELECT COUNT(DISTINCT sale_date) AS days FROM sales;
SELECT COUNT(*) AS saved_rows FROM daily_sales;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO daily_sales (sale_date, total)
SELECT sale_date, SUM(amount) FROM sales GROUP BY sale_date;
SELECT * FROM daily_sales;
```

Actual error output:

```
ERROR 1140 (42000): In aggregated query without GROUP BY, expression #1 of SELECT list contains nonaggregated column 'lab_a.sales.sale_date'; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+------------+-------+
| sale_date  | total |
+------------+-------+
| 2026-12-30 |   300 |
| 2026-12-31 |   400 |
+------------+-------+
2 rows in set (0.00 sec)
```

## 14. JSON_OBJECT with JSON_ARRAYAGG inside
<a id="14-json-object-with-arrayagg"></a>

The query builds one JSON document per post. JSON_ARRAYAGG is an aggregate function like SUM, so p.title in the same JSON_OBJECT needs a GROUP BY.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1140 · JSON_OBJECT with JSON_ARRAYAGG inside
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE posts (id INT PRIMARY KEY, title VARCHAR(30));
CREATE TABLE tags (post_id INT, tag VARCHAR(20));
INSERT INTO posts VALUES (1, 'Hello'), (2, 'MySQL');
INSERT INTO tags VALUES (1, 'intro'), (2, 'db'), (2, 'sql');

-- [2] Reproduce · run as lab_a · expect ERROR 1140
SELECT JSON_OBJECT('title', p.title, 'tags', JSON_ARRAYAGG(t.tag)) AS doc
FROM posts p JOIN tags t ON t.post_id = p.id;

-- [3] Check the cause · run as lab_a
SELECT p.id, p.title, t.tag FROM posts p JOIN tags t ON t.post_id = p.id ORDER BY p.id, t.tag;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT JSON_OBJECT('title', p.title, 'tags', JSON_ARRAYAGG(t.tag)) AS doc
FROM posts p JOIN tags t ON t.post_id = p.id
GROUP BY p.id ORDER BY p.id;
```

Actual error output:

```
ERROR 1140 (42000): In aggregated query without GROUP BY, expression #1 of SELECT list contains nonaggregated column 'lab_a.p.title'; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
+-------------------------------------------+
| doc                                       |
+-------------------------------------------+
| {"tags": ["intro"], "title": "Hello"}     |
| {"tags": ["db", "sql"], "title": "MySQL"} |
+-------------------------------------------+
2 rows in set (0.00 sec)
```

## 15. ROW_NUMBER() OVER (...) next to a plain COUNT(*)
<a id="15-row-number-with-plain-count"></a>

ROW_NUMBER() keeps every row, and COUNT(*) without OVER collapses them. One of them forgot its OVER.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1140 · ROW_NUMBER() OVER (...) next to a plain COUNT(*)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer VARCHAR(20), amount INT);
INSERT INTO orders VALUES (1, 'Kim', 100), (2, 'Lee', 200), (3, 'Kim', 150);

-- [2] Reproduce · run as lab_a · expect ERROR 1140
SELECT id, ROW_NUMBER() OVER (ORDER BY id) AS rn, COUNT(*) AS total_rows FROM orders;

-- [3] Check the cause · run as lab_a
SELECT id, ROW_NUMBER() OVER (ORDER BY id) AS rn FROM orders;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, ROW_NUMBER() OVER (ORDER BY id) AS rn, COUNT(*) OVER () AS total_rows FROM orders;
```

Actual error output:

```
ERROR 1140 (42000): In aggregated query without GROUP BY, expression #1 of SELECT list contains nonaggregated column 'lab_a.orders.id'; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
+----+----+------------+
| id | rn | total_rows |
+----+----+------------+
|  1 |  1 |          3 |
|  2 |  2 |          3 |
|  3 |  3 |          3 |
+----+----+------------+
3 rows in set (0.00 sec)
```

## 16. CREATE VIEW succeeded, but SELECT * FROM the view fails
<a id="16-view-created-but-select-fails"></a>

The failing statement, SELECT * FROM item_totals, contains no aggregate at all. The problem is in the view definition, which MySQL accepted without an error when the view was created.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1140 · CREATE VIEW succeeded, but SELECT * FROM the view fails
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE order_items (id INT PRIMARY KEY, item VARCHAR(20), qty INT);
INSERT INTO order_items VALUES (1, 'pen', 3), (2, 'bag', 1), (3, 'pen', 5);
CREATE VIEW item_totals AS
SELECT item, SUM(qty) AS total_qty FROM order_items;

-- [2] Reproduce · run as lab_a · expect ERROR 1140
SELECT * FROM item_totals;

-- [3] Check the cause · run as lab_a
SELECT TABLE_NAME, VIEW_DEFINITION LIKE '%group by%' AS has_group_by FROM information_schema.VIEWS WHERE TABLE_SCHEMA = DATABASE();

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE OR REPLACE VIEW item_totals AS
SELECT item, SUM(qty) AS total_qty FROM order_items GROUP BY item;
SELECT * FROM item_totals ORDER BY item;
```

Actual error output:

```
ERROR 1140 (42000): In aggregated query without GROUP BY, expression #1 of SELECT list contains nonaggregated column 'lab_a.order_items.item'; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+------+-----------+
| item | total_qty |
+------+-----------+
| bag  |         1 |
| pen  |         8 |
+------+-----------+
2 rows in set (0.00 sec)
```

## 17. A procedure runs SELECT name, COUNT(*) INTO ...
<a id="17-procedure-select-into"></a>

CREATE PROCEDURE succeeded, and the error appears only on CALL. The SELECT INTO reads a name and a count at the same time.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1140 · A procedure runs SELECT name, COUNT(*) INTO ...
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, grade VARCHAR(10), name VARCHAR(20));
INSERT INTO members VALUES (1, 'gold', 'Kim'), (2, 'gold', 'Lee'), (3, 'silver', 'Park');
DELIMITER //
CREATE PROCEDURE grade_info(IN p_grade VARCHAR(10))
BEGIN
  DECLARE v_name VARCHAR(20);
  DECLARE v_cnt INT;
  SELECT name, COUNT(*) INTO v_name, v_cnt FROM members WHERE grade = p_grade;
  SELECT v_name AS first_name, v_cnt AS members;
END //
DELIMITER ;

-- [2] Reproduce · run as lab_a · expect ERROR 1140
CALL grade_info('gold');

-- [3] Check the cause · run as lab_a
SELECT ROUTINE_NAME, SQL_MODE LIKE '%ONLY_FULL_GROUP_BY%' AS only_full_group_by FROM information_schema.ROUTINES WHERE ROUTINE_SCHEMA = DATABASE();
SELECT name FROM members WHERE grade = 'gold';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
DROP PROCEDURE grade_info;
DELIMITER //
CREATE PROCEDURE grade_info(IN p_grade VARCHAR(10))
BEGIN
  DECLARE v_name VARCHAR(20);
  DECLARE v_cnt INT;
  SELECT MIN(name), COUNT(*) INTO v_name, v_cnt FROM members WHERE grade = p_grade;
  SELECT v_name AS first_name, v_cnt AS members;
END //
DELIMITER ;
CALL grade_info('gold');
```

Actual error output:

```
ERROR 1140 (42000): In aggregated query without GROUP BY, expression #1 of SELECT list contains nonaggregated column 'lab_a.members.name'; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.01 sec)

+------------+---------+
| first_name | members |
+------------+---------+
| Kim        |       2 |
+------------+---------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 18. The query worked on the old server
<a id="18-query-from-a-server-without-the-mode"></a>

Servers without ONLY_FULL_GROUP_BY accept this query, so it can break after a move. It did run there, but look at what it returned.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1140 · The query worked on the old server
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer VARCHAR(20), amount INT);
INSERT INTO orders VALUES (1, 'Kim', 100), (2, 'Lee', 200), (3, 'Kim', 150);

-- [2] Reproduce · run as lab_a · expect ERROR 1140
SELECT customer, SUM(amount) AS total FROM orders WHERE amount >= 150;

-- [3] Check the cause · run as lab_a
SELECT @@SESSION.sql_mode LIKE '%ONLY_FULL_GROUP_BY%' AS only_full_group_by;
SET SESSION sql_mode = (SELECT REPLACE(@@sql_mode, 'ONLY_FULL_GROUP_BY', ''));
SELECT customer, SUM(amount) AS total FROM orders WHERE amount >= 150;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT customer, SUM(amount) AS total FROM orders WHERE amount >= 150 GROUP BY customer ORDER BY customer;
```

Actual error output:

```
ERROR 1140 (42000): In aggregated query without GROUP BY, expression #1 of SELECT list contains nonaggregated column 'lab_a.orders.customer'; this is incompatible with sql_mode=only_full_group_by
```

After the fix:

```
+----------+-------+
| customer | total |
+----------+-------+
| Kim      |   150 |
| Lee      |   200 |
+----------+-------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1140](https://errorfixlab.96ssg.com/en/mysql-1140/). Outputs are copied from the verification run, not written by hand.
