# MySQL ERROR 1265 (01000): Data truncated for column

The value does not fit the column type (an ENUM value that is not in the list, or text in a numeric column), and strict mode turns the truncation into an error.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1265/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1265/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1265/)

## Causes

1. [Inserting a value that is not in the ENUM list](#1-enum-value-not-in-list)
2. [ALTER TABLE removes an ENUM value that rows still use](#2-alter-enum-remove-used-value)
3. [Number with unit text (like '5 EA') into an INT column](#3-number-with-unit-text)
4. [ALTER shrinking a VARCHAR while longer values exist](#4-alter-varchar-shrink)

## 1. Inserting a value that is not in the ENUM list
<a id="1-enum-value-not-in-list"></a>

status is ENUM('NEW', 'PAID'). A new status 'SHIPPED' from the application is not in the list, so the INSERT fails at row 1.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1265 · Inserting a value that is not in the ENUM list
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, status ENUM('NEW', 'PAID'));

-- [2] Reproduce · run as lab_a · expect ERROR 1265
INSERT INTO orders VALUES (1, 'SHIPPED');

-- [3] Fix · run as lab_a
ALTER TABLE orders MODIFY status ENUM('NEW', 'PAID', 'SHIPPED');

-- [4] After the fix · run as lab_a · expect no error
INSERT INTO orders VALUES (1, 'SHIPPED');
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1265 (01000): Data truncated for column 'status' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+---------+
| id | status  |
+----+---------+
|  1 | SHIPPED |
+----+---------+
1 row in set (0.00 sec)
```

## 2. ALTER TABLE removes an ENUM value that rows still use
<a id="2-alter-enum-remove-used-value"></a>

The column is changed from ENUM('NEW', 'PAID', 'HOLD') to ENUM('NEW', 'PAID'), but row 2 still holds 'HOLD'. The ALTER fails at row 2 and the table is not changed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1265 · ALTER TABLE removes an ENUM value that rows still use
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, status ENUM('NEW', 'PAID', 'HOLD'));
INSERT INTO orders VALUES (1, 'NEW'), (2, 'HOLD'), (3, 'PAID');

-- [2] Reproduce · run as lab_a · expect ERROR 1265
ALTER TABLE orders MODIFY status ENUM('NEW', 'PAID');

-- [3] Check · run as lab_a
SELECT status, COUNT(*) FROM orders GROUP BY status;

-- [4] Fix · run as lab_a
UPDATE orders SET status = 'NEW' WHERE status = 'HOLD';

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE orders MODIFY status ENUM('NEW', 'PAID');
SELECT * FROM orders ORDER BY id;
```

Actual error output:

```
ERROR 1265 (01000): Data truncated for column 'status' at row 2
```

After the fix:

```
Query OK, 3 rows affected (0.04 sec)
Records: 3  Duplicates: 0  Warnings: 0

+----+--------+
| id | status |
+----+--------+
|  1 | NEW    |
|  2 | NEW    |
|  3 | PAID   |
+----+--------+
3 rows in set (0.00 sec)
```

## 3. Number with unit text (like '5 EA') into an INT column
<a id="3-number-with-unit-text"></a>

An upload table stores quantities as text. Row 2 has '5 EA', which is not a pure number, so INSERT … SELECT into the INT column fails at row 2.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1265 · Number with unit text (like '5 EA') into an INT column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock (item VARCHAR(10) PRIMARY KEY, qty INT);
CREATE TABLE stock_upload (item VARCHAR(10), qty VARCHAR(20));
INSERT INTO stock_upload VALUES ('A100', '12'), ('B200', '5 EA');

-- [2] Reproduce · run as lab_a · expect ERROR 1265
INSERT INTO stock SELECT item, qty FROM stock_upload;

-- [3] Check · run as lab_a
SELECT item, qty FROM stock_upload WHERE qty NOT REGEXP '^[0-9]+$';

-- [4] After the fix · run as lab_a · expect no error
INSERT INTO stock SELECT item, CAST(REGEXP_REPLACE(qty, '[^0-9]', '') AS UNSIGNED) FROM stock_upload;
SELECT * FROM stock ORDER BY item;
```

Actual error output:

```
ERROR 1265 (01000): Data truncated for column 'qty' at row 2
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+------+------+
| item | qty  |
+------+------+
| A100 |   12 |
| B200 |    5 |
+------+------+
2 rows in set (0.00 sec)
```

## 4. ALTER shrinking a VARCHAR while longer values exist
<a id="4-alter-varchar-shrink"></a>

Shrinking name from VARCHAR(50) to VARCHAR(10) fails at row 2, because 'Alexandria Johnson' is 18 characters. The whole ALTER is rolled back, so the column stays VARCHAR(50).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1265 · ALTER shrinking a VARCHAR while longer values exist
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Alexandria Johnson'), (3, 'Lee');

-- [2] Reproduce · run as lab_a · expect ERROR 1265
ALTER TABLE customers MODIFY name VARCHAR(10);

-- [3] Check · run as lab_a
SELECT id, name, CHAR_LENGTH(name) AS len FROM customers WHERE CHAR_LENGTH(name) > 10;

-- [4] After the fix · run as lab_a · expect no error
ALTER TABLE customers MODIFY name VARCHAR(20);
SELECT * FROM customers ORDER BY id;
```

Actual error output:

```
ERROR 1265 (01000): Data truncated for column 'name' at row 2
```

After the fix:

```
Query OK, 3 rows affected (0.03 sec)
Records: 3  Duplicates: 0  Warnings: 0

+----+--------------------+
| id | name               |
+----+--------------------+
|  1 | Kim                |
|  2 | Alexandria Johnson |
|  3 | Lee                |
+----+--------------------+
3 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1265](https://errorfixlab.96ssg.com/en/mysql-1265/). Outputs are copied from the verification run, not written by hand.
