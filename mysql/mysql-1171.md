# MySQL ERROR 1171 (42000): All parts of a PRIMARY KEY must be NOT NULL

A primary key column is written as NULL or DEFAULT NULL. Make it NOT NULL, or move the nullable column into a UNIQUE key.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1171/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1171/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1171/)

## Causes

1. [A composite primary key includes a column declared NULL](#1-composite-pk-nullable-column)
2. [Soft delete: deleted_at is part of the primary key](#2-soft-delete-date-in-the-key)
3. [History table: the key uses an end date that is still open](#3-open-end-date-in-the-key)
4. [The partition column was added to the key but is still NULL](#4-partition-column-is-nullable)
5. [An old script has DEFAULT NULL on the key column](#5-old-script-says-default-null)
6. [MODIFY of a primary key column to NULL](#6-modify-pk-column-null)
7. [CHANGE was used to rename a key column, with NULL in the definition](#7-rename-with-change-and-null)
8. [A new key column is added as NULL because the table already has rows](#8-new-key-column-on-a-filled-table)
9. [ON DELETE SET NULL needs a nullable column, but it is in the key](#9-set-null-foreign-key-on-a-key-column)
10. [Summary table: the ROLLUP total row has a NULL key](#10-total-row-in-a-summary-table)
11. [The CREATE TABLE is inside a stored procedure](#11-temporary-table-inside-a-procedure)
12. [A generated column taken from JSON is the key and says NULL](#12-generated-column-from-json)

## 1. A composite primary key includes a column declared NULL
<a id="1-composite-pk-nullable-column"></a>

region_code was declared NULL because a price can apply to all regions (no region). Putting it in PRIMARY KEY (product_id, region_code) was rejected.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1171 · A composite primary key includes a column declared NULL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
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
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+------------+-------------+-------+
| product_id | region_code | price |
+------------+-------------+-------+
|          1 | KR          |  1000 |
|          1 | NULL        |   900 |
+------------+-------------+-------+
2 rows in set (0.00 sec)
```

## 2. Soft delete: deleted_at is part of the primary key
<a id="2-soft-delete-date-in-the-key"></a>

The idea was to let kim@example.com sign up again after deletion, so the key was (email, deleted_at). Active members have no deletion date, so deleted_at was declared DATETIME NULL and the CREATE TABLE failed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1171 · Soft delete: deleted_at is part of the primary key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1171
CREATE TABLE members (
  email VARCHAR(100),
  name VARCHAR(30),
  deleted_at DATETIME NULL,
  PRIMARY KEY (email, deleted_at)
);

-- [2] Fix · run as lab_a
CREATE TABLE members (
  id INT AUTO_INCREMENT PRIMARY KEY,
  email VARCHAR(100) NOT NULL,
  name VARCHAR(30),
  deleted_at DATETIME NULL,
  UNIQUE KEY uk_active_email (email, (COALESCE(deleted_at, CAST('1970-01-01 00:00:00' AS DATETIME))))
);

-- [3] After the fix · run as lab_a · expect no error
INSERT INTO members (email, name, deleted_at) VALUES
  ('kim@example.com', 'Kim', '2026-10-01 09:00:00'),
  ('kim@example.com', 'Kim', NULL);
INSERT IGNORE INTO members (email, name) VALUES ('kim@example.com', 'Kim again');
SHOW WARNINGS;
SELECT id, email, name, deleted_at FROM members ORDER BY id;
```

Actual error output:

```
ERROR 1171 (42000): All parts of a PRIMARY KEY must be NOT NULL; if you need NULL in a key, use UNIQUE instead
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

Query OK, 0 rows affected, 1 warning (0.00 sec)

+---------+------+-----------------------------------------------------------------------------------------+
| Level   | Code | Message                                                                                 |
+---------+------+-----------------------------------------------------------------------------------------+
| Warning | 1062 | Duplicate entry 'kim@example.com-1970-01-01 00:00:00' for key 'members.uk_active_email' |
+---------+------+-----------------------------------------------------------------------------------------+
1 row in set (0.00 sec)

+----+-----------------+------+---------------------+
| id | email           | name | deleted_at          |
+----+-----------------+------+---------------------+
|  1 | kim@example.com | Kim  | 2026-10-01 09:00:00 |
|  2 | kim@example.com | Kim  | NULL                |
+----+-----------------+------+---------------------+
2 rows in set (0.00 sec)
```

## 3. History table: the key uses an end date that is still open
<a id="3-open-end-date-in-the-key"></a>

The current department has no end date, so valid_to is NULL for the row people look up most. PRIMARY KEY (emp_id, valid_to) cannot hold that row.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1171 · History table: the key uses an end date that is still open
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1171
CREATE TABLE dept_history (
  emp_id INT,
  dept VARCHAR(20),
  valid_from DATE NOT NULL,
  valid_to DATE NULL,
  PRIMARY KEY (emp_id, valid_to)
);

-- [2] Fix · run as lab_a
CREATE TABLE dept_history (
  emp_id INT NOT NULL,
  dept VARCHAR(20),
  valid_from DATE NOT NULL,
  valid_to DATE NULL,
  PRIMARY KEY (emp_id, valid_from)
);

-- [3] After the fix · run as lab_a · expect no error
INSERT INTO dept_history VALUES
  (7, 'Sales', '2024-01-01', '2026-06-30'),
  (7, 'Purchasing', '2026-07-01', NULL);
SELECT emp_id, dept, valid_from, valid_to FROM dept_history WHERE valid_to IS NULL;
```

Actual error output:

```
ERROR 1171 (42000): All parts of a PRIMARY KEY must be NOT NULL; if you need NULL in a key, use UNIQUE instead
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+--------+------------+------------+----------+
| emp_id | dept       | valid_from | valid_to |
+--------+------------+------------+----------+
|      7 | Purchasing | 2026-07-01 | NULL     |
+--------+------------+------------+----------+
1 row in set (0.00 sec)
```

## 4. The partition column was added to the key but is still NULL
<a id="4-partition-column-is-nullable"></a>

access_log is partitioned by created_at, and that column was put in the primary key next to id. It was still declared TIMESTAMP NULL.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1171 · The partition column was added to the key but is still NULL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1171
CREATE TABLE access_log (
  id BIGINT AUTO_INCREMENT,
  created_at TIMESTAMP NULL,
  path VARCHAR(100),
  PRIMARY KEY (id, created_at)
)
PARTITION BY RANGE (UNIX_TIMESTAMP(created_at)) (
  PARTITION p2026 VALUES LESS THAN (UNIX_TIMESTAMP('2027-01-01 00:00:00')),
  PARTITION pmax VALUES LESS THAN MAXVALUE
);

-- [2] Fix · run as lab_a
CREATE TABLE access_log (
  id BIGINT AUTO_INCREMENT,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  path VARCHAR(100),
  PRIMARY KEY (id, created_at)
)
PARTITION BY RANGE (UNIX_TIMESTAMP(created_at)) (
  PARTITION p2026 VALUES LESS THAN (UNIX_TIMESTAMP('2027-01-01 00:00:00')),
  PARTITION pmax VALUES LESS THAN MAXVALUE
);

-- [3] After the fix · run as lab_a · expect no error
INSERT INTO access_log (created_at, path) VALUES ('2026-12-30 10:00:00', '/login'), ('2027-01-02 10:00:00', '/orders');
SELECT id, created_at, path FROM access_log PARTITION (p2026);
```

Actual error output:

```
ERROR 1171 (42000): All parts of a PRIMARY KEY must be NOT NULL; if you need NULL in a key, use UNIQUE instead
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+---------------------+--------+
| id | created_at          | path   |
+----+---------------------+--------+
|  1 | 2026-12-30 10:00:00 | /login |
+----+---------------------+--------+
1 row in set (0.00 sec)
```

## 5. An old script has DEFAULT NULL on the key column
<a id="5-old-script-says-default-null"></a>

There is no bare NULL in this script, which makes it easy to miss: code CHAR(2) DEFAULT NULL with PRIMARY KEY (code) at the end. DEFAULT NULL counts as asking for NULL.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1171 · An old script has DEFAULT NULL on the key column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1171
CREATE TABLE country_codes (
  code CHAR(2) DEFAULT NULL,
  name VARCHAR(50) DEFAULT NULL,
  PRIMARY KEY (code)
);

-- [2] Fix · run as lab_a
CREATE TABLE country_codes (
  code CHAR(2) NOT NULL,
  name VARCHAR(50) DEFAULT NULL,
  PRIMARY KEY (code)
);

-- [3] After the fix · run as lab_a · expect no error
INSERT INTO country_codes VALUES ('KR', 'Korea'), ('JP', 'Japan');
SELECT code, name FROM country_codes ORDER BY code;
```

Actual error output:

```
ERROR 1171 (42000): All parts of a PRIMARY KEY must be NOT NULL; if you need NULL in a key, use UNIQUE instead
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+------+-------+
| code | name  |
+------+-------+
| JP   | Japan |
| KR   | Korea |
+------+-------+
2 rows in set (0.00 sec)
```

## 6. MODIFY of a primary key column to NULL
<a id="6-modify-pk-column-null"></a>

line_no is part of PRIMARY KEY (order_id, line_no). ALTER TABLE ... MODIFY line_no INT NULL failed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1171 · MODIFY of a primary key column to NULL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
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

## 7. CHANGE was used to rename a key column, with NULL in the definition
<a id="7-rename-with-change-and-null"></a>

CHANGE id supplier_id INT NULL renames the column and also redefines it. The NULL at the end is what failed, not the rename.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1171 · CHANGE was used to rename a key column, with NULL in the definition
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE suppliers (id INT PRIMARY KEY, name VARCHAR(30));
INSERT INTO suppliers VALUES (1, 'Hansol');

-- [2] Reproduce · run as lab_a · expect ERROR 1171
ALTER TABLE suppliers CHANGE id supplier_id INT NULL;

-- [3] Check the cause · run as lab_a
SELECT column_name, is_nullable, column_key
FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'suppliers'
ORDER BY ordinal_position;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE suppliers RENAME COLUMN id TO supplier_id;
SELECT column_name, is_nullable, column_key
FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'suppliers'
ORDER BY ordinal_position;
```

Actual error output:

```
ERROR 1171 (42000): All parts of a PRIMARY KEY must be NOT NULL; if you need NULL in a key, use UNIQUE instead
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0

+-------------+-------------+------------+
| COLUMN_NAME | IS_NULLABLE | COLUMN_KEY |
+-------------+-------------+------------+
| supplier_id | NO          | PRI        |
| name        | YES         |            |
+-------------+-------------+------------+
2 rows in set (0.00 sec)
```

## 8. A new key column is added as NULL because the table already has rows
<a id="8-new-key-column-on-a-filled-table"></a>

warehouses had two rows and no codes yet, so the column was added as NULL and as the primary key in one step.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1171 · A new key column is added as NULL because the table already has rows
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE warehouses (name VARCHAR(30));
INSERT INTO warehouses VALUES ('Seoul'), ('Busan');

-- [2] Reproduce · run as lab_a · expect ERROR 1171
ALTER TABLE warehouses ADD COLUMN code VARCHAR(5) NULL PRIMARY KEY FIRST;

-- [3] Check the cause · run as lab_a
SELECT COUNT(*) AS existing_rows FROM warehouses;
SELECT column_name, is_nullable, column_key
FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'warehouses'
ORDER BY ordinal_position;

-- [4] Fix · run as lab_a
ALTER TABLE warehouses ADD COLUMN code VARCHAR(5) NULL FIRST;
UPDATE warehouses SET code = CASE name WHEN 'Seoul' THEN 'SEL' WHEN 'Busan' THEN 'PUS' END;
SELECT COUNT(*) AS rows_without_code FROM warehouses WHERE code IS NULL;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE warehouses ADD PRIMARY KEY (code);
SELECT column_name, is_nullable, column_key
FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'warehouses'
ORDER BY ordinal_position;
```

Actual error output:

```
ERROR 1171 (42000): All parts of a PRIMARY KEY must be NOT NULL; if you need NULL in a key, use UNIQUE instead
```

After the fix:

```
Query OK, 0 rows affected (0.04 sec)
Records: 0  Duplicates: 0  Warnings: 0

+-------------+-------------+------------+
| COLUMN_NAME | IS_NULLABLE | COLUMN_KEY |
+-------------+-------------+------------+
| code        | NO          | PRI        |
| name        | YES         |            |
+-------------+-------------+------------+
2 rows in set (0.00 sec)
```

## 9. ON DELETE SET NULL needs a nullable column, but it is in the key
<a id="9-set-null-foreign-key-on-a-key-column"></a>

Deleting a coupon should keep the order's discount and just clear coupon_id. SET NULL needs a nullable column, but coupon_id is half of the primary key of order_coupons.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1171 · ON DELETE SET NULL needs a nullable column, but it is in the key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE coupons (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE order_coupons (
  order_id INT,
  coupon_id INT,
  discount INT,
  PRIMARY KEY (order_id, coupon_id)
);
INSERT INTO coupons VALUES (10, 'WELCOME');
INSERT INTO order_coupons VALUES (1001, 10, 500);

-- [2] Reproduce · run as lab_a · expect ERROR 1171
ALTER TABLE order_coupons
  MODIFY coupon_id INT NULL,
  ADD CONSTRAINT fk_oc_coupon FOREIGN KEY (coupon_id) REFERENCES coupons (id) ON DELETE SET NULL;

-- [3] Check the cause · run as lab_a
SELECT column_name, is_nullable, column_key
FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'order_coupons'
ORDER BY ordinal_position;

-- [4] Fix · run as lab_a
ALTER TABLE order_coupons
  DROP PRIMARY KEY,
  ADD COLUMN id INT AUTO_INCREMENT PRIMARY KEY FIRST,
  ADD UNIQUE KEY uk_order_coupon (order_id, coupon_id);

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE order_coupons
  MODIFY coupon_id INT NULL,
  ADD CONSTRAINT fk_oc_coupon FOREIGN KEY (coupon_id) REFERENCES coupons (id) ON DELETE SET NULL;
DELETE FROM coupons WHERE id = 10;
SELECT id, order_id, coupon_id, discount FROM order_coupons;
```

Actual error output:

```
ERROR 1171 (42000): All parts of a PRIMARY KEY must be NOT NULL; if you need NULL in a key, use UNIQUE instead
```

After the fix:

```
Query OK, 1 row affected (0.05 sec)
Records: 1  Duplicates: 0  Warnings: 0

Query OK, 1 row affected (0.00 sec)

+----+----------+-----------+----------+
| id | order_id | coupon_id | discount |
+----+----------+-----------+----------+
|  1 |     1001 |      NULL |      500 |
+----+----------+-----------+----------+
1 row in set (0.00 sec)
```

## 10. Summary table: the ROLLUP total row has a NULL key
<a id="10-total-row-in-a-summary-table"></a>

region was declared NULL to make room for the total row that WITH ROLLUP adds, and it is also the key.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1171 · Summary table: the ROLLUP total row has a NULL key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE sales (region VARCHAR(10), amount INT);
INSERT INTO sales VALUES ('KR', 100), ('KR', 50), ('JP', 70);

-- [2] Reproduce · run as lab_a · expect ERROR 1171
CREATE TABLE sales_summary (
  region VARCHAR(10) NULL,
  total INT,
  PRIMARY KEY (region)
) SELECT region, SUM(amount) AS total FROM sales GROUP BY region WITH ROLLUP;

-- [3] Check the cause · run as lab_a
SELECT region, SUM(amount) AS total FROM sales GROUP BY region WITH ROLLUP;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE sales_summary (
  region VARCHAR(10) NOT NULL,
  total INT,
  PRIMARY KEY (region)
) SELECT IF(GROUPING(s.region), 'TOTAL', s.region) AS region, SUM(s.amount) AS total
  FROM sales s GROUP BY s.region WITH ROLLUP;
SELECT region, total FROM sales_summary ORDER BY total;
```

Actual error output:

```
ERROR 1171 (42000): All parts of a PRIMARY KEY must be NOT NULL; if you need NULL in a key, use UNIQUE instead
```

After the fix:

```
Query OK, 3 rows affected (0.02 sec)
Records: 3  Duplicates: 0  Warnings: 0

+--------+-------+
| region | total |
+--------+-------+
| JP     |    70 |
| KR     |   150 |
| TOTAL  |   220 |
+--------+-------+
3 rows in set (0.00 sec)
```

## 11. The CREATE TABLE is inside a stored procedure
<a id="11-temporary-table-inside-a-procedure"></a>

CREATE PROCEDURE succeeded, and ERROR 1171 came only from CALL load_stock(). The table definition is not in the statement you ran.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1171 · The CREATE TABLE is inside a stored procedure
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock (item VARCHAR(10), lot VARCHAR(10), qty INT);
INSERT INTO stock VALUES ('pen', 'A1', 5), ('ink', NULL, 3);
DELIMITER //
CREATE PROCEDURE load_stock()
BEGIN
  CREATE TEMPORARY TABLE tmp_stock (
    item VARCHAR(10),
    lot VARCHAR(10) NULL,
    qty INT,
    PRIMARY KEY (item, lot)
  );
  INSERT INTO tmp_stock SELECT item, lot, qty FROM stock;
  SELECT item, lot, qty FROM tmp_stock ORDER BY item;
END//
DELIMITER ;

-- [2] Reproduce · run as lab_a · expect ERROR 1171
CALL load_stock();

-- [3] Check the cause · run as lab_a
SELECT routine_name, routine_definition
FROM information_schema.routines
WHERE routine_schema = DATABASE() AND routine_definition LIKE '%PRIMARY KEY%'\G

-- [4] Fix · run as lab_a
DROP PROCEDURE load_stock;
DELIMITER //
CREATE PROCEDURE load_stock()
BEGIN
  DROP TEMPORARY TABLE IF EXISTS tmp_stock;
  CREATE TEMPORARY TABLE tmp_stock (
    item VARCHAR(10) NOT NULL,
    lot VARCHAR(10) NOT NULL,
    qty INT,
    PRIMARY KEY (item, lot)
  );
  INSERT INTO tmp_stock SELECT item, COALESCE(lot, '-'), qty FROM stock;
  SELECT item, lot, qty FROM tmp_stock ORDER BY item;
END//
DELIMITER ;

-- [5] After the fix · run as lab_a · expect no error
CALL load_stock();
```

Actual error output:

```
ERROR 1171 (42000): All parts of a PRIMARY KEY must be NOT NULL; if you need NULL in a key, use UNIQUE instead
```

After the fix:

```
+------+-----+------+
| item | lot | qty  |
+------+-----+------+
| ink  | -   |    3 |
| pen  | A1  |    5 |
+------+-----+------+
2 rows in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 12. A generated column taken from JSON is the key and says NULL
<a id="12-generated-column-from-json"></a>

doc_id is read from body->>'$.id'. The column was declared STORED NULL and used as the primary key.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1171 · A generated column taken from JSON is the key and says NULL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1171
CREATE TABLE documents (
  body JSON,
  doc_id VARCHAR(20) GENERATED ALWAYS AS (body->>'$.id') STORED NULL,
  PRIMARY KEY (doc_id)
);

-- [2] Fix · run as lab_a
CREATE TABLE documents (
  body JSON,
  doc_id VARCHAR(20) GENERATED ALWAYS AS (body->>'$.id') STORED NOT NULL,
  PRIMARY KEY (doc_id)
);

-- [3] After the fix · run as lab_a · expect no error
INSERT INTO documents (body) VALUES ('{"id": "D-1", "title": "Quote"}');
SELECT doc_id, body->>'$.title' AS title FROM documents;
```

Actual error output:

```
ERROR 1171 (42000): All parts of a PRIMARY KEY must be NOT NULL; if you need NULL in a key, use UNIQUE instead
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+--------+-------+
| doc_id | title |
+--------+-------+
| D-1    | Quote |
+--------+-------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1171](https://errorfixlab.96ssg.com/en/mysql-1171/). Outputs are copied from the verification run, not written by hand.
