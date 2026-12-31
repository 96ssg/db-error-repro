# MySQL ERROR 1241 (21000): Operand should contain 1 column(s)

Two or more columns were given where MySQL expects one value, either by a subquery or by a comma inside parentheses.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-31

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1241/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1241/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1241/)

## Causes

1. [IN (SELECT id, name ...) returns two columns](#1-in-subquery-two-columns)
2. [SELECT (id, name): parentheses around the column list](#2-select-list-in-parentheses)
3. [IN ((1, 3)): one pair of parentheses too many](#3-in-list-with-double-parentheses)
4. [WHERE id = (1, 3): = used with a list](#4-equals-a-list-of-values)
5. [A subquery in the SELECT list returns two columns](#5-scalar-subquery-two-columns)
6. [NOT IN (SELECT * FROM ...)](#6-select-star-in-not-in)
7. [SUM(amount) is still in the IN subquery](#7-group-total-left-in-the-subquery)
8. [SELECT DISTINCT (region, grade)](#8-distinct-in-parentheses)
9. [COUNT(DISTINCT (region, grade))](#9-count-distinct-in-parentheses)
10. [GROUP BY (region, grade)](#10-group-by-in-parentheses)
11. [ORDER BY (grade, name) DESC](#11-order-by-in-parentheses)
12. [VALUES ((101, 5), (102, 8)): all rows in one extra pair](#12-insert-rows-in-one-extra-pair)
13. [INSERT INTO ... SELECT (id, name)](#13-insert-select-in-parentheses)
14. [UPDATE ... SET price = (SELECT new_name, new_price ...)](#14-update-set-from-two-columns)
15. [(item, valid_from) IN (subquery with one column)](#15-row-comparison-column-count)
16. [One pair in the list has only one value](#16-one-pair-in-the-list-is-short)
17. [LIKE ('%.pdf', '%.png')](#17-like-with-several-patterns)
18. [(email, phone) IS NULL](#18-is-null-on-two-columns)
19. [SET v_name = (SELECT name, grade ...) in a procedure](#19-procedure-variable-gets-two-columns)
20. [A procedure failed after ADD COLUMN on another table](#20-procedure-breaks-after-add-column)
21. [JSON_ARRAYAGG((id, name))](#21-json-arrayagg-of-two-columns)
22. [price * (1,1): a comma as the decimal separator](#22-decimal-comma-in-a-calculation)

## 1. IN (SELECT id, name ...) returns two columns
<a id="1-in-subquery-two-columns"></a>

customer_id is one column, but the subquery after IN selects id and name. MySQL cannot compare one value with a pair, so the statement fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1241 · IN (SELECT id, name ...) returns two columns
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20), grade CHAR(1));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount INT);
INSERT INTO customers VALUES (1, 'Kim', 'A'), (2, 'Lee', 'B');
INSERT INTO orders VALUES (10, 1, 500), (11, 2, 300), (12, 1, 200);

-- [2] Reproduce · run as lab_a · expect ERROR 1241
SELECT id, amount FROM orders
WHERE customer_id IN (SELECT id, name FROM customers WHERE grade = 'A');

-- [3] Check the cause · run as lab_a
SELECT id FROM customers WHERE grade = 'A';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, amount FROM orders
WHERE customer_id IN (SELECT id FROM customers WHERE grade = 'A')
ORDER BY id;
```

Actual error output:

```
ERROR 1241 (21000): Operand should contain 1 column(s)
```

After the fix:

```
+----+--------+
| id | amount |
+----+--------+
| 10 |    500 |
| 12 |    200 |
+----+--------+
2 rows in set (0.00 sec)
```

## 2. SELECT (id, name): parentheses around the column list
<a id="2-select-list-in-parentheses"></a>

(id, name) is not a list of columns. In MySQL it is a row value, one item made of two parts, and a result column can hold only one value.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1241 · SELECT (id, name): parentheses around the column list
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20), region VARCHAR(10), grade CHAR(1));
INSERT INTO customers VALUES (1, 'Kim', 'Seoul', 'A'), (2, 'Lee', 'Busan', 'B'), (3, 'Park', 'Seoul', 'A');

-- [2] Reproduce · run as lab_a · expect ERROR 1241
SELECT (id, name) FROM customers;

-- [3] Check the cause · run as lab_a
SELECT (id) FROM customers;
SELECT (1, 'Kim') = (1, 'Kim') AS row_equals_row;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, name FROM customers ORDER BY id;
```

Actual error output:

```
ERROR 1241 (21000): Operand should contain 1 column(s)
```

After the fix:

```
+----+------+
| id | name |
+----+------+
|  1 | Kim  |
|  2 | Lee  |
|  3 | Park |
+----+------+
3 rows in set (0.00 sec)
```

## 3. IN ((1, 3)): one pair of parentheses too many
<a id="3-in-list-with-double-parentheses"></a>

The list after IN has a single element here, the row (1, 3), and id is compared with it. This often happens when code adds parentheses around a list that already has them.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1241 · IN ((1, 3)): one pair of parentheses too many
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20), region VARCHAR(10), grade CHAR(1));
INSERT INTO customers VALUES (1, 'Kim', 'Seoul', 'A'), (2, 'Lee', 'Busan', 'B'), (3, 'Park', 'Seoul', 'A');

-- [2] Reproduce · run as lab_a · expect ERROR 1241
SELECT id, name FROM customers WHERE id IN ((1, 3));

-- [3] Check the cause · run as lab_a
SELECT id, name FROM customers WHERE id IN ((1), (3)) ORDER BY id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, name FROM customers WHERE id IN (1, 3) ORDER BY id;
```

Actual error output:

```
ERROR 1241 (21000): Operand should contain 1 column(s)
```

After the fix:

```
+----+------+
| id | name |
+----+------+
|  1 | Kim  |
|  3 | Park |
+----+------+
2 rows in set (0.00 sec)
```

## 4. WHERE id = (1, 3): = used with a list
<a id="4-equals-a-list-of-values"></a>

= compares with one value. Given (1, 3), MySQL treats the right side as a two-column row and id as the wrong size.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1241 · WHERE id = (1, 3): = used with a list
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20), region VARCHAR(10), grade CHAR(1));
INSERT INTO customers VALUES (1, 'Kim', 'Seoul', 'A'), (2, 'Lee', 'Busan', 'B'), (3, 'Park', 'Seoul', 'A');

-- [2] Reproduce · run as lab_a · expect ERROR 1241
SELECT id, name FROM customers WHERE id = (1, 3);

-- [3] Check the cause · run as lab_a
SELECT id, name FROM customers WHERE id = (1);

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, name FROM customers WHERE id IN (1, 3) ORDER BY id;
```

Actual error output:

```
ERROR 1241 (21000): Operand should contain 1 column(s)
```

After the fix:

```
+----+------+
| id | name |
+----+------+
|  1 | Kim  |
|  3 | Park |
+----+------+
2 rows in set (0.00 sec)
```

## 5. A subquery in the SELECT list returns two columns
<a id="5-scalar-subquery-two-columns"></a>

A subquery used as a column must return one column. (SELECT c.name, c.grade ...) AS customer returns two.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1241 · A subquery in the SELECT list returns two columns
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20), grade CHAR(1));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount INT);
INSERT INTO customers VALUES (1, 'Kim', 'A'), (2, 'Lee', 'B');
INSERT INTO orders VALUES (10, 1, 500), (11, 2, 300), (12, 1, 200);

-- [2] Reproduce · run as lab_a · expect ERROR 1241
SELECT o.id,
       (SELECT c.name, c.grade FROM customers c WHERE c.id = o.customer_id) AS customer
FROM orders o;

-- [3] Check the cause · run as lab_a
SELECT o.id, c.name, c.grade
FROM orders o JOIN customers c ON c.id = o.customer_id
ORDER BY o.id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT o.id,
       (SELECT c.name FROM customers c WHERE c.id = o.customer_id) AS name,
       (SELECT c.grade FROM customers c WHERE c.id = o.customer_id) AS grade
FROM orders o
ORDER BY o.id;
```

Actual error output:

```
ERROR 1241 (21000): Operand should contain 1 column(s)
```

After the fix:

```
+----+------+-------+
| id | name | grade |
+----+------+-------+
| 10 | Kim  | A     |
| 11 | Lee  | B     |
| 12 | Kim  | A     |
+----+------+-------+
3 rows in set (0.00 sec)
```

## 6. NOT IN (SELECT * FROM ...)
<a id="6-select-star-in-not-in"></a>

SELECT * returns every column of unsubscribed, not only the key you had in mind.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1241 · NOT IN (SELECT * FROM ...)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, email VARCHAR(40));
CREATE TABLE unsubscribed (member_id INT PRIMARY KEY, unsubscribed_on DATE);
INSERT INTO members VALUES (1, 'kim@shop.test'), (2, 'lee@shop.test'), (3, 'park@shop.test');
INSERT INTO unsubscribed VALUES (2, '2026-10-04');

-- [2] Reproduce · run as lab_a · expect ERROR 1241
SELECT id, email FROM members
WHERE id NOT IN (SELECT * FROM unsubscribed);

-- [3] Check the cause · run as lab_a
SELECT ordinal_position, column_name, is_nullable FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'unsubscribed' ORDER BY ordinal_position;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, email FROM members
WHERE id NOT IN (SELECT member_id FROM unsubscribed)
ORDER BY id;
```

Actual error output:

```
ERROR 1241 (21000): Operand should contain 1 column(s)
```

After the fix:

```
+----+----------------+
| id | email          |
+----+----------------+
|  1 | kim@shop.test  |
|  3 | park@shop.test |
+----+----------------+
2 rows in set (0.00 sec)
```

## 7. SUM(amount) is still in the IN subquery
<a id="7-group-total-left-in-the-subquery"></a>

While writing the subquery it helps to see the total, but customer_id, SUM(amount) makes two columns.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1241 · SUM(amount) is still in the IN subquery
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount INT);
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee'), (3, 'Park');
INSERT INTO orders VALUES (10, 1, 700), (11, 1, 600), (12, 2, 300), (13, 3, 1500);

-- [2] Reproduce · run as lab_a · expect ERROR 1241
SELECT id, name FROM customers
WHERE id IN (SELECT customer_id, SUM(amount) FROM orders
             GROUP BY customer_id HAVING SUM(amount) >= 1000);

-- [3] Check the cause · run as lab_a
SELECT customer_id, SUM(amount) FROM orders
GROUP BY customer_id HAVING SUM(amount) >= 1000 ORDER BY customer_id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT c.id, c.name, t.total
FROM customers c
JOIN (SELECT customer_id, SUM(amount) AS total FROM orders
      GROUP BY customer_id HAVING SUM(amount) >= 1000) t ON t.customer_id = c.id
ORDER BY c.id;
```

Actual error output:

```
ERROR 1241 (21000): Operand should contain 1 column(s)
```

After the fix:

```
+----+------+-------+
| id | name | total |
+----+------+-------+
|  1 | Kim  |  1300 |
|  3 | Park |  1500 |
+----+------+-------+
2 rows in set (0.00 sec)
```

## 8. SELECT DISTINCT (region, grade)
<a id="8-distinct-in-parentheses"></a>

DISTINCT is not a function. It always applies to the whole select list, and (region, grade) after it becomes a row value.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1241 · SELECT DISTINCT (region, grade)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20), region VARCHAR(10), grade CHAR(1));
INSERT INTO customers VALUES (1, 'Kim', 'Seoul', 'A'), (2, 'Lee', 'Busan', 'B'), (3, 'Park', 'Seoul', 'A');

-- [2] Reproduce · run as lab_a · expect ERROR 1241
SELECT DISTINCT (region, grade) FROM customers;

-- [3] Check the cause · run as lab_a
SELECT DISTINCT (region), grade, name FROM customers ORDER BY name;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT DISTINCT region, grade FROM customers ORDER BY region;
```

Actual error output:

```
ERROR 1241 (21000): Operand should contain 1 column(s)
```

After the fix:

```
+--------+-------+
| region | grade |
+--------+-------+
| Busan  | B     |
| Seoul  | A     |
+--------+-------+
2 rows in set (0.00 sec)
```

## 9. COUNT(DISTINCT (region, grade))
<a id="9-count-distinct-in-parentheses"></a>

MySQL can count distinct combinations of several columns, but they must be separated by commas without an inner pair of parentheses.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1241 · COUNT(DISTINCT (region, grade))
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20), region VARCHAR(10), grade CHAR(1));
INSERT INTO customers VALUES (1, 'Kim', 'Seoul', 'A'), (2, 'Lee', 'Busan', 'B'), (3, 'Park', 'Seoul', 'A');
INSERT INTO customers VALUES (4, 'Choi', 'Daegu', NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1241
SELECT COUNT(DISTINCT (region, grade)) FROM customers;

-- [3] Check the cause · run as lab_a
SELECT region, grade, COUNT(*) FROM customers GROUP BY region, grade ORDER BY region;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT COUNT(DISTINCT region, grade) AS without_null_pairs FROM customers;
SELECT COUNT(*) AS all_pairs FROM (SELECT DISTINCT region, grade FROM customers) t;
```

Actual error output:

```
ERROR 1241 (21000): Operand should contain 1 column(s)
```

After the fix:

```
+--------------------+
| without_null_pairs |
+--------------------+
|                  2 |
+--------------------+
1 row in set (0.00 sec)

+-----------+
| all_pairs |
+-----------+
|         3 |
+-----------+
1 row in set (0.00 sec)
```

## 10. GROUP BY (region, grade)
<a id="10-group-by-in-parentheses"></a>

GROUP BY (region, grade) asks MySQL to group by one row value, which it does not support.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1241 · GROUP BY (region, grade)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20), region VARCHAR(10), grade CHAR(1));
INSERT INTO customers VALUES (1, 'Kim', 'Seoul', 'A'), (2, 'Lee', 'Busan', 'B'), (3, 'Park', 'Seoul', 'A');

-- [2] Reproduce · run as lab_a · expect ERROR 1241
SELECT region, grade, COUNT(*) FROM customers
GROUP BY (region, grade);

-- [3] Check the cause · run as lab_a
SELECT region, COUNT(*) FROM customers GROUP BY (region) ORDER BY region;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT region, grade, COUNT(*) FROM customers
GROUP BY region, grade ORDER BY region;
```

Actual error output:

```
ERROR 1241 (21000): Operand should contain 1 column(s)
```

After the fix:

```
+--------+-------+----------+
| region | grade | COUNT(*) |
+--------+-------+----------+
| Busan  | B     |        1 |
| Seoul  | A     |        2 |
+--------+-------+----------+
2 rows in set (0.00 sec)
```

## 11. ORDER BY (grade, name) DESC
<a id="11-order-by-in-parentheses"></a>

The idea is to apply one DESC to both columns, but the parentheses turn them into a row value.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1241 · ORDER BY (grade, name) DESC
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20), region VARCHAR(10), grade CHAR(1));
INSERT INTO customers VALUES (1, 'Kim', 'Seoul', 'A'), (2, 'Lee', 'Busan', 'B'), (3, 'Park', 'Seoul', 'A');

-- [2] Reproduce · run as lab_a · expect ERROR 1241
SELECT id, name, grade FROM customers
ORDER BY (grade, name) DESC;

-- [3] Check the cause · run as lab_a
SELECT id, name, grade FROM customers ORDER BY grade, name DESC;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, name, grade FROM customers
ORDER BY grade DESC, name DESC;
```

Actual error output:

```
ERROR 1241 (21000): Operand should contain 1 column(s)
```

After the fix:

```
+----+------+-------+
| id | name | grade |
+----+------+-------+
|  2 | Lee  | B     |
|  3 | Park | A     |
|  1 | Kim  | A     |
+----+------+-------+
3 rows in set (0.00 sec)
```

## 12. VALUES ((101, 5), (102, 8)): all rows in one extra pair
<a id="12-insert-rows-in-one-extra-pair"></a>

The outer parentheses make this a single row whose two values are themselves rows. The table has two columns, so the count matches and MySQL fails with 1241 instead of 1136.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1241 · VALUES ((101, 5), (102, 8)): all rows in one extra pair
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock (item_id INT PRIMARY KEY, qty INT);

-- [2] Reproduce · run as lab_a · expect ERROR 1241
INSERT INTO stock (item_id, qty) VALUES ((101, 5), (102, 8));

-- [3] Check the cause · run as lab_a
SELECT column_name, ordinal_position FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'stock' ORDER BY ordinal_position;
SELECT COUNT(*) FROM stock;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO stock (item_id, qty) VALUES (101, 5), (102, 8);
SELECT * FROM stock;
```

Actual error output:

```
ERROR 1241 (21000): Operand should contain 1 column(s)
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+---------+------+
| item_id | qty  |
+---------+------+
|     101 |    5 |
|     102 |    8 |
+---------+------+
2 rows in set (0.00 sec)
```

## 13. INSERT INTO ... SELECT (id, name)
<a id="13-insert-select-in-parentheses"></a>

The column list after the table name needs parentheses. The SELECT list must not have them.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1241 · INSERT INTO ... SELECT (id, name)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20), region VARCHAR(10), grade CHAR(1));
INSERT INTO customers VALUES (1, 'Kim', 'Seoul', 'A'), (2, 'Lee', 'Busan', 'B'), (3, 'Park', 'Seoul', 'A');
CREATE TABLE customers_backup (id INT PRIMARY KEY, name VARCHAR(20));

-- [2] Reproduce · run as lab_a · expect ERROR 1241
INSERT INTO customers_backup (id, name)
SELECT (id, name) FROM customers;

-- [3] Check the cause · run as lab_a
SELECT COUNT(*) FROM customers_backup;
SELECT id, name FROM customers ORDER BY id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO customers_backup (id, name)
SELECT id, name FROM customers;
SELECT * FROM customers_backup ORDER BY id;
```

Actual error output:

```
ERROR 1241 (21000): Operand should contain 1 column(s)
```

After the fix:

```
Query OK, 3 rows affected (0.00 sec)
Records: 3  Duplicates: 0  Warnings: 0

+----+------+
| id | name |
+----+------+
|  1 | Kim  |
|  2 | Lee  |
|  3 | Park |
+----+------+
3 rows in set (0.00 sec)
```

## 14. UPDATE ... SET price = (SELECT new_name, new_price ...)
<a id="14-update-set-from-two-columns"></a>

One SET target takes one value. Here the subquery returns the new name and the new price together.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1241 · UPDATE ... SET price = (SELECT new_name, new_price ...)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, name VARCHAR(20), price INT);
CREATE TABLE price_changes (product_id INT PRIMARY KEY, new_name VARCHAR(20), new_price INT);
INSERT INTO products VALUES (1, 'Mouse', 9000), (2, 'Keyboard', 30000);
INSERT INTO price_changes VALUES (1, 'Mouse v2', 11000);

-- [2] Reproduce · run as lab_a · expect ERROR 1241
UPDATE products p
SET p.price = (SELECT c.new_name, c.new_price FROM price_changes c WHERE c.product_id = p.id)
WHERE p.id = 1;

-- [3] Check the cause · run as lab_a
SELECT p.id, p.name, p.price, c.new_name, c.new_price
FROM products p JOIN price_changes c ON c.product_id = p.id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
UPDATE products p JOIN price_changes c ON c.product_id = p.id
SET p.name = c.new_name, p.price = c.new_price;
SELECT * FROM products ORDER BY id;
```

Actual error output:

```
ERROR 1241 (21000): Operand should contain 1 column(s)
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+----------+-------+
| id | name     | price |
+----+----------+-------+
|  1 | Mouse v2 | 11000 |
|  2 | Keyboard | 30000 |
+----+----------+-------+
2 rows in set (0.00 sec)
```

## 15. (item, valid_from) IN (subquery with one column)
<a id="15-row-comparison-column-count"></a>

This time the message says 2 column(s). The left side has two columns and the subquery returns only MAX(valid_from).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1241 · (item, valid_from) IN (subquery with one column)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE prices (item VARCHAR(10), valid_from DATE, price INT, PRIMARY KEY (item, valid_from));
INSERT INTO prices VALUES ('A1', '2024-01-01', 100), ('A1', '2024-03-01', 120), ('B7', '2024-01-01', 300);

-- [2] Reproduce · run as lab_a · expect ERROR 1241
SELECT item, valid_from, price FROM prices
WHERE (item, valid_from) IN (SELECT MAX(valid_from) FROM prices GROUP BY item);

-- [3] Check the cause · run as lab_a
SELECT item, MAX(valid_from) FROM prices GROUP BY item ORDER BY item;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT item, valid_from, price FROM prices
WHERE (item, valid_from) IN (SELECT item, MAX(valid_from) FROM prices GROUP BY item)
ORDER BY item;
```

Actual error output:

```
ERROR 1241 (21000): Operand should contain 2 column(s)
```

After the fix:

```
+------+------------+-------+
| item | valid_from | price |
+------+------------+-------+
| A1   | 2024-03-01 |   120 |
| B7   | 2024-01-01 |   300 |
+------+------------+-------+
2 rows in set (0.00 sec)
```

## 16. One pair in the list has only one value
<a id="16-one-pair-in-the-list-is-short"></a>

('W1', 'A100') is complete, but ('W2') has no item code. One short element is enough to make the whole statement fail with 2 column(s).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1241 · One pair in the list has only one value
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock (warehouse CHAR(2), item_code VARCHAR(10), qty INT, PRIMARY KEY (warehouse, item_code));
INSERT INTO stock VALUES ('W1', 'A100', 5), ('W1', 'B200', 7), ('W2', 'A100', 9);

-- [2] Reproduce · run as lab_a · expect ERROR 1241
SELECT * FROM stock
WHERE (warehouse, item_code) IN (('W1', 'A100'), ('W2'));

-- [3] Check the cause · run as lab_a
SELECT column_name, seq_in_index FROM information_schema.statistics
WHERE table_schema = DATABASE() AND table_name = 'stock' AND index_name = 'PRIMARY' ORDER BY seq_in_index;
SELECT * FROM stock WHERE warehouse = 'W2';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT * FROM stock
WHERE (warehouse, item_code) IN (('W1', 'A100'), ('W2', 'A100'))
ORDER BY warehouse;
```

Actual error output:

```
ERROR 1241 (21000): Operand should contain 2 column(s)
```

After the fix:

```
+-----------+-----------+------+
| warehouse | item_code | qty  |
+-----------+-----------+------+
| W1        | A100      |    5 |
| W2        | A100      |    9 |
+-----------+-----------+------+
2 rows in set (0.00 sec)
```

## 17. LIKE ('%.pdf', '%.png')
<a id="17-like-with-several-patterns"></a>

LIKE takes one pattern. There is no LIKE version of IN in MySQL.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1241 · LIKE ('%.pdf', '%.png')
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE files (id INT PRIMARY KEY, name VARCHAR(30));
INSERT INTO files VALUES (1, 'invoice.pdf'), (2, 'photo.png'), (3, 'notes.txt');

-- [2] Reproduce · run as lab_a · expect ERROR 1241
SELECT id, name FROM files WHERE name LIKE ('%.pdf', '%.png');

-- [3] Check the cause · run as lab_a
SELECT id, name, name LIKE '%.pdf' AS is_pdf, name LIKE '%.png' AS is_png FROM files ORDER BY id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, name FROM files WHERE name LIKE '%.pdf' OR name LIKE '%.png' ORDER BY id;
SELECT id, name FROM files WHERE REGEXP_LIKE(name, '[.](pdf|png)$') ORDER BY id;
```

Actual error output:

```
ERROR 1241 (21000): Operand should contain 1 column(s)
```

After the fix:

```
+----+-------------+
| id | name        |
+----+-------------+
|  1 | invoice.pdf |
|  2 | photo.png   |
+----+-------------+
2 rows in set (0.00 sec)

+----+-------------+
| id | name        |
+----+-------------+
|  1 | invoice.pdf |
|  2 | photo.png   |
+----+-------------+
2 rows in set (0.00 sec)
```

## 18. (email, phone) IS NULL
<a id="18-is-null-on-two-columns"></a>

IS NULL tests one value, so a pair of columns is rejected.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1241 · (email, phone) IS NULL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE contacts (id INT PRIMARY KEY, email VARCHAR(30), phone VARCHAR(20));
INSERT INTO contacts VALUES (1, 'kim@shop.test', '010-1111'), (2, NULL, '010-2222'), (3, NULL, NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1241
SELECT id FROM contacts WHERE (email, phone) IS NULL;

-- [3] Check the cause · run as lab_a
SELECT id, email IS NULL AS no_email, phone IS NULL AS no_phone FROM contacts ORDER BY id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id FROM contacts WHERE email IS NULL AND phone IS NULL;
SELECT id FROM contacts WHERE COALESCE(email, phone) IS NULL;
```

Actual error output:

```
ERROR 1241 (21000): Operand should contain 1 column(s)
```

After the fix:

```
+----+
| id |
+----+
|  3 |
+----+
1 row in set (0.00 sec)

+----+
| id |
+----+
|  3 |
+----+
1 row in set (0.00 sec)
```

## 19. SET v_name = (SELECT name, grade ...) in a procedure
<a id="19-procedure-variable-gets-two-columns"></a>

CREATE PROCEDURE succeeded. The error appeared only on CALL, when the SET line ran.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1241 · SET v_name = (SELECT name, grade ...) in a procedure
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20), region VARCHAR(10), grade CHAR(1));
INSERT INTO customers VALUES (1, 'Kim', 'Seoul', 'A'), (2, 'Lee', 'Busan', 'B'), (3, 'Park', 'Seoul', 'A');

-- [2] Reproduce · run as lab_a · expect ERROR 1241
DELIMITER //
CREATE PROCEDURE customer_label(IN p_id INT)
BEGIN
  DECLARE v_name VARCHAR(20);
  DECLARE v_grade CHAR(1);
  SET v_name = (SELECT name, grade FROM customers WHERE id = p_id);
  SELECT CONCAT(v_name, ' / ', v_grade) AS label;
END//
DELIMITER ;
CALL customer_label(1);

-- [3] Check the cause · run as lab_a
SELECT routine_name, routine_definition FROM information_schema.routines
WHERE routine_schema = DATABASE();

-- [4] Fix · run as lab_a
DROP PROCEDURE customer_label;
DELIMITER //
CREATE PROCEDURE customer_label(IN p_id INT)
BEGIN
  DECLARE v_name VARCHAR(20);
  DECLARE v_grade CHAR(1);
  SELECT name, grade INTO v_name, v_grade FROM customers WHERE id = p_id;
  SELECT CONCAT(v_name, ' / ', v_grade) AS label;
END//
DELIMITER ;

-- [5] After the fix · run as lab_a · expect no error
CALL customer_label(1);
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1241 (21000): Operand should contain 1 column(s)
```

After the fix:

```
+---------+
| label   |
+---------+
| Kim / A |
+---------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 20. A procedure failed after ADD COLUMN on another table
<a id="20-procedure-breaks-after-add-column"></a>

The procedure uses NOT IN (SELECT * FROM blocked). It worked while blocked had one column. Adding reason made it two, and nobody had touched the procedure.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1241 · A procedure failed after ADD COLUMN on another table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE blocked (member_id INT PRIMARY KEY);
INSERT INTO members VALUES (1, 'Kim'), (2, 'Lee'), (3, 'Park');
INSERT INTO blocked VALUES (2);
CREATE PROCEDURE active_members()
  SELECT id, name FROM members WHERE id NOT IN (SELECT * FROM blocked) ORDER BY id;
CALL active_members();
ALTER TABLE blocked ADD COLUMN reason VARCHAR(50);

-- [2] Reproduce · run as lab_a · expect ERROR 1241
CALL active_members();

-- [3] Check the cause · run as lab_a
SELECT routine_name FROM information_schema.routines
WHERE routine_schema = DATABASE() AND routine_definition LIKE '%SELECT * FROM blocked%';
SELECT ordinal_position, column_name FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'blocked' ORDER BY ordinal_position;

-- [4] Fix · run as lab_a
DROP PROCEDURE active_members;
CREATE PROCEDURE active_members()
  SELECT id, name FROM members WHERE id NOT IN (SELECT member_id FROM blocked) ORDER BY id;

-- [5] After the fix · run as lab_a · expect no error
CALL active_members();
```

Actual error output:

```
ERROR 1241 (21000): Operand should contain 1 column(s)
```

After the fix:

```
+----+------+
| id | name |
+----+------+
|  1 | Kim  |
|  3 | Park |
+----+------+
2 rows in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 21. JSON_ARRAYAGG((id, name))
<a id="21-json-arrayagg-of-two-columns"></a>

The function takes one argument, and a pair in parentheses is not a value it can turn into JSON.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1241 · JSON_ARRAYAGG((id, name))
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20), region VARCHAR(10), grade CHAR(1));
INSERT INTO customers VALUES (1, 'Kim', 'Seoul', 'A'), (2, 'Lee', 'Busan', 'B'), (3, 'Park', 'Seoul', 'A');

-- [2] Reproduce · run as lab_a · expect ERROR 1241
SELECT JSON_ARRAYAGG((id, name)) FROM customers;

-- [3] Check the cause · run as lab_a
SELECT JSON_ARRAYAGG(id) AS ids FROM customers;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT JSON_ARRAYAGG(JSON_OBJECT('id', id, 'name', name)) AS customers FROM customers;
```

Actual error output:

```
ERROR 1241 (21000): Operand should contain 1 column(s)
```

After the fix:

```
+---------------------------------------------------------------------------------+
| customers                                                                       |
+---------------------------------------------------------------------------------+
| [{"id": 1, "name": "Kim"}, {"id": 2, "name": "Lee"}, {"id": 3, "name": "Park"}] |
+---------------------------------------------------------------------------------+
1 row in set (0.00 sec)
```

## 22. price * (1,1): a comma as the decimal separator
<a id="22-decimal-comma-in-a-calculation"></a>

In several countries 1.1 is written 1,1. In SQL the comma separates values, so (1,1) is a row of two ones.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1241 · price * (1,1): a comma as the decimal separator
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE items (id INT PRIMARY KEY, price DECIMAL(10,2));
INSERT INTO items VALUES (1, 100.00), (2, 250.00);

-- [2] Reproduce · run as lab_a · expect ERROR 1241
UPDATE items SET price = price * (1,1);

-- [3] Check the cause · run as lab_a
SELECT id, price, price * 1.1 AS new_price FROM items ORDER BY id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
UPDATE items SET price = price * 1.1;
SELECT * FROM items ORDER BY id;
```

Actual error output:

```
ERROR 1241 (21000): Operand should contain 1 column(s)
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Rows matched: 2  Changed: 2  Warnings: 0

+----+--------+
| id | price  |
+----+--------+
|  1 | 110.00 |
|  2 | 275.00 |
+----+--------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1241](https://errorfixlab.96ssg.com/en/mysql-1241/). Outputs are copied from the verification run, not written by hand.
