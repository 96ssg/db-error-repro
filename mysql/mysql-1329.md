# MySQL ERROR 1329 (02000): No data - zero rows fetched, selected, or processed

A cursor FETCH found no more rows, and no NOT FOUND handler caught it.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1329/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1329/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1329/)

## Causes

1. [Cursor loop without a NOT FOUND handler](#1-cursor-loop-no-handler)
2. [The handler is for SQLEXCEPTION, not NOT FOUND](#2-handler-for-sqlexception)
3. [A cursor used to look up one row, and the row is missing](#3-single-lookup-finds-no-row)
4. [The loop counts rows with a different query than the cursor](#4-loop-count-from-another-query)
5. [Nested cursors: only the inner block has a handler](#5-handler-only-in-the-inner-block)
6. [The FETCH is in a procedure that your procedure calls](#6-error-comes-from-a-called-procedure)
7. [An INSERT fails because its trigger fetches a missing row](#7-insert-fails-inside-a-trigger)
8. [A stored function in a SELECT fails for one row](#8-function-in-a-select-list)
9. [The rollback handler catches NOT FOUND and raises it again](#9-rollback-handler-resignals)
10. [The cursor was opened before the rows were inserted](#10-cursor-opened-before-the-rows-exist)
11. [Two cursors read side by side, one is shorter](#11-two-cursors-of-different-length)
12. [The handler is for SQLWARNING](#12-handler-for-sqlwarning)

## 1. Cursor loop without a NOT FOUND handler
<a id="1-cursor-loop-no-handler"></a>

sum_orders opens a cursor on orders (3 rows) and loops FETCH cur INTO v_amt; with no exit condition. The fourth FETCH has no row, and CALL sum_orders(); fails with ERROR 1329.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1329 · Cursor loop without a NOT FOUND handler
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT);
INSERT INTO orders VALUES (1, 100), (2, 250), (3, 400);
DELIMITER $$
CREATE PROCEDURE sum_orders()
BEGIN
  DECLARE v_amt INT;
  DECLARE v_total INT DEFAULT 0;
  DECLARE cur CURSOR FOR SELECT amount FROM orders;
  OPEN cur;
  read_loop: LOOP
    FETCH cur INTO v_amt;
    SET v_total = v_total + v_amt;
  END LOOP;
  CLOSE cur;
  SELECT v_total;
END$$
DELIMITER ;

-- [2] Reproduce · run as lab_a · expect ERROR 1329
CALL sum_orders();

-- [3] Fix · run as lab_a
DROP PROCEDURE sum_orders;
DELIMITER $$
CREATE PROCEDURE sum_orders()
BEGIN
  DECLARE v_amt INT;
  DECLARE v_total INT DEFAULT 0;
  DECLARE done INT DEFAULT FALSE;
  DECLARE cur CURSOR FOR SELECT amount FROM orders;
  DECLARE CONTINUE HANDLER FOR NOT FOUND SET done = TRUE;
  OPEN cur;
  read_loop: LOOP
    FETCH cur INTO v_amt;
    IF done THEN
      LEAVE read_loop;
    END IF;
    SET v_total = v_total + v_amt;
  END LOOP;
  CLOSE cur;
  SELECT v_total;
END$$
DELIMITER ;

-- [4] After the fix · run as lab_a · expect no error
CALL sum_orders();
```

Actual error output:

```
ERROR 1329 (02000): No data - zero rows fetched, selected, or processed
```

After the fix:

```
+---------+
| v_total |
+---------+
|     750 |
+---------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 2. The handler is for SQLEXCEPTION, not NOT FOUND
<a id="2-handler-for-sqlexception"></a>

first_vip fetches the first customer with grade 'V', and there is none. It has DECLARE CONTINUE HANDLER FOR SQLEXCEPTION SET p_id = NULL;, yet CALL first_vip(@id); still failed with ERROR 1329. SQLSTATE 02000 is a NOT FOUND condition, not an exception.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1329 · The handler is for SQLEXCEPTION, not NOT FOUND
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, grade CHAR(1));
INSERT INTO customers VALUES (1, 'A'), (2, 'B');
DELIMITER $$
CREATE PROCEDURE first_vip(OUT p_id INT)
BEGIN
  DECLARE cur CURSOR FOR SELECT id FROM customers WHERE grade = 'V' ORDER BY id;
  DECLARE CONTINUE HANDLER FOR SQLEXCEPTION SET p_id = NULL;
  OPEN cur;
  FETCH cur INTO p_id;
  CLOSE cur;
END$$
DELIMITER ;

-- [2] Reproduce · run as lab_a · expect ERROR 1329
CALL first_vip(@id);

-- [3] Fix · run as lab_a
DROP PROCEDURE first_vip;
DELIMITER $$
CREATE PROCEDURE first_vip(OUT p_id INT)
BEGIN
  DECLARE cur CURSOR FOR SELECT id FROM customers WHERE grade = 'V' ORDER BY id;
  DECLARE CONTINUE HANDLER FOR NOT FOUND SET p_id = NULL;
  OPEN cur;
  FETCH cur INTO p_id;
  CLOSE cur;
END$$
DELIMITER ;

-- [4] After the fix · run as lab_a · expect no error
CALL first_vip(@id);
SELECT @id AS vip_id;
```

Actual error output:

```
ERROR 1329 (02000): No data - zero rows fetched, selected, or processed
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+--------+
| vip_id |
+--------+
|   NULL |
+--------+
1 row in set (0.00 sec)
```

## 3. A cursor used to look up one row, and the row is missing
<a id="3-single-lookup-finds-no-row"></a>

member_points worked for kim@example.com (300 points) and failed for park@example.com, who is not in members. There is no loop here; a single FETCH on an empty result is enough.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1329 · A cursor used to look up one row, and the row is missing
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, email VARCHAR(50), points INT);
INSERT INTO members VALUES (1, 'kim@example.com', 300);
DELIMITER $$
CREATE PROCEDURE member_points(p_email VARCHAR(50))
BEGIN
  DECLARE v_points INT;
  DECLARE cur CURSOR FOR SELECT points FROM members WHERE email = p_email;
  OPEN cur;
  FETCH cur INTO v_points;
  CLOSE cur;
  SELECT v_points;
END$$
DELIMITER ;

-- [2] Reproduce · run as lab_a · expect ERROR 1329
CALL member_points('kim@example.com');
CALL member_points('park@example.com');

-- [3] Check the cause · run as lab_a
SELECT COUNT(*) AS matching_rows FROM members WHERE email = 'park@example.com';

-- [4] Fix · run as lab_a
DROP PROCEDURE member_points;
DELIMITER $$
CREATE PROCEDURE member_points(p_email VARCHAR(50))
BEGIN
  DECLARE v_points INT;
  SELECT points INTO v_points FROM members WHERE email = p_email;
  SELECT v_points;
END$$
DELIMITER ;

-- [5] After the fix · run as lab_a · expect no error
CALL member_points('kim@example.com');
CALL member_points('park@example.com');
```

Actual error output:

```
+----------+
| v_points |
+----------+
|      300 |
+----------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

ERROR 1329 (02000): No data - zero rows fetched, selected, or processed
```

After the fix:

```
+----------+
| v_points |
+----------+
|      300 |
+----------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+----------+
| v_points |
+----------+
|     NULL |
+----------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 4. The loop counts rows with a different query than the cursor
<a id="4-loop-count-from-another-query"></a>

paid_total loops COUNT(*) FROM orders times, but the cursor only selects status = 'PAID'. The third FETCH failed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1329 · The loop counts rows with a different query than the cursor
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, status VARCHAR(10), amount INT);
INSERT INTO orders VALUES (1, 'PAID', 100), (2, 'CANCEL', 200), (3, 'PAID', 300);
DELIMITER $$
CREATE PROCEDURE paid_total()
BEGIN
  DECLARE i INT DEFAULT 0;
  DECLARE n INT;
  DECLARE v_amt INT;
  DECLARE v_total INT DEFAULT 0;
  DECLARE cur CURSOR FOR SELECT amount FROM orders WHERE status = 'PAID';
  SELECT COUNT(*) INTO n FROM orders;
  OPEN cur;
  WHILE i < n DO
    FETCH cur INTO v_amt;
    SET v_total = v_total + v_amt;
    SET i = i + 1;
  END WHILE;
  CLOSE cur;
  SELECT v_total;
END$$
DELIMITER ;

-- [2] Reproduce · run as lab_a · expect ERROR 1329
CALL paid_total();

-- [3] Check the cause · run as lab_a
SELECT COUNT(*) AS loop_count, SUM(status = 'PAID') AS cursor_rows FROM orders;

-- [4] Fix · run as lab_a
DROP PROCEDURE paid_total;
DELIMITER $$
CREATE PROCEDURE paid_total()
BEGIN
  DECLARE v_amt INT;
  DECLARE v_total INT DEFAULT 0;
  DECLARE done BOOLEAN DEFAULT FALSE;
  DECLARE cur CURSOR FOR SELECT amount FROM orders WHERE status = 'PAID';
  DECLARE CONTINUE HANDLER FOR NOT FOUND SET done = TRUE;
  OPEN cur;
  FETCH cur INTO v_amt;
  WHILE NOT done DO
    SET v_total = v_total + v_amt;
    FETCH cur INTO v_amt;
  END WHILE;
  CLOSE cur;
  SELECT v_total;
END$$
DELIMITER ;

-- [5] After the fix · run as lab_a · expect no error
CALL paid_total();
```

Actual error output:

```
ERROR 1329 (02000): No data - zero rows fetched, selected, or processed
```

After the fix:

```
+---------+
| v_total |
+---------+
|     400 |
+---------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 5. Nested cursors: only the inner block has a handler
<a id="5-handler-only-in-the-inner-block"></a>

The inner loop over order_items ends properly. The outer FETCH orders_cur is outside that block, so the inner handler does not cover it, and the third order fetch ends in ERROR 1329.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1329 · Nested cursors: only the inner block has a handler
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY);
CREATE TABLE order_items (order_id INT, qty INT);
CREATE TABLE order_log (order_id INT, total_qty INT);
INSERT INTO orders VALUES (1), (2);
INSERT INTO order_items VALUES (1, 5), (1, 3), (2, 4);
DELIMITER $$
CREATE PROCEDURE sum_items()
BEGIN
  DECLARE v_order INT;
  DECLARE orders_cur CURSOR FOR SELECT id FROM orders ORDER BY id;
  OPEN orders_cur;
  order_loop: LOOP
    FETCH orders_cur INTO v_order;
    BEGIN
      DECLARE v_qty INT;
      DECLARE v_total INT DEFAULT 0;
      DECLARE done BOOLEAN DEFAULT FALSE;
      DECLARE items_cur CURSOR FOR SELECT qty FROM order_items WHERE order_id = v_order;
      DECLARE CONTINUE HANDLER FOR NOT FOUND SET done = TRUE;
      OPEN items_cur;
      item_loop: LOOP
        FETCH items_cur INTO v_qty;
        IF done THEN LEAVE item_loop; END IF;
        SET v_total = v_total + v_qty;
      END LOOP;
      CLOSE items_cur;
      INSERT INTO order_log VALUES (v_order, v_total);
    END;
  END LOOP;
  CLOSE orders_cur;
END$$
DELIMITER ;

-- [2] Reproduce · run as lab_a · expect ERROR 1329
CALL sum_items();

-- [3] Check the cause · run as lab_a
SELECT order_id, total_qty, COUNT(*) AS times_logged FROM order_log GROUP BY order_id, total_qty ORDER BY order_id;

-- [4] Fix · run as lab_a
TRUNCATE TABLE order_log;

-- [5] Fix · run as lab_a
DROP PROCEDURE sum_items;
DELIMITER $$
CREATE PROCEDURE sum_items()
BEGIN
  DECLARE v_order INT;
  DECLARE orders_done BOOLEAN DEFAULT FALSE;
  DECLARE orders_cur CURSOR FOR SELECT id FROM orders ORDER BY id;
  DECLARE CONTINUE HANDLER FOR NOT FOUND SET orders_done = TRUE;
  OPEN orders_cur;
  order_loop: LOOP
    FETCH orders_cur INTO v_order;
    IF orders_done THEN LEAVE order_loop; END IF;
    BEGIN
      DECLARE v_qty INT;
      DECLARE v_total INT DEFAULT 0;
      DECLARE done BOOLEAN DEFAULT FALSE;
      DECLARE items_cur CURSOR FOR SELECT qty FROM order_items WHERE order_id = v_order;
      DECLARE CONTINUE HANDLER FOR NOT FOUND SET done = TRUE;
      OPEN items_cur;
      item_loop: LOOP
        FETCH items_cur INTO v_qty;
        IF done THEN LEAVE item_loop; END IF;
        SET v_total = v_total + v_qty;
      END LOOP;
      CLOSE items_cur;
      INSERT INTO order_log VALUES (v_order, v_total);
    END;
  END LOOP;
  CLOSE orders_cur;
END$$
DELIMITER ;

-- [6] After the fix · run as lab_a · expect no error
CALL sum_items();
SELECT * FROM order_log ORDER BY order_id;
```

Actual error output:

```
ERROR 1329 (02000): No data - zero rows fetched, selected, or processed
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+----------+-----------+
| order_id | total_qty |
+----------+-----------+
|        1 |         8 |
|        2 |         4 |
+----------+-----------+
2 rows in set (0.00 sec)
```

## 6. The FETCH is in a procedure that your procedure calls
<a id="6-error-comes-from-a-called-procedure"></a>

to_krw has no cursor, yet CALL to_krw(100, 'EUR') failed with ERROR 1329. It calls get_rate, which fetches from rates, and only USD is stored there. The message does not say which procedure it came from.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1329 · The FETCH is in a procedure that your procedure calls
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE rates (currency CHAR(3) PRIMARY KEY, rate DECIMAL(10,2));
INSERT INTO rates VALUES ('USD', 1380.50);
DELIMITER $$
CREATE PROCEDURE get_rate(p_cur CHAR(3), OUT p_rate DECIMAL(10,2))
BEGIN
  DECLARE cur CURSOR FOR SELECT rate FROM rates WHERE currency = p_cur;
  OPEN cur;
  FETCH cur INTO p_rate;
  CLOSE cur;
END$$
DELIMITER ;
DELIMITER $$
CREATE PROCEDURE to_krw(p_amount INT, p_cur CHAR(3))
BEGIN
  DECLARE v_rate DECIMAL(10,2);
  CALL get_rate(p_cur, v_rate);
  SELECT p_amount * v_rate AS krw;
END$$
DELIMITER ;

-- [2] Reproduce · run as lab_a · expect ERROR 1329
CALL to_krw(100, 'EUR');

-- [3] Check the cause · run as lab_a
SELECT ROUTINE_NAME, ROUTINE_TYPE,
  ROUTINE_DEFINITION LIKE '%FETCH%' AS has_fetch,
  ROUTINE_DEFINITION LIKE '%FOR NOT FOUND%' AS has_not_found_handler
FROM information_schema.ROUTINES
WHERE ROUTINE_SCHEMA = DATABASE()
ORDER BY ROUTINE_NAME;

-- [4] Fix · run as lab_a
DROP PROCEDURE get_rate;
DELIMITER $$
CREATE PROCEDURE get_rate(p_cur CHAR(3), OUT p_rate DECIMAL(10,2))
BEGIN
  DECLARE cur CURSOR FOR SELECT rate FROM rates WHERE currency = p_cur;
  DECLARE EXIT HANDLER FOR NOT FOUND
    SET p_rate = NULL;
  OPEN cur;
  FETCH cur INTO p_rate;
  CLOSE cur;
END$$
DELIMITER ;

-- [5] After the fix · run as lab_a · expect no error
CALL to_krw(100, 'EUR');
CALL to_krw(100, 'USD');
```

Actual error output:

```
ERROR 1329 (02000): No data - zero rows fetched, selected, or processed
```

After the fix:

```
+------+
| krw  |
+------+
| NULL |
+------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+-----------+
| krw       |
+-----------+
| 138050.00 |
+-----------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 7. An INSERT fails because its trigger fetches a missing row
<a id="7-insert-fails-inside-a-trigger"></a>

INSERT INTO sales (id, item) VALUES (1, 'washer') is a plain INSERT, but the trigger sales_price fetches the price of the item, and prices has only bolt. The INSERT was rejected with ERROR 1329.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1329 · An INSERT fails because its trigger fetches a missing row
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE prices (item VARCHAR(10) PRIMARY KEY, price INT);
CREATE TABLE sales (id INT PRIMARY KEY, item VARCHAR(10), price INT);
INSERT INTO prices VALUES ('bolt', 150);

-- [2] Setup · run as root
DELIMITER $$
CREATE TRIGGER lab_a.sales_price BEFORE INSERT ON lab_a.sales FOR EACH ROW
BEGIN
  DECLARE v_price INT;
  DECLARE cur CURSOR FOR SELECT price FROM lab_a.prices WHERE item = NEW.item;
  OPEN cur;
  FETCH cur INTO v_price;
  CLOSE cur;
  SET NEW.price = v_price;
END$$
DELIMITER ;

-- [3] Reproduce · run as lab_a · expect ERROR 1329
INSERT INTO sales (id, item) VALUES (1, 'washer');

-- [4] Check the cause · run as lab_a
SELECT TRIGGER_NAME, EVENT_MANIPULATION, ACTION_TIMING,
  ACTION_STATEMENT LIKE '%FETCH%' AS has_fetch,
  ACTION_STATEMENT LIKE '%FOR NOT FOUND%' AS has_not_found_handler
FROM information_schema.TRIGGERS
WHERE EVENT_OBJECT_SCHEMA = DATABASE() AND EVENT_OBJECT_TABLE = 'sales';

-- [5] Fix · run as root
DROP TRIGGER lab_a.sales_price;
DELIMITER $$
CREATE TRIGGER lab_a.sales_price BEFORE INSERT ON lab_a.sales FOR EACH ROW
BEGIN
  SET NEW.price = (SELECT price FROM lab_a.prices WHERE item = NEW.item);
END$$
DELIMITER ;

-- [6] After the fix · run as lab_a · expect no error
INSERT INTO sales (id, item) VALUES (1, 'washer'), (2, 'bolt');
SELECT * FROM sales;
```

Actual error output:

```
ERROR 1329 (02000): No data - zero rows fetched, selected, or processed
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+--------+-------+
| id | item   | price |
+----+--------+-------+
|  1 | washer |  NULL |
|  2 | bolt   |   150 |
+----+--------+-------+
2 rows in set (0.00 sec)
```

## 8. A stored function in a SELECT fails for one row
<a id="8-function-in-a-select-list"></a>

dept_name(dept_id) fetches from depts. Kim's department 10 exists and Lee's 99 does not, so the whole query failed and Kim's row was not shown either.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1329 · A stored function in a SELECT fails for one row
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE depts (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE emps (id INT PRIMARY KEY, name VARCHAR(20), dept_id INT);
INSERT INTO depts VALUES (10, 'Sales');
INSERT INTO emps VALUES (1, 'Kim', 10), (2, 'Lee', 99);

-- [2] Setup · run as root
DELIMITER $$
CREATE FUNCTION lab_a.dept_name(p_id INT) RETURNS VARCHAR(20) READS SQL DATA
BEGIN
  DECLARE v_name VARCHAR(20);
  DECLARE cur CURSOR FOR SELECT name FROM lab_a.depts WHERE id = p_id;
  OPEN cur;
  FETCH cur INTO v_name;
  CLOSE cur;
  RETURN v_name;
END$$
DELIMITER ;

-- [3] Reproduce · run as lab_a · expect ERROR 1329
SELECT id, name, dept_name(dept_id) AS dept FROM emps;

-- [4] Check the cause · run as lab_a
SELECT e.id, e.name, e.dept_id
FROM emps e LEFT JOIN depts d ON d.id = e.dept_id
WHERE d.id IS NULL;

-- [5] Fix · run as root
DROP FUNCTION lab_a.dept_name;
DELIMITER $$
CREATE FUNCTION lab_a.dept_name(p_id INT) RETURNS VARCHAR(20) READS SQL DATA
BEGIN
  DECLARE v_name VARCHAR(20);
  DECLARE cur CURSOR FOR SELECT name FROM lab_a.depts WHERE id = p_id;
  DECLARE CONTINUE HANDLER FOR NOT FOUND SET v_name = '(no dept)';
  OPEN cur;
  FETCH cur INTO v_name;
  CLOSE cur;
  RETURN v_name;
END$$
DELIMITER ;

-- [6] After the fix · run as lab_a · expect no error
SELECT id, name, dept_name(dept_id) AS dept FROM emps;
```

Actual error output:

```
ERROR 1329 (02000): No data - zero rows fetched, selected, or processed
```

After the fix:

```
+----+------+-----------+
| id | name | dept      |
+----+------+-----------+
|  1 | Kim  | Sales     |
|  2 | Lee  | (no dept) |
+----+------+-----------+
2 rows in set (0.00 sec)
```

## 9. The rollback handler catches NOT FOUND and raises it again
<a id="9-rollback-handler-resignals"></a>

copy_stock has EXIT HANDLER FOR SQLEXCEPTION, NOT FOUND with ROLLBACK; RESIGNAL;. After the last row, NOT FOUND went into this handler: the copied rows were rolled back and ERROR 1329 was raised again.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1329 · The rollback handler catches NOT FOUND and raises it again
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock (item VARCHAR(10) PRIMARY KEY, qty INT);
CREATE TABLE stock_log (item VARCHAR(10), qty INT);
INSERT INTO stock VALUES ('bolt', 10), ('nut', 20);
DELIMITER $$
CREATE PROCEDURE copy_stock()
BEGIN
  DECLARE v_item VARCHAR(10);
  DECLARE v_qty INT;
  DECLARE cur CURSOR FOR SELECT item, qty FROM stock;
  DECLARE EXIT HANDLER FOR SQLEXCEPTION, NOT FOUND
  BEGIN
    ROLLBACK;
    RESIGNAL;
  END;
  START TRANSACTION;
  OPEN cur;
  LOOP
    FETCH cur INTO v_item, v_qty;
    INSERT INTO stock_log VALUES (v_item, v_qty);
  END LOOP;
END$$
DELIMITER ;

-- [2] Reproduce · run as lab_a · expect ERROR 1329
CALL copy_stock();

-- [3] Check the cause · run as lab_a
SELECT (SELECT COUNT(*) FROM stock) AS stock_rows, (SELECT COUNT(*) FROM stock_log) AS log_rows;

-- [4] Fix · run as lab_a
DROP PROCEDURE copy_stock;
DELIMITER $$
CREATE PROCEDURE copy_stock()
BEGIN
  DECLARE v_item VARCHAR(10);
  DECLARE v_qty INT;
  DECLARE done BOOLEAN DEFAULT FALSE;
  DECLARE cur CURSOR FOR SELECT item, qty FROM stock;
  DECLARE CONTINUE HANDLER FOR NOT FOUND SET done = TRUE;
  DECLARE EXIT HANDLER FOR SQLEXCEPTION
  BEGIN
    ROLLBACK;
    RESIGNAL;
  END;
  START TRANSACTION;
  OPEN cur;
  copy_loop: LOOP
    FETCH cur INTO v_item, v_qty;
    IF done THEN LEAVE copy_loop; END IF;
    INSERT INTO stock_log VALUES (v_item, v_qty);
  END LOOP;
  CLOSE cur;
  COMMIT;
END$$
DELIMITER ;

-- [5] After the fix · run as lab_a · expect no error
CALL copy_stock();
SELECT * FROM stock_log;
```

Actual error output:

```
ERROR 1329 (02000): No data - zero rows fetched, selected, or processed
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+------+------+
| item | qty  |
+------+------+
| bolt |   10 |
| nut  |   20 |
+------+------+
2 rows in set (0.00 sec)
```

## 10. The cursor was opened before the rows were inserted
<a id="10-cursor-opened-before-the-rows-exist"></a>

top_order empties work_top, opens the cursor, and only then inserts the row to read. The FETCH found nothing.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1329 · The cursor was opened before the rows were inserted
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT);
CREATE TABLE work_top (order_id INT, amount INT);
INSERT INTO orders VALUES (1, 100), (2, 900), (3, 400);
DELIMITER $$
CREATE PROCEDURE top_order()
BEGIN
  DECLARE v_id INT;
  DECLARE cur CURSOR FOR SELECT order_id FROM work_top;
  DELETE FROM work_top;
  OPEN cur;
  INSERT INTO work_top SELECT id, amount FROM orders ORDER BY amount DESC LIMIT 1;
  FETCH cur INTO v_id;
  CLOSE cur;
  SELECT v_id;
END$$
DELIMITER ;

-- [2] Reproduce · run as lab_a · expect ERROR 1329
CALL top_order();

-- [3] Check the cause · run as lab_a
SELECT * FROM work_top;

-- [4] Fix · run as lab_a
DROP PROCEDURE top_order;
DELIMITER $$
CREATE PROCEDURE top_order()
BEGIN
  DECLARE v_id INT;
  DECLARE cur CURSOR FOR SELECT order_id FROM work_top;
  DELETE FROM work_top;
  INSERT INTO work_top SELECT id, amount FROM orders ORDER BY amount DESC LIMIT 1;
  OPEN cur;
  FETCH cur INTO v_id;
  CLOSE cur;
  SELECT v_id;
END$$
DELIMITER ;

-- [5] After the fix · run as lab_a · expect no error
CALL top_order();
```

Actual error output:

```
ERROR 1329 (02000): No data - zero rows fetched, selected, or processed
```

After the fix:

```
+------+
| v_id |
+------+
|    2 |
+------+
1 row in set (0.01 sec)

Query OK, 0 rows affected (0.01 sec)
```

## 11. Two cursors read side by side, one is shorter
<a id="11-two-cursors-of-different-length"></a>

compare_qty fetches from plan_cur and actual_cur in the same pass, three times. The plan has October to December, the actuals stop at November, so FETCH actual_cur failed on the third pass.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1329 · Two cursors read side by side, one is shorter
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE plan_qty (month INT PRIMARY KEY, qty INT);
CREATE TABLE actual_qty (month INT PRIMARY KEY, qty INT);
INSERT INTO plan_qty VALUES (10, 50), (11, 60), (12, 70);
INSERT INTO actual_qty VALUES (10, 48), (11, 65);
DELIMITER $$
CREATE PROCEDURE compare_qty()
BEGIN
  DECLARE i INT DEFAULT 1;
  DECLARE v_plan INT;
  DECLARE v_actual INT;
  DECLARE v_diff INT DEFAULT 0;
  DECLARE plan_cur CURSOR FOR SELECT qty FROM plan_qty ORDER BY month;
  DECLARE actual_cur CURSOR FOR SELECT qty FROM actual_qty ORDER BY month;
  OPEN plan_cur;
  OPEN actual_cur;
  WHILE i <= 3 DO
    FETCH plan_cur INTO v_plan;
    FETCH actual_cur INTO v_actual;
    SET v_diff = v_diff + v_actual - v_plan;
    SET i = i + 1;
  END WHILE;
  SELECT v_diff;
END$$
DELIMITER ;

-- [2] Reproduce · run as lab_a · expect ERROR 1329
CALL compare_qty();

-- [3] Check the cause · run as lab_a
SELECT p.month, p.qty AS plan_qty, a.qty AS actual_qty
FROM plan_qty p LEFT JOIN actual_qty a ON a.month = p.month
ORDER BY p.month;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT SUM(a.qty - p.qty) AS diff
FROM plan_qty p JOIN actual_qty a ON a.month = p.month;
```

Actual error output:

```
ERROR 1329 (02000): No data - zero rows fetched, selected, or processed
```

After the fix:

```
+------+
| diff |
+------+
|    3 |
+------+
1 row in set (0.00 sec)
```

## 12. The handler is for SQLWARNING
<a id="12-handler-for-sqlwarning"></a>

next_coupon looks for an unused coupon, and the only one is used. CONTINUE HANDLER FOR SQLWARNING did not run and the CALL failed. SQLWARNING covers SQLSTATE values starting with 01; this one is 02000.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1329 · The handler is for SQLWARNING
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE coupons (code VARCHAR(10) PRIMARY KEY, used BOOLEAN);
INSERT INTO coupons VALUES ('WELCOME', TRUE);
DELIMITER $$
CREATE PROCEDURE next_coupon()
BEGIN
  DECLARE v_code VARCHAR(10);
  DECLARE cur CURSOR FOR SELECT code FROM coupons WHERE used = FALSE LIMIT 1;
  DECLARE CONTINUE HANDLER FOR SQLWARNING SET v_code = 'NONE';
  OPEN cur;
  FETCH cur INTO v_code;
  CLOSE cur;
  SELECT v_code;
END$$
DELIMITER ;

-- [2] Reproduce · run as lab_a · expect ERROR 1329
CALL next_coupon();

-- [3] Check the cause · run as lab_a
SELECT ROUTINE_NAME, ROUTINE_TYPE,
  ROUTINE_DEFINITION LIKE '%FETCH%' AS has_fetch,
  ROUTINE_DEFINITION LIKE '%FOR NOT FOUND%' AS has_not_found_handler
FROM information_schema.ROUTINES
WHERE ROUTINE_SCHEMA = DATABASE()
ORDER BY ROUTINE_NAME;

-- [4] Fix · run as lab_a
DROP PROCEDURE next_coupon;
DELIMITER $$
CREATE PROCEDURE next_coupon()
BEGIN
  DECLARE v_code VARCHAR(10);
  DECLARE cur CURSOR FOR SELECT code FROM coupons WHERE used = FALSE LIMIT 1;
  DECLARE CONTINUE HANDLER FOR NOT FOUND SET v_code = 'NONE';
  OPEN cur;
  FETCH cur INTO v_code;
  CLOSE cur;
  SELECT v_code;
END$$
DELIMITER ;

-- [5] After the fix · run as lab_a · expect no error
CALL next_coupon();
```

Actual error output:

```
ERROR 1329 (02000): No data - zero rows fetched, selected, or processed
```

After the fix:

```
+--------+
| v_code |
+--------+
| NONE   |
+--------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

---
Source: [ErrorFixLab — 1329](https://errorfixlab.96ssg.com/en/mysql-1329/). Outputs are copied from the verification run, not written by hand.
