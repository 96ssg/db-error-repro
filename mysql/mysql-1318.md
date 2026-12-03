# MySQL ERROR 1318 (42000): Incorrect number of arguments for PROCEDURE; expected 2, got 1

The number of arguments in the call does not match the parameters of the procedure or function.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1318/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1318/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1318/)

## Causes

1. [An IN argument is missing in CALL](#1-missing-in-argument)
2. [The OUT argument is left out](#2-missing-out-argument)
3. [Too many arguments to a stored function](#3-function-extra-argument)

## 1. An IN argument is missing in CALL
<a id="1-missing-in-argument"></a>

add_order takes p_customer_id and p_amount. CALL add_order(7); failed with expected 2, got 1.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1318 · An IN argument is missing in CALL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT AUTO_INCREMENT PRIMARY KEY, customer_id INT, amount INT);
CREATE PROCEDURE add_order(IN p_customer_id INT, IN p_amount INT)
INSERT INTO orders (customer_id, amount) VALUES (p_customer_id, p_amount);

-- [2] Reproduce · run as lab_a · expect ERROR 1318
CALL add_order(7);

-- [3] Check · run as lab_a
SELECT ORDINAL_POSITION AS pos, PARAMETER_MODE AS mode, PARAMETER_NAME AS name, DATA_TYPE AS type
FROM information_schema.PARAMETERS
WHERE SPECIFIC_SCHEMA = DATABASE() AND SPECIFIC_NAME = 'add_order'
ORDER BY ORDINAL_POSITION;

-- [4] After the fix · run as lab_a · expect no error
CALL add_order(7, 15000);
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1318 (42000): Incorrect number of arguments for PROCEDURE lab_a.add_order; expected 2, got 1
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+-------------+--------+
| id | customer_id | amount |
+----+-------------+--------+
|  1 |           7 |  15000 |
+----+-------------+--------+
1 row in set (0.00 sec)
```

## 2. The OUT argument is left out
<a id="2-missing-out-argument"></a>

OUT parameters count too. get_customer_name(IN p_id, OUT p_name) was called as CALL get_customer_name(1); and failed with expected 2, got 1.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1318 · The OUT argument is left out
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(30));
INSERT INTO customers VALUES (1, 'Kim');
CREATE PROCEDURE get_customer_name(IN p_id INT, OUT p_name VARCHAR(30))
SELECT name INTO p_name FROM customers WHERE id = p_id;

-- [2] Reproduce · run as lab_a · expect ERROR 1318
CALL get_customer_name(1);

-- [3] Check · run as lab_a
SELECT ORDINAL_POSITION AS pos, PARAMETER_MODE AS mode, PARAMETER_NAME AS name
FROM information_schema.PARAMETERS
WHERE SPECIFIC_SCHEMA = DATABASE() AND SPECIFIC_NAME = 'get_customer_name'
ORDER BY ORDINAL_POSITION;

-- [4] After the fix · run as lab_a · expect no error
CALL get_customer_name(1, @name);
SELECT @name AS name;
```

Actual error output:

```
ERROR 1318 (42000): Incorrect number of arguments for PROCEDURE lab_a.get_customer_name; expected 2, got 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+------+
| name |
+------+
| Kim  |
+------+
1 row in set (0.00 sec)
```

## 3. Too many arguments to a stored function
<a id="3-function-extra-argument"></a>

The same error appears for stored functions, with FUNCTION in the message. add_tax(p_price) takes one argument, but SELECT add_tax(1000, 0.08) passed two: expected 1, got 2.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1318 · Too many arguments to a stored function
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE FUNCTION lab_a.add_tax(p_price INT) RETURNS INT DETERMINISTIC
RETURN ROUND(p_price * 1.1);

-- [2] Reproduce · run as lab_a · expect ERROR 1318
SELECT add_tax(1000, 0.08) AS price;

-- [3] Check · run as lab_a
SELECT ROUTINE_NAME, DTD_IDENTIFIER AS returns_type
FROM information_schema.ROUTINES
WHERE ROUTINE_SCHEMA = DATABASE() AND ROUTINE_NAME = 'add_tax';
SELECT ORDINAL_POSITION AS pos, PARAMETER_NAME AS name, DATA_TYPE AS type
FROM information_schema.PARAMETERS
WHERE SPECIFIC_SCHEMA = DATABASE() AND SPECIFIC_NAME = 'add_tax' AND ORDINAL_POSITION > 0;

-- [4] After the fix · run as lab_a · expect no error
SELECT add_tax(1000) AS price;
```

Actual error output:

```
ERROR 1318 (42000): Incorrect number of arguments for FUNCTION lab_a.add_tax; expected 1, got 2
```

After the fix:

```
+-------+
| price |
+-------+
|  1100 |
+-------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1318](https://errorfixlab.96ssg.com/en/mysql-1318/). Outputs are copied from the verification run, not written by hand.
