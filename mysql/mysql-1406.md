# MySQL ERROR 1406 (22001): Data too long for column

A string is longer than the column length, and strict mode rejects it instead of cutting it.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1406/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1406/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1406/)

## Causes

1. [The value is longer than VARCHAR(n)](#1-value-longer-than-varchar)
2. [An UPDATE with CONCAT makes the value longer](#2-update-concat-grows)
3. [INSERT ... SELECT into a shorter column](#3-insert-select-narrower-column)
4. [Content larger than a TEXT column (65,535 bytes)](#4-text-over-64kb)
5. [A stored procedure variable shorter than the column it reads](#5-procedure-variable-too-short)

## 1. The value is longer than VARCHAR(n)
<a id="1-value-longer-than-varchar"></a>

phone is VARCHAR(11), sized for digits only. A number with dashes, 010-1234-5678, is 13 characters, so the INSERT fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1406 · The value is longer than VARCHAR(n)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, phone VARCHAR(11));

-- [2] Reproduce · run as lab_a · expect ERROR 1406
INSERT INTO members VALUES (1, '010-1234-5678');

-- [3] Check · run as lab_a
SELECT CHAR_LENGTH('010-1234-5678') AS len, CHARACTER_MAXIMUM_LENGTH AS max_len FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'members' AND column_name = 'phone';

-- [4] Fix · run as lab_a
ALTER TABLE members MODIFY phone VARCHAR(20);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO members VALUES (1, '010-1234-5678');
SELECT * FROM members;
```

Actual error output:

```
ERROR 1406 (22001): Data too long for column 'phone' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+---------------+
| id | phone         |
+----+---------------+
|  1 | 010-1234-5678 |
+----+---------------+
1 row in set (0.00 sec)
```

## 2. An UPDATE with CONCAT makes the value longer
<a id="2-update-concat-grows"></a>

memo is VARCHAR(20). Appending ' [checked]' makes row 2 27 characters long, so the UPDATE fails at row 2. Row 1 (19 characters) is not updated either.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1406 · An UPDATE with CONCAT makes the value longer
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, memo VARCHAR(20));
INSERT INTO orders VALUES (1, 'gift wrap'), (2, 'leave at the door');

-- [2] Reproduce · run as lab_a · expect ERROR 1406
UPDATE orders SET memo = CONCAT(memo, ' [checked]');

-- [3] Check · run as lab_a
SELECT id, memo, CHAR_LENGTH(CONCAT(memo, ' [checked]')) AS new_len FROM orders ORDER BY id;

-- [4] Fix · run as lab_a
ALTER TABLE orders MODIFY memo VARCHAR(100);

-- [5] After the fix · run as lab_a · expect no error
UPDATE orders SET memo = CONCAT(memo, ' [checked]');
SELECT * FROM orders ORDER BY id;
```

Actual error output:

```
ERROR 1406 (22001): Data too long for column 'memo' at row 2
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Rows matched: 2  Changed: 2  Warnings: 0

+----+-----------------------------+
| id | memo                        |
+----+-----------------------------+
|  1 | gift wrap [checked]         |
|  2 | leave at the door [checked] |
+----+-----------------------------+
2 rows in set (0.00 sec)
```

## 3. INSERT ... SELECT into a shorter column
<a id="3-insert-select-narrower-column"></a>

products.name is VARCHAR(100) but label_print.label is VARCHAR(20). One product name is 47 characters, so the copy fails at row 2.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1406 · INSERT ... SELECT into a shorter column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, name VARCHAR(100));
INSERT INTO products VALUES (1, 'USB cable'), (2, 'Wireless ergonomic keyboard with numeric keypad');
CREATE TABLE label_print (id INT PRIMARY KEY, label VARCHAR(20));

-- [2] Reproduce · run as lab_a · expect ERROR 1406
INSERT INTO label_print (id, label) SELECT id, name FROM products;

-- [3] Check · run as lab_a
SELECT id, CHAR_LENGTH(name) AS len FROM products WHERE CHAR_LENGTH(name) > 20;

-- [4] After the fix · run as lab_a · expect no error
INSERT INTO label_print (id, label) SELECT id, LEFT(name, 20) FROM products;
SELECT * FROM label_print ORDER BY id;
```

Actual error output:

```
ERROR 1406 (22001): Data too long for column 'label' at row 2
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+----------------------+
| id | label                |
+----+----------------------+
|  1 | USB cable            |
|  2 | Wireless ergonomic k |
+----+----------------------+
2 rows in set (0.00 sec)
```

## 4. Content larger than a TEXT column (65,535 bytes)
<a id="4-text-over-64kb"></a>

TEXT looks unlimited, but it holds at most 65,535 bytes. Saving a 70,000-byte log or article body fails with Data too long for column 'body' at row 1.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1406 · Content larger than a TEXT column (65,535 bytes)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE posts (id INT PRIMARY KEY, title VARCHAR(100), body TEXT);

-- [2] Reproduce · run as lab_a · expect ERROR 1406
INSERT INTO posts VALUES (1, 'Long log', REPEAT('a', 70000));

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, DATA_TYPE, CHARACTER_OCTET_LENGTH FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'posts' AND COLUMN_NAME = 'body';
SELECT LENGTH(REPEAT('a', 70000)) AS new_bytes;

-- [4] Fix · run as lab_a
ALTER TABLE posts MODIFY body MEDIUMTEXT;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO posts VALUES (1, 'Long log', REPEAT('a', 70000));
SELECT id, title, LENGTH(body) AS body_bytes FROM posts;
```

Actual error output:

```
ERROR 1406 (22001): Data too long for column 'body' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+----------+------------+
| id | title    | body_bytes |
+----+----------+------------+
|  1 | Long log |      70000 |
+----+----------+------------+
1 row in set (0.00 sec)
```

## 5. A stored procedure variable shorter than the column it reads
<a id="5-procedure-variable-too-short"></a>

The message says column 'v_name', but there is no such column: it is a variable declared in the procedure as VARCHAR(20). CALL get_customer_name(1) (Kim) works, and only customer 2, whose name is 34 characters, fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1406 · A stored procedure variable shorter than the column it reads
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(100));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'International Trading Company Ltd.');
DELIMITER //
CREATE PROCEDURE get_customer_name(IN p_id INT)
BEGIN
  DECLARE v_name VARCHAR(20);
  SELECT name INTO v_name FROM customers WHERE id = p_id;
  SELECT p_id AS id, v_name AS name;
END //
DELIMITER ;

-- [2] Reproduce · run as lab_a · expect ERROR 1406
CALL get_customer_name(1);
CALL get_customer_name(2);

-- [3] Check the cause · run as lab_a
SELECT id, name, CHAR_LENGTH(name) AS len FROM customers ORDER BY id;
SHOW CREATE PROCEDURE get_customer_name\G

-- [4] Fix · run as lab_a
DROP PROCEDURE get_customer_name;
DELIMITER //
CREATE PROCEDURE get_customer_name(IN p_id INT)
BEGIN
  DECLARE v_name VARCHAR(100);
  SELECT name INTO v_name FROM customers WHERE id = p_id;
  SELECT p_id AS id, v_name AS name;
END //
DELIMITER ;

-- [5] After the fix · run as lab_a · expect no error
CALL get_customer_name(2);
```

Actual error output:

```
+------+------+
| id   | name |
+------+------+
|    1 | Kim  |
+------+------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

ERROR 1406 (22001): Data too long for column 'v_name' at row 1
```

After the fix:

```
+------+------------------------------------+
| id   | name                               |
+------+------------------------------------+
|    2 | International Trading Company Ltd. |
+------+------------------------------------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

---
Source: [ErrorFixLab — 1406](https://errorfixlab.96ssg.com/en/mysql-1406/). Outputs are copied from the verification run, not written by hand.
