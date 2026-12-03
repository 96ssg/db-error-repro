# MySQL ERROR 1060 (42S21): Duplicate column name 'phone'

A table or view would end up with two columns of the same name.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1060/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1060/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1060/)

## Causes

1. [ALTER TABLE ... ADD COLUMN run a second time](#1-add-column-twice)
2. [CREATE TABLE ... AS SELECT o.*, c.* from a join](#2-create-table-as-join)
3. [CREATE VIEW selecting the same column name from two tables](#3-view-select-star-join)

## 1. ALTER TABLE ... ADD COLUMN run a second time
<a id="1-add-column-twice"></a>

phone was already added, and the same migration ran again. MySQL 8.4 has no ADD COLUMN IF NOT EXISTS, so the second run fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1060 · ALTER TABLE ... ADD COLUMN run a second time
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, name VARCHAR(50));
ALTER TABLE users ADD COLUMN phone VARCHAR(20);

-- [2] Reproduce · run as lab_a · expect ERROR 1060
ALTER TABLE users ADD COLUMN phone VARCHAR(20);

-- [3] Check · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'users' ORDER BY ORDINAL_POSITION;

-- [4] After the fix · run as lab_a · expect no error
SET @ddl = IF((SELECT COUNT(*) FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'users' AND COLUMN_NAME = 'phone') = 0,
  'ALTER TABLE users ADD COLUMN phone VARCHAR(20)',
  'SELECT ''phone already exists'' AS msg');
PREPARE stmt FROM @ddl;
EXECUTE stmt;
DEALLOCATE PREPARE stmt;
```

Actual error output:

```
ERROR 1060 (42S21): Duplicate column name 'phone'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
Statement prepared

+----------------------+
| msg                  |
+----------------------+
| phone already exists |
+----------------------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 2. CREATE TABLE ... AS SELECT o.*, c.* from a join
<a id="2-create-table-as-join"></a>

Both orders and customers have an id column. o.*, c.* returns two id columns, and a table cannot have that.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1060 · CREATE TABLE ... AS SELECT o.*, c.* from a join
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount INT);
INSERT INTO customers VALUES (1, 'kim');
INSERT INTO orders VALUES (10, 1, 5000);

-- [2] Reproduce · run as lab_a · expect ERROR 1060
CREATE TABLE order_backup AS
SELECT o.*, c.* FROM orders o JOIN customers c ON c.id = o.customer_id;

-- [3] Check · run as lab_a
SELECT COLUMN_NAME, GROUP_CONCAT(TABLE_NAME ORDER BY TABLE_NAME) AS tables FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME IN ('orders', 'customers') GROUP BY COLUMN_NAME HAVING COUNT(*) > 1;

-- [4] After the fix · run as lab_a · expect no error
CREATE TABLE order_backup AS
SELECT o.*, c.id AS cust_id, c.name AS customer_name FROM orders o JOIN customers c ON c.id = o.customer_id;
SELECT * FROM order_backup;
```

Actual error output:

```
ERROR 1060 (42S21): Duplicate column name 'id'
```

After the fix:

```
Query OK, 1 row affected (0.02 sec)
Records: 1  Duplicates: 0  Warnings: 0

+----+-------------+--------+---------+---------------+
| id | customer_id | amount | cust_id | customer_name |
+----+-------------+--------+---------+---------------+
| 10 |           1 |   5000 |       1 | kim           |
+----+-------------+--------+---------+---------------+
1 row in set (0.00 sec)
```

## 3. CREATE VIEW selecting the same column name from two tables
<a id="3-view-select-star-join"></a>

e.name and d.name both come out as name. The view definition fails with Duplicate column name 'name'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1060 · CREATE VIEW selecting the same column name from two tables
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE depts (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE emps (id INT PRIMARY KEY, dept_id INT, name VARCHAR(50));
INSERT INTO depts VALUES (1, 'sales');
INSERT INTO emps VALUES (100, 1, 'lee');

-- [2] Reproduce · run as lab_a · expect ERROR 1060
CREATE VIEW emp_dept AS
SELECT e.id, e.name, d.name FROM emps e JOIN depts d ON d.id = e.dept_id;

-- [3] Check · run as lab_a
SELECT COLUMN_NAME, GROUP_CONCAT(TABLE_NAME ORDER BY TABLE_NAME) AS tables FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME IN ('emps', 'depts') GROUP BY COLUMN_NAME HAVING COUNT(*) > 1;

-- [4] After the fix · run as lab_a · expect no error
CREATE VIEW emp_dept AS
SELECT e.id, e.name AS emp_name, d.name AS dept_name FROM emps e JOIN depts d ON d.id = e.dept_id;
SELECT * FROM emp_dept;
```

Actual error output:

```
ERROR 1060 (42S21): Duplicate column name 'name'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+-----+----------+-----------+
| id  | emp_name | dept_name |
+-----+----------+-----------+
| 100 | lee      | sales     |
+-----+----------+-----------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1060](https://errorfixlab.96ssg.com/en/mysql-1060/). Outputs are copied from the verification run, not written by hand.
