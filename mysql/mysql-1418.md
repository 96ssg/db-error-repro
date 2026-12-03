# MySQL ERROR 1418 (HY000): This function has none of DETERMINISTIC, NO SQL, or READS SQL DATA in its declaration and binary logging is enabled

Binary logging is on and CREATE FUNCTION declares none of DETERMINISTIC, NO SQL or READS SQL DATA.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1418/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1418/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1418/)

## Causes

1. [Calculation function declared with no characteristic](#1-function-without-characteristic)
2. [Function that runs a SELECT, declared with no characteristic](#2-function-reads-table)

## 1. Calculation function declared with no characteristic
<a id="1-function-without-characteristic"></a>

CREATE FUNCTION add_tax(p INT) RETURNS INT RETURN ROUND(p * 1.1) failed with ERROR 1418. SHOW VARIABLES showed log_bin ON and log_bin_trust_function_creators OFF.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1418 · Calculation function declared with no characteristic
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;

-- [2] Reproduce · run as root · expect ERROR 1418
USE shop;
CREATE FUNCTION add_tax(p INT) RETURNS INT
RETURN ROUND(p * 1.1);

-- [3] Check · run as root
SHOW VARIABLES WHERE Variable_name IN ('log_bin', 'log_bin_trust_function_creators');

-- [4] After the fix · run as root · expect no error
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

## 2. Function that runs a SELECT, declared with no characteristic
<a id="2-function-reads-table"></a>

customer_name(p_id) returns (SELECT name FROM customers WHERE id = p_id). Created without a characteristic it failed with ERROR 1418, and information_schema.ROUTINES showed no routine in the database.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1418 · Function that runs a SELECT, declared with no characteristic
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.customers (id INT PRIMARY KEY, name VARCHAR(20));
INSERT INTO shop.customers VALUES (1, 'Kim');

-- [2] Reproduce · run as root · expect ERROR 1418
USE shop;
CREATE FUNCTION customer_name(p_id INT) RETURNS VARCHAR(20)
RETURN (SELECT name FROM customers WHERE id = p_id);

-- [3] Check · run as root
SELECT ROUTINE_NAME FROM information_schema.ROUTINES WHERE ROUTINE_SCHEMA = 'shop';

-- [4] After the fix · run as root · expect no error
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
Query OK, 0 rows affected (0.01 sec)

+------+
| name |
+------+
| Kim  |
+------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1418](https://errorfixlab.96ssg.com/en/mysql-1418/). Outputs are copied from the verification run, not written by hand.
