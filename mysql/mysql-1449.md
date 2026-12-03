# MySQL ERROR 1449 (HY000): The user specified as a definer does not exist

A view, trigger or stored procedure runs as its DEFINER account, and that account does not exist on this server.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1449/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1449/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1449/)

## Causes

1. [View created with DEFINER = 'old_dev'@'%', and old_dev does not exist](#1-view-definer-missing)
2. [BEFORE INSERT trigger whose DEFINER does not exist](#2-trigger-definer-missing)
3. [Stored procedure whose DEFINER account is missing — create the account](#3-procedure-definer-missing)

## 1. View created with DEFINER = 'old_dev'@'%', and old_dev does not exist
<a id="1-view-definer-missing"></a>

The view order_summary was created with DEFINER = 'old_dev'@'%' (CREATE VIEW only gave a warning). SELECT * FROM lab_a.order_summary then failed with The user specified as a definer ('old_dev'@'%') does not exist.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1449 · View created with DEFINER = 'old_dev'@'%', and old_dev does not exist
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount DECIMAL(10,2));
INSERT INTO orders VALUES (1, 100.00), (2, 70.00);

-- [2] Setup · run as root
CREATE DEFINER = 'old_dev'@'%' SQL SECURITY DEFINER VIEW lab_a.order_summary AS SELECT COUNT(*) AS cnt, SUM(amount) AS total FROM lab_a.orders;

-- [3] Reproduce · run as root · expect ERROR 1449
SELECT * FROM lab_a.order_summary;

-- [4] Check · run as root
SELECT table_name, definer, security_type FROM information_schema.views WHERE table_schema = 'lab_a';

-- [5] Fix · run as root
ALTER DEFINER = 'lab_a'@'%' SQL SECURITY DEFINER VIEW lab_a.order_summary AS SELECT COUNT(*) AS cnt, SUM(amount) AS total FROM lab_a.orders;

-- [6] After the fix · run as lab_a · expect no error
SELECT * FROM order_summary;
```

Actual error output:

```
ERROR 1449 (HY000): The user specified as a definer ('old_dev'@'%') does not exist
```

After the fix:

```
+-----+--------+
| cnt | total  |
+-----+--------+
|   2 | 170.00 |
+-----+--------+
1 row in set (0.00 sec)
```

## 2. BEFORE INSERT trigger whose DEFINER does not exist
<a id="2-trigger-definer-missing"></a>

A BEFORE INSERT trigger on orders had DEFINER old_dev@%. A plain INSERT INTO lab_a.orders failed with 1449, because the trigger fires on every insert.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1449 · BEFORE INSERT trigger whose DEFINER does not exist
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount DECIMAL(10,2), created_at DATETIME);

-- [2] Setup · run as root
CREATE DEFINER = 'old_dev'@'%' TRIGGER lab_a.orders_bi BEFORE INSERT ON lab_a.orders FOR EACH ROW SET NEW.created_at = '2026-01-01 00:00:00';

-- [3] Reproduce · run as root · expect ERROR 1449
INSERT INTO lab_a.orders (id, amount) VALUES (1, 100.00);

-- [4] Check · run as root
SELECT trigger_name, definer FROM information_schema.triggers WHERE trigger_schema = 'lab_a';

-- [5] Fix · run as root
DROP TRIGGER lab_a.orders_bi;
CREATE DEFINER = 'lab_a'@'%' TRIGGER lab_a.orders_bi BEFORE INSERT ON lab_a.orders FOR EACH ROW SET NEW.created_at = '2026-01-01 00:00:00';

-- [6] After the fix · run as lab_a · expect no error
INSERT INTO orders (id, amount) VALUES (1, 100.00);
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1449 (HY000): The user specified as a definer ('old_dev'@'%') does not exist
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+--------+---------------------+
| id | amount | created_at          |
+----+--------+---------------------+
|  1 | 100.00 | 2026-01-01 00:00:00 |
+----+--------+---------------------+
1 row in set (0.00 sec)
```

## 3. Stored procedure whose DEFINER account is missing — create the account
<a id="3-procedure-definer-missing"></a>

The procedure order_total had DEFINER batch_user@%, but that user did not exist. CALL lab_a.order_total() failed with ('batch_user'@'%') does not exist.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1449 · Stored procedure whose DEFINER account is missing — create the account
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
DROP USER IF EXISTS 'batch_user'@'%';

-- [2] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount DECIMAL(10,2));
INSERT INTO orders VALUES (1, 100.00), (2, 70.00);

-- [3] Setup · run as root
CREATE DEFINER = 'batch_user'@'%' PROCEDURE lab_a.order_total() SQL SECURITY DEFINER SELECT SUM(amount) AS total FROM lab_a.orders;

-- [4] Reproduce · run as root · expect ERROR 1449
CALL lab_a.order_total();

-- [5] Check · run as root
SELECT routine_name, definer FROM information_schema.routines WHERE routine_schema = 'lab_a';

-- [6] Fix · run as root
CREATE USER 'batch_user'@'%' IDENTIFIED BY 'Batch#2026' ACCOUNT LOCK;
GRANT SELECT, EXECUTE ON lab_a.* TO 'batch_user'@'%';

-- [7] After the fix · run as lab_a · expect no error
CALL order_total();
```

Actual error output:

```
ERROR 1449 (HY000): The user specified as a definer ('batch_user'@'%') does not exist
```

After the fix:

```
+--------+
| total  |
+--------+
| 170.00 |
+--------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

---
Source: [ErrorFixLab — 1449](https://errorfixlab.96ssg.com/en/mysql-1449/). Outputs are copied from the verification run, not written by hand.
