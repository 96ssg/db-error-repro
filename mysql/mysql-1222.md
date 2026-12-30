# MySQL ERROR 1222 (21000): The used SELECT statements have a different number of columns

The SELECTs joined by UNION, EXCEPT or a recursive CTE return different numbers of columns, or SELECT ... INTO has the wrong number of variables.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1222/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1222/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1222/)

## Causes

1. [One table has a column the other does not](#1-union-different-column-count)
2. [SELECT * UNION ALL after ALTER TABLE on one table](#2-select-star-after-alter)
3. [A total row with fewer columns than the list above it](#3-total-row-under-a-list)
4. [A missing comma turned a column into an alias](#4-missing-comma-became-an-alias)
5. [Emulating FULL OUTER JOIN with LEFT JOIN UNION RIGHT JOIN](#5-full-outer-join-from-two-joins)
6. [SELECT ... INTO with fewer variables than columns](#6-select-into-with-fewer-variables)
7. [A stored procedure with SELECT * INTO broke after ALTER TABLE](#7-procedure-select-star-into-after-alter)
8. [WITH RECURSIVE: the recursive part has an extra column](#8-recursive-cte-with-an-extra-column)
9. [Comparing a table with its backup using EXCEPT](#9-except-to-compare-a-backup)
10. [Both tables have the same columns, but one is INVISIBLE](#10-invisible-column-is-not-in-select-star)
11. [One of several monthly tables is missing a column](#11-one-of-many-branches-is-short)
12. [A generated UNION picked up a table it should not have](#12-generated-union-picked-up-another-table)
13. [INSERT ... SELECT with UNION ALL: one line has a value missing](#13-insert-select-union-with-constants)

## 1. One table has a column the other does not
<a id="1-union-different-column-count"></a>

customers has an email column and suppliers does not, so the first SELECT returns 3 columns and the second 2.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1222 · One table has a column the other does not
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20), email VARCHAR(40));
CREATE TABLE suppliers (id INT PRIMARY KEY, name VARCHAR(20));
INSERT INTO customers VALUES (1, 'Kim', 'kim@example.com');
INSERT INTO suppliers VALUES (7, 'Acme');

-- [2] Reproduce · run as lab_a · expect ERROR 1222
SELECT id, name, email FROM customers
UNION
SELECT id, name FROM suppliers;

-- [3] Check the cause · run as lab_a
SELECT table_name, COUNT(*) AS columns FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name IN ('customers', 'suppliers')
GROUP BY table_name ORDER BY table_name;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, name, email FROM customers
UNION
SELECT id, name, NULL FROM suppliers;
```

Actual error output:

```
ERROR 1222 (21000): The used SELECT statements have a different number of columns
```

After the fix:

```
+----+------+-----------------+
| id | name | email           |
+----+------+-----------------+
|  1 | Kim  | kim@example.com |
|  7 | Acme | NULL            |
+----+------+-----------------+
2 rows in set (0.00 sec)
```

## 2. SELECT * UNION ALL after ALTER TABLE on one table
<a id="2-select-star-after-alter"></a>

orders and orders_2023 started out identical. ALTER TABLE orders ADD COLUMN status changed only one of them, and the UNION ALL with SELECT * stopped working.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1222 · SELECT * UNION ALL after ALTER TABLE on one table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT);
CREATE TABLE orders_2023 (id INT PRIMARY KEY, amount INT);
INSERT INTO orders VALUES (2, 300);
INSERT INTO orders_2023 VALUES (1, 100);
ALTER TABLE orders ADD COLUMN status VARCHAR(10) DEFAULT 'NEW';

-- [2] Reproduce · run as lab_a · expect ERROR 1222
SELECT * FROM orders_2023
UNION ALL
SELECT * FROM orders;

-- [3] Check the cause · run as lab_a
SHOW COLUMNS FROM orders;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, amount FROM orders_2023
UNION ALL
SELECT id, amount FROM orders
ORDER BY id;
```

Actual error output:

```
ERROR 1222 (21000): The used SELECT statements have a different number of columns
```

After the fix:

```
+----+--------+
| id | amount |
+----+--------+
|  1 |    100 |
|  2 |    300 |
+----+--------+
2 rows in set (0.00 sec)
```

## 3. A total row with fewer columns than the list above it
<a id="3-total-row-under-a-list"></a>

The list returns region, product, amount. The total row returns only 'TOTAL' and SUM(amount), so the second SELECT is one column short.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1222 · A total row with fewer columns than the list above it
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE sales (region VARCHAR(10), product VARCHAR(10), amount INT);
INSERT INTO sales VALUES ('Seoul', 'Mouse', 100), ('Busan', 'Mouse', 60);

-- [2] Reproduce · run as lab_a · expect ERROR 1222
SELECT region, product, amount FROM sales
UNION ALL
SELECT 'TOTAL', SUM(amount) FROM sales;

-- [3] Check the cause · run as lab_a
SELECT table_name, GROUP_CONCAT(column_name ORDER BY ordinal_position) AS cols, COUNT(*) AS cnt
  FROM information_schema.columns WHERE table_schema = DATABASE() AND table_name IN ('sales')
 GROUP BY table_name ORDER BY table_name;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT region, product, amount FROM sales
UNION ALL
SELECT 'TOTAL', '', SUM(amount) FROM sales;
```

Actual error output:

```
ERROR 1222 (21000): The used SELECT statements have a different number of columns
```

After the fix:

```
+--------+---------+--------+
| region | product | amount |
+--------+---------+--------+
| Seoul  | Mouse   |    100 |
| Busan  | Mouse   |     60 |
| TOTAL  |         |    160 |
+--------+---------+--------+
3 rows in set (0.00 sec)
```

## 4. A missing comma turned a column into an alias
<a id="4-missing-comma-became-an-alias"></a>

SELECT id, name phone FROM partners is valid SQL: without the comma, phone is read as an alias for name. MySQL reports the column count, not a syntax error, which makes the typo hard to spot.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1222 · A missing comma turned a column into an alias
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE staff (id INT, name VARCHAR(20), phone VARCHAR(20));
CREATE TABLE partners (id INT, name VARCHAR(20), phone VARCHAR(20));
INSERT INTO staff VALUES (1, 'Kim', '010-1111');
INSERT INTO partners VALUES (9, 'Lee', '010-9999');

-- [2] Reproduce · run as lab_a · expect ERROR 1222
SELECT id, name, phone FROM staff
UNION ALL
SELECT id, name phone FROM partners;

-- [3] Check the cause · run as lab_a
SELECT id, name phone FROM partners;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, name, phone FROM staff
UNION ALL
SELECT id, name, phone FROM partners;
```

Actual error output:

```
ERROR 1222 (21000): The used SELECT statements have a different number of columns
```

After the fix:

```
+------+------+----------+
| id   | name | phone    |
+------+------+----------+
|    1 | Kim  | 010-1111 |
|    9 | Lee  | 010-9999 |
+------+------+----------+
2 rows in set (0.00 sec)
```

## 5. Emulating FULL OUTER JOIN with LEFT JOIN UNION RIGHT JOIN
<a id="5-full-outer-join-from-two-joins"></a>

The LEFT JOIN half selects b.*, s.used (3 columns) and the RIGHT JOIN half selects b.*, s.* (5 columns).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1222 · Emulating FULL OUTER JOIN with LEFT JOIN UNION RIGHT JOIN
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE budget (dept VARCHAR(10), plan INT);
CREATE TABLE spent (dept VARCHAR(10), used INT, memo VARCHAR(20));
INSERT INTO budget VALUES ('HR', 100), ('IT', 300);
INSERT INTO spent VALUES ('IT', 250, 'servers'), ('PR', 40, 'ads');

-- [2] Reproduce · run as lab_a · expect ERROR 1222
SELECT b.*, s.used FROM budget b LEFT JOIN spent s ON s.dept = b.dept
UNION
SELECT b.*, s.* FROM budget b RIGHT JOIN spent s ON s.dept = b.dept;

-- [3] Check the cause · run as lab_a
SELECT table_name, GROUP_CONCAT(column_name ORDER BY ordinal_position) AS cols, COUNT(*) AS cnt
  FROM information_schema.columns WHERE table_schema = DATABASE() AND table_name IN ('budget', 'spent')
 GROUP BY table_name ORDER BY table_name;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT b.dept, b.plan, s.used FROM budget b LEFT JOIN spent s ON s.dept = b.dept
UNION
SELECT s.dept, b.plan, s.used FROM budget b RIGHT JOIN spent s ON s.dept = b.dept;
```

Actual error output:

```
ERROR 1222 (21000): The used SELECT statements have a different number of columns
```

After the fix:

```
+------+------+------+
| dept | plan | used |
+------+------+------+
| HR   |  100 | NULL |
| IT   |  300 |  250 |
| PR   | NULL |   40 |
+------+------+------+
3 rows in set (0.00 sec)
```

## 6. SELECT ... INTO with fewer variables than columns
<a id="6-select-into-with-fewer-variables"></a>

There is no UNION here. SELECT id, name, grade INTO @id, @name reads 3 columns into 2 variables, and MySQL uses the same error for that.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1222 · SELECT ... INTO with fewer variables than columns
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, name VARCHAR(20), grade VARCHAR(10));
INSERT INTO members VALUES (1, 'Kim', 'GOLD');

-- [2] Reproduce · run as lab_a · expect ERROR 1222
SELECT id, name, grade INTO @id, @name FROM members WHERE id = 1;

-- [3] Check the cause · run as lab_a
SELECT table_name, GROUP_CONCAT(column_name ORDER BY ordinal_position) AS cols, COUNT(*) AS cnt
  FROM information_schema.columns WHERE table_schema = DATABASE() AND table_name IN ('members')
 GROUP BY table_name ORDER BY table_name;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, name, grade INTO @id, @name, @grade FROM members WHERE id = 1;
SELECT @id, @name, @grade;
```

Actual error output:

```
ERROR 1222 (21000): The used SELECT statements have a different number of columns
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+------+-------+--------+
| @id  | @name | @grade |
+------+-------+--------+
|    1 | Kim   | GOLD   |
+------+-------+--------+
1 row in set (0.00 sec)
```

## 7. A stored procedure with SELECT * INTO broke after ALTER TABLE
<a id="7-procedure-select-star-into-after-alter"></a>

show_balance was called once without a problem. Then accounts got a currency column, and the next CALL failed even though nobody touched the procedure: SELECT * INTO v_id, v_balance now reads 3 columns.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1222 · A stored procedure with SELECT * INTO broke after ALTER TABLE
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE accounts (id INT PRIMARY KEY, balance INT);
INSERT INTO accounts VALUES (1, 500);
DELIMITER //
CREATE PROCEDURE show_balance(IN p_id INT)
BEGIN
  DECLARE v_id INT;
  DECLARE v_balance INT;
  SELECT * INTO v_id, v_balance FROM accounts WHERE id = p_id;
  SELECT v_id, v_balance;
END //
DELIMITER ;
CALL show_balance(1);
ALTER TABLE accounts ADD COLUMN currency CHAR(3) DEFAULT 'KRW';

-- [2] Reproduce · run as lab_a · expect ERROR 1222
CALL show_balance(1);

-- [3] Check the cause · run as lab_a
SHOW COLUMNS FROM accounts;
SELECT routine_name, LOCATE('SELECT *', routine_definition) > 0 AS uses_select_star
  FROM information_schema.routines WHERE routine_schema = DATABASE();

-- [4] Fix · run as lab_a
DROP PROCEDURE show_balance;
DELIMITER //
CREATE PROCEDURE show_balance(IN p_id INT)
BEGIN
  DECLARE v_id INT;
  DECLARE v_balance INT;
  SELECT id, balance INTO v_id, v_balance FROM accounts WHERE id = p_id;
  SELECT v_id, v_balance;
END //
DELIMITER ;

-- [5] After the fix · run as lab_a · expect no error
CALL show_balance(1);
```

Actual error output:

```
ERROR 1222 (21000): The used SELECT statements have a different number of columns
```

After the fix:

```
+------+-----------+
| v_id | v_balance |
+------+-----------+
|    1 |       500 |
+------+-----------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 8. WITH RECURSIVE: the recursive part has an extra column
<a id="8-recursive-cte-with-an-extra-column"></a>

The first SELECT of tree returns id, name. The recursive one returns m.id, m.parent_id, m.name. The two halves of a recursive CTE are a UNION ALL, so they follow the same rule.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1222 · WITH RECURSIVE: the recursive part has an extra column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE menus (id INT PRIMARY KEY, parent_id INT, name VARCHAR(20));
INSERT INTO menus VALUES (1, NULL, 'Home'), (2, 1, 'Orders'), (3, 2, 'Returns');

-- [2] Reproduce · run as lab_a · expect ERROR 1222
WITH RECURSIVE tree AS (
  SELECT id, name FROM menus WHERE parent_id IS NULL
  UNION ALL
  SELECT m.id, m.parent_id, m.name FROM menus m JOIN tree t ON m.parent_id = t.id
)
SELECT * FROM tree;

-- [3] Check the cause · run as lab_a
SELECT id, name FROM menus WHERE parent_id IS NULL;
SELECT m.id, m.parent_id, m.name FROM menus m WHERE m.parent_id = 1;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
WITH RECURSIVE tree AS (
  SELECT id, parent_id, name FROM menus WHERE parent_id IS NULL
  UNION ALL
  SELECT m.id, m.parent_id, m.name FROM menus m JOIN tree t ON m.parent_id = t.id
)
SELECT * FROM tree;
```

Actual error output:

```
ERROR 1222 (21000): The used SELECT statements have a different number of columns
```

After the fix:

```
+------+-----------+---------+
| id   | parent_id | name    |
+------+-----------+---------+
|    1 |      NULL | Home    |
|    2 |         1 | Orders  |
|    3 |         2 | Returns |
+------+-----------+---------+
3 rows in set (0.00 sec)
```

## 9. Comparing a table with its backup using EXCEPT
<a id="9-except-to-compare-a-backup"></a>

items_backup was made with an extra copied_at column, so SELECT * ... EXCEPT SELECT * ... compares 2 columns with 3. EXCEPT has the same column rule as UNION.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1222 · Comparing a table with its backup using EXCEPT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE items (id INT PRIMARY KEY, price INT);
INSERT INTO items VALUES (1, 10), (2, 20);
CREATE TABLE items_backup AS SELECT *, NOW() AS copied_at FROM items;
UPDATE items SET price = 25 WHERE id = 2;

-- [2] Reproduce · run as lab_a · expect ERROR 1222
SELECT * FROM items
EXCEPT
SELECT * FROM items_backup;

-- [3] Check the cause · run as lab_a
SELECT table_name, GROUP_CONCAT(column_name ORDER BY ordinal_position) AS cols, COUNT(*) AS cnt
  FROM information_schema.columns WHERE table_schema = DATABASE() AND table_name IN ('items', 'items_backup')
 GROUP BY table_name ORDER BY table_name;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, price FROM items
EXCEPT
SELECT id, price FROM items_backup;
```

Actual error output:

```
ERROR 1222 (21000): The used SELECT statements have a different number of columns
```

After the fix:

```
+----+-------+
| id | price |
+----+-------+
|  2 |    25 |
+----+-------+
1 row in set (0.00 sec)
```

## 10. Both tables have the same columns, but one is INVISIBLE
<a id="10-invisible-column-is-not-in-select-star"></a>

logins and logins_2025 both have id, user_name and ip. In logins, ip is INVISIBLE, and SELECT * leaves invisible columns out, so it returns 2 columns instead of 3.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1222 · Both tables have the same columns, but one is INVISIBLE
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE logins (id INT, user_name VARCHAR(20), ip VARCHAR(15) INVISIBLE);
CREATE TABLE logins_2025 (id INT, user_name VARCHAR(20), ip VARCHAR(15));
INSERT INTO logins (id, user_name, ip) VALUES (2, 'lee', '10.0.0.2');
INSERT INTO logins_2025 VALUES (1, 'kim', '10.0.0.1');

-- [2] Reproduce · run as lab_a · expect ERROR 1222
SELECT * FROM logins_2025
UNION ALL
SELECT * FROM logins;

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, extra FROM information_schema.columns
 WHERE table_schema = DATABASE() AND table_name LIKE 'logins%' ORDER BY table_name, ordinal_position;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, user_name, ip FROM logins_2025
UNION ALL
SELECT id, user_name, ip FROM logins;
```

Actual error output:

```
ERROR 1222 (21000): The used SELECT statements have a different number of columns
```

After the fix:

```
+------+-----------+----------+
| id   | user_name | ip       |
+------+-----------+----------+
|    1 | kim       | 10.0.0.1 |
|    2 | lee       | 10.0.0.2 |
+------+-----------+----------+
2 rows in set (0.00 sec)
```

## 11. One of several monthly tables is missing a column
<a id="11-one-of-many-branches-is-short"></a>

CREATE VIEW pay_all joins three monthly tables, and the message does not say which SELECT is wrong. Here it is the third: pay_03 was created without bonus.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1222 · One of several monthly tables is missing a column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE pay_01 (emp INT, base INT, bonus INT);
CREATE TABLE pay_02 (emp INT, base INT, bonus INT);
CREATE TABLE pay_03 (emp INT, base INT);
INSERT INTO pay_01 VALUES (1, 300, 10);
INSERT INTO pay_02 VALUES (1, 300, 20);
INSERT INTO pay_03 VALUES (1, 310);

-- [2] Reproduce · run as lab_a · expect ERROR 1222
CREATE VIEW pay_all AS
SELECT '01' AS mon, p.* FROM pay_01 p
UNION ALL
SELECT '02', p.* FROM pay_02 p
UNION ALL
SELECT '03', p.* FROM pay_03 p;

-- [3] Check the cause · run as lab_a
SELECT table_name, GROUP_CONCAT(column_name ORDER BY ordinal_position) AS cols, COUNT(*) AS cnt
  FROM information_schema.columns WHERE table_schema = DATABASE() AND table_name IN ('pay_01', 'pay_02', 'pay_03')
 GROUP BY table_name ORDER BY table_name;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE VIEW pay_all AS
SELECT '01' AS mon, emp, base, bonus FROM pay_01
UNION ALL
SELECT '02', emp, base, bonus FROM pay_02
UNION ALL
SELECT '03', emp, base, 0 FROM pay_03;
SELECT * FROM pay_all;
```

Actual error output:

```
ERROR 1222 (21000): The used SELECT statements have a different number of columns
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+-----+------+------+-------+
| mon | emp  | base | bonus |
+-----+------+------+-------+
| 01  |    1 |  300 |    10 |
| 02  |    1 |  300 |    20 |
| 03  |    1 |  310 |     0 |
+-----+------+------+-------+
3 rows in set (0.00 sec)
```

## 12. A generated UNION picked up a table it should not have
<a id="12-generated-union-picked-up-another-table"></a>

The query text is built from information_schema.tables with LIKE 'log%'. That also matches log_settings, which is not a log table and has 3 columns. PREPARE then fails with 1222.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1222 · A generated UNION picked up a table it should not have
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE log_2024 (id INT, msg VARCHAR(20));
CREATE TABLE log_2025 (id INT, msg VARCHAR(20));
CREATE TABLE log_settings (name VARCHAR(20), value VARCHAR(20), updated_at DATETIME);
INSERT INTO log_2024 VALUES (1, 'old');
INSERT INTO log_2025 VALUES (2, 'new');

-- [2] Reproduce · run as lab_a · expect ERROR 1222
SELECT GROUP_CONCAT('SELECT * FROM ', table_name ORDER BY table_name SEPARATOR ' UNION ALL ') INTO @q
  FROM information_schema.tables WHERE table_schema = DATABASE() AND table_name LIKE 'log%';
PREPARE s FROM @q;

-- [3] Check the cause · run as lab_a
SELECT table_name, COUNT(*) AS cnt FROM information_schema.columns
 WHERE table_schema = DATABASE() AND table_name LIKE 'log%' GROUP BY table_name ORDER BY table_name;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT GROUP_CONCAT('SELECT * FROM ', table_name ORDER BY table_name SEPARATOR ' UNION ALL ') INTO @q
  FROM information_schema.tables WHERE table_schema = DATABASE() AND table_name REGEXP '^log_[0-9]{4}$';
SELECT @q;
PREPARE s FROM @q;
EXECUTE s;
```

Actual error output:

```
Query OK, 1 row affected (0.00 sec)

ERROR 1222 (21000): The used SELECT statements have a different number of columns
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+---------------------------------------------------------+
| @q                                                      |
+---------------------------------------------------------+
| SELECT * FROM log_2024 UNION ALL SELECT * FROM log_2025 |
+---------------------------------------------------------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
Statement prepared

+------+------+
| id   | msg  |
+------+------+
|    1 | old  |
|    2 | new  |
+------+------+
2 rows in set (0.00 sec)
```

## 13. INSERT ... SELECT with UNION ALL: one line has a value missing
<a id="13-insert-select-union-with-constants"></a>

A code table is loaded with one SELECT per row. The third line, SELECT 'PAY', 'P', has no label.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1222 · INSERT ... SELECT with UNION ALL: one line has a value missing
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE codes (grp VARCHAR(10), code VARCHAR(5), label VARCHAR(20));

-- [2] Reproduce · run as lab_a · expect ERROR 1222
INSERT INTO codes (grp, code, label)
SELECT 'PAY', 'C', 'Card'
UNION ALL SELECT 'PAY', 'T', 'Transfer'
UNION ALL SELECT 'PAY', 'P';

-- [3] Check the cause · run as lab_a
SELECT COUNT(*) AS loaded FROM codes;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO codes (grp, code, label)
SELECT 'PAY', 'C', 'Card'
UNION ALL SELECT 'PAY', 'T', 'Transfer'
UNION ALL SELECT 'PAY', 'P', 'Points';
SELECT * FROM codes;
```

Actual error output:

```
ERROR 1222 (21000): The used SELECT statements have a different number of columns
```

After the fix:

```
Query OK, 3 rows affected (0.00 sec)
Records: 3  Duplicates: 0  Warnings: 0

+------+------+----------+
| grp  | code | label    |
+------+------+----------+
| PAY  | C    | Card     |
| PAY  | T    | Transfer |
| PAY  | P    | Points   |
+------+------+----------+
3 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1222](https://errorfixlab.96ssg.com/en/mysql-1222/). Outputs are copied from the verification run, not written by hand.
