# MySQL ERROR 1050 (42S01): Table already exists

A table or view with that name already exists in the database.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1050/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1050/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1050/)

## Causes

1. [Running the same CREATE TABLE twice (re-running a migration or setup script)](#1-create-table-twice)
2. [RENAME TABLE onto a name that is still in use](#2-rename-to-existing)
3. [A view with the same name already exists](#3-view-with-same-name)
4. [A procedure creates a TEMPORARY table and is called twice on the same connection](#4-temporary-table-in-procedure)

## 1. Running the same CREATE TABLE twice (re-running a migration or setup script)
<a id="1-create-table-twice"></a>

logs was created by the first run. The second CREATE TABLE logs fails. SHOW TABLES LIKE 'logs' shows it is already there.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1050 · Running the same CREATE TABLE twice (re-running a migration or setup script)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE logs (id INT PRIMARY KEY, msg VARCHAR(100));

-- [2] Reproduce · run as lab_a · expect ERROR 1050
CREATE TABLE logs (id INT PRIMARY KEY, msg VARCHAR(100));

-- [3] Check · run as lab_a
SHOW TABLES LIKE 'logs';

-- [4] After the fix · run as lab_a · expect no error
CREATE TABLE IF NOT EXISTS logs (id INT PRIMARY KEY, msg VARCHAR(100));
SHOW WARNINGS;
```

Actual error output:

```
ERROR 1050 (42S01): Table 'logs' already exists
```

After the fix:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

+-------+------+-----------------------------+
| Level | Code | Message                     |
+-------+------+-----------------------------+
| Note  | 1050 | Table 'logs' already exists |
+-------+------+-----------------------------+
1 row in set (0.00 sec)
```

## 2. RENAME TABLE onto a name that is still in use
<a id="2-rename-to-existing"></a>

You built users_new to replace users, but users still exists, so RENAME TABLE users_new TO users fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1050 · RENAME TABLE onto a name that is still in use
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY);
CREATE TABLE users_new (id INT PRIMARY KEY, email VARCHAR(100));

-- [2] Reproduce · run as lab_a · expect ERROR 1050
RENAME TABLE users_new TO users;

-- [3] Check · run as lab_a
SHOW TABLES LIKE 'users%';

-- [4] After the fix · run as lab_a · expect no error
RENAME TABLE users TO users_old, users_new TO users;
SHOW TABLES;
```

Actual error output:

```
ERROR 1050 (42S01): Table 'users' already exists
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

+-----------------+
| Tables_in_lab_a |
+-----------------+
| users           |
| users_old       |
+-----------------+
2 rows in set (0.00 sec)
```

## 3. A view with the same name already exists
<a id="3-view-with-same-name"></a>

order_summary is a view, but the error still says Table 'order_summary' already exists. information_schema.tables shows its TABLE_TYPE as VIEW.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1050 · A view with the same name already exists
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT);
CREATE VIEW order_summary AS SELECT COUNT(*) AS cnt FROM orders;

-- [2] Reproduce · run as lab_a · expect ERROR 1050
CREATE TABLE order_summary (cnt INT);

-- [3] Check · run as lab_a
SELECT table_name, table_type FROM information_schema.tables WHERE table_schema = 'lab_a' ORDER BY table_name;

-- [4] After the fix · run as lab_a · expect no error
CREATE TABLE order_summary_snapshot (cnt INT);
SHOW FULL TABLES;
```

Actual error output:

```
ERROR 1050 (42S01): Table 'order_summary' already exists
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

+------------------------+------------+
| Tables_in_lab_a        | Table_type |
+------------------------+------------+
| order_summary          | VIEW       |
| order_summary_snapshot | BASE TABLE |
| orders                 | BASE TABLE |
+------------------------+------------+
3 rows in set (0.00 sec)
```

## 4. A procedure creates a TEMPORARY table and is called twice on the same connection
<a id="4-temporary-table-in-procedure"></a>

monthly_report() runs CREATE TEMPORARY TABLE tmp_sales and selects from it. The first CALL worked. The second CALL on the same connection failed with Table 'tmp_sales' already exists. A temporary table lives until the connection closes, not until the procedure ends. With a connection pool, the same connection is reused, so this shows up from the second request on.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1050 · A procedure creates a TEMPORARY table and is called twice on the same connection
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE sales (id INT PRIMARY KEY, item VARCHAR(10), amount INT);
INSERT INTO sales VALUES (1, 'pen', 300), (2, 'note', 500), (3, 'pen', 200);
DELIMITER //
CREATE PROCEDURE monthly_report()
BEGIN
  CREATE TEMPORARY TABLE tmp_sales AS SELECT item, SUM(amount) AS total FROM sales GROUP BY item;
  SELECT item, total FROM tmp_sales ORDER BY item;
END//
DELIMITER ;

-- [2] Reproduce · run as lab_a · expect ERROR 1050
CALL monthly_report();
CALL monthly_report();

-- [3] Check the cause · run as lab_a
CALL monthly_report();
SHOW TABLES LIKE 'tmp_sales';
SELECT COUNT(*) AS rows_in_tmp FROM tmp_sales;

-- [4] Fix · run as lab_a
DROP PROCEDURE monthly_report;
DELIMITER //
CREATE PROCEDURE monthly_report()
BEGIN
  DROP TEMPORARY TABLE IF EXISTS tmp_sales;
  CREATE TEMPORARY TABLE tmp_sales AS SELECT item, SUM(amount) AS total FROM sales GROUP BY item;
  SELECT item, total FROM tmp_sales ORDER BY item;
END//
DELIMITER ;

-- [5] After the fix · run as lab_a · expect no error
CALL monthly_report();
CALL monthly_report();
```

Actual error output:

```
+------+-------+
| item | total |
+------+-------+
| note |   500 |
| pen  |   500 |
+------+-------+
2 rows in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

ERROR 1050 (42S01): Table 'tmp_sales' already exists
```

After the fix:

```
+------+-------+
| item | total |
+------+-------+
| note |   500 |
| pen  |   500 |
+------+-------+
2 rows in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+------+-------+
| item | total |
+------+-------+
| note |   500 |
| pen  |   500 |
+------+-------+
2 rows in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

---
Source: [ErrorFixLab — 1050](https://errorfixlab.96ssg.com/en/mysql-1050/). Outputs are copied from the verification run, not written by hand.
