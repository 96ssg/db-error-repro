# MySQL ERROR 1359 (HY000): Trigger already exists

A trigger with the same name already exists in this database (schema).

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1359/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1359/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1359/)

## Causes

1. [The deploy script ran CREATE TRIGGER a second time](#1-rerun-deploy-script)
2. [The same trigger name was reused for another table](#2-same-name-on-another-table)

## 1. The deploy script ran CREATE TRIGGER a second time
<a id="1-rerun-deploy-script"></a>

trg_orders_bu was already created by an earlier run. Running the same CREATE TRIGGER trg_orders_bu ... again fails with ERROR 1359 (HY000): Trigger already exists.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1359 · The deploy script ran CREATE TRIGGER a second time
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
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
Query OK, 0 rows affected (0.01 sec)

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
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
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

---
Source: [ErrorFixLab — 1359](https://errorfixlab.96ssg.com/en/mysql-1359/). Outputs are copied from the verification run, not written by hand.
