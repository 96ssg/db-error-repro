# MySQL ERROR 1644 (45000): SIGNAL from a trigger or procedure

A trigger or stored procedure ran SIGNAL SQLSTATE '45000' and nobody handled it.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1644/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1644/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1644/)

## Causes

1. [Validation trigger rejected the row](#1-trigger-signal-validation)
2. [Procedure SIGNAL not handled by the caller](#2-procedure-signal-not-handled)
3. [SIGNAL without MESSAGE_TEXT (Unhandled user-defined exception condition)](#3-signal-without-message-text)

## 1. Validation trigger rejected the row
<a id="1-trigger-signal-validation"></a>

INSERT INTO orders VALUES (1, 0) failed with ERROR 1644 (45000): amount must be greater than 0. The table has a trigger: information_schema.TRIGGERS showed orders_bi, INSERT, BEFORE.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1644 · Validation trigger rejected the row
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
USE shop;
CREATE TABLE orders (id INT PRIMARY KEY, amount DECIMAL(10,2));
DELIMITER //
CREATE TRIGGER orders_bi BEFORE INSERT ON orders FOR EACH ROW
BEGIN
  IF NEW.amount <= 0 THEN
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'amount must be greater than 0';
  END IF;
END//
DELIMITER ;

-- [2] Reproduce · run as root · expect ERROR 1644
USE shop;
INSERT INTO orders VALUES (1, 0);

-- [3] Check · run as root
USE shop;
SELECT TRIGGER_NAME, EVENT_MANIPULATION, ACTION_TIMING FROM information_schema.TRIGGERS WHERE EVENT_OBJECT_SCHEMA = 'shop' AND EVENT_OBJECT_TABLE = 'orders';

-- [4] After the fix · run as root · expect no error
USE shop;
INSERT INTO orders VALUES (1, 15000);
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1644 (45000): amount must be greater than 0
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+----------+
| id | amount   |
+----+----------+
|  1 | 15000.00 |
+----+----------+
1 row in set (0.00 sec)
```

## 2. Procedure SIGNAL not handled by the caller
<a id="2-procedure-signal-not-handled"></a>

take_stock signals not enough stock when qty is too small. CALL take_stock('pen', 5) with 3 in stock failed with ERROR 1644.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1644 · Procedure SIGNAL not handled by the caller
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
USE shop;
CREATE TABLE stock (item VARCHAR(10) PRIMARY KEY, qty INT);
INSERT INTO stock VALUES ('pen', 3);
DELIMITER //
CREATE PROCEDURE take_stock(IN p_item VARCHAR(10), IN p_qty INT)
BEGIN
  IF (SELECT qty FROM stock WHERE item = p_item) < p_qty THEN
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'not enough stock';
  END IF;
  UPDATE stock SET qty = qty - p_qty WHERE item = p_item;
END//
DELIMITER ;

-- [2] Reproduce · run as root · expect ERROR 1644
USE shop;
CALL take_stock('pen', 5);

-- [3] Fix · run as root
USE shop;
DELIMITER //
CREATE PROCEDURE order_item(IN p_item VARCHAR(10), IN p_qty INT, OUT p_result VARCHAR(100))
BEGIN
  DECLARE EXIT HANDLER FOR SQLSTATE '45000'
  BEGIN
    GET DIAGNOSTICS CONDITION 1 p_result = MESSAGE_TEXT;
  END;
  CALL take_stock(p_item, p_qty);
  SET p_result = 'OK';
END//
DELIMITER ;

-- [4] After the fix · run as root · expect no error
USE shop;
CALL order_item('pen', 5, @r);
SELECT @r AS result;
CALL order_item('pen', 2, @r);
SELECT @r AS result, (SELECT qty FROM stock WHERE item = 'pen') AS qty_left;
```

Actual error output:

```
ERROR 1644 (45000): not enough stock
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+------------------+
| result           |
+------------------+
| not enough stock |
+------------------+
1 row in set (0.00 sec)

Query OK, 1 row affected (0.00 sec)

+--------+----------+
| result | qty_left |
+--------+----------+
| OK     |        1 |
+--------+----------+
1 row in set (0.00 sec)
```

## 3. SIGNAL without MESSAGE_TEXT (Unhandled user-defined exception condition)
<a id="3-signal-without-message-text"></a>

A BEFORE DELETE trigger runs SIGNAL SQLSTATE '45000'; for paid orders but sets no text. DELETE FROM orders WHERE id = 1 failed with ERROR 1644 (45000): Unhandled user-defined exception condition, which tells the user nothing.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1644 · SIGNAL without MESSAGE_TEXT (Unhandled user-defined exception condition)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
USE shop;
CREATE TABLE orders (id INT PRIMARY KEY, status VARCHAR(10));
INSERT INTO orders VALUES (1, 'PAID'), (2, 'NEW');
DELIMITER //
CREATE TRIGGER orders_bd BEFORE DELETE ON orders FOR EACH ROW
BEGIN
  IF OLD.status = 'PAID' THEN
    SIGNAL SQLSTATE '45000';
  END IF;
END//
DELIMITER ;

-- [2] Reproduce · run as root · expect ERROR 1644
USE shop;
DELETE FROM orders WHERE id = 1;

-- [3] Fix · run as root
USE shop;
DROP TRIGGER orders_bd;
DELIMITER //
CREATE TRIGGER orders_bd BEFORE DELETE ON orders FOR EACH ROW
BEGIN
  IF OLD.status = 'PAID' THEN
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'paid order cannot be deleted';
  END IF;
END//
DELIMITER ;

-- [4] Check · run as root
USE shop;
SELECT id, status FROM orders;

-- [5] After the fix · run as root · expect no error
USE shop;
UPDATE orders SET status = 'CANCELLED' WHERE id = 1;
SELECT id, status FROM orders;
```

Actual error output:

```
ERROR 1644 (45000): Unhandled user-defined exception condition
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+-----------+
| id | status    |
+----+-----------+
|  1 | CANCELLED |
|  2 | NEW       |
+----+-----------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1644](https://errorfixlab.96ssg.com/en/mysql-1644/). Outputs are copied from the verification run, not written by hand.
