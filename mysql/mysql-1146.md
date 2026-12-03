# MySQL ERROR 1146 (42S02): Table doesn't exist

MySQL looked for the table in the database shown in the message and did not find a table with exactly that name.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1146/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1146/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1146/)

## Causes

1. [The table name is misspelled or the table was never created](#1-typo-or-missing)
2. [Table name case differs (Linux, lower_case_table_names = 0)](#2-case-sensitive-linux)
3. [The table is in a different database from the connection's default](#3-wrong-database)
4. [A trigger writes to a log table that was dropped (the message names a different table)](#4-trigger-missing-log-table)
5. [A temporary table created in another connection (CREATE TEMPORARY TABLE)](#5-temporary-table-other-session)

## 1. The table name is misspelled or the table was never created
<a id="1-typo-or-missing"></a>

The most common case. The real table is customers, but the query says customer. SHOW TABLES LIKE 'customer%' lists what actually exists with a similar name.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1146 · The table name is misspelled or the table was never created
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');

-- [2] Reproduce · run as lab_a · expect ERROR 1146
SELECT COUNT(*) FROM customer;

-- [3] Check · run as lab_a
SHOW TABLES LIKE 'customer%';

-- [4] After the fix · run as lab_a · expect no error
SELECT COUNT(*) FROM customers;
```

Actual error output:

```
ERROR 1146 (42S02): Table 'lab_a.customer' doesn't exist
```

After the fix:

```
+----------+
| COUNT(*) |
+----------+
|        2 |
+----------+
1 row in set (0.00 sec)
```

## 2. Table name case differs (Linux, lower_case_table_names = 0)
<a id="2-case-sensitive-linux"></a>

The table was created as Orders and the query uses orders. On this server @@lower_case_table_names is 0, so names are stored and compared exactly as written. The same query works on Windows or macOS (where the default is 1 or 2), which is why this often shows up only after moving an app or a dump to a Linux server.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1146 · Table name case differs (Linux, lower_case_table_names = 0)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE Orders (id INT PRIMARY KEY, amount DECIMAL(10,2));
INSERT INTO Orders VALUES (1, 100.00);

-- [2] Reproduce · run as lab_a · expect ERROR 1146
SELECT * FROM orders;

-- [3] Check · run as lab_a
SELECT @@lower_case_table_names;
SHOW TABLES;

-- [4] After the fix · run as lab_a · expect no error
SELECT * FROM Orders;
```

Actual error output:

```
ERROR 1146 (42S02): Table 'lab_a.orders' doesn't exist
```

After the fix:

```
+----+--------+
| id | amount |
+----+--------+
|  1 | 100.00 |
+----+--------+
1 row in set (0.00 sec)
```

## 3. The table is in a different database from the connection's default
<a id="3-wrong-database"></a>

The table is shop.products, but the connection's default database is lab_a. An unqualified products is looked up only in lab_a, so the message says Table 'lab_a.products' doesn't exist. SELECT DATABASE() shows the current database and information_schema.tables shows where the table really is.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1146 · The table is in a different database from the connection's default
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.products (id INT PRIMARY KEY, name VARCHAR(50));
INSERT INTO shop.products VALUES (1, 'Pen');
GRANT SELECT ON shop.* TO lab_a;

-- [2] Reproduce · run as lab_a · expect ERROR 1146
SELECT * FROM products;

-- [3] Check · run as lab_a
SELECT DATABASE();
SELECT table_schema, table_name FROM information_schema.tables WHERE table_name = 'products';

-- [4] After the fix · run as lab_a · expect no error
SELECT * FROM shop.products;
```

Actual error output:

```
ERROR 1146 (42S02): Table 'lab_a.products' doesn't exist
```

After the fix:

```
+----+------+
| id | name |
+----+------+
|  1 | Pen  |
+----+------+
1 row in set (0.00 sec)
```

## 4. A trigger writes to a log table that was dropped (the message names a different table)
<a id="4-trigger-missing-log-table"></a>

The INSERT was into orders, but the message says Table 'lab_a.order_log' doesn't exist. An AFTER INSERT trigger on orders writes to order_log, and that table had been dropped during a cleanup. When the trigger fails, the original INSERT fails with it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1146 · A trigger writes to a log table that was dropped (the message names a different table)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT);
CREATE TABLE order_log (order_id INT, logged_at DATETIME);

-- [2] Setup · run as root
CREATE TRIGGER lab_a.trg_orders_ai AFTER INSERT ON lab_a.orders
FOR EACH ROW INSERT INTO order_log VALUES (NEW.id, NOW());

-- [3] Setup · run as lab_a
DROP TABLE order_log;

-- [4] Reproduce · run as lab_a · expect ERROR 1146
INSERT INTO orders VALUES (1, 5000);

-- [5] Check the cause · run as lab_a
SELECT trigger_name, event_manipulation, action_statement
FROM information_schema.triggers
WHERE event_object_table = 'orders';

-- [6] Fix · run as lab_a
CREATE TABLE order_log (order_id INT, logged_at DATETIME);

-- [7] After the fix · run as lab_a · expect no error
INSERT INTO orders VALUES (1, 5000);
SELECT order_id FROM order_log;
```

Actual error output:

```
ERROR 1146 (42S02): Table 'lab_a.order_log' doesn't exist
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----------+
| order_id |
+----------+
|        1 |
+----------+
1 row in set (0.00 sec)
```

## 5. A temporary table created in another connection (CREATE TEMPORARY TABLE)
<a id="5-temporary-table-other-session"></a>

One connection created CREATE TEMPORARY TABLE tmp_report and could even query it, but SELECT * FROM tmp_report from the next connection failed with 1146. A temporary table is visible only to the connection that created it and disappears when that connection ends. A connection pool that hands out a different connection per statement hits exactly this.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1146 · A temporary table created in another connection (CREATE TEMPORARY TABLE)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TEMPORARY TABLE tmp_report (dept VARCHAR(20), total INT);
INSERT INTO tmp_report VALUES ('Sales', 300), ('IT', 200);
SELECT * FROM tmp_report;
SELECT CONNECTION_ID() AS conn_id;

-- [2] Reproduce · run as lab_a · expect ERROR 1146
SELECT * FROM tmp_report;

-- [3] Check the cause · run as lab_a
SELECT CONNECTION_ID() AS conn_id;
SELECT table_name FROM information_schema.tables WHERE table_schema = DATABASE();

-- [4] Check · run as lab_a
SELECT CONNECTION_ID() AS conn_id;

-- [5] After the fix · run as lab_a · expect no error
CREATE TEMPORARY TABLE tmp_report (dept VARCHAR(20), total INT);
INSERT INTO tmp_report VALUES ('Sales', 300), ('IT', 200);
SELECT * FROM tmp_report;
```

Actual error output:

```
ERROR 1146 (42S02): Table 'lab_a.tmp_report' doesn't exist
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+-------+-------+
| dept  | total |
+-------+-------+
| Sales |   300 |
| IT    |   200 |
+-------+-------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1146](https://errorfixlab.96ssg.com/en/mysql-1146/). Outputs are copied from the verification run, not written by hand.
