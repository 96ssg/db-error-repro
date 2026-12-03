# MySQL ERROR 1136 (21S01): Column count doesn't match value count at row 1

The number of values in an INSERT does not match the number of target columns.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1136/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1136/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1136/)

## Causes

1. [INSERT without a column list skips AUTO_INCREMENT/DEFAULT columns](#1-insert-without-column-list)
2. [A column was added to the table and old INSERT code breaks](#2-column-added-later)
3. [One row in a multi-row INSERT is missing a value](#3-multi-row-missing-value)
4. [INSERT … SELECT * into a table with a different number of columns](#4-insert-select-column-mismatch)

## 1. INSERT without a column list skips AUTO_INCREMENT/DEFAULT columns
<a id="1-insert-without-column-list"></a>

members has 4 columns (id, name, email, created_at), but INSERT INTO members VALUES ('Kim', 'kim@example.com') gives only 2 values. MySQL does not guess which columns they are for.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1136 · INSERT without a column list skips AUTO_INCREMENT/DEFAULT columns
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(30), email VARCHAR(50), created_at DATETIME DEFAULT CURRENT_TIMESTAMP);

-- [2] Reproduce · run as lab_a · expect ERROR 1136
INSERT INTO members VALUES ('Kim', 'kim@example.com');

-- [3] Check · run as lab_a
SHOW COLUMNS FROM members;

-- [4] After the fix · run as lab_a · expect no error
INSERT INTO members (name, email) VALUES ('Kim', 'kim@example.com');
SELECT id, name, email FROM members;
```

Actual error output:

```
ERROR 1136 (21S01): Column count doesn't match value count at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+------+-----------------+
| id | name | email           |
+----+------+-----------------+
|  1 | Kim  | kim@example.com |
+----+------+-----------------+
1 row in set (0.00 sec)
```

## 2. A column was added to the table and old INSERT code breaks
<a id="2-column-added-later"></a>

products had 3 columns, then ALTER TABLE … ADD COLUMN category made it 4. An existing INSERT INTO products VALUES ('P100', 'Mouse', 15000) now fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1136 · A column was added to the table and old INSERT code breaks
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (code VARCHAR(10) PRIMARY KEY, name VARCHAR(30), price INT);
ALTER TABLE products ADD COLUMN category VARCHAR(20);

-- [2] Reproduce · run as lab_a · expect ERROR 1136
INSERT INTO products VALUES ('P100', 'Mouse', 15000);

-- [3] Check · run as lab_a
SHOW COLUMNS FROM products;

-- [4] After the fix · run as lab_a · expect no error
INSERT INTO products (code, name, price) VALUES ('P100', 'Mouse', 15000);
SELECT * FROM products;
```

Actual error output:

```
ERROR 1136 (21S01): Column count doesn't match value count at row 1
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+------+-------+-------+----------+
| code | name  | price | category |
+------+-------+-------+----------+
| P100 | Mouse | 15000 | NULL     |
+------+-------+-------+----------+
1 row in set (0.00 sec)
```

## 3. One row in a multi-row INSERT is missing a value
<a id="3-multi-row-missing-value"></a>

The second row ('B200', 5) has 2 values for 3 columns, so the message says at row 2. SELECT COUNT(*) returns 0: rows 1 and 3 were not inserted either.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1136 · One row in a multi-row INSERT is missing a value
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock (item VARCHAR(10) PRIMARY KEY, qty INT, location VARCHAR(10));

-- [2] Reproduce · run as lab_a · expect ERROR 1136
INSERT INTO stock (item, qty, location) VALUES ('A100', 10, 'W1'), ('B200', 5), ('C300', 7, 'W2');

-- [3] Check · run as lab_a
SELECT COUNT(*) FROM stock;

-- [4] After the fix · run as lab_a · expect no error
INSERT INTO stock (item, qty, location) VALUES ('A100', 10, 'W1'), ('B200', 5, 'W1'), ('C300', 7, 'W2');
SELECT * FROM stock ORDER BY item;
```

Actual error output:

```
ERROR 1136 (21S01): Column count doesn't match value count at row 2
```

After the fix:

```
Query OK, 3 rows affected (0.00 sec)
Records: 3  Duplicates: 0  Warnings: 0

+------+------+----------+
| item | qty  | location |
+------+------+----------+
| A100 |   10 | W1       |
| B200 |    5 | W1       |
| C300 |    7 | W2       |
+------+------+----------+
3 rows in set (0.00 sec)
```

## 4. INSERT … SELECT * into a table with a different number of columns
<a id="4-insert-select-column-mismatch"></a>

orders has 4 columns and the history table orders_hist has 3. INSERT INTO orders_hist SELECT * FROM orders sends 4 values per row.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1136 · INSERT … SELECT * into a table with a different number of columns
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer VARCHAR(20), amount INT, status VARCHAR(10));
CREATE TABLE orders_hist (id INT PRIMARY KEY, customer VARCHAR(20), amount INT);
INSERT INTO orders VALUES (1, 'Kim', 5000, 'DONE');

-- [2] Reproduce · run as lab_a · expect ERROR 1136
INSERT INTO orders_hist SELECT * FROM orders;

-- [3] Check · run as lab_a
SELECT table_name, COUNT(*) AS columns FROM information_schema.columns WHERE table_schema = DATABASE() AND table_name IN ('orders', 'orders_hist') GROUP BY table_name;

-- [4] After the fix · run as lab_a · expect no error
INSERT INTO orders_hist (id, customer, amount) SELECT id, customer, amount FROM orders;
SELECT * FROM orders_hist;
```

Actual error output:

```
ERROR 1136 (21S01): Column count doesn't match value count at row 1
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
Records: 1  Duplicates: 0  Warnings: 0

+----+----------+--------+
| id | customer | amount |
+----+----------+--------+
|  1 | Kim      |   5000 |
+----+----------+--------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1136](https://errorfixlab.96ssg.com/en/mysql-1136/). Outputs are copied from the verification run, not written by hand.
