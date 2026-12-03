# MySQL ERROR 1329 (02000): No data - zero rows fetched, selected, or processed

A cursor FETCH found no more rows, and no NOT FOUND handler caught it.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1329/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1329/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1329/)

## Causes

1. [Cursor loop without a NOT FOUND handler](#1-cursor-loop-no-handler)
2. [The handler is for SQLEXCEPTION, not NOT FOUND](#2-handler-for-sqlexception)

## 1. Cursor loop without a NOT FOUND handler
<a id="1-cursor-loop-no-handler"></a>

sum_orders opens a cursor on orders (3 rows) and loops FETCH cur INTO v_amt; with no exit condition. The fourth FETCH has no row, and CALL sum_orders(); fails with ERROR 1329.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1329 · Cursor loop without a NOT FOUND handler
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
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
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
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

---
Source: [ErrorFixLab — 1329](https://errorfixlab.96ssg.com/en/mysql-1329/). Outputs are copied from the verification run, not written by hand.
