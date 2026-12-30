# MySQL ERROR 1442 (HY000): Can't update table in stored function/trigger because it is already used by statement

A trigger or function tried to change a table that the statement calling it is already using, even if that statement only reads it.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1442/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1442/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1442/)

## Causes

1. [AFTER UPDATE trigger runs UPDATE on its own table](#1-trigger-updates-same-table)
2. [A trigger clears the flag on the other rows (only one default)](#2-only-one-default-row)
3. [INSERT ... SELECT reads the table that the trigger updates](#3-insert-select-reads-the-counted-table)
4. [UPDATE ... JOIN uses the table that the trigger keeps up to date](#4-update-joins-the-summary-table)
5. [AFTER INSERT trigger inserts another row into the same table](#5-trigger-inserts-into-same-table)
6. [Two triggers update each other's table](#6-two-triggers-update-each-other)
7. [The trigger calls a procedure that updates the table](#7-trigger-calls-a-procedure)
8. [AFTER INSERT trigger deletes rows from its own table](#8-trigger-deletes-same-table)
9. [A stored function updates the table being selected](#9-function-updates-the-selected-table)

## 1. AFTER UPDATE trigger runs UPDATE on its own table
<a id="1-trigger-updates-same-table"></a>

Trigger products_au runs UPDATE lab_a.products SET updated_at = NOW() WHERE id = NEW.id; after each update of products. So UPDATE products SET price = 1200 WHERE id = 1; fails with ERROR 1442 for table 'products'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1442 · AFTER UPDATE trigger runs UPDATE on its own table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE TABLE lab_a.products (id INT PRIMARY KEY, price INT, updated_at DATETIME);
INSERT INTO lab_a.products VALUES (1, 1000, NULL);
CREATE TRIGGER lab_a.products_au AFTER UPDATE ON lab_a.products FOR EACH ROW
  UPDATE lab_a.products SET updated_at = NOW() WHERE id = NEW.id;

-- [2] Reproduce · run as lab_a · expect ERROR 1442
UPDATE products SET price = 1200 WHERE id = 1;

-- [3] Check the cause · run as lab_a
SELECT TRIGGER_NAME, ACTION_TIMING, EVENT_MANIPULATION, EVENT_OBJECT_TABLE
FROM information_schema.TRIGGERS
WHERE EVENT_OBJECT_TABLE IN ('products');
SELECT id, price, updated_at FROM products;

-- [4] Fix · run as root
DROP TRIGGER lab_a.products_au;
CREATE TRIGGER lab_a.products_bu BEFORE UPDATE ON lab_a.products FOR EACH ROW
  SET NEW.updated_at = NOW();

-- [5] After the fix · run as lab_a · expect no error
UPDATE products SET price = 1200 WHERE id = 1;
SELECT id, price, updated_at FROM products;
```

Actual error output:

```
ERROR 1442 (HY000): Can't update table 'products' in stored function/trigger because it is already used by statement which invoked this stored function/trigger.
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+-------+---------------------+
| id | price | updated_at          |
+----+-------+---------------------+
|  1 |  1200 | 2026-12-30 08:39:58 |
+----+-------+---------------------+
1 row in set (0.00 sec)
```

## 2. A trigger clears the flag on the other rows (only one default)
<a id="2-only-one-default-row"></a>

User 7 has three addresses and only one may be the default. addresses_bu tries to keep that rule: whenever a row changes, it runs UPDATE lab_a.addresses SET is_default = 0 on the user's other rows. Setting address 3 as default failed at once.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1442 · A trigger clears the flag on the other rows (only one default)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE TABLE lab_a.addresses (id INT PRIMARY KEY, user_id INT, city VARCHAR(20), is_default TINYINT);
INSERT INTO lab_a.addresses VALUES (1, 7, 'Seoul', 1), (2, 7, 'Busan', 0), (3, 7, 'Daegu', 0);
CREATE TRIGGER lab_a.addresses_bu BEFORE UPDATE ON lab_a.addresses FOR EACH ROW
  UPDATE lab_a.addresses SET is_default = 0 WHERE user_id = NEW.user_id AND id <> NEW.id;

-- [2] Reproduce · run as lab_a · expect ERROR 1442
UPDATE addresses SET is_default = 1 WHERE id = 3;

-- [3] Check the cause · run as lab_a
SELECT TRIGGER_NAME, ACTION_TIMING, EVENT_MANIPULATION, EVENT_OBJECT_TABLE
FROM information_schema.TRIGGERS
WHERE EVENT_OBJECT_TABLE IN ('addresses');
SELECT id, city, is_default FROM addresses;

-- [4] Fix · run as root
DROP TRIGGER lab_a.addresses_bu;

-- [5] After the fix · run as lab_a · expect no error
UPDATE addresses SET is_default = (id = 3) WHERE user_id = 7;
SELECT id, city, is_default FROM addresses;
```

Actual error output:

```
ERROR 1442 (HY000): Can't update table 'addresses' in stored function/trigger because it is already used by statement which invoked this stored function/trigger.
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Rows matched: 3  Changed: 2  Warnings: 0

+----+-------+------------+
| id | city  | is_default |
+----+-------+------------+
|  1 | Seoul |          0 |
|  2 | Busan |          0 |
|  3 | Daegu |          1 |
+----+-------+------------+
3 rows in set (0.00 sec)
```

## 3. INSERT ... SELECT reads the table that the trigger updates
<a id="3-insert-select-reads-the-counted-table"></a>

Trigger comments_ai adds 1 to posts.comment_count for each new comment. A normal insert worked, and Hello was saved that way during setup. Then an admin added one comment to every post with INSERT INTO comments ... SELECT id, 'Closed by admin' FROM posts and got ERROR 1442 for posts.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1442 · INSERT ... SELECT reads the table that the trigger updates
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE TABLE lab_a.posts (id INT PRIMARY KEY, title VARCHAR(20), comment_count INT DEFAULT 0);
CREATE TABLE lab_a.comments (id INT AUTO_INCREMENT PRIMARY KEY, post_id INT, body VARCHAR(50));
INSERT INTO lab_a.posts (id, title) VALUES (1, 'Notice'), (2, 'Event');
CREATE TRIGGER lab_a.comments_ai AFTER INSERT ON lab_a.comments FOR EACH ROW
  UPDATE lab_a.posts SET comment_count = comment_count + 1 WHERE id = NEW.post_id;

-- [2] Setup · run as lab_a
INSERT INTO comments (post_id, body) VALUES (1, 'Hello');

-- [3] Reproduce · run as lab_a · expect ERROR 1442
INSERT INTO comments (post_id, body)
SELECT id, 'Closed by admin' FROM posts;

-- [4] Check the cause · run as lab_a
SELECT TRIGGER_NAME, ACTION_TIMING, EVENT_MANIPULATION, EVENT_OBJECT_TABLE
FROM information_schema.TRIGGERS
WHERE EVENT_OBJECT_TABLE IN ('comments', 'posts');
SELECT id, post_id, body FROM comments;

-- [5] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TEMPORARY TABLE target_posts AS SELECT id FROM posts;
INSERT INTO comments (post_id, body)
SELECT id, 'Closed by admin' FROM target_posts;
SELECT post_id, body FROM comments;
SELECT id, title, comment_count FROM posts;
```

Actual error output:

```
ERROR 1442 (HY000): Can't update table 'posts' in stored function/trigger because it is already used by statement which invoked this stored function/trigger.
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+---------+-----------------+
| post_id | body            |
+---------+-----------------+
|       1 | Hello           |
|       1 | Closed by admin |
|       2 | Closed by admin |
+---------+-----------------+
3 rows in set (0.00 sec)

+----+--------+---------------+
| id | title  | comment_count |
+----+--------+---------------+
|  1 | Notice |             2 |
|  2 | Event  |             1 |
+----+--------+---------------+
2 rows in set (0.00 sec)
```

## 4. UPDATE ... JOIN uses the table that the trigger keeps up to date
<a id="4-update-joins-the-summary-table"></a>

order_items_au keeps orders.total correct when an item changes. The UPDATE sets the price of items in NEW orders, and joins orders only to check the status. That join puts orders in the statement, so the trigger cannot write to it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1442 · UPDATE ... JOIN uses the table that the trigger keeps up to date
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE TABLE lab_a.orders (id INT PRIMARY KEY, status VARCHAR(10), total INT);
CREATE TABLE lab_a.order_items (id INT PRIMARY KEY, order_id INT, qty INT, price INT);
INSERT INTO lab_a.orders VALUES (10, 'NEW', 300), (11, 'PAID', 500);
INSERT INTO lab_a.order_items VALUES (1, 10, 3, 100), (2, 11, 1, 500);
CREATE TRIGGER lab_a.order_items_au AFTER UPDATE ON lab_a.order_items FOR EACH ROW
  UPDATE lab_a.orders SET total = total + NEW.qty * NEW.price - OLD.qty * OLD.price
  WHERE id = NEW.order_id;

-- [2] Reproduce · run as lab_a · expect ERROR 1442
UPDATE order_items i JOIN orders o ON o.id = i.order_id
SET i.price = 90
WHERE o.status = 'NEW';

-- [3] Check the cause · run as lab_a
SELECT TRIGGER_NAME, ACTION_TIMING, EVENT_MANIPULATION, EVENT_OBJECT_TABLE
FROM information_schema.TRIGGERS
WHERE EVENT_OBJECT_TABLE IN ('orders', 'order_items');
SELECT id, order_id, qty, price FROM order_items;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id FROM orders WHERE status = 'NEW';
UPDATE order_items SET price = 90 WHERE order_id IN (10);
SELECT id, status, total FROM orders;
```

Actual error output:

```
ERROR 1442 (HY000): Can't update table 'orders' in stored function/trigger because it is already used by statement which invoked this stored function/trigger.
```

After the fix:

```
+----+
| id |
+----+
| 10 |
+----+
1 row in set (0.00 sec)

Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+--------+-------+
| id | status | total |
+----+--------+-------+
| 10 | NEW    |   270 |
| 11 | PAID   |   500 |
+----+--------+-------+
2 rows in set (0.00 sec)
```

## 5. AFTER INSERT trigger inserts another row into the same table
<a id="5-trigger-inserts-into-same-table"></a>

points_ai gives a 100 point bonus for orders of 1000 points or more by inserting a second row into points. The first INSERT, 500 points, went through because the IF was false. The second, 1000 points, reached the inner INSERT and failed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1442 · AFTER INSERT trigger inserts another row into the same table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE TABLE lab_a.points (id INT AUTO_INCREMENT PRIMARY KEY, user_id INT, amount INT, reason VARCHAR(10));
DELIMITER //
CREATE TRIGGER lab_a.points_ai AFTER INSERT ON lab_a.points FOR EACH ROW
BEGIN
  IF NEW.reason = 'order' AND NEW.amount >= 1000 THEN
    INSERT INTO lab_a.points (user_id, amount, reason) VALUES (NEW.user_id, 100, 'bonus');
  END IF;
END//
DELIMITER ;

-- [2] Reproduce · run as lab_a · expect ERROR 1442
INSERT INTO points (user_id, amount, reason) VALUES (7, 500, 'order');
INSERT INTO points (user_id, amount, reason) VALUES (8, 1000, 'order');

-- [3] Check the cause · run as lab_a
SELECT TRIGGER_NAME, ACTION_TIMING, EVENT_MANIPULATION, EVENT_OBJECT_TABLE
FROM information_schema.TRIGGERS
WHERE EVENT_OBJECT_TABLE IN ('points');
SELECT user_id, amount, reason FROM points WHERE user_id = 8;

-- [4] Fix · run as root
DROP TRIGGER lab_a.points_ai;
DELIMITER //
CREATE PROCEDURE lab_a.add_order_points(p_user INT, p_amount INT)
BEGIN
  START TRANSACTION;
  INSERT INTO lab_a.points (user_id, amount, reason) VALUES (p_user, p_amount, 'order');
  IF p_amount >= 1000 THEN
    INSERT INTO lab_a.points (user_id, amount, reason) VALUES (p_user, 100, 'bonus');
  END IF;
  COMMIT;
END//
DELIMITER ;

-- [5] After the fix · run as lab_a · expect no error
CALL add_order_points(8, 1000);
SELECT user_id, amount, reason FROM points WHERE user_id = 8;
```

Actual error output:

```
Query OK, 1 row affected (0.01 sec)

ERROR 1442 (HY000): Can't update table 'points' in stored function/trigger because it is already used by statement which invoked this stored function/trigger.
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+---------+--------+--------+
| user_id | amount | reason |
+---------+--------+--------+
|       8 |   1000 | order  |
|       8 |    100 | bonus  |
+---------+--------+--------+
2 rows in set (0.00 sec)
```

## 6. Two triggers update each other's table
<a id="6-two-triggers-update-each-other"></a>

Renaming a customer copies the name to orders. Changing an order adjusts customers.total. Each trigger is fine alone, but UPDATE customers SET name = 'Lee' fires the first, which updates orders, which fires the second, which writes to customers again.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1442 · Two triggers update each other's table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE TABLE lab_a.customers (id INT PRIMARY KEY, name VARCHAR(20), total INT);
CREATE TABLE lab_a.orders (id INT PRIMARY KEY, customer_id INT, customer_name VARCHAR(20), amount INT);
INSERT INTO lab_a.customers VALUES (1, 'Kim', 300);
INSERT INTO lab_a.orders VALUES (10, 1, 'Kim', 300);
CREATE TRIGGER lab_a.customers_au AFTER UPDATE ON lab_a.customers FOR EACH ROW
  UPDATE lab_a.orders SET customer_name = NEW.name WHERE customer_id = NEW.id;
CREATE TRIGGER lab_a.orders_au AFTER UPDATE ON lab_a.orders FOR EACH ROW
  UPDATE lab_a.customers SET total = total + NEW.amount - OLD.amount WHERE id = NEW.customer_id;

-- [2] Reproduce · run as lab_a · expect ERROR 1442
UPDATE customers SET name = 'Lee' WHERE id = 1;

-- [3] Check the cause · run as lab_a
SELECT TRIGGER_NAME, ACTION_TIMING, EVENT_MANIPULATION, EVENT_OBJECT_TABLE
FROM information_schema.TRIGGERS
WHERE EVENT_OBJECT_TABLE IN ('customers', 'orders');

-- [4] Fix · run as root
DROP TRIGGER lab_a.customers_au;
DROP TRIGGER lab_a.orders_au;
DELIMITER //
CREATE TRIGGER lab_a.customers_au AFTER UPDATE ON lab_a.customers FOR EACH ROW
BEGIN
  IF NOT (NEW.name <=> OLD.name) THEN
    UPDATE lab_a.orders SET customer_name = NEW.name WHERE customer_id = NEW.id;
  END IF;
END//
CREATE TRIGGER lab_a.orders_au AFTER UPDATE ON lab_a.orders FOR EACH ROW
BEGIN
  IF NOT (NEW.amount <=> OLD.amount) THEN
    UPDATE lab_a.customers SET total = total + NEW.amount - OLD.amount WHERE id = NEW.customer_id;
  END IF;
END//
DELIMITER ;

-- [5] After the fix · run as lab_a · expect no error
UPDATE customers SET name = 'Lee' WHERE id = 1;
UPDATE orders SET amount = 500 WHERE id = 10;
SELECT id, name, total FROM customers;
SELECT id, customer_name, amount FROM orders;
```

Actual error output:

```
ERROR 1442 (HY000): Can't update table 'customers' in stored function/trigger because it is already used by statement which invoked this stored function/trigger.
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+------+-------+
| id | name | total |
+----+------+-------+
|  1 | Lee  |   500 |
+----+------+-------+
1 row in set (0.00 sec)

+----+---------------+--------+
| id | customer_name | amount |
+----+---------------+--------+
| 10 | Lee           |    500 |
+----+---------------+--------+
1 row in set (0.00 sec)
```

## 7. The trigger calls a procedure that updates the table
<a id="7-trigger-calls-a-procedure"></a>

The trigger body has no UPDATE, only CALL lab_a.refresh_total(NEW.id). The procedure does the UPDATE on invoices, and MySQL treats it as part of the same statement. Moving the UPDATE into a procedure is not a way around ERROR 1442.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1442 · The trigger calls a procedure that updates the table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE TABLE lab_a.invoices (id INT PRIMARY KEY, qty INT, price INT, total INT);
CREATE PROCEDURE lab_a.refresh_total(p_id INT)
  UPDATE lab_a.invoices SET total = qty * price WHERE id = p_id;
CREATE TRIGGER lab_a.invoices_ai AFTER INSERT ON lab_a.invoices FOR EACH ROW
  CALL lab_a.refresh_total(NEW.id);

-- [2] Reproduce · run as lab_a · expect ERROR 1442
INSERT INTO invoices (id, qty, price) VALUES (1, 3, 200);

-- [3] Check the cause · run as root
SELECT TRIGGER_NAME, ACTION_STATEMENT
FROM information_schema.TRIGGERS
WHERE EVENT_OBJECT_TABLE = 'invoices';
SELECT ROUTINE_NAME, ROUTINE_DEFINITION
FROM information_schema.ROUTINES
WHERE ROUTINE_NAME = 'refresh_total';

-- [4] Fix · run as root
DROP TRIGGER lab_a.invoices_ai;
ALTER TABLE lab_a.invoices DROP COLUMN total,
  ADD COLUMN total INT GENERATED ALWAYS AS (qty * price) STORED;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO invoices (id, qty, price) VALUES (1, 3, 200);
SELECT id, qty, price, total FROM invoices;
```

Actual error output:

```
ERROR 1442 (HY000): Can't update table 'invoices' in stored function/trigger because it is already used by statement which invoked this stored function/trigger.
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+------+-------+-------+
| id | qty  | price | total |
+----+------+-------+-------+
|  1 |    3 |   200 |   600 |
+----+------+-------+-------+
1 row in set (0.00 sec)
```

## 8. AFTER INSERT trigger deletes rows from its own table
<a id="8-trigger-deletes-same-table"></a>

Trigger cart_ai tries to remove older duplicates: after an insert it runs DELETE FROM lab_a.cart WHERE user_id = NEW.user_id AND item = NEW.item AND id < NEW.id;. Inserting (7, 'pen') fails with ERROR 1442 for table 'cart'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1442 · AFTER INSERT trigger deletes rows from its own table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE TABLE lab_a.cart (id INT AUTO_INCREMENT PRIMARY KEY, user_id INT, item VARCHAR(20));
INSERT INTO lab_a.cart (user_id, item) VALUES (7, 'pen'), (7, 'pen');
CREATE TRIGGER lab_a.cart_ai AFTER INSERT ON lab_a.cart FOR EACH ROW
  DELETE FROM lab_a.cart WHERE user_id = NEW.user_id AND item = NEW.item AND id < NEW.id;

-- [2] Reproduce · run as lab_a · expect ERROR 1442
INSERT INTO cart (user_id, item) VALUES (7, 'pen');

-- [3] Check the cause · run as lab_a
SELECT TRIGGER_NAME, ACTION_TIMING, EVENT_MANIPULATION, EVENT_OBJECT_TABLE
FROM information_schema.TRIGGERS
WHERE EVENT_OBJECT_TABLE IN ('cart');
SELECT id, user_id, item FROM cart;

-- [4] Fix · run as root
DROP TRIGGER lab_a.cart_ai;

-- [5] Fix · run as lab_a
DELETE c1 FROM cart c1 JOIN cart c2
  ON c1.user_id = c2.user_id AND c1.item = c2.item AND c1.id < c2.id;
ALTER TABLE cart ADD UNIQUE KEY cart_user_item_uk (user_id, item);

-- [6] After the fix · run as lab_a · expect no error
INSERT INTO cart (user_id, item) VALUES (7, 'pen') AS new
  ON DUPLICATE KEY UPDATE item = new.item;
SELECT id, user_id, item FROM cart;
```

Actual error output:

```
ERROR 1442 (HY000): Can't update table 'cart' in stored function/trigger because it is already used by statement which invoked this stored function/trigger.
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+----+---------+------+
| id | user_id | item |
+----+---------+------+
|  2 |       7 | pen  |
+----+---------+------+
1 row in set (0.00 sec)
```

## 9. A stored function updates the table being selected
<a id="9-function-updates-the-selected-table"></a>

No trigger here. SELECT title, add_view(id) FROM articles looks like a read, but add_view runs an UPDATE on articles, and the SELECT is already using that table.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1442 · A stored function updates the table being selected
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE TABLE lab_a.articles (id INT PRIMARY KEY, title VARCHAR(20), views INT);
INSERT INTO lab_a.articles VALUES (1, 'Notice', 0), (2, 'Event', 0);
DELIMITER //
CREATE FUNCTION lab_a.add_view(p_id INT) RETURNS INT DETERMINISTIC MODIFIES SQL DATA
BEGIN
  UPDATE lab_a.articles SET views = views + 1 WHERE id = p_id;
  RETURN 1;
END//
DELIMITER ;

-- [2] Reproduce · run as lab_a · expect ERROR 1442
SELECT title, add_view(id) FROM articles WHERE id = 1;

-- [3] Check the cause · run as lab_a
SELECT ROUTINE_NAME, ROUTINE_TYPE, SQL_DATA_ACCESS
FROM information_schema.ROUTINES
WHERE ROUTINE_NAME = 'add_view';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
UPDATE articles SET views = views + 1 WHERE id = 1;
SELECT title, views FROM articles WHERE id = 1;
```

Actual error output:

```
ERROR 1442 (HY000): Can't update table 'articles' in stored function/trigger because it is already used by statement which invoked this stored function/trigger.
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+--------+-------+
| title  | views |
+--------+-------+
| Notice |     1 |
+--------+-------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1442](https://errorfixlab.96ssg.com/en/mysql-1442/). Outputs are copied from the verification run, not written by hand.
