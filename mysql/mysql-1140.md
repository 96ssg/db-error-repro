# MySQL ERROR 1140 (42000): In aggregated query without GROUP BY, expression contains nonaggregated column

The SELECT has an aggregate function and a plain column, but no GROUP BY, so MySQL cannot know which row's value to show.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1140/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1140/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1140/)

## Causes

1. [Total per customer, but GROUP BY is missing](#1-sum-without-group-by)
2. [MAX() plus the id of the row that has the max](#2-max-with-other-column)
3. [COUNT with a LIKE filter, no GROUP BY](#3-count-with-like-filter)

## 1. Total per customer, but GROUP BY is missing
<a id="1-sum-without-group-by"></a>

SELECT customer, SUM(amount) FROM orders was meant to total each customer. Without GROUP BY it failed with ERROR 1140 on orders.customer.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1140 · Total per customer, but GROUP BY is missing
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer VARCHAR(20), amount INT);
INSERT INTO orders VALUES (1, 'Kim', 100), (2, 'Lee', 200), (3, 'Kim', 150);

-- [2] Reproduce · run as lab_a · expect ERROR 1140
SELECT customer, SUM(amount) AS total FROM orders;

-- [3] Check the cause · run as lab_a
SELECT @@SESSION.sql_mode LIKE '%ONLY_FULL_GROUP_BY%' AS only_full_group_by;

-- [4] Check · run as lab_a
SELECT SUM(amount) AS total FROM orders;

-- [5] After the fix · run as lab_a · expect no error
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

## 2. MAX() plus the id of the row that has the max
<a id="2-max-with-other-column"></a>

SELECT id, customer, MAX(amount) FROM orders tries to get the order with the biggest amount. MAX does not bring its row along, so MySQL failed on orders.id.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1140 · MAX() plus the id of the row that has the max
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer VARCHAR(20), amount INT);
INSERT INTO orders VALUES (1, 'Kim', 100), (2, 'Lee', 200), (3, 'Kim', 150);

-- [2] Reproduce · run as lab_a · expect ERROR 1140
SELECT id, customer, MAX(amount) AS max_amount FROM orders;

-- [3] Check · run as lab_a
SELECT MAX(amount) AS max_amount FROM orders;

-- [4] After the fix · run as lab_a · expect no error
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

## 3. COUNT with a LIKE filter, no GROUP BY
<a id="3-count-with-like-filter"></a>

SELECT customer, COUNT(*) FROM orders WHERE customer LIKE 'K%' failed with ERROR 1140, because K% matches both Kim and Kang.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1140 · COUNT with a LIKE filter, no GROUP BY
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer VARCHAR(20), amount INT);
INSERT INTO orders VALUES (1, 'Kim', 100), (2, 'Lee', 200), (3, 'Kim', 150), (4, 'Kang', 80);

-- [2] Reproduce · run as lab_a · expect ERROR 1140
SELECT customer, COUNT(*) AS cnt FROM orders WHERE customer LIKE 'K%';

-- [3] Check · run as lab_a
SELECT customer, COUNT(*) AS cnt FROM orders WHERE customer = 'Kim';

-- [4] After the fix · run as lab_a · expect no error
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

---
Source: [ErrorFixLab — 1140](https://errorfixlab.96ssg.com/en/mysql-1140/). Outputs are copied from the verification run, not written by hand.
