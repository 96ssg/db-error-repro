# MySQL ERROR 1171 (42000): All parts of a PRIMARY KEY must be NOT NULL

Every primary key column must be NOT NULL. If a key column needs NULL, use a UNIQUE key instead.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1171/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1171/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1171/)

## Causes

1. [A composite primary key includes a column declared NULL](#1-composite-pk-nullable-column)
2. [MODIFY of a primary key column to NULL](#2-modify-pk-column-null)

## 1. A composite primary key includes a column declared NULL
<a id="1-composite-pk-nullable-column"></a>

region_code was declared NULL because a price can apply to all regions (no region). Putting it in PRIMARY KEY (product_id, region_code) was rejected.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1171 · A composite primary key includes a column declared NULL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1171
CREATE TABLE product_prices (
  product_id INT,
  region_code VARCHAR(5) NULL,
  price INT,
  PRIMARY KEY (product_id, region_code)
);

-- [2] Fix · run as lab_a
CREATE TABLE product_prices (
  id INT AUTO_INCREMENT PRIMARY KEY,
  product_id INT NOT NULL,
  region_code VARCHAR(5) NULL,
  price INT,
  UNIQUE KEY uk_product_region (product_id, region_code)
);

-- [3] After the fix · run as lab_a · expect no error
INSERT INTO product_prices (product_id, region_code, price) VALUES (1, 'KR', 1000), (1, NULL, 900);
SELECT product_id, region_code, price FROM product_prices ORDER BY id;
```

Actual error output:

```
ERROR 1171 (42000): All parts of a PRIMARY KEY must be NOT NULL; if you need NULL in a key, use UNIQUE instead
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+------------+-------------+-------+
| product_id | region_code | price |
+------------+-------------+-------+
|          1 | KR          |  1000 |
|          1 | NULL        |   900 |
+------------+-------------+-------+
2 rows in set (0.00 sec)
```

## 2. MODIFY of a primary key column to NULL
<a id="2-modify-pk-column-null"></a>

line_no is part of PRIMARY KEY (order_id, line_no). ALTER TABLE ... MODIFY line_no INT NULL failed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1171 · MODIFY of a primary key column to NULL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE order_lines (
  order_id INT,
  line_no INT,
  item VARCHAR(20),
  PRIMARY KEY (order_id, line_no)
);
INSERT INTO order_lines VALUES (1001, 1, 'pen');

-- [2] Reproduce · run as lab_a · expect ERROR 1171
ALTER TABLE order_lines MODIFY line_no INT NULL;

-- [3] Check the cause · run as lab_a
SELECT column_name, is_nullable, column_key FROM information_schema.columns
WHERE table_schema = 'lab_a' AND table_name = 'order_lines' ORDER BY ordinal_position;

-- [4] Fix · run as lab_a
ALTER TABLE order_lines
  DROP PRIMARY KEY,
  ADD COLUMN id INT AUTO_INCREMENT PRIMARY KEY FIRST,
  ADD UNIQUE KEY uk_order_line (order_id, line_no);

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE order_lines MODIFY line_no INT NULL;
INSERT INTO order_lines (order_id, line_no, item) VALUES (1001, NULL, 'gift');
SELECT id, order_id, line_no, item FROM order_lines ORDER BY id;
```

Actual error output:

```
ERROR 1171 (42000): All parts of a PRIMARY KEY must be NOT NULL; if you need NULL in a key, use UNIQUE instead
```

After the fix:

```
Query OK, 0 rows affected (0.04 sec)
Records: 0  Duplicates: 0  Warnings: 0

Query OK, 1 row affected (0.00 sec)

+----+----------+---------+------+
| id | order_id | line_no | item |
+----+----------+---------+------+
|  1 |     1001 |       1 | pen  |
|  2 |     1001 |    NULL | gift |
+----+----------+---------+------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1171](https://errorfixlab.96ssg.com/en/mysql-1171/). Outputs are copied from the verification run, not written by hand.
