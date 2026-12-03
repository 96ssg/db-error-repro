# MySQL ERROR 1100 (HY000): Table 'customers' was not locked with LOCK TABLES

While LOCK TABLES is active, the query used a table name or alias that is not in the lock list.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-02

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1100/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1100/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1100/)

## Causes

1. [A table used by the query is not in LOCK TABLES](#1-table-not-in-lock-list)
2. [The query uses an alias, but the table was locked without it](#2-alias-not-locked)
3. [Self-join: the same table under two aliases, only one locked](#3-self-join)

## 1. A table used by the query is not in LOCK TABLES
<a id="1-table-not-in-lock-list"></a>

Only orders is locked, but INSERT ... SELECT also reads customers. The message names customers.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1100 · A table used by the query is not in LOCK TABLES
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(30));
CREATE TABLE orders (id INT AUTO_INCREMENT PRIMARY KEY, customer_id INT, amount INT);
INSERT INTO customers VALUES (1, 'ACME'), (2, 'GLOBEX');

-- [2] Reproduce · run as lab_a · expect ERROR 1100
LOCK TABLES orders WRITE;
INSERT INTO orders (customer_id, amount)
SELECT id, 0 FROM customers WHERE name = 'ACME';
UNLOCK TABLES;

-- [3] Check the cause · run as lab_a
SHOW TABLES;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
LOCK TABLES orders WRITE, customers READ;
INSERT INTO orders (customer_id, amount)
SELECT id, 0 FROM customers WHERE name = 'ACME';
UNLOCK TABLES;
SELECT * FROM orders;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1100 (HY000): Table 'customers' was not locked with LOCK TABLES
Query OK, 0 rows affected (0.00 sec)
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Records: 1  Duplicates: 0  Warnings: 0

Query OK, 0 rows affected (0.00 sec)

+----+-------------+--------+
| id | customer_id | amount |
+----+-------------+--------+
|  1 |           1 |      0 |
+----+-------------+--------+
1 row in set (0.00 sec)
```

## 2. The query uses an alias, but the table was locked without it
<a id="2-alias-not-locked"></a>

LOCK TABLES orders READ locks the name orders. The query refers to it as o, and MySQL reports Table 'o' was not locked.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1100 · The query uses an alias, but the table was locked without it
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer VARCHAR(30), amount INT);
INSERT INTO orders VALUES (1, 'ACME', 120000), (2, 'GLOBEX', 45000);

-- [2] Reproduce · run as lab_a · expect ERROR 1100
LOCK TABLES orders READ;
SELECT o.id, o.amount FROM orders o WHERE o.amount > 50000;
UNLOCK TABLES;

-- [3] Check · run as lab_a
SHOW TABLES;

-- [4] After the fix · run as lab_a · expect no error
LOCK TABLES orders AS o READ;
SELECT o.id, o.amount FROM orders o WHERE o.amount > 50000;
UNLOCK TABLES;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1100 (HY000): Table 'o' was not locked with LOCK TABLES
Query OK, 0 rows affected (0.00 sec)
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+----+--------+
| id | amount |
+----+--------+
|  1 | 120000 |
+----+--------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 3. Self-join: the same table under two aliases, only one locked
<a id="3-self-join"></a>

The query joins employees e with employees m. Only alias e is locked, so m fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1100 · Self-join: the same table under two aliases, only one locked
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE employees (id INT PRIMARY KEY, name VARCHAR(30), manager_id INT);
INSERT INTO employees VALUES (1, 'Kim', NULL), (2, 'Lee', 1), (3, 'Park', 1);

-- [2] Reproduce · run as lab_a · expect ERROR 1100
LOCK TABLES employees AS e READ;
SELECT e.name, m.name AS manager
  FROM employees e JOIN employees m ON m.id = e.manager_id;
UNLOCK TABLES;

-- [3] Check · run as lab_a
SHOW TABLES;

-- [4] After the fix · run as lab_a · expect no error
LOCK TABLES employees AS e READ, employees AS m READ;
SELECT e.name, m.name AS manager
  FROM employees e JOIN employees m ON m.id = e.manager_id;
UNLOCK TABLES;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1100 (HY000): Table 'm' was not locked with LOCK TABLES
Query OK, 0 rows affected (0.00 sec)
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+------+---------+
| name | manager |
+------+---------+
| Lee  | Kim     |
| Park | Kim     |
+------+---------+
2 rows in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

---
Source: [ErrorFixLab — 1100](https://errorfixlab.96ssg.com/en/mysql-1100/). Outputs are copied from the verification run, not written by hand.
