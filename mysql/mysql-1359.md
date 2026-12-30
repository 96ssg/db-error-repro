# MySQL ERROR 1359 (HY000): Trigger already exists

A trigger with the same name already exists in this database (schema).

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1359/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1359/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1359/)

## Causes

1. [The deploy script ran CREATE TRIGGER a second time](#1-rerun-deploy-script)
2. [The same trigger name was reused for another table](#2-same-name-on-another-table)
3. [The trigger body was edited and CREATE TRIGGER was run again](#3-edited-body-and-ran-create-again)
4. [One name for both the INSERT and the UPDATE trigger](#4-one-name-for-insert-and-update)
5. [After a table swap, the trigger is still on the old table](#5-table-swap-left-the-trigger-on-the-old-table)
6. [DROP TRIGGER IF EXISTS ran in a different database](#6-drop-if-exists-ran-in-another-database)
7. [The names differ only in upper and lower case](#7-names-differ-only-in-case)
8. [The existing trigger is on a table your account cannot see](#8-existing-trigger-is-hidden-by-privileges)
9. [Two servers ran the same migration at the same time](#9-two-servers-checked-then-created)

## 1. The deploy script ran CREATE TRIGGER a second time
<a id="1-rerun-deploy-script"></a>

trg_orders_bu was already created by an earlier run. Running the same CREATE TRIGGER trg_orders_bu ... again fails with ERROR 1359 (HY000): Trigger already exists.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1359 · The deploy script ran CREATE TRIGGER a second time
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
USE shop;
CREATE TABLE orders (id INT PRIMARY KEY, amount DECIMAL(10,2), updated_at DATETIME);
CREATE TRIGGER trg_orders_bu BEFORE UPDATE ON orders
FOR EACH ROW SET NEW.updated_at = NOW();

-- [2] Reproduce · run as root · expect ERROR 1359
USE shop;
CREATE TRIGGER trg_orders_bu BEFORE UPDATE ON orders
FOR EACH ROW SET NEW.updated_at = NOW();

-- [3] Check the cause · run as root
USE shop;
SELECT trigger_name, event_object_table, action_timing, event_manipulation
FROM information_schema.triggers WHERE trigger_schema = DATABASE();

-- [4] Fix · run as root
USE shop;
DROP TRIGGER IF EXISTS trg_orders_bu;

-- [5] After the fix · run as root · expect no error
USE shop;
CREATE TRIGGER trg_orders_bu BEFORE UPDATE ON orders
FOR EACH ROW SET NEW.updated_at = NOW();
SELECT trigger_name, event_object_table FROM information_schema.triggers WHERE trigger_schema = DATABASE();
```

Actual error output:

```
ERROR 1359 (HY000): Trigger already exists
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+---------------+--------------------+
| TRIGGER_NAME  | EVENT_OBJECT_TABLE |
+---------------+--------------------+
| trg_orders_bu | orders             |
+---------------+--------------------+
1 row in set (0.00 sec)
```

## 2. The same trigger name was reused for another table
<a id="2-same-name-on-another-table"></a>

A generic name trg_set_updated was used for orders. Creating trg_set_updated on customers with a copy-pasted script fails with ERROR 1359, even though the table is different, because the name is taken in this database.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1359 · The same trigger name was reused for another table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
USE shop;
CREATE TABLE orders (id INT PRIMARY KEY, amount DECIMAL(10,2), updated_at DATETIME);
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50), updated_at DATETIME);
CREATE TRIGGER trg_set_updated BEFORE UPDATE ON orders
FOR EACH ROW SET NEW.updated_at = NOW();

-- [2] Reproduce · run as root · expect ERROR 1359
USE shop;
CREATE TRIGGER trg_set_updated BEFORE UPDATE ON customers
FOR EACH ROW SET NEW.updated_at = NOW();

-- [3] Check the cause · run as root
USE shop;
SELECT trigger_name, event_object_table, action_timing, event_manipulation
FROM information_schema.triggers WHERE trigger_schema = DATABASE();

-- [4] Fix · run as root
USE shop;
CREATE TRIGGER trg_customers_bu BEFORE UPDATE ON customers
FOR EACH ROW SET NEW.updated_at = NOW();

-- [5] After the fix · run as root · expect no error
USE shop;
SELECT trigger_name, event_object_table FROM information_schema.triggers WHERE trigger_schema = DATABASE() ORDER BY trigger_name;
```

Actual error output:

```
ERROR 1359 (HY000): Trigger already exists
```

After the fix:

```
+------------------+--------------------+
| TRIGGER_NAME     | EVENT_OBJECT_TABLE |
+------------------+--------------------+
| trg_customers_bu | customers          |
| trg_set_updated  | orders             |
+------------------+--------------------+
2 rows in set (0.00 sec)
```

## 3. The trigger body was edited and CREATE TRIGGER was run again
<a id="3-edited-body-and-ran-create-again"></a>

The fee rule changed from 5% to 10%, and the edited CREATE TRIGGER trg_orders_fee was run over the old one. It failed with ERROR 1359, and the next order of 1000 still got a fee of 50.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1359 · The trigger body was edited and CREATE TRIGGER was run again
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
USE shop;
CREATE TABLE orders (id INT PRIMARY KEY, amount INT, fee INT);
CREATE TRIGGER trg_orders_fee BEFORE INSERT ON orders
FOR EACH ROW SET NEW.fee = NEW.amount * 0.05;

-- [2] Reproduce · run as root · expect ERROR 1359
USE shop;
CREATE TRIGGER trg_orders_fee BEFORE INSERT ON orders
FOR EACH ROW SET NEW.fee = NEW.amount * 0.10;
REPLACE INTO orders (id, amount) VALUES (1, 1000);
SELECT * FROM orders;

-- [3] Check the cause · run as root
SELECT trigger_name, action_statement, created FROM information_schema.triggers
WHERE trigger_schema = 'shop';

-- [4] Fix · run as root
USE shop;
LOCK TABLES orders WRITE;
DROP TRIGGER trg_orders_fee;
CREATE TRIGGER trg_orders_fee BEFORE INSERT ON orders
FOR EACH ROW SET NEW.fee = NEW.amount * 0.10;
UNLOCK TABLES;

-- [5] After the fix · run as root · expect no error
USE shop;
INSERT INTO orders (id, amount) VALUES (2, 1000);
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1359 (HY000): Trigger already exists
Query OK, 1 row affected (0.00 sec)

+----+--------+------+
| id | amount | fee  |
+----+--------+------+
|  1 |   1000 |   50 |
+----+--------+------+
1 row in set (0.00 sec)
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+--------+------+
| id | amount | fee  |
+----+--------+------+
|  1 |   1000 |   50 |
|  2 |   1000 |  100 |
+----+--------+------+
2 rows in set (0.00 sec)
```

## 4. One name for both the INSERT and the UPDATE trigger
<a id="4-one-name-for-insert-and-update"></a>

trg_products_log already logs INSERTs on products. Creating a trigger with the same name for UPDATE failed with ERROR 1359, because one MySQL trigger handles one event.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1359 · One name for both the INSERT and the UPDATE trigger
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
USE shop;
CREATE TABLE products (id INT PRIMARY KEY, price INT);
CREATE TABLE product_log (id INT AUTO_INCREMENT PRIMARY KEY, product_id INT, action VARCHAR(10));
CREATE TRIGGER trg_products_log AFTER INSERT ON products
FOR EACH ROW INSERT INTO product_log (product_id, action) VALUES (NEW.id, 'INSERT');

-- [2] Reproduce · run as root · expect ERROR 1359
USE shop;
CREATE TRIGGER trg_products_log AFTER UPDATE ON products
FOR EACH ROW INSERT INTO product_log (product_id, action) VALUES (NEW.id, 'UPDATE');

-- [3] Check the cause · run as root
SELECT trigger_name, event_object_table, action_timing, event_manipulation
FROM information_schema.triggers WHERE trigger_schema = 'shop';

-- [4] Fix · run as root
USE shop;
CREATE TRIGGER trg_products_log_upd AFTER UPDATE ON products
FOR EACH ROW INSERT INTO product_log (product_id, action) VALUES (NEW.id, 'UPDATE');
CREATE TRIGGER trg_products_log_del AFTER DELETE ON products
FOR EACH ROW INSERT INTO product_log (product_id, action) VALUES (OLD.id, 'DELETE');

-- [5] After the fix · run as root · expect no error
USE shop;
INSERT INTO products VALUES (1, 900);
UPDATE products SET price = 950 WHERE id = 1;
DELETE FROM products WHERE id = 1;
SELECT * FROM product_log;
```

Actual error output:

```
ERROR 1359 (HY000): Trigger already exists
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

Query OK, 1 row affected (0.00 sec)

+----+------------+--------+
| id | product_id | action |
+----+------------+--------+
|  1 |          1 | INSERT |
|  2 |          1 | UPDATE |
|  3 |          1 | DELETE |
+----+------------+--------+
3 rows in set (0.00 sec)
```

## 5. After a table swap, the trigger is still on the old table
<a id="5-table-swap-left-the-trigger-on-the-old-table"></a>

orders_new was made with CREATE TABLE ... LIKE orders, and then the two tables were swapped with RENAME TABLE. LIKE does not copy triggers, and RENAME takes them along. So the new orders had no trigger, but creating trg_orders_bu failed with ERROR 1359.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1359 · After a table swap, the trigger is still on the old table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
USE shop;
CREATE TABLE orders (id INT PRIMARY KEY, amount INT, updated_at DATETIME);
CREATE TRIGGER trg_orders_bu BEFORE UPDATE ON orders
FOR EACH ROW SET NEW.updated_at = NOW();
CREATE TABLE orders_new LIKE orders;
RENAME TABLE orders TO orders_old, orders_new TO orders;

-- [2] Reproduce · run as root · expect ERROR 1359
USE shop;
CREATE TRIGGER trg_orders_bu BEFORE UPDATE ON orders
FOR EACH ROW SET NEW.updated_at = NOW();

-- [3] Check the cause · run as root
SELECT trigger_name, event_object_table FROM information_schema.triggers
WHERE trigger_schema = 'shop';

-- [4] Fix · run as root
USE shop;
DROP TRIGGER trg_orders_bu;

-- [5] After the fix · run as root · expect no error
USE shop;
CREATE TRIGGER trg_orders_bu BEFORE UPDATE ON orders
FOR EACH ROW SET NEW.updated_at = NOW();
INSERT INTO orders (id, amount) VALUES (1, 100);
UPDATE orders SET amount = 200 WHERE id = 1;
SELECT id, amount, updated_at IS NOT NULL AS has_time FROM orders;
```

Actual error output:

```
ERROR 1359 (HY000): Trigger already exists
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+--------+----------+
| id | amount | has_time |
+----+--------+----------+
|  1 |    200 |        1 |
+----+--------+----------+
1 row in set (0.00 sec)
```

## 6. DROP TRIGGER IF EXISTS ran in a different database
<a id="6-drop-if-exists-ran-in-another-database"></a>

The script has DROP TRIGGER IF EXISTS and still fails. The current database was shop_test, so the DROP looked for shop_test.trg_stock_bi and only left a note. Then CREATE TRIGGER shop.trg_stock_bi met the trigger that was still in shop.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1359 · DROP TRIGGER IF EXISTS ran in a different database
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE DATABASE shop_test;
USE shop;
CREATE TABLE stock (id INT PRIMARY KEY, qty INT);
CREATE TRIGGER trg_stock_bi BEFORE INSERT ON stock
FOR EACH ROW SET NEW.qty = IFNULL(NEW.qty, 0);

-- [2] Reproduce · run as root · expect ERROR 1359
USE shop_test;
DROP TRIGGER IF EXISTS trg_stock_bi;
SHOW WARNINGS;
CREATE TRIGGER shop.trg_stock_bi BEFORE INSERT ON shop.stock
FOR EACH ROW SET NEW.qty = IFNULL(NEW.qty, 0);

-- [3] Check the cause · run as root
SELECT trigger_schema, trigger_name FROM information_schema.triggers
WHERE trigger_name = 'trg_stock_bi';

-- [4] Fix: run the corrected statement · run as root · expect no error
USE shop_test;
DROP TRIGGER IF EXISTS shop.trg_stock_bi;
CREATE TRIGGER shop.trg_stock_bi BEFORE INSERT ON shop.stock
FOR EACH ROW SET NEW.qty = IFNULL(NEW.qty, 0);
INSERT INTO shop.stock VALUES (1, NULL);
SELECT * FROM shop.stock;
```

Actual error output:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

+-------+------+------------------------+
| Level | Code | Message                |
+-------+------+------------------------+
| Note  | 1360 | Trigger does not exist |
+-------+------+------------------------+
1 row in set (0.00 sec)

ERROR 1359 (HY000): Trigger already exists
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.01 sec)

Query OK, 1 row affected (0.00 sec)

+----+------+
| id | qty  |
+----+------+
|  1 |    0 |
+----+------+
1 row in set (0.00 sec)
```

## 7. The names differ only in upper and lower case
<a id="7-names-differ-only-in-case"></a>

trg_users_email handles INSERT. TRG_USERS_EMAIL was meant to be a separate trigger for UPDATE, but it failed with ERROR 1359.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1359 · The names differ only in upper and lower case
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
USE shop;
CREATE TABLE users (id INT PRIMARY KEY, email VARCHAR(50));
CREATE TRIGGER trg_users_email BEFORE INSERT ON users
FOR EACH ROW SET NEW.email = LOWER(NEW.email);

-- [2] Reproduce · run as root · expect ERROR 1359
USE shop;
CREATE TRIGGER TRG_USERS_EMAIL BEFORE UPDATE ON users
FOR EACH ROW SET NEW.email = LOWER(NEW.email);

-- [3] Check the cause · run as root
SELECT trigger_name, event_manipulation, @@lower_case_table_names
FROM information_schema.triggers WHERE trigger_schema = 'shop';

-- [4] Fix: run the corrected statement · run as root · expect no error
USE shop;
CREATE TRIGGER trg_users_email_upd BEFORE UPDATE ON users
FOR EACH ROW SET NEW.email = LOWER(NEW.email);
INSERT INTO users VALUES (1, 'KIM@example.com');
UPDATE users SET email = 'LEE@example.com' WHERE id = 1;
SELECT * FROM users;
```

Actual error output:

```
ERROR 1359 (HY000): Trigger already exists
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+-----------------+
| id | email           |
+----+-----------------+
|  1 | lee@example.com |
+----+-----------------+
1 row in set (0.00 sec)
```

## 8. The existing trigger is on a table your account cannot see
<a id="8-existing-trigger-is-hidden-by-privileges"></a>

dev_user has privileges only on coupons. SHOW TRIGGERS returned an empty set, and CREATE TRIGGER trg_check_amount still failed with ERROR 1359.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1359 · The existing trigger is on a table your account cannot see
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
USE shop;
CREATE TABLE salaries (id INT PRIMARY KEY, amount INT);
CREATE TABLE coupons (id INT PRIMARY KEY, amount INT);
CREATE TRIGGER trg_check_amount BEFORE INSERT ON salaries
FOR EACH ROW SET NEW.amount = GREATEST(NEW.amount, 0);
CREATE USER dev_user IDENTIFIED BY 'App#1234';
GRANT ALL ON shop.coupons TO dev_user;
SET GLOBAL log_bin_trust_function_creators = ON;

-- [2] Reproduce · run as dev_user · expect ERROR 1359
-- $ mysql -h 127.0.0.1 -u dev_user -p'App#1234' shop
SHOW TRIGGERS;
CREATE TRIGGER trg_check_amount BEFORE INSERT ON coupons
FOR EACH ROW SET NEW.amount = GREATEST(NEW.amount, 0);

-- [3] Check the cause · run as root
SELECT trigger_name, event_object_table FROM information_schema.triggers
WHERE trigger_schema = 'shop';

-- [4] Fix: run the corrected statement · run as dev_user · expect no error
-- $ mysql -h 127.0.0.1 -u dev_user -p'App#1234' shop
CREATE TRIGGER trg_coupons_check_amount BEFORE INSERT ON coupons
FOR EACH ROW SET NEW.amount = GREATEST(NEW.amount, 0);
INSERT INTO coupons VALUES (1, -50);
SELECT * FROM coupons;
```

Actual error output:

```
Empty set (0.00 sec)

ERROR 1359 (HY000): Trigger already exists
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.01 sec)

+----+--------+
| id | amount |
+----+--------+
|  1 |      0 |
+----+--------+
1 row in set (0.00 sec)
```

## 9. Two servers ran the same migration at the same time
<a id="9-two-servers-checked-then-created"></a>

Session B counted the triggers and got 0. Session A then created trg_carts_bi, and session B, trusting its earlier answer, failed with ERROR 1359.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1359 · Two servers ran the same migration at the same time
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
USE shop;
CREATE TABLE carts (id INT PRIMARY KEY, qty INT);

-- [2] Reproduce · expect ERROR 1359 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as root
USE shop;
DROP TRIGGER IF EXISTS trg_carts_bi;
-- Session B · run as root
USE shop;
SELECT COUNT(*) AS found FROM information_schema.triggers
WHERE trigger_schema = 'shop' AND trigger_name = 'trg_carts_bi';
-- Session A · run as root
CREATE TRIGGER trg_carts_bi BEFORE INSERT ON carts
FOR EACH ROW SET NEW.qty = IFNULL(NEW.qty, 1);
-- Session B · run as root
CREATE TRIGGER trg_carts_bi BEFORE INSERT ON carts
FOR EACH ROW SET NEW.qty = IFNULL(NEW.qty, 1);

-- [3] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · Fix · run as root
USE shop;
CREATE TRIGGER IF NOT EXISTS trg_carts_bi BEFORE INSERT ON carts
FOR EACH ROW SET NEW.qty = IFNULL(NEW.qty, 1);
-- Session B · Fix · run as root
USE shop;
CREATE TRIGGER IF NOT EXISTS trg_carts_bi BEFORE INSERT ON carts
FOR EACH ROW SET NEW.qty = IFNULL(NEW.qty, 1);
SHOW WARNINGS;
```

Actual error output:

```
[A] Query OK, 0 rows affected, 1 warning (0.00 sec)
[B] +-------+
| found |
+-------+
|     0 |
+-------+
1 row in set (0.00 sec)
[A] Query OK, 0 rows affected (0.01 sec)
[B] ERROR 1359 (HY000): Trigger already exists
```

After the fix:

```
[A] Query OK, 0 rows affected, 1 warning (0.00 sec)
[B] Query OK, 0 rows affected, 1 warning (0.01 sec)

+-------+------+--------------------------------------------------------------------+
| Level | Code | Message                                                            |
+-------+------+--------------------------------------------------------------------+
| Note  | 4099 | Trigger 'trg_carts_bi' already exists on the table 'shop'.'carts'. |
+-------+------+--------------------------------------------------------------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1359](https://errorfixlab.96ssg.com/en/mysql-1359/). Outputs are copied from the verification run, not written by hand.
