# MySQL ERROR 1138 (22004): Invalid use of NULL value

ALTER TABLE tried to make a column NOT NULL while some rows still have NULL in it.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1138/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1138/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1138/)

## Causes

1. [MODIFY ... NOT NULL while NULL rows exist](#1-modify-not-null-with-nulls)
2. [You added a DEFAULT and expected it to fill old rows](#2-default-does-not-fill-old-rows)
3. [The backfill compared with = NULL](#3-update-used-equals-null)
4. [ADD PRIMARY KEY on a column with NULL](#4-add-primary-key-with-nulls)
5. [Some rows never got an id](#5-id-column-without-numbers)
6. [The backfill JOIN did not match every row](#6-backfill-join-missed-rows)
7. [One ALTER changes several columns, and one of them has NULL](#7-one-of-several-columns-has-null)
8. [A rename with CHANGE quietly added NOT NULL](#8-rename-with-change-adds-not-null)
9. [The NULL rows are hidden by a view or a soft delete filter](#9-view-hides-the-null-rows)
10. [The application writes NULL again after the backfill](#10-app-writes-null-after-the-backfill)
11. [A summary table was created from a LEFT JOIN](#11-table-made-from-a-left-join)
12. [A UNIQUE key let several NULL rows through](#12-unique-key-allowed-null-duplicates)
13. [A location column has to be NOT NULL for a spatial index](#13-spatial-index-needs-not-null)

## 1. MODIFY ... NOT NULL while NULL rows exist
<a id="1-modify-not-null-with-nulls"></a>

customers.phone was NULL for Lee and Park, so MODIFY phone VARCHAR(20) NOT NULL failed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1138 · MODIFY ... NOT NULL while NULL rows exist
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(30), phone VARCHAR(20));
INSERT INTO customers VALUES (1, 'Kim', '010-1111-2222'), (2, 'Lee', NULL), (3, 'Park', NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1138
ALTER TABLE customers MODIFY phone VARCHAR(20) NOT NULL;

-- [3] Check the cause · run as lab_a
SELECT id, name FROM customers WHERE phone IS NULL;

-- [4] Fix · run as lab_a
UPDATE customers SET phone = '' WHERE phone IS NULL;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE customers MODIFY phone VARCHAR(20) NOT NULL;
SELECT id, name, phone FROM customers;
```

Actual error output:

```
ERROR 1138 (22004): Invalid use of NULL value
```

After the fix:

```
Query OK, 0 rows affected (0.03 sec)
Records: 0  Duplicates: 0  Warnings: 0

+----+------+---------------+
| id | name | phone         |
+----+------+---------------+
|  1 | Kim  | 010-1111-2222 |
|  2 | Lee  |               |
|  3 | Park |               |
+----+------+---------------+
3 rows in set (0.00 sec)
```

## 2. You added a DEFAULT and expected it to fill old rows
<a id="2-default-does-not-fill-old-rows"></a>

status was added later, so orders 1 and 2 had NULL. MODIFY status VARCHAR(10) NOT NULL DEFAULT 'NEW' still failed with 1138.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1138 · You added a DEFAULT and expected it to fill old rows
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, item VARCHAR(20));
INSERT INTO orders VALUES (1, 'pen'), (2, 'ink');
ALTER TABLE orders ADD COLUMN status VARCHAR(10);
INSERT INTO orders VALUES (3, 'paper', 'PAID');

-- [2] Reproduce · run as lab_a · expect ERROR 1138
ALTER TABLE orders MODIFY status VARCHAR(10) NOT NULL DEFAULT 'NEW';

-- [3] Check the cause · run as lab_a
SELECT status, COUNT(*) FROM orders GROUP BY status;

-- [4] Fix · run as lab_a
UPDATE orders SET status = 'NEW' WHERE status IS NULL;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE orders MODIFY status VARCHAR(10) NOT NULL DEFAULT 'NEW';
INSERT INTO orders (id, item) VALUES (4, 'clip');
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1138 (22004): Invalid use of NULL value
```

After the fix:

```
Query OK, 0 rows affected (0.04 sec)
Records: 0  Duplicates: 0  Warnings: 0

Query OK, 1 row affected (0.00 sec)

+----+-------+--------+
| id | item  | status |
+----+-------+--------+
|  1 | pen   | NEW    |
|  2 | ink   | NEW    |
|  3 | paper | PAID   |
|  4 | clip  | NEW    |
+----+-------+--------+
4 rows in set (0.00 sec)
```

## 3. The backfill compared with = NULL
<a id="3-update-used-equals-null"></a>

The UPDATE used WHERE phone = NULL OR phone = ''. It changed 1 row, the empty string, and left the NULL row alone, so the ALTER failed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1138 · The backfill compared with = NULL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, phone VARCHAR(20));
INSERT INTO customers VALUES (1, '010-1111-2222'), (2, NULL), (3, '');

-- [2] Reproduce · run as lab_a · expect ERROR 1138
UPDATE customers SET phone = '-' WHERE phone = NULL OR phone = '';
ALTER TABLE customers MODIFY phone VARCHAR(20) NOT NULL;

-- [3] Check the cause · run as lab_a
SELECT id, phone, phone = NULL, phone IS NULL FROM customers;

-- [4] Fix · run as lab_a
UPDATE customers SET phone = '-' WHERE phone IS NULL;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE customers MODIFY phone VARCHAR(20) NOT NULL;
SELECT * FROM customers;
```

Actual error output:

```
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

ERROR 1138 (22004): Invalid use of NULL value
```

After the fix:

```
Query OK, 0 rows affected (0.04 sec)
Records: 0  Duplicates: 0  Warnings: 0

+----+---------------+
| id | phone         |
+----+---------------+
|  1 | 010-1111-2222 |
|  2 | -             |
|  3 | -             |
+----+---------------+
3 rows in set (0.00 sec)
```

## 4. ADD PRIMARY KEY on a column with NULL
<a id="4-add-primary-key-with-nulls"></a>

Primary key columns are always NOT NULL. In order_items, order 101 had no line_no, so ADD PRIMARY KEY (order_id, line_no) failed with 1138.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1138 · ADD PRIMARY KEY on a column with NULL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE order_items (order_id INT, line_no INT, item VARCHAR(20));
INSERT INTO order_items VALUES (100, 1, 'pen'), (100, 2, 'ink'), (101, NULL, 'paper');

-- [2] Reproduce · run as lab_a · expect ERROR 1138
ALTER TABLE order_items ADD PRIMARY KEY (order_id, line_no);

-- [3] Check the cause · run as lab_a
SELECT order_id, line_no, item FROM order_items WHERE order_id IS NULL OR line_no IS NULL;

-- [4] Fix · run as lab_a
UPDATE order_items SET line_no = 1 WHERE order_id = 101 AND line_no IS NULL;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE order_items ADD PRIMARY KEY (order_id, line_no);
SHOW KEYS FROM order_items WHERE Key_name = 'PRIMARY';
```

Actual error output:

```
ERROR 1138 (22004): Invalid use of NULL value
```

After the fix:

```
Query OK, 0 rows affected (0.04 sec)
Records: 0  Duplicates: 0  Warnings: 0

+-------------+------------+----------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
| Table       | Non_unique | Key_name | Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
+-------------+------------+----------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
| order_items |          0 | PRIMARY  |            1 | order_id    | A         |           2 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| order_items |          0 | PRIMARY  |            2 | line_no     | A         |           3 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
+-------------+------------+----------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
2 rows in set (0.00 sec)
```

## 5. Some rows never got an id
<a id="5-id-column-without-numbers"></a>

import_log.id was a plain nullable column, and two rows were inserted without it. ADD PRIMARY KEY (id) failed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1138 · Some rows never got an id
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE import_log (id INT, msg VARCHAR(20));
INSERT INTO import_log VALUES (1, 'start'), (2, 'loaded');
INSERT INTO import_log (msg) VALUES ('retry'), ('done');

-- [2] Reproduce · run as lab_a · expect ERROR 1138
ALTER TABLE import_log ADD PRIMARY KEY (id);

-- [3] Check the cause · run as lab_a
SELECT id, msg FROM import_log;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE import_log MODIFY id INT NOT NULL AUTO_INCREMENT, ADD PRIMARY KEY (id);
SELECT id, msg FROM import_log;
```

Actual error output:

```
ERROR 1138 (22004): Invalid use of NULL value
```

After the fix:

```
Query OK, 4 rows affected (0.04 sec)
Records: 4  Duplicates: 0  Warnings: 0

+----+--------+
| id | msg    |
+----+--------+
|  1 | start  |
|  2 | loaded |
|  3 | retry  |
|  4 | done   |
+----+--------+
4 rows in set (0.00 sec)
```

## 6. The backfill JOIN did not match every row
<a id="6-backfill-join-missed-rows"></a>

emp.region was filled from dept with UPDATE ... JOIN. Employee 3 has department 99, which is not in dept, and employee 4 has no department. An inner join skips both, so their region stayed NULL.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1138 · The backfill JOIN did not match every row
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE dept (dept_id INT PRIMARY KEY, region VARCHAR(10));
CREATE TABLE emp (emp_id INT PRIMARY KEY, dept_id INT);
INSERT INTO dept VALUES (10, 'SEOUL'), (20, 'BUSAN');
INSERT INTO emp VALUES (1, 10), (2, 20), (3, 99), (4, NULL);
ALTER TABLE emp ADD COLUMN region VARCHAR(10);
UPDATE emp e JOIN dept d ON d.dept_id = e.dept_id SET e.region = d.region;

-- [2] Reproduce · run as lab_a · expect ERROR 1138
ALTER TABLE emp MODIFY region VARCHAR(10) NOT NULL;

-- [3] Check the cause · run as lab_a
SELECT e.emp_id, e.dept_id, d.dept_id AS found_dept, e.region
  FROM emp e LEFT JOIN dept d ON d.dept_id = e.dept_id
 WHERE e.region IS NULL;

-- [4] Fix · run as lab_a
UPDATE emp SET region = 'NONE' WHERE region IS NULL;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE emp MODIFY region VARCHAR(10) NOT NULL;
SELECT * FROM emp;
```

Actual error output:

```
ERROR 1138 (22004): Invalid use of NULL value
```

After the fix:

```
Query OK, 0 rows affected (0.03 sec)
Records: 0  Duplicates: 0  Warnings: 0

+--------+---------+--------+
| emp_id | dept_id | region |
+--------+---------+--------+
|      1 |      10 | SEOUL  |
|      2 |      20 | BUSAN  |
|      3 |      99 | NONE   |
|      4 |    NULL | NONE   |
+--------+---------+--------+
4 rows in set (0.00 sec)
```

## 7. One ALTER changes several columns, and one of them has NULL
<a id="7-one-of-several-columns-has-null"></a>

Three columns were set to NOT NULL in one statement. name and price were complete, and unit had a single NULL. The message does not say which column is at fault.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1138 · One ALTER changes several columns, and one of them has NULL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, name VARCHAR(20), price INT, unit VARCHAR(5));
INSERT INTO products VALUES (1, 'pen', 500, 'EA'), (2, 'ink', 3000, NULL), (3, 'paper', 9000, 'BOX');

-- [2] Reproduce · run as lab_a · expect ERROR 1138
ALTER TABLE products
  MODIFY name VARCHAR(20) NOT NULL,
  MODIFY price INT NOT NULL,
  MODIFY unit VARCHAR(5) NOT NULL;

-- [3] Check the cause · run as lab_a
SELECT SUM(name IS NULL) AS name_nulls, SUM(price IS NULL) AS price_nulls, SUM(unit IS NULL) AS unit_nulls FROM products;

-- [4] Fix · run as lab_a
UPDATE products SET unit = 'EA' WHERE unit IS NULL;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE products
  MODIFY name VARCHAR(20) NOT NULL,
  MODIFY price INT NOT NULL,
  MODIFY unit VARCHAR(5) NOT NULL;
DESC products;
```

Actual error output:

```
ERROR 1138 (22004): Invalid use of NULL value
```

After the fix:

```
Query OK, 0 rows affected (0.04 sec)
Records: 0  Duplicates: 0  Warnings: 0

+-------+-------------+------+-----+---------+-------+
| Field | Type        | Null | Key | Default | Extra |
+-------+-------------+------+-----+---------+-------+
| id    | int         | NO   | PRI | NULL    |       |
| name  | varchar(20) | NO   |     | NULL    |       |
| price | int         | NO   |     | NULL    |       |
| unit  | varchar(5)  | NO   |     | NULL    |       |
+-------+-------------+------+-----+---------+-------+
4 rows in set (0.00 sec)
```

## 8. A rename with CHANGE quietly added NOT NULL
<a id="8-rename-with-change-adds-not-null"></a>

The goal was only to rename tel to phone. CHANGE needs the full definition again, and the one written there said NOT NULL, although the column was nullable.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1138 · A rename with CHANGE quietly added NOT NULL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, tel VARCHAR(20));
INSERT INTO members VALUES (1, '02-123-4567'), (2, NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1138
ALTER TABLE members CHANGE tel phone VARCHAR(20) NOT NULL;

-- [3] Check the cause · run as lab_a
SELECT column_name, column_type, is_nullable FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'members';
SELECT COUNT(*) AS null_rows FROM members WHERE tel IS NULL;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE members RENAME COLUMN tel TO phone;
SHOW CREATE TABLE members\G
```

Actual error output:

```
ERROR 1138 (22004): Invalid use of NULL value
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)
Records: 0  Duplicates: 0  Warnings: 0

*************************** 1. row ***************************
       Table: members
Create Table: CREATE TABLE `members` (
  `id` int NOT NULL,
  `phone` varchar(20) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci
1 row in set (0.00 sec)
```

## 9. The NULL rows are hidden by a view or a soft delete filter
<a id="9-view-hides-the-null-rows"></a>

A count on active_users found 0 NULL emails, and the ALTER on users failed right after it. The view leaves out deleted accounts, and ALTER TABLE looks at every row.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1138 · The NULL rows are hidden by a view or a soft delete filter
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, email VARCHAR(40), deleted_at DATETIME);
INSERT INTO users VALUES (1, 'kim@example.com', NULL), (2, NULL, '2026-05-01 10:00:00'), (3, 'park@example.com', NULL);
CREATE VIEW active_users AS SELECT id, email FROM users WHERE deleted_at IS NULL;

-- [2] Reproduce · run as lab_a · expect ERROR 1138
SELECT COUNT(*) AS null_emails FROM active_users WHERE email IS NULL;
ALTER TABLE users MODIFY email VARCHAR(40) NOT NULL;

-- [3] Check the cause · run as lab_a
SELECT id, email, deleted_at FROM users WHERE email IS NULL;

-- [4] Fix · run as lab_a
UPDATE users SET email = CONCAT('deleted-', id) WHERE email IS NULL AND deleted_at IS NOT NULL;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE users MODIFY email VARCHAR(40) NOT NULL;
SELECT id, email, deleted_at FROM users;
```

Actual error output:

```
+-------------+
| null_emails |
+-------------+
|           0 |
+-------------+
1 row in set (0.00 sec)

ERROR 1138 (22004): Invalid use of NULL value
```

After the fix:

```
Query OK, 0 rows affected (0.04 sec)
Records: 0  Duplicates: 0  Warnings: 0

+----+------------------+---------------------+
| id | email            | deleted_at          |
+----+------------------+---------------------+
|  1 | kim@example.com  | NULL                |
|  2 | deleted-2        | 2026-05-01 10:00:00 |
|  3 | park@example.com | NULL                |
+----+------------------+---------------------+
3 rows in set (0.00 sec)
```

## 10. The application writes NULL again after the backfill
<a id="10-app-writes-null-after-the-backfill"></a>

Session A filled the NULLs. Before it ran the ALTER, session B cleared Kim's phone number, and 1138 came back.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1138 · The application writes NULL again after the backfill
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(20), phone VARCHAR(20));
INSERT INTO customers (name, phone) VALUES ('Kim', '010-1111-2222'), ('Lee', NULL);

-- [2] Reproduce · expect ERROR 1138 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
UPDATE customers SET phone = '-' WHERE phone IS NULL;
-- Session B · run as lab_a
UPDATE customers SET phone = NULL WHERE id = 1;
-- Session A · run as lab_a
ALTER TABLE customers MODIFY phone VARCHAR(20) NOT NULL;

-- [3] Check the cause · run as lab_a
SELECT id, name, phone FROM customers WHERE phone IS NULL;

-- [4] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · Fix · run as lab_a
LOCK TABLES customers WRITE;
UPDATE customers SET phone = '-' WHERE phone IS NULL;
-- Session B · run as lab_a · waits (lock / still running)
UPDATE customers SET phone = '010-3333-4444' WHERE id = 1;
-- Session A · run as lab_a
ALTER TABLE customers MODIFY phone VARCHAR(20) NOT NULL DEFAULT '-';
UNLOCK TABLES;
-- Session A · Check · run as lab_a
SELECT id, name, phone FROM customers;
```

Actual error output:

```
[A] Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[B] Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[A] ERROR 1138 (22004): Invalid use of NULL value
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[A] Query OK, 0 rows affected (0.04 sec)
Records: 0  Duplicates: 0  Warnings: 0

Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 1 row affected (1.84 sec)
Rows matched: 1  Changed: 1  Warnings: 0
[A] +----+------+---------------+
| id | name | phone         |
+----+------+---------------+
|  1 | Kim  | 010-3333-4444 |
|  2 | Lee  | -             |
+----+------+---------------+
2 rows in set (0.00 sec)
```

## 11. A summary table was created from a LEFT JOIN
<a id="11-table-made-from-a-left-join"></a>

sales_report was built with CREATE TABLE ... AS SELECT and a LEFT JOIN. Lee has no order, so amount is NULL for that row.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1138 · A summary table was created from a LEFT JOIN
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20) NOT NULL);
CREATE TABLE orders (order_id INT PRIMARY KEY, customer_id INT NOT NULL, amount INT NOT NULL);
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO orders VALUES (100, 1, 5000);
CREATE TABLE sales_report AS
  SELECT c.id AS customer_id, c.name, o.order_id, o.amount
    FROM customers c LEFT JOIN orders o ON o.customer_id = c.id;

-- [2] Reproduce · run as lab_a · expect ERROR 1138
ALTER TABLE sales_report MODIFY amount INT NOT NULL;

-- [3] Check the cause · run as lab_a
SELECT * FROM sales_report WHERE amount IS NULL;

-- [4] Fix · run as lab_a
DROP TABLE sales_report;
CREATE TABLE sales_report AS
  SELECT c.id AS customer_id, c.name, o.order_id, COALESCE(o.amount, 0) AS amount
    FROM customers c LEFT JOIN orders o ON o.customer_id = c.id;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE sales_report MODIFY amount INT NOT NULL;
SELECT * FROM sales_report;
```

Actual error output:

```
ERROR 1138 (22004): Invalid use of NULL value
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0

+-------------+------+----------+--------+
| customer_id | name | order_id | amount |
+-------------+------+----------+--------+
|           1 | Kim  |      100 |   5000 |
|           2 | Lee  |     NULL |      0 |
+-------------+------+----------+--------+
2 rows in set (0.00 sec)
```

## 12. A UNIQUE key let several NULL rows through
<a id="12-unique-key-allowed-null-duplicates"></a>

coupon_use has a UNIQUE key on (user_id, branch), yet user 7 is there twice, because NULLs do not count as equal. MODIFY branch ... NOT NULL failed with 1138.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1138 · A UNIQUE key let several NULL rows through
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE coupon_use (id INT PRIMARY KEY, user_id INT NOT NULL, branch VARCHAR(5), UNIQUE KEY uk_user_branch (user_id, branch));
INSERT INTO coupon_use VALUES (1, 7, NULL), (2, 7, NULL), (3, 8, 'S01');

-- [2] Reproduce · run as lab_a · expect ERROR 1138
ALTER TABLE coupon_use MODIFY branch VARCHAR(5) NOT NULL;

-- [3] Check the cause · run as lab_a
SELECT user_id, branch, COUNT(*) AS cnt, MIN(id) AS keep_id FROM coupon_use WHERE branch IS NULL GROUP BY user_id, branch;

-- [4] Fix · run as lab_a
DELETE FROM coupon_use WHERE user_id = 7 AND branch IS NULL AND id > 1;
UPDATE coupon_use SET branch = '' WHERE branch IS NULL;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE coupon_use MODIFY branch VARCHAR(5) NOT NULL;
SELECT * FROM coupon_use;
```

Actual error output:

```
ERROR 1138 (22004): Invalid use of NULL value
```

After the fix:

```
Query OK, 0 rows affected (0.04 sec)
Records: 0  Duplicates: 0  Warnings: 0

+----+---------+--------+
| id | user_id | branch |
+----+---------+--------+
|  1 |       7 |        |
|  3 |       8 | S01    |
+----+---------+--------+
2 rows in set (0.00 sec)
```

## 13. A location column has to be NOT NULL for a spatial index
<a id="13-spatial-index-needs-not-null"></a>

A SPATIAL index needs a NOT NULL column, so pos was changed to NOT NULL. The online shop has no location, and 1138 followed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1138 · A location column has to be NOT NULL for a spatial index
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stores (id INT PRIMARY KEY, name VARCHAR(20), pos POINT SRID 4326);
INSERT INTO stores VALUES (1, 'Gangnam', ST_GeomFromText('POINT(37.4979 127.0276)', 4326)), (2, 'Online', NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1138
ALTER TABLE stores MODIFY pos POINT NOT NULL SRID 4326;

-- [3] Check the cause · run as lab_a
SELECT id, name, ST_AsText(pos) FROM stores;

-- [4] Fix · run as lab_a
CREATE TABLE store_pos (store_id INT PRIMARY KEY, pos POINT NOT NULL SRID 4326);
INSERT INTO store_pos SELECT id, pos FROM stores WHERE pos IS NOT NULL;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE store_pos ADD SPATIAL INDEX (pos);
SELECT s.id, s.name, ST_AsText(p.pos) FROM stores s LEFT JOIN store_pos p ON p.store_id = s.id;
```

Actual error output:

```
ERROR 1138 (22004): Invalid use of NULL value
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)
Records: 0  Duplicates: 0  Warnings: 0

+----+---------+-------------------------+
| id | name    | ST_AsText(p.pos)        |
+----+---------+-------------------------+
|  1 | Gangnam | POINT(37.4979 127.0276) |
|  2 | Online  | NULL                    |
+----+---------+-------------------------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1138](https://errorfixlab.96ssg.com/en/mysql-1138/). Outputs are copied from the verification run, not written by hand.
