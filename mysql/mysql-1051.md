# MySQL ERROR 1051 (42S02): Unknown table

DROP TABLE named a table that does not exist as a base table in the database shown in the message.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1051/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1051/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1051/)

## Causes

1. [The table was already dropped (or never created)](#1-table-not-there)
2. [One of the tables in a multi-table DROP TABLE does not exist](#2-multi-table-drop)
3. [The object is a view, not a table](#3-drop-table-on-view)

## 1. The table was already dropped (or never created)
<a id="1-table-not-there"></a>

Typical when a setup or migration script runs a second time. order_tmp was dropped earlier, so the next DROP TABLE order_tmp fails. SHOW TABLES LIKE 'order%' shows only orders is left.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1051 · The table was already dropped (or never created)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT);
CREATE TABLE order_tmp (id INT PRIMARY KEY);
DROP TABLE order_tmp;

-- [2] Reproduce · run as lab_a · expect ERROR 1051
DROP TABLE order_tmp;

-- [3] Check the cause · run as lab_a
SHOW TABLES LIKE 'order%';

-- [4] Check · run as lab_a
SELECT DATABASE();

-- [5] After the fix · run as lab_a · expect no error
DROP TABLE IF EXISTS order_tmp;
SHOW WARNINGS;
```

Actual error output:

```
ERROR 1051 (42S02): Unknown table 'lab_a.order_tmp'
```

After the fix:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

+-------+------+---------------------------------+
| Level | Code | Message                         |
+-------+------+---------------------------------+
| Note  | 1051 | Unknown table 'lab_a.order_tmp' |
+-------+------+---------------------------------+
1 row in set (0.00 sec)
```

## 2. One of the tables in a multi-table DROP TABLE does not exist
<a id="2-multi-table-drop"></a>

DROP TABLE tmp_a, tmp_b, tmp_c failed on tmp_c. Right after the error, SHOW TABLES LIKE 'tmp%' still lists tmp_a and tmp_b: nothing was dropped, not even the tables that existed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1051 · One of the tables in a multi-table DROP TABLE does not exist
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE tmp_a (id INT PRIMARY KEY);
CREATE TABLE tmp_b (id INT PRIMARY KEY);

-- [2] Reproduce · run as lab_a · expect ERROR 1051
DROP TABLE tmp_a, tmp_b, tmp_c;

-- [3] Check the cause · run as lab_a
SHOW TABLES LIKE 'tmp%';

-- [4] Check · run as lab_a
SHOW TABLES LIKE 'tmp%';

-- [5] After the fix · run as lab_a · expect no error
DROP TABLE IF EXISTS tmp_a, tmp_b, tmp_c;
SHOW TABLES LIKE 'tmp%';
```

Actual error output:

```
ERROR 1051 (42S02): Unknown table 'lab_a.tmp_c'
```

After the fix:

```
Query OK, 0 rows affected, 1 warning (0.02 sec)

Empty set (0.00 sec)
```

## 3. The object is a view, not a table
<a id="3-drop-table-on-view"></a>

v_orders is a view. information_schema.tables shows it with TABLE_TYPE = VIEW. DROP TABLE only drops base tables, so it reports the view as an unknown table.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1051 · The object is a view, not a table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT);
CREATE VIEW v_orders AS SELECT id, amount FROM orders WHERE amount > 0;

-- [2] Reproduce · run as lab_a · expect ERROR 1051
DROP TABLE v_orders;

-- [3] Check the cause · run as lab_a
SELECT table_name, table_type FROM information_schema.tables WHERE table_schema = DATABASE() AND table_name = 'v_orders';

-- [4] Check · run as lab_a
SHOW FULL TABLES WHERE Table_type = 'VIEW';

-- [5] After the fix · run as lab_a · expect no error
DROP VIEW v_orders;
SHOW FULL TABLES;
```

Actual error output:

```
ERROR 1051 (42S02): Unknown table 'lab_a.v_orders'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+-----------------+------------+
| Tables_in_lab_a | Table_type |
+-----------------+------------+
| orders          | BASE TABLE |
+-----------------+------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1051](https://errorfixlab.96ssg.com/en/mysql-1051/). Outputs are copied from the verification run, not written by hand.
