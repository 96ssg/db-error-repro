# MySQL ERROR 1442 (HY000): Can't update table in stored function/trigger because it is already used by statement

A trigger tried to change the same table that the statement firing it is already changing.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1442/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1442/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1442/)

## Causes

1. [AFTER UPDATE trigger runs UPDATE on its own table](#1-trigger-updates-same-table)
2. [AFTER INSERT trigger deletes rows from its own table](#2-trigger-deletes-same-table)

## 1. AFTER UPDATE trigger runs UPDATE on its own table
<a id="1-trigger-updates-same-table"></a>

Trigger products_au runs UPDATE lab_a.products SET updated_at = NOW() WHERE id = NEW.id; after each update of products. So UPDATE products SET price = 1200 WHERE id = 1; fails with ERROR 1442 for table 'products'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1442 · AFTER UPDATE trigger runs UPDATE on its own table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE TABLE lab_a.products (id INT PRIMARY KEY, price INT, updated_at DATETIME);
INSERT INTO lab_a.products VALUES (1, 1000, NULL);
CREATE TRIGGER lab_a.products_au AFTER UPDATE ON lab_a.products FOR EACH ROW
  UPDATE lab_a.products SET updated_at = NOW() WHERE id = NEW.id;

-- [2] Reproduce · run as lab_a · expect ERROR 1442
UPDATE products SET price = 1200 WHERE id = 1;

-- [3] Fix · run as root
DROP TRIGGER lab_a.products_au;
CREATE TRIGGER lab_a.products_bu BEFORE UPDATE ON lab_a.products FOR EACH ROW
  SET NEW.updated_at = NOW();

-- [4] After the fix · run as lab_a · expect no error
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
|  1 |  1200 | 2026-11-29 22:00:14 |
+----+-------+---------------------+
1 row in set (0.00 sec)
```

## 2. AFTER INSERT trigger deletes rows from its own table
<a id="2-trigger-deletes-same-table"></a>

Trigger cart_ai tries to remove older duplicates: after an insert it runs DELETE FROM lab_a.cart WHERE user_id = NEW.user_id AND item = NEW.item AND id < NEW.id;. Inserting (7, 'pen') fails with ERROR 1442 for table 'cart'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1442 · AFTER INSERT trigger deletes rows from its own table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE TABLE lab_a.cart (id INT AUTO_INCREMENT PRIMARY KEY, user_id INT, item VARCHAR(20));
INSERT INTO lab_a.cart (user_id, item) VALUES (7, 'pen'), (7, 'pen');
CREATE TRIGGER lab_a.cart_ai AFTER INSERT ON lab_a.cart FOR EACH ROW
  DELETE FROM lab_a.cart WHERE user_id = NEW.user_id AND item = NEW.item AND id < NEW.id;

-- [2] Reproduce · run as lab_a · expect ERROR 1442
INSERT INTO cart (user_id, item) VALUES (7, 'pen');

-- [3] Fix · run as root
DROP TRIGGER lab_a.cart_ai;

-- [4] Fix · run as lab_a
DELETE c1 FROM cart c1 JOIN cart c2
  ON c1.user_id = c2.user_id AND c1.item = c2.item AND c1.id < c2.id;
ALTER TABLE cart ADD UNIQUE KEY cart_user_item_uk (user_id, item);

-- [5] After the fix · run as lab_a · expect no error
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
Query OK, 0 rows affected (0.01 sec)

+----+---------+------+
| id | user_id | item |
+----+---------+------+
|  2 |       7 | pen  |
+----+---------+------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1442](https://errorfixlab.96ssg.com/en/mysql-1442/). Outputs are copied from the verification run, not written by hand.
