# MySQL ERROR 3065 (HY000): Expression of ORDER BY clause is not in SELECT list; incompatible with DISTINCT

SELECT DISTINCT was sorted by a column that is not in the SELECT list.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-3065/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-3065/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-3065/)

## Causes

1. [Customers by most recent order date](#1-distinct-order-by-date)
2. [Top N customers by amount with DISTINCT and LIMIT](#2-distinct-top-n-by-amount)
3. [An extra sort key (id) added for stable paging](#3-distinct-tie-breaker-id)

## 1. Customers by most recent order date
<a id="1-distinct-order-by-date"></a>

SELECT DISTINCT customer FROM orders ORDER BY created DESC failed for lab_a.orders.created. Kim has orders on 11-01 and 11-05; which date should place Kim in the list?

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3065 · Customers by most recent order date
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer VARCHAR(10), created DATE, amount INT);
INSERT INTO orders VALUES
  (1, 'Kim',  '2026-11-01', 100),
  (2, 'Lee',  '2026-11-03', 300),
  (3, 'Kim',  '2026-11-05', 70),
  (4, 'Park', '2026-11-02', 50),
  (5, 'Lee',  '2026-11-04', 20);

-- [2] Reproduce · run as lab_a · expect ERROR 3065
SELECT DISTINCT customer
  FROM orders
 ORDER BY created DESC;

-- [3] Check · run as lab_a
SELECT DISTINCT customer, created
  FROM orders
 ORDER BY created DESC;

-- [4] After the fix · run as lab_a · expect no error
SELECT customer, MAX(created) AS last_order
  FROM orders
 GROUP BY customer
 ORDER BY last_order DESC;
```

Actual error output:

```
ERROR 3065 (HY000): Expression #1 of ORDER BY clause is not in SELECT list, references column 'lab_a.orders.created' which is not in SELECT list; this is incompatible with DISTINCT
```

After the fix:

```
+----------+------------+
| customer | last_order |
+----------+------------+
| Kim      | 2026-11-05 |
| Lee      | 2026-11-04 |
| Park     | 2026-11-02 |
+----------+------------+
3 rows in set (0.00 sec)
```

## 2. Top N customers by amount with DISTINCT and LIMIT
<a id="2-distinct-top-n-by-amount"></a>

SELECT DISTINCT o.customer ... ORDER BY o.amount DESC LIMIT 2 failed for lab_a.o.amount. Each customer has several amounts (Kim 100 and 70, Lee 300 and 20).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3065 · Top N customers by amount with DISTINCT and LIMIT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer VARCHAR(10), created DATE, amount INT);
INSERT INTO orders VALUES
  (1, 'Kim',  '2026-11-01', 100),
  (2, 'Lee',  '2026-11-03', 300),
  (3, 'Kim',  '2026-11-05', 70),
  (4, 'Park', '2026-11-02', 50),
  (5, 'Lee',  '2026-11-04', 20);

-- [2] Reproduce · run as lab_a · expect ERROR 3065
SELECT DISTINCT o.customer
  FROM orders o
 ORDER BY o.amount DESC
 LIMIT 2;

-- [3] Check · run as lab_a
SELECT customer, amount FROM orders ORDER BY amount DESC;

-- [4] After the fix · run as lab_a · expect no error
SELECT o.customer, MAX(o.amount) AS max_amount
  FROM orders o
 GROUP BY o.customer
 ORDER BY max_amount DESC
 LIMIT 2;
```

Actual error output:

```
ERROR 3065 (HY000): Expression #1 of ORDER BY clause is not in SELECT list, references column 'lab_a.o.amount' which is not in SELECT list; this is incompatible with DISTINCT
```

After the fix:

```
+----------+------------+
| customer | max_amount |
+----------+------------+
| Lee      |        300 |
| Kim      |        100 |
+----------+------------+
2 rows in set (0.00 sec)
```

## 3. An extra sort key (id) added for stable paging
<a id="3-distinct-tie-breaker-id"></a>

ORDER BY customer, id failed with Expression #2 of ORDER BY clause for lab_a.orders.id: the first key is selected, the second is not. A tie-breaker like this is often added by paging code.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3065 · An extra sort key (id) added for stable paging
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer VARCHAR(10), created DATE, amount INT);
INSERT INTO orders VALUES
  (1, 'Kim',  '2026-11-01', 100),
  (2, 'Lee',  '2026-11-03', 300),
  (3, 'Kim',  '2026-11-05', 70),
  (4, 'Park', '2026-11-02', 50),
  (5, 'Lee',  '2026-11-04', 20);

-- [2] Reproduce · run as lab_a · expect ERROR 3065
SELECT DISTINCT customer
  FROM orders
 ORDER BY customer, id
 LIMIT 10;

-- [3] Check · run as lab_a
SELECT customer, id FROM orders ORDER BY customer, id;

-- [4] After the fix · run as lab_a · expect no error
SELECT DISTINCT customer
  FROM orders
 ORDER BY customer
 LIMIT 10;
```

Actual error output:

```
ERROR 3065 (HY000): Expression #2 of ORDER BY clause is not in SELECT list, references column 'lab_a.orders.id' which is not in SELECT list; this is incompatible with DISTINCT
```

After the fix:

```
+----------+
| customer |
+----------+
| Kim      |
| Lee      |
| Park     |
+----------+
3 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 3065](https://errorfixlab.96ssg.com/en/mysql-3065/). Outputs are copied from the verification run, not written by hand.
