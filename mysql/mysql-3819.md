# MySQL ERROR 3819 (HY000): Check constraint is violated

A row did not satisfy a CHECK constraint, on INSERT, UPDATE or when adding the constraint.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-3819/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-3819/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-3819/)

## Causes

1. [INSERT a value the CHECK does not allow](#1-insert-violates-check)
2. [UPDATE one column of a rule that compares two columns](#2-update-violates-check)
3. [ADD CONSTRAINT CHECK on a table that already has bad rows](#3-add-check-on-existing-data)

## 1. INSERT a value the CHECK does not allow
<a id="1-insert-violates-check"></a>

The table was created with qty INT CHECK (qty > 0). INSERT INTO order_items VALUES (1, 0) fails with Check constraint 'order_items_chk_1' is violated. An unnamed constraint gets an automatic name <table>_chk_<n>.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3819 · INSERT a value the CHECK does not allow
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE order_items (id INT PRIMARY KEY, qty INT CHECK (qty > 0));

-- [2] Reproduce · run as lab_a · expect ERROR 3819
INSERT INTO order_items VALUES (1, 0);

-- [3] Check · run as lab_a
SELECT CONSTRAINT_NAME, CHECK_CLAUSE FROM information_schema.CHECK_CONSTRAINTS WHERE CONSTRAINT_SCHEMA = DATABASE();

-- [4] After the fix · run as lab_a · expect no error
INSERT INTO order_items VALUES (1, 1);
SELECT * FROM order_items;
```

Actual error output:

```
ERROR 3819 (HY000): Check constraint 'order_items_chk_1' is violated.
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+------+
| id | qty  |
+----+------+
|  1 |    1 |
+----+------+
1 row in set (0.00 sec)
```

## 2. UPDATE one column of a rule that compares two columns
<a id="2-update-violates-check"></a>

Coupons have CONSTRAINT coupons_period_chk CHECK (end_date >= start_date). Moving only start_date to 2024-06-01 while end_date is still 2024-05-31 fails with ERROR 3819.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3819 · UPDATE one column of a rule that compares two columns
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE coupons (id INT PRIMARY KEY, start_date DATE, end_date DATE,
  CONSTRAINT coupons_period_chk CHECK (end_date >= start_date));
INSERT INTO coupons VALUES (1, '2024-05-01', '2024-05-31');

-- [2] Reproduce · run as lab_a · expect ERROR 3819
UPDATE coupons SET start_date = '2024-06-01' WHERE id = 1;

-- [3] Check · run as lab_a
SELECT CONSTRAINT_NAME, CHECK_CLAUSE FROM information_schema.CHECK_CONSTRAINTS WHERE CONSTRAINT_NAME = 'coupons_period_chk';

-- [4] After the fix · run as lab_a · expect no error
UPDATE coupons SET start_date = '2024-06-01', end_date = '2024-06-30' WHERE id = 1;
SELECT * FROM coupons;
```

Actual error output:

```
ERROR 3819 (HY000): Check constraint 'coupons_period_chk' is violated.
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+------------+------------+
| id | start_date | end_date   |
+----+------------+------------+
|  1 | 2024-06-01 | 2024-06-30 |
+----+------------+------------+
1 row in set (0.00 sec)
```

## 3. ADD CONSTRAINT CHECK on a table that already has bad rows
<a id="3-add-check-on-existing-data"></a>

ALTER TABLE products ADD CONSTRAINT products_price_chk CHECK (price >= 0) fails with ERROR 3819, because MySQL checks existing rows when adding the constraint and row 2 has price -500.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3819 · ADD CONSTRAINT CHECK on a table that already has bad rows
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, price INT);
INSERT INTO products VALUES (1, 1000), (2, -500), (3, 2000);

-- [2] Reproduce · run as lab_a · expect ERROR 3819
ALTER TABLE products ADD CONSTRAINT products_price_chk CHECK (price >= 0);

-- [3] Check · run as lab_a
SELECT id, price FROM products WHERE NOT (price >= 0);

-- [4] Fix · run as lab_a
UPDATE products SET price = 500 WHERE id = 2;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE products ADD CONSTRAINT products_price_chk CHECK (price >= 0);
SELECT * FROM products;
```

Actual error output:

```
ERROR 3819 (HY000): Check constraint 'products_price_chk' is violated.
```

After the fix:

```
Query OK, 3 rows affected (0.04 sec)
Records: 3  Duplicates: 0  Warnings: 0

+----+-------+
| id | price |
+----+-------+
|  1 |  1000 |
|  2 |   500 |
|  3 |  2000 |
+----+-------+
3 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 3819](https://errorfixlab.96ssg.com/en/mysql-3819/). Outputs are copied from the verification run, not written by hand.
