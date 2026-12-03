# MySQL ERROR 1054 (42S22): Unknown column

MySQL could not find a column with that name in the tables available at that point of the query.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1054/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1054/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1054/)

## Causes

1. [The column name is misspelled](#1-column-typo)
2. [A string value without quotes in WHERE](#2-unquoted-string)
3. [Using a SELECT alias in WHERE](#3-alias-in-where)
4. [Mixing comma joins with JOIN … ON](#4-comma-join-on)

## 1. The column name is misspelled
<a id="1-column-typo"></a>

The table has user_name, but the query asks for username. SHOW COLUMNS FROM users lists the real column names.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1054 · The column name is misspelled
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, user_name VARCHAR(50), email VARCHAR(100));
INSERT INTO users VALUES (1, 'Kim', 'kim@example.com');

-- [2] Reproduce · run as lab_a · expect ERROR 1054
SELECT id, username FROM users;

-- [3] Check · run as lab_a
SHOW COLUMNS FROM users;

-- [4] After the fix · run as lab_a · expect no error
SELECT id, user_name FROM users;
```

Actual error output:

```
ERROR 1054 (42S22): Unknown column 'username' in 'field list'
```

After the fix:

```
+----+-----------+
| id | user_name |
+----+-----------+
|  1 | Kim       |
+----+-----------+
1 row in set (0.00 sec)
```

## 2. A string value without quotes in WHERE
<a id="2-unquoted-string"></a>

WHERE user_name = Kim has no quotes, so MySQL reads Kim as a column name and reports Unknown column 'Kim' in 'where clause'. This often happens when SQL is built by concatenating a variable into the string.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1054 · A string value without quotes in WHERE
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, user_name VARCHAR(50));
INSERT INTO users VALUES (1, 'Kim'), (2, 'Lee');

-- [2] Reproduce · run as lab_a · expect ERROR 1054
SELECT id, user_name FROM users WHERE user_name = Kim;

-- [3] Check · run as lab_a
SELECT 'Kim' AS quoted_value;

-- [4] After the fix · run as lab_a · expect no error
SELECT id, user_name FROM users WHERE user_name = 'Kim';
```

Actual error output:

```
ERROR 1054 (42S22): Unknown column 'Kim' in 'where clause'
```

After the fix:

```
+----+-----------+
| id | user_name |
+----+-----------+
|  1 | Kim       |
+----+-----------+
1 row in set (0.00 sec)
```

## 3. Using a SELECT alias in WHERE
<a id="3-alias-in-where"></a>

total is an alias created in the SELECT list. WHERE is evaluated before the SELECT list, so the alias does not exist yet and MySQL reports Unknown column 'total' in 'where clause'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1054 · Using a SELECT alias in WHERE
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE order_lines (id INT PRIMARY KEY, price DECIMAL(10,2), qty INT);
INSERT INTO order_lines VALUES (1, 30.00, 2), (2, 50.00, 3), (3, 10.00, 1);

-- [2] Reproduce · run as lab_a · expect ERROR 1054
SELECT id, price * qty AS total FROM order_lines WHERE total > 50;

-- [3] Check · run as lab_a
SELECT id, price * qty AS total FROM order_lines;

-- [4] After the fix · run as lab_a · expect no error
SELECT id, price * qty AS total FROM order_lines WHERE price * qty > 50;
```

Actual error output:

```
ERROR 1054 (42S22): Unknown column 'total' in 'where clause'
```

After the fix:

```
+----+--------+
| id | total  |
+----+--------+
|  1 |  60.00 |
|  2 | 150.00 |
+----+--------+
2 rows in set (0.00 sec)
```

## 4. Mixing comma joins with JOIN … ON
<a id="4-comma-join-on"></a>

In FROM customers c, orders o JOIN items i ON …, JOIN binds tighter than the comma. The ON clause belongs to orders o JOIN items i only, so c.id is not visible there and MySQL reports Unknown column 'c.id' in 'on clause'. This is a classic error in queries written for older MySQL versions.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1054 · Mixing comma joins with JOIN … ON
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, item_id INT);
CREATE TABLE items (id INT PRIMARY KEY, title VARCHAR(50));
INSERT INTO customers VALUES (1, 'Kim');
INSERT INTO items VALUES (10, 'pen');
INSERT INTO orders VALUES (100, 1, 10);

-- [2] Reproduce · run as lab_a · expect ERROR 1054
SELECT c.name, i.title
FROM customers c, orders o
JOIN items i ON i.id = o.item_id AND o.customer_id = c.id;

-- [3] Check · run as lab_a
SELECT c.name, o.id AS order_id FROM customers c, orders o WHERE o.customer_id = c.id;

-- [4] After the fix · run as lab_a · expect no error
SELECT c.name, i.title
FROM customers c
JOIN orders o ON o.customer_id = c.id
JOIN items i ON i.id = o.item_id;
```

Actual error output:

```
ERROR 1054 (42S22): Unknown column 'c.id' in 'on clause'
```

After the fix:

```
+------+-------+
| name | title |
+------+-------+
| Kim  | pen   |
+------+-------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1054](https://errorfixlab.96ssg.com/en/mysql-1054/). Outputs are copied from the verification run, not written by hand.
