# MySQL ERROR 1418 (HY000): This function has none of DETERMINISTIC, NO SQL, or READS SQL DATA in its declaration and binary logging is enabled

Binary logging is on and CREATE FUNCTION declares none of DETERMINISTIC, NO SQL or READS SQL DATA.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1418/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1418/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1418/)

## Causes

1. [A calculation-only function created with no characteristic](#1-function-without-characteristic)
2. [A function that SELECTs from a table, created with no characteristic](#2-function-reads-table)
3. [Writing CONTAINS SQL and expecting it to count](#3-contains-sql-written-explicitly)
4. [A function that is honestly NOT DETERMINISTIC (UUID)](#4-not-deterministic-uuid-function)
5. [The same query worked as a procedure but fails as a function](#5-procedure-body-moved-into-a-function)
6. [A function that INSERTs into a table (MODIFIES SQL DATA)](#6-function-writes-a-log-table)
7. [An application account without SUPER creates a function](#7-app-account-without-super)

## 1. A calculation-only function created with no characteristic
<a id="1-function-without-characteristic"></a>

CREATE FUNCTION add_tax(p INT) RETURNS INT RETURN ROUND(p * 1.1) failed with ERROR 1418. The function only works on its argument, so it always returns the same value for the same input.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1418 · A calculation-only function created with no characteristic
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;

-- [2] Reproduce · run as root · expect ERROR 1418
USE shop;
CREATE FUNCTION add_tax(p INT) RETURNS INT
RETURN ROUND(p * 1.1);

-- [3] Check the cause · run as root
SHOW VARIABLES WHERE Variable_name IN ('log_bin', 'log_bin_trust_function_creators');

-- [4] Fix: run the corrected statement · run as root · expect no error
USE shop;
CREATE FUNCTION add_tax(p INT) RETURNS INT DETERMINISTIC
RETURN ROUND(p * 1.1);
SELECT add_tax(1000) AS price;
```

Actual error output:

```
ERROR 1418 (HY000): This function has none of DETERMINISTIC, NO SQL, or READS SQL DATA in its declaration and binary logging is enabled (you *might* want to use the less safe log_bin_trust_function_creators variable)
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+-------+
| price |
+-------+
|  1100 |
+-------+
1 row in set (0.00 sec)
```

## 2. A function that SELECTs from a table, created with no characteristic
<a id="2-function-reads-table"></a>

customer_name(p_id) returns (SELECT name FROM customers WHERE id = p_id). Created without a characteristic, it failed with ERROR 1418.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1418 · A function that SELECTs from a table, created with no characteristic
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.customers (id INT PRIMARY KEY, name VARCHAR(20));
INSERT INTO shop.customers VALUES (1, 'Kim');

-- [2] Reproduce · run as root · expect ERROR 1418
USE shop;
CREATE FUNCTION customer_name(p_id INT) RETURNS VARCHAR(20)
RETURN (SELECT name FROM customers WHERE id = p_id);

-- [3] Check the cause · run as root
SELECT ROUTINE_NAME FROM information_schema.ROUTINES WHERE ROUTINE_SCHEMA = 'shop';

-- [4] Fix: run the corrected statement · run as root · expect no error
USE shop;
CREATE FUNCTION customer_name(p_id INT) RETURNS VARCHAR(20) READS SQL DATA
RETURN (SELECT name FROM customers WHERE id = p_id);
SELECT customer_name(1) AS name;
```

Actual error output:

```
ERROR 1418 (HY000): This function has none of DETERMINISTIC, NO SQL, or READS SQL DATA in its declaration and binary logging is enabled (you *might* want to use the less safe log_bin_trust_function_creators variable)
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+------+
| name |
+------+
| Kim  |
+------+
1 row in set (0.00 sec)
```

## 3. Writing CONTAINS SQL and expecting it to count
<a id="3-contains-sql-written-explicitly"></a>

add_fee was declared RETURNS INT CONTAINS SQL. CONTAINS SQL is not one of the three accepted words, so it failed the same way as no characteristic at all.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1418 · Writing CONTAINS SQL and expecting it to count
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE FUNCTION shop.add_vat(p INT) RETURNS INT DETERMINISTIC
RETURN ROUND(p * 1.1);

-- [2] Reproduce · run as root · expect ERROR 1418
USE shop;
CREATE FUNCTION add_fee(p INT) RETURNS INT CONTAINS SQL
RETURN p + 500;

-- [3] Check the cause · run as root
SELECT ROUTINE_NAME, IS_DETERMINISTIC, SQL_DATA_ACCESS
FROM information_schema.ROUTINES WHERE ROUTINE_SCHEMA = 'shop';

-- [4] Fix: run the corrected statement · run as root · expect no error
USE shop;
CREATE FUNCTION add_fee(p INT) RETURNS INT DETERMINISTIC CONTAINS SQL
RETURN p + 500;
SELECT add_fee(1000) AS total;
```

Actual error output:

```
ERROR 1418 (HY000): This function has none of DETERMINISTIC, NO SQL, or READS SQL DATA in its declaration and binary logging is enabled (you *might* want to use the less safe log_bin_trust_function_creators variable)
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+-------+
| total |
+-------+
|  1500 |
+-------+
1 row in set (0.00 sec)
```

## 4. A function that is honestly NOT DETERMINISTIC (UUID)
<a id="4-not-deterministic-uuid-function"></a>

new_order_key() returns UUID() and was declared NOT DETERMINISTIC, which is true. But NOT DETERMINISTIC alone is not accepted, so CREATE FUNCTION failed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1418 · A function that is honestly NOT DETERMINISTIC (UUID)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;

-- [2] Reproduce · run as root · expect ERROR 1418
USE shop;
CREATE FUNCTION new_order_key() RETURNS CHAR(36) NOT DETERMINISTIC
RETURN UUID();

-- [3] Check the cause · run as root
SELECT UUID() = UUID() AS same_value;

-- [4] Fix: run the corrected statement · run as root · expect no error
USE shop;
CREATE FUNCTION new_order_key() RETURNS CHAR(36) NOT DETERMINISTIC NO SQL
RETURN UUID();
SELECT LENGTH(new_order_key()) AS key_length, new_order_key() = new_order_key() AS same_value;
```

Actual error output:

```
ERROR 1418 (HY000): This function has none of DETERMINISTIC, NO SQL, or READS SQL DATA in its declaration and binary logging is enabled (you *might* want to use the less safe log_bin_trust_function_creators variable)
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+------------+------------+
| key_length | same_value |
+------------+------------+
|         36 |          0 |
+------------+------------+
1 row in set (0.00 sec)
```

## 5. The same query worked as a procedure but fails as a function
<a id="5-procedure-body-moved-into-a-function"></a>

get_stock was a procedure with no characteristic. The same SELECT qty FROM stock rewritten as CREATE FUNCTION stock_qty failed with ERROR 1418.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1418 · The same query worked as a procedure but fails as a function
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.stock (item VARCHAR(10) PRIMARY KEY, qty INT);
INSERT INTO shop.stock VALUES ('A100', 7);
CREATE PROCEDURE shop.get_stock(IN p_item VARCHAR(10), OUT p_qty INT)
SELECT qty INTO p_qty FROM shop.stock WHERE item = p_item;

-- [2] Reproduce · run as root · expect ERROR 1418
USE shop;
CREATE FUNCTION stock_qty(p_item VARCHAR(10)) RETURNS INT
RETURN (SELECT qty FROM stock WHERE item = p_item);

-- [3] Check the cause · run as root
SELECT ROUTINE_NAME, ROUTINE_TYPE, IS_DETERMINISTIC, SQL_DATA_ACCESS
FROM information_schema.ROUTINES WHERE ROUTINE_SCHEMA = 'shop';

-- [4] Fix: run the corrected statement · run as root · expect no error
USE shop;
CREATE FUNCTION stock_qty(p_item VARCHAR(10)) RETURNS INT READS SQL DATA
RETURN (SELECT qty FROM stock WHERE item = p_item);
SELECT stock_qty('A100') AS qty;
```

Actual error output:

```
ERROR 1418 (HY000): This function has none of DETERMINISTIC, NO SQL, or READS SQL DATA in its declaration and binary logging is enabled (you *might* want to use the less safe log_bin_trust_function_creators variable)
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+------+
| qty  |
+------+
|    7 |
+------+
1 row in set (0.00 sec)
```

## 6. A function that INSERTs into a table (MODIFIES SQL DATA)
<a id="6-function-writes-a-log-table"></a>

log_lookup inserts into call_log and returns the new id, so it was declared MODIFIES SQL DATA. That is the honest characteristic, but it is not one of the three accepted, so it failed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1418 · A function that INSERTs into a table (MODIFIES SQL DATA)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.call_log (id INT AUTO_INCREMENT PRIMARY KEY, item VARCHAR(10));

-- [2] Reproduce · run as root · expect ERROR 1418
USE shop;
DELIMITER //
CREATE FUNCTION log_lookup(p_item VARCHAR(10)) RETURNS INT MODIFIES SQL DATA
BEGIN
  INSERT INTO call_log (item) VALUES (p_item);
  RETURN LAST_INSERT_ID();
END//
DELIMITER ;

-- [3] Check the cause · run as root
SHOW VARIABLES WHERE Variable_name IN ('log_bin', 'binlog_format', 'log_bin_trust_function_creators');

-- [4] Fix · run as root
SET GLOBAL log_bin_trust_function_creators = ON;

-- [5] After the fix · run as root · expect no error
USE shop;
DELIMITER //
CREATE FUNCTION log_lookup(p_item VARCHAR(10)) RETURNS INT MODIFIES SQL DATA
BEGIN
  INSERT INTO call_log (item) VALUES (p_item);
  RETURN LAST_INSERT_ID();
END//
DELIMITER ;
SELECT log_lookup('A100') AS log_id;
SELECT * FROM call_log;
```

Actual error output:

```
ERROR 1418 (HY000): This function has none of DETERMINISTIC, NO SQL, or READS SQL DATA in its declaration and binary logging is enabled (you *might* want to use the less safe log_bin_trust_function_creators variable)
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+--------+
| log_id |
+--------+
|      1 |
+--------+
1 row in set (0.00 sec)

+----+------+
| id | item |
+----+------+
|  1 | A100 |
+----+------+
1 row in set (0.00 sec)
```

## 7. An application account without SUPER creates a function
<a id="7-app-account-without-super"></a>

lab_a only has ALL PRIVILEGES ON lab_a.*. Its CREATE FUNCTION add_tax with no characteristic failed with ERROR 1418. In a separate run on the same server, adding DETERMINISTIC as lab_a moved on to ERROR 1419 (You do not have the SUPER privilege and binary logging is enabled).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1418 · An application account without SUPER creates a function
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SELECT 1 AS ready;

-- [2] Reproduce · run as lab_a · expect ERROR 1418
CREATE FUNCTION add_tax(p INT) RETURNS INT
RETURN ROUND(p * 1.1);

-- [3] Check the cause · run as lab_a
SHOW GRANTS;
SELECT @@log_bin AS log_bin, @@log_bin_trust_function_creators AS trust_creators;

-- [4] Fix · run as root
SET GLOBAL log_bin_trust_function_creators = ON;

-- [5] After the fix · run as lab_a · expect no error
CREATE FUNCTION add_tax(p INT) RETURNS INT DETERMINISTIC
RETURN ROUND(p * 1.1);
SELECT add_tax(1000) AS price;
```

Actual error output:

```
ERROR 1418 (HY000): This function has none of DETERMINISTIC, NO SQL, or READS SQL DATA in its declaration and binary logging is enabled (you *might* want to use the less safe log_bin_trust_function_creators variable)
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+-------+
| price |
+-------+
|  1100 |
+-------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1418](https://errorfixlab.96ssg.com/en/mysql-1418/). Outputs are copied from the verification run, not written by hand.
