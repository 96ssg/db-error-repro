# MySQL ERROR 1242 (21000): Subquery returns more than 1 row

A subquery standing where one value is expected (SELECT list, =, >, SET, IF) returned two or more rows.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-31

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1242/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1242/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1242/)

## Causes

1. [A subquery in the SELECT list finds several rows for one customer](#1-scalar-subquery-in-select)
2. [WHERE col = (SELECT ...) when the subquery returns a list](#2-where-equals-subquery)
3. [UPDATE ... SET col = (SELECT ...) from a table with duplicate keys](#3-update-set-subquery)
4. [Two rows share the latest date (= (SELECT MAX(...)))](#4-latest-row-has-a-tie)
5. [INSERT ... VALUES looks up an id by a name that is not unique](#5-insert-values-lookup)
6. [WHERE customer_id = customer_id: the outer column has no alias](#6-outer-column-without-alias)
7. [A procedure parameter has the same name as the column](#7-procedure-parameter-named-like-the-column)
8. [You want all the values, shown in one cell](#8-want-all-values-in-one-cell)
9. [GROUP BY inside a counting subquery](#9-group-by-in-the-subquery)
10. [A JOIN inside the subquery repeats the same row](#10-join-inside-the-subquery)
11. [Only part of a composite key is in the condition](#11-part-of-a-composite-key)
12. [Two validity periods share a boundary day](#12-price-periods-overlap)
13. [A soft-deleted row is still in the table](#13-soft-deleted-row-still-there)
14. [Comparing with > against several rows](#14-greater-than-a-list)
15. [IF (SELECT 1 FROM ...) used as an existence check](#15-if-condition-in-a-procedure)
16. [The subquery is inside a stored function](#16-stored-function-hides-the-subquery)
17. [A trigger runs the subquery on INSERT](#17-trigger-looks-up-a-price)
18. [UNION inside the subquery finds a value in both tables](#18-union-of-two-tables)
19. [A text code compared with an unquoted number](#19-text-code-compared-to-a-number)
20. [The collation ignores upper and lower case](#20-case-insensitive-match)

## 1. A subquery in the SELECT list finds several rows for one customer
<a id="1-scalar-subquery-in-select"></a>

(SELECT a.city FROM addresses a WHERE a.customer_id = c.id) works while every customer has one address. kim has two, Seoul and Busan, so the whole query fails, including the row for lee.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1242 · A subquery in the SELECT list finds several rows for one customer
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE addresses (id INT PRIMARY KEY, customer_id INT, city VARCHAR(20));
INSERT INTO customers VALUES (1, 'kim'), (2, 'lee');
INSERT INTO addresses VALUES (1, 1, 'Seoul'), (2, 1, 'Busan'), (3, 2, 'Incheon');

-- [2] Reproduce · run as lab_a · expect ERROR 1242
SELECT c.name,
  (SELECT a.city FROM addresses a WHERE a.customer_id = c.id) AS city
FROM customers c;

-- [3] Check the cause · run as lab_a
SELECT customer_id, COUNT(*) FROM addresses GROUP BY customer_id HAVING COUNT(*) > 1;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT c.name,
  (SELECT a.city FROM addresses a WHERE a.customer_id = c.id ORDER BY a.id LIMIT 1) AS city
FROM customers c ORDER BY c.id;
```

Actual error output:

```
ERROR 1242 (21000): Subquery returns more than 1 row
```

After the fix:

```
+------+---------+
| name | city    |
+------+---------+
| kim  | Seoul   |
| lee  | Incheon |
+------+---------+
2 rows in set (0.00 sec)
```

## 2. WHERE col = (SELECT ...) when the subquery returns a list
<a id="2-where-equals-subquery"></a>

dept_id = (SELECT id FROM depts WHERE region = 'EAST') expects one department, but EAST has two.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1242 · WHERE col = (SELECT ...) when the subquery returns a list
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE depts (id INT PRIMARY KEY, name VARCHAR(20), region VARCHAR(10));
CREATE TABLE employees (id INT PRIMARY KEY, name VARCHAR(20), dept_id INT);
INSERT INTO depts VALUES (10, 'Sales', 'EAST'), (20, 'Support', 'EAST'), (30, 'Dev', 'WEST');
INSERT INTO employees VALUES (1, 'kim', 10), (2, 'lee', 20), (3, 'park', 30);

-- [2] Reproduce · run as lab_a · expect ERROR 1242
SELECT name FROM employees
WHERE dept_id = (SELECT id FROM depts WHERE region = 'EAST');

-- [3] Check the cause · run as lab_a
SELECT id, name FROM depts WHERE region = 'EAST';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT name FROM employees
WHERE dept_id IN (SELECT id FROM depts WHERE region = 'EAST')
ORDER BY id;
```

Actual error output:

```
ERROR 1242 (21000): Subquery returns more than 1 row
```

After the fix:

```
+------+
| name |
+------+
| kim  |
| lee  |
+------+
2 rows in set (0.00 sec)
```

## 3. UPDATE ... SET col = (SELECT ...) from a table with duplicate keys
<a id="3-update-set-subquery"></a>

price_upload holds two prices for P1, uploaded on 11-01 and 11-02. The UPDATE cannot choose between them, so it stops, and P2 is not updated either.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1242 · UPDATE ... SET col = (SELECT ...) from a table with duplicate keys
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (code VARCHAR(10) PRIMARY KEY, price INT);
CREATE TABLE price_upload (code VARCHAR(10), price INT, uploaded_at DATETIME);
INSERT INTO products VALUES ('P1', 1000), ('P2', 2000);
INSERT INTO price_upload VALUES ('P1', 1100, '2026-11-01 09:00:00'), ('P1', 1200, '2026-11-02 09:00:00'), ('P2', 2100, '2026-11-01 09:00:00');

-- [2] Reproduce · run as lab_a · expect ERROR 1242
UPDATE products p
SET price = (SELECT u.price FROM price_upload u WHERE u.code = p.code);

-- [3] Check the cause · run as lab_a
SELECT code, COUNT(*) FROM price_upload GROUP BY code HAVING COUNT(*) > 1;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
UPDATE products p
SET price = (SELECT u.price FROM price_upload u WHERE u.code = p.code
             ORDER BY u.uploaded_at DESC LIMIT 1);
SELECT * FROM products ORDER BY code;
```

Actual error output:

```
ERROR 1242 (21000): Subquery returns more than 1 row
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Rows matched: 2  Changed: 2  Warnings: 0

+------+-------+
| code | price |
+------+-------+
| P1   |  1200 |
| P2   |  2100 |
+------+-------+
2 rows in set (0.00 sec)
```

## 4. Two rows share the latest date (= (SELECT MAX(...)))
<a id="4-latest-row-has-a-tie"></a>

The query looks up the row whose changed_at equals the maximum. That is one row only if times never repeat. Order 100 went to PACKED and SHIPPED in the same second, 14:20:00.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1242 · Two rows share the latest date (= (SELECT MAX(...)))
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE order_status (id INT PRIMARY KEY, order_id INT, status VARCHAR(10), changed_at DATETIME);
INSERT INTO order_status VALUES
  (1, 100, 'PAID', '2026-12-30 09:00:00'),
  (2, 100, 'PACKED', '2026-12-30 14:20:00'),
  (3, 100, 'SHIPPED', '2026-12-30 14:20:00');

-- [2] Reproduce · run as lab_a · expect ERROR 1242
SELECT 100 AS order_id,
  (SELECT s.status FROM order_status s
   WHERE s.order_id = 100
     AND s.changed_at = (SELECT MAX(changed_at) FROM order_status WHERE order_id = 100)) AS last_status;

-- [3] Check the cause · run as lab_a
SELECT order_id, changed_at, COUNT(*) AS cnt, GROUP_CONCAT(id, ':', status ORDER BY id) AS row_list
FROM order_status GROUP BY order_id, changed_at HAVING COUNT(*) > 1;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT 100 AS order_id,
  (SELECT s.status FROM order_status s
   WHERE s.order_id = 100
   ORDER BY s.changed_at DESC, s.id DESC LIMIT 1) AS last_status;
```

Actual error output:

```
ERROR 1242 (21000): Subquery returns more than 1 row
```

After the fix:

```
+----------+-------------+
| order_id | last_status |
+----------+-------------+
|      100 | SHIPPED     |
+----------+-------------+
1 row in set (0.00 sec)
```

## 5. INSERT ... VALUES looks up an id by a name that is not unique
<a id="5-insert-values-lookup"></a>

The INSERT finds the category with WHERE name = 'Shoes'. There is a Shoes under MEN and another under WOMEN.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1242 · INSERT ... VALUES looks up an id by a name that is not unique
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE categories (id INT PRIMARY KEY, parent VARCHAR(10), name VARCHAR(20));
CREATE TABLE items (id INT PRIMARY KEY, name VARCHAR(20), category_id INT);
INSERT INTO categories VALUES (1, 'MEN', 'Shoes'), (2, 'WOMEN', 'Shoes'), (3, 'MEN', 'Bags');

-- [2] Reproduce · run as lab_a · expect ERROR 1242
INSERT INTO items VALUES (1, 'Runner X', (SELECT id FROM categories WHERE name = 'Shoes'));

-- [3] Check the cause · run as lab_a
SELECT id, parent, name FROM categories WHERE name = 'Shoes';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO items VALUES (1, 'Runner X', (SELECT id FROM categories WHERE parent = 'MEN' AND name = 'Shoes'));
SELECT * FROM items;
```

Actual error output:

```
ERROR 1242 (21000): Subquery returns more than 1 row
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+----------+-------------+
| id | name     | category_id |
+----+----------+-------------+
|  1 | Runner X |           1 |
+----+----------+-------------+
1 row in set (0.00 sec)
```

## 6. WHERE customer_id = customer_id: the outer column has no alias
<a id="6-outer-column-without-alias"></a>

Each customer has exactly one membership, yet the subquery returns two. Inside it, both customer_id names resolve to memberships, so the condition compares a column with itself and is true for every row.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1242 · WHERE customer_id = customer_id: the outer column has no alias
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (customer_id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE memberships (customer_id INT PRIMARY KEY, grade VARCHAR(10));
INSERT INTO customers VALUES (1, 'kim'), (2, 'lee');
INSERT INTO memberships VALUES (1, 'GOLD'), (2, 'SILVER');

-- [2] Reproduce · run as lab_a · expect ERROR 1242
SELECT name,
  (SELECT grade FROM memberships WHERE customer_id = customer_id) AS grade
FROM customers;

-- [3] Check the cause · run as lab_a
SELECT customer_id, COUNT(*) FROM memberships GROUP BY customer_id;
SELECT grade FROM memberships WHERE customer_id = customer_id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT c.name,
  (SELECT m.grade FROM memberships m WHERE m.customer_id = c.customer_id) AS grade
FROM customers c ORDER BY c.customer_id;
```

Actual error output:

```
ERROR 1242 (21000): Subquery returns more than 1 row
```

After the fix:

```
+------+--------+
| name | grade  |
+------+--------+
| kim  | GOLD   |
| lee  | SILVER |
+------+--------+
2 rows in set (0.00 sec)
```

## 7. A procedure parameter has the same name as the column
<a id="7-procedure-parameter-named-like-the-column"></a>

show_balance(2) runs WHERE account_id = account_id. MySQL takes both names as the parameter, so the condition is 2 = 2 and all three accounts match.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1242 · A procedure parameter has the same name as the column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE accounts (account_id INT PRIMARY KEY, balance INT);
INSERT INTO accounts VALUES (1, 1000), (2, 2500), (3, 700);
DELIMITER //
CREATE PROCEDURE show_balance(IN account_id INT)
BEGIN
  DECLARE v_balance INT;
  SET v_balance = (SELECT balance FROM accounts WHERE account_id = account_id);
  SELECT v_balance AS balance;
END //
DELIMITER ;

-- [2] Reproduce · run as lab_a · expect ERROR 1242
CALL show_balance(2);

-- [3] Check the cause · run as lab_a
SELECT p.specific_name, p.parameter_name, c.table_name, c.column_name
FROM information_schema.parameters p
JOIN information_schema.columns c
  ON c.table_schema = p.specific_schema AND c.column_name = p.parameter_name
WHERE p.specific_schema = DATABASE();

-- [4] Fix · run as lab_a
DROP PROCEDURE show_balance;
DELIMITER //
CREATE PROCEDURE show_balance(IN p_account_id INT)
BEGIN
  DECLARE v_balance INT;
  SET v_balance = (SELECT balance FROM accounts WHERE account_id = p_account_id);
  SELECT v_balance AS balance;
END //
DELIMITER ;

-- [5] After the fix · run as lab_a · expect no error
CALL show_balance(2);
```

Actual error output:

```
ERROR 1242 (21000): Subquery returns more than 1 row
```

After the fix:

```
+---------+
| balance |
+---------+
|    2500 |
+---------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 8. You want all the values, shown in one cell
<a id="8-want-all-values-in-one-cell"></a>

The post Backup guide has two tags and both should be displayed. A subquery in the SELECT list still has to produce a single value.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1242 · You want all the values, shown in one cell
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE posts (id INT PRIMARY KEY, title VARCHAR(30));
CREATE TABLE post_tags (post_id INT, tag VARCHAR(20), PRIMARY KEY (post_id, tag));
INSERT INTO posts VALUES (1, 'Backup guide'), (2, 'Index tips');
INSERT INTO post_tags VALUES (1, 'mysql'), (1, 'backup'), (2, 'mysql');

-- [2] Reproduce · run as lab_a · expect ERROR 1242
SELECT p.title, (SELECT t.tag FROM post_tags t WHERE t.post_id = p.id) AS tags
FROM posts p;

-- [3] Check the cause · run as lab_a
SELECT post_id, COUNT(*) FROM post_tags GROUP BY post_id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT p.title,
  (SELECT GROUP_CONCAT(t.tag ORDER BY t.tag SEPARATOR ', ') FROM post_tags t WHERE t.post_id = p.id) AS tags
FROM posts p ORDER BY p.id;
```

Actual error output:

```
ERROR 1242 (21000): Subquery returns more than 1 row
```

After the fix:

```
+--------------+---------------+
| title        | tags          |
+--------------+---------------+
| Backup guide | backup, mysql |
| Index tips   | mysql         |
+--------------+---------------+
2 rows in set (0.00 sec)
```

## 9. GROUP BY inside a counting subquery
<a id="9-group-by-in-the-subquery"></a>

(SELECT COUNT(*) FROM orders GROUP BY customer_id) returns one count per customer, not the count of the current customer.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1242 · GROUP BY inside a counting subquery
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT);
INSERT INTO customers VALUES (1, 'kim'), (2, 'lee'), (3, 'park');
INSERT INTO orders VALUES (1, 1), (2, 1), (3, 2);

-- [2] Reproduce · run as lab_a · expect ERROR 1242
SELECT c.name, (SELECT COUNT(*) FROM orders GROUP BY customer_id) AS order_cnt
FROM customers c;

-- [3] Check the cause · run as lab_a
SELECT customer_id, COUNT(*) FROM orders GROUP BY customer_id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT c.name, (SELECT COUNT(*) FROM orders o WHERE o.customer_id = c.id) AS order_cnt
FROM customers c ORDER BY c.id;
```

Actual error output:

```
ERROR 1242 (21000): Subquery returns more than 1 row
```

After the fix:

```
+------+-----------+
| name | order_cnt |
+------+-----------+
| kim  |         2 |
| lee  |         1 |
| park |         0 |
+------+-----------+
3 rows in set (0.00 sec)
```

## 10. A JOIN inside the subquery repeats the same row
<a id="10-join-inside-the-subquery"></a>

Order 1 has one shipment, but the subquery also joins shipment_items. One shipment with three items becomes three rows, all saying CJ.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1242 · A JOIN inside the subquery repeats the same row
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer VARCHAR(20));
CREATE TABLE shipments (id INT PRIMARY KEY, order_id INT, carrier VARCHAR(10));
CREATE TABLE shipment_items (shipment_id INT, item_code VARCHAR(10), PRIMARY KEY (shipment_id, item_code));
INSERT INTO orders VALUES (1, 'kim');
INSERT INTO shipments VALUES (10, 1, 'CJ');
INSERT INTO shipment_items VALUES (10, 'A100'), (10, 'B200'), (10, 'C300');

-- [2] Reproduce · run as lab_a · expect ERROR 1242
SELECT o.id, (SELECT s.carrier FROM shipments s
  JOIN shipment_items i ON i.shipment_id = s.id
  WHERE s.order_id = o.id) AS carrier
FROM orders o;

-- [3] Check the cause · run as lab_a
SELECT s.id AS shipment_id, s.carrier, i.item_code
FROM shipments s JOIN shipment_items i ON i.shipment_id = s.id
WHERE s.order_id = 1;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT o.id, (SELECT s.carrier FROM shipments s WHERE s.order_id = o.id) AS carrier
FROM orders o;
```

Actual error output:

```
ERROR 1242 (21000): Subquery returns more than 1 row
```

After the fix:

```
+----+---------+
| id | carrier |
+----+---------+
|  1 | CJ      |
+----+---------+
1 row in set (0.00 sec)
```

## 11. Only part of a composite key is in the condition
<a id="11-part-of-a-composite-key"></a>

Prices are stored per store and item. The subquery filters on item_code only, so it finds the A100 price of store 1 and of store 2.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1242 · Only part of a composite key is in the condition
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE store_prices (store_id INT, item_code VARCHAR(10), price INT, PRIMARY KEY (store_id, item_code));
CREATE TABLE sales (id INT PRIMARY KEY, store_id INT, item_code VARCHAR(10), qty INT);
INSERT INTO store_prices VALUES (1, 'A100', 5000), (2, 'A100', 5500);
INSERT INTO sales VALUES (1, 1, 'A100', 3), (2, 2, 'A100', 2);

-- [2] Reproduce · run as lab_a · expect ERROR 1242
SELECT s.id, s.qty * (SELECT p.price FROM store_prices p WHERE p.item_code = s.item_code) AS amount
FROM sales s;

-- [3] Check the cause · run as lab_a
SELECT index_name, seq_in_index, column_name FROM information_schema.statistics
WHERE table_schema = DATABASE() AND table_name = 'store_prices' AND non_unique = 0
ORDER BY index_name, seq_in_index;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT s.id, s.qty * (SELECT p.price FROM store_prices p
  WHERE p.store_id = s.store_id AND p.item_code = s.item_code) AS amount
FROM sales s ORDER BY s.id;
```

Actual error output:

```
ERROR 1242 (21000): Subquery returns more than 1 row
```

After the fix:

```
+----+--------+
| id | amount |
+----+--------+
|  1 |  15000 |
|  2 |  11000 |
+----+--------+
2 rows in set (0.00 sec)
```

## 12. Two validity periods share a boundary day
<a id="12-price-periods-overlap"></a>

The order of 2026-06-30 gets its price, the one of 2026-07-01 fails. One period ends on 2026-07-01 and the next starts on the same day, and BETWEEN includes both ends.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1242 · Two validity periods share a boundary day
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE price_history (item_code VARCHAR(10), start_date DATE, end_date DATE, price INT);
CREATE TABLE orders (id INT PRIMARY KEY, item_code VARCHAR(10), order_date DATE);
INSERT INTO price_history VALUES
  ('A100', '2026-01-01', '2026-07-01', 5000),
  ('A100', '2026-07-01', '9999-12-31', 5500);
INSERT INTO orders VALUES (1, 'A100', '2026-06-30'), (2, 'A100', '2026-07-01');

-- [2] Reproduce · run as lab_a · expect ERROR 1242
SELECT o.id, (SELECT h.price FROM price_history h
  WHERE h.item_code = o.item_code AND o.order_date BETWEEN h.start_date AND h.end_date) AS price
FROM orders o WHERE o.id = 1;
SELECT o.id, (SELECT h.price FROM price_history h
  WHERE h.item_code = o.item_code AND o.order_date BETWEEN h.start_date AND h.end_date) AS price
FROM orders o WHERE o.id = 2;

-- [3] Check the cause · run as lab_a
SELECT a.item_code, a.start_date AS start_1, a.end_date AS end_1, b.start_date AS start_2, b.end_date AS end_2
FROM price_history a JOIN price_history b
  ON a.item_code = b.item_code AND a.start_date < b.start_date AND a.end_date >= b.start_date;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT o.id, o.order_date, (SELECT h.price FROM price_history h
  WHERE h.item_code = o.item_code AND o.order_date >= h.start_date AND o.order_date < h.end_date) AS price
FROM orders o ORDER BY o.id;
```

Actual error output:

```
+----+-------+
| id | price |
+----+-------+
|  1 |  5000 |
+----+-------+
1 row in set (0.00 sec)

ERROR 1242 (21000): Subquery returns more than 1 row
```

After the fix:

```
+----+------------+-------+
| id | order_date | price |
+----+------------+-------+
|  1 | 2026-06-30 |  5000 |
|  2 | 2026-07-01 |  5500 |
+----+------------+-------+
2 rows in set (0.00 sec)
```

## 13. A soft-deleted row is still in the table
<a id="13-soft-deleted-row-still-there"></a>

The user with kim@example.com left and signed up again. The old row stays with deleted_at filled in, and the lookup by email does not exclude it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1242 · A soft-deleted row is still in the table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, email VARCHAR(50), deleted_at DATETIME);
CREATE TABLE tickets (id INT PRIMARY KEY, email VARCHAR(50));
INSERT INTO users VALUES (1, 'kim@example.com', '2026-10-05 10:00:00'), (7, 'kim@example.com', NULL);
INSERT INTO tickets VALUES (1, 'kim@example.com');

-- [2] Reproduce · run as lab_a · expect ERROR 1242
SELECT t.id, (SELECT u.id FROM users u WHERE u.email = t.email) AS user_id FROM tickets t;

-- [3] Check the cause · run as lab_a
SELECT id, email, deleted_at FROM users WHERE email = 'kim@example.com';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT t.id, (SELECT u.id FROM users u WHERE u.email = t.email AND u.deleted_at IS NULL) AS user_id FROM tickets t;
```

Actual error output:

```
ERROR 1242 (21000): Subquery returns more than 1 row
```

After the fix:

```
+----+---------+
| id | user_id |
+----+---------+
|  1 |       7 |
+----+---------+
1 row in set (0.00 sec)
```

## 14. Comparing with > against several rows
<a id="14-greater-than-a-list"></a>

salary > (SELECT salary ... WHERE team = 'SALES') has two salaries on the right side, and MySQL cannot tell whether you mean above both or above either.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1242 · Comparing with > against several rows
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE employees (id INT PRIMARY KEY, name VARCHAR(20), team VARCHAR(10), salary INT);
INSERT INTO employees VALUES (1, 'kim', 'SALES', 3000), (2, 'lee', 'SALES', 4000), (3, 'park', 'DEV', 3500), (4, 'choi', 'DEV', 4500);

-- [2] Reproduce · run as lab_a · expect ERROR 1242
SELECT name, salary FROM employees
WHERE salary > (SELECT salary FROM employees WHERE team = 'SALES');

-- [3] Check the cause · run as lab_a
SELECT COUNT(*), MIN(salary), MAX(salary) FROM employees WHERE team = 'SALES';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT name, salary FROM employees
WHERE salary > ALL (SELECT salary FROM employees WHERE team = 'SALES');
SELECT name, salary FROM employees
WHERE salary > ANY (SELECT salary FROM employees WHERE team = 'SALES') ORDER BY id;
```

Actual error output:

```
ERROR 1242 (21000): Subquery returns more than 1 row
```

After the fix:

```
+------+--------+
| name | salary |
+------+--------+
| choi |   4500 |
+------+--------+
1 row in set (0.00 sec)

+------+--------+
| name | salary |
+------+--------+
| lee  |   4000 |
| park |   3500 |
| choi |   4500 |
+------+--------+
3 rows in set (0.01 sec)
```

## 15. IF (SELECT 1 FROM ...) used as an existence check
<a id="15-if-condition-in-a-procedure"></a>

check_customer(10) prints has orders, check_customer(20) fails. The IF works for customers with one order and breaks at the second.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1242 · IF (SELECT 1 FROM ...) used as an existence check
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT);
INSERT INTO orders VALUES (1, 10), (2, 20), (3, 20);
DELIMITER //
CREATE PROCEDURE check_customer(IN p_customer_id INT)
BEGIN
  IF (SELECT 1 FROM orders WHERE customer_id = p_customer_id) THEN
    SELECT 'has orders' AS result;
  ELSE
    SELECT 'no orders' AS result;
  END IF;
END //
DELIMITER ;

-- [2] Reproduce · run as lab_a · expect ERROR 1242
CALL check_customer(10);
CALL check_customer(20);

-- [3] Check the cause · run as lab_a
SELECT customer_id, COUNT(*) FROM orders GROUP BY customer_id;

-- [4] Fix · run as lab_a
DROP PROCEDURE check_customer;
DELIMITER //
CREATE PROCEDURE check_customer(IN p_customer_id INT)
BEGIN
  IF EXISTS (SELECT 1 FROM orders WHERE customer_id = p_customer_id) THEN
    SELECT 'has orders' AS result;
  ELSE
    SELECT 'no orders' AS result;
  END IF;
END //
DELIMITER ;

-- [5] After the fix · run as lab_a · expect no error
CALL check_customer(20);
CALL check_customer(30);
```

Actual error output:

```
+------------+
| result     |
+------------+
| has orders |
+------------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

ERROR 1242 (21000): Subquery returns more than 1 row
```

After the fix:

```
+------------+
| result     |
+------------+
| has orders |
+------------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+-----------+
| result    |
+-----------+
| no orders |
+-----------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 16. The subquery is inside a stored function
<a id="16-stored-function-hides-the-subquery"></a>

SELECT id, manager_of(dept) FROM projects contains no subquery, and the message does not mention the function. The function's RETURN holds one, and DEV has two managers: park, who left the post, and choi.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1242 · The subquery is inside a stored function
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SET GLOBAL log_bin_trust_function_creators = ON;

-- [2] Setup · run as lab_a
CREATE TABLE managers (dept VARCHAR(10), name VARCHAR(20), end_date DATE);
CREATE TABLE projects (id INT PRIMARY KEY, dept VARCHAR(10));
INSERT INTO managers VALUES ('DEV', 'park', '2026-09-30'), ('DEV', 'choi', NULL), ('SALES', 'kim', NULL);
INSERT INTO projects VALUES (1, 'SALES'), (2, 'DEV');
CREATE FUNCTION manager_of(p_dept VARCHAR(10)) RETURNS VARCHAR(20) READS SQL DATA
  RETURN (SELECT name FROM managers WHERE dept = p_dept);

-- [3] Reproduce · run as lab_a · expect ERROR 1242
SELECT id, manager_of(dept) AS manager FROM projects;

-- [4] Check the cause · run as lab_a
SELECT routine_name, routine_definition FROM information_schema.routines
WHERE routine_schema = DATABASE() AND routine_type = 'FUNCTION';
SELECT dept, COUNT(*), SUM(end_date IS NULL) AS current_cnt FROM managers GROUP BY dept;

-- [5] Fix · run as lab_a
DROP FUNCTION manager_of;
CREATE FUNCTION manager_of(p_dept VARCHAR(10)) RETURNS VARCHAR(20) READS SQL DATA
  RETURN (SELECT name FROM managers WHERE dept = p_dept AND end_date IS NULL);

-- [6] After the fix · run as lab_a · expect no error
SELECT id, manager_of(dept) AS manager FROM projects;
```

Actual error output:

```
ERROR 1242 (21000): Subquery returns more than 1 row
```

After the fix:

```
+----+---------+
| id | manager |
+----+---------+
|  1 | kim     |
|  2 | choi    |
+----+---------+
2 rows in set (0.00 sec)
```

## 17. A trigger runs the subquery on INSERT
<a id="17-trigger-looks-up-a-price"></a>

The INSERT only gives an id, an item and a quantity. The BEFORE INSERT trigger then reads the price from item_prices, where A100 was loaded twice.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1242 · A trigger runs the subquery on INSERT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SET GLOBAL log_bin_trust_function_creators = ON;

-- [2] Setup · run as lab_a
CREATE TABLE item_prices (item_code VARCHAR(10), price INT);
CREATE TABLE order_lines (id INT PRIMARY KEY, item_code VARCHAR(10), qty INT, price INT);
INSERT INTO item_prices VALUES ('A100', 5000), ('A100', 5000), ('B200', 800);
CREATE TRIGGER order_lines_bi BEFORE INSERT ON order_lines FOR EACH ROW
  SET NEW.price = (SELECT price FROM item_prices WHERE item_code = NEW.item_code);

-- [3] Reproduce · run as lab_a · expect ERROR 1242
INSERT INTO order_lines (id, item_code, qty) VALUES (1, 'A100', 3);

-- [4] Check the cause · run as lab_a
SELECT trigger_name, action_timing, event_manipulation, action_statement
FROM information_schema.triggers WHERE event_object_schema = DATABASE() AND event_object_table = 'order_lines';
SELECT item_code, price, COUNT(*) FROM item_prices GROUP BY item_code, price HAVING COUNT(*) > 1;

-- [5] Fix · run as lab_a
CREATE TABLE item_prices_new (item_code VARCHAR(10) PRIMARY KEY, price INT);
INSERT INTO item_prices_new SELECT DISTINCT item_code, price FROM item_prices;
RENAME TABLE item_prices TO item_prices_old, item_prices_new TO item_prices;

-- [6] After the fix · run as lab_a · expect no error
INSERT INTO order_lines (id, item_code, qty) VALUES (1, 'A100', 3);
SELECT * FROM order_lines;
```

Actual error output:

```
ERROR 1242 (21000): Subquery returns more than 1 row
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+-----------+------+-------+
| id | item_code | qty  | price |
+----+-----------+------+-------+
|  1 | A100      |    3 |  5000 |
+----+-----------+------+-------+
1 row in set (0.00 sec)
```

## 18. UNION inside the subquery finds a value in both tables
<a id="18-union-of-two-tables"></a>

The idea was to use the mobile number and otherwise the office number. UNION does not choose; kim has both, so two rows come back.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1242 · UNION inside the subquery finds a value in both tables
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE mobile (customer_id INT PRIMARY KEY, phone VARCHAR(20));
CREATE TABLE office (customer_id INT PRIMARY KEY, phone VARCHAR(20));
INSERT INTO customers VALUES (1, 'kim'), (2, 'lee');
INSERT INTO mobile VALUES (1, '010-1111-2222');
INSERT INTO office VALUES (1, '02-333-4444'), (2, '02-555-6666');

-- [2] Reproduce · run as lab_a · expect ERROR 1242
SELECT c.name,
  (SELECT phone FROM mobile m WHERE m.customer_id = c.id
   UNION
   SELECT phone FROM office o WHERE o.customer_id = c.id) AS phone
FROM customers c;

-- [3] Check the cause · run as lab_a
SELECT m.customer_id, m.phone AS mobile, o.phone AS office
FROM mobile m JOIN office o ON o.customer_id = m.customer_id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT c.name,
  COALESCE((SELECT phone FROM mobile m WHERE m.customer_id = c.id),
           (SELECT phone FROM office o WHERE o.customer_id = c.id)) AS phone
FROM customers c ORDER BY c.id;
```

Actual error output:

```
ERROR 1242 (21000): Subquery returns more than 1 row
```

After the fix:

```
+------+---------------+
| name | phone         |
+------+---------------+
| kim  | 010-1111-2222 |
| lee  | 02-555-6666   |
+------+---------------+
2 rows in set (0.00 sec)
```

## 19. A text code compared with an unquoted number
<a id="19-text-code-compared-to-a-number"></a>

member_no is a VARCHAR with a UNIQUE key, so a duplicate seems impossible. But member_no = 123 compares as numbers, and '0123' and '123' are both 123.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1242 · A text code compared with an unquoted number
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, member_no VARCHAR(10) UNIQUE, name VARCHAR(20));
INSERT INTO members VALUES (1, '0123', 'kim'), (2, '123', 'lee');

-- [2] Reproduce · run as lab_a · expect ERROR 1242
SET @member_name = (SELECT name FROM members WHERE member_no = 123);

-- [3] Check the cause · run as lab_a
SELECT id, member_no, name FROM members WHERE member_no = 123;
SELECT id, member_no, name FROM members WHERE member_no = '123';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET @member_name = (SELECT name FROM members WHERE member_no = '123');
SELECT @member_name;
```

Actual error output:

```
ERROR 1242 (21000): Subquery returns more than 1 row
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+--------------+
| @member_name |
+--------------+
| lee          |
+--------------+
1 row in set (0.00 sec)
```

## 20. The collation ignores upper and lower case
<a id="20-case-insensitive-match"></a>

Coupon codes aB3x and Ab3X are meant to be different. The column uses utf8mb4_0900_ai_ci, where they are equal, so the lookup finds both.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1242 · The collation ignores upper and lower case
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE coupons (id INT PRIMARY KEY, code VARCHAR(10), discount INT);
INSERT INTO coupons VALUES (1, 'aB3x', 10), (2, 'Ab3X', 30);

-- [2] Reproduce · run as lab_a · expect ERROR 1242
SELECT 50000 * (100 - (SELECT discount FROM coupons WHERE code = 'aB3x')) / 100 AS pay;

-- [3] Check the cause · run as lab_a
SELECT id, code, code = 'aB3x' AS same, code COLLATE utf8mb4_0900_as_cs = 'aB3x' AS same_cs FROM coupons;
SELECT column_name, collation_name FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'coupons' AND column_name = 'code';

-- [4] Fix · run as lab_a
ALTER TABLE coupons MODIFY code VARCHAR(10) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_as_cs;

-- [5] After the fix · run as lab_a · expect no error
SELECT 50000 * (100 - (SELECT discount FROM coupons WHERE code = 'aB3x')) / 100 AS pay;
```

Actual error output:

```
ERROR 1242 (21000): Subquery returns more than 1 row
```

After the fix:

```
+------------+
| pay        |
+------------+
| 45000.0000 |
+------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1242](https://errorfixlab.96ssg.com/en/mysql-1242/). Outputs are copied from the verification run, not written by hand.
