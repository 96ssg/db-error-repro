# MySQL ERROR 1419 (HY000): You do not have the SUPER privilege and binary logging is enabled

Binary logging is on, and an account without SUPER tried to create a stored function or trigger.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1419/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1419/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1419/)

## Causes

1. [A normal account creates a stored function](#1-function-without-super)
2. [A normal account creates a trigger](#2-trigger-without-super)

## 1. A normal account creates a stored function
<a id="1-function-without-super"></a>

lab_a runs CREATE FUNCTION add_tax(p INT) RETURNS INT DETERMINISTIC RETURN ROUND(p * 1.1); and gets ERROR 1419. DETERMINISTIC is already there, so this is not ERROR 1418.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1419 · A normal account creates a stored function
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1419
CREATE FUNCTION add_tax(p INT) RETURNS INT DETERMINISTIC
RETURN ROUND(p * 1.1);

-- [2] Check · run as root
SHOW VARIABLES WHERE Variable_name IN ('log_bin', 'log_bin_trust_function_creators');

-- [3] Fix · run as root
CREATE FUNCTION lab_a.add_tax(p INT) RETURNS INT DETERMINISTIC
RETURN ROUND(p * 1.1);

-- [4] After the fix · run as lab_a · expect no error
SELECT add_tax(1000) AS price;
```

Actual error output:

```
ERROR 1419 (HY000): You do not have the SUPER privilege and binary logging is enabled (you *might* want to use the less safe log_bin_trust_function_creators variable)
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

## 2. A normal account creates a trigger
<a id="2-trigger-without-super"></a>

Triggers are checked the same way. lab_a owns the orders table, but CREATE TRIGGER orders_bi BEFORE INSERT ON orders … SET NEW.created_at = NOW(); failed with the same ERROR 1419.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1419 · A normal account creates a trigger
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT, created_at DATETIME);

-- [2] Reproduce · run as lab_a · expect ERROR 1419
CREATE TRIGGER orders_bi BEFORE INSERT ON orders
FOR EACH ROW SET NEW.created_at = NOW();

-- [3] Fix · run as root
CREATE TRIGGER lab_a.orders_bi BEFORE INSERT ON lab_a.orders
FOR EACH ROW SET NEW.created_at = NOW();

-- [4] After the fix · run as lab_a · expect no error
INSERT INTO orders (id, amount) VALUES (1, 500);
SELECT id, amount, created_at IS NOT NULL AS has_time FROM orders;
```

Actual error output:

```
ERROR 1419 (HY000): You do not have the SUPER privilege and binary logging is enabled (you *might* want to use the less safe log_bin_trust_function_creators variable)
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+--------+----------+
| id | amount | has_time |
+----+--------+----------+
|  1 |    500 |        1 |
+----+--------+----------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1419](https://errorfixlab.96ssg.com/en/mysql-1419/). Outputs are copied from the verification run, not written by hand.
