# MySQL ERROR 1114 (HY000): The table 'sess_cache' is full

A MEMORY table hit its size limit (16MB by default). The limit comes from max_heap_table_size in the session that created or altered the table.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1114/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1114/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1114/)

## Causes

1. [MEMORY table created while max_heap_table_size was small](#1-memory-table-max-heap-size)
2. [A work table created as TEMPORARY ... ENGINE=MEMORY (16MB default limit)](#2-memory-temporary-work-table)
3. [A cache table built with CREATE TABLE ... ENGINE=MEMORY AS SELECT](#3-create-table-as-select-into-memory)
4. [Converting an InnoDB table with ALTER TABLE ... ENGINE=MEMORY](#4-alter-innodb-table-to-memory)
5. [A long VARCHAR in a MEMORY table takes its full width in every row](#5-varchar-stored-at-full-length)
6. [MAX_ROWS on the MEMORY table is too small](#6-memory-table-max-rows)

## 1. MEMORY table created while max_heap_table_size was small
<a id="1-memory-table-max-heap-size"></a>

The table was created in a session with max_heap_table_size = 65536. Loading 1000 rows stopped with ERROR 1114. MEMORY is not transactional, so the 70 rows inserted before the error stayed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1114 · MEMORY table created while max_heap_table_size was small
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SET SESSION max_heap_table_size = 65536;
CREATE TABLE sess_cache (
  id INT PRIMARY KEY,
  payload VARCHAR(200)
) ENGINE=MEMORY;

-- [2] Reproduce · run as lab_a · expect ERROR 1114
INSERT INTO sess_cache
WITH RECURSIVE n AS (SELECT 1 AS i UNION ALL SELECT i + 1 FROM n WHERE i < 1000)
SELECT i, REPEAT('x', 200) FROM n;

-- [3] Check the cause · run as lab_a
SELECT table_name, engine, table_rows, max_data_length, create_options
FROM information_schema.TABLES
WHERE table_schema = 'lab_a' AND table_name = 'sess_cache';
SELECT @@max_heap_table_size;

-- [4] Fix · run as lab_a
SET SESSION max_heap_table_size = 64 * 1024 * 1024;
ALTER TABLE sess_cache ENGINE=MEMORY;

-- [5] After the fix · run as lab_a · expect no error
SELECT COUNT(*) AS rows_left_from_failed_load FROM sess_cache;
DELETE FROM sess_cache;
INSERT INTO sess_cache
WITH RECURSIVE n AS (SELECT 1 AS i UNION ALL SELECT i + 1 FROM n WHERE i < 1000)
SELECT i, REPEAT('x', 200) FROM n;
SELECT COUNT(*) AS loaded FROM sess_cache;
```

Actual error output:

```
ERROR 1114 (HY000): The table 'sess_cache' is full
```

After the fix:

```
+----------------------------+
| rows_left_from_failed_load |
+----------------------------+
|                         70 |
+----------------------------+
1 row in set (0.00 sec)

Query OK, 70 rows affected (0.01 sec)

Query OK, 1000 rows affected (0.00 sec)
Records: 1000  Duplicates: 0  Warnings: 0

+--------+
| loaded |
+--------+
|   1000 |
+--------+
1 row in set (0.00 sec)
```

## 2. A work table created as TEMPORARY ... ENGINE=MEMORY (16MB default limit)
<a id="2-memory-temporary-work-table"></a>

Copying 10,000 rows of orders into CREATE TEMPORARY TABLE work_orders ... ENGINE=MEMORY failed with ERROR 1114, and the SELECT COUNT(*) right after returned 8320. The rows that got in stay, so later steps can run on half the data.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1114 · A work table created as TEMPORARY ... ENGINE=MEMORY (16MB default limit)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SET SESSION cte_max_recursion_depth = 20000;
CREATE TABLE orders (
  id INT PRIMARY KEY,
  memo VARCHAR(500)
) DEFAULT CHARSET=utf8mb4;
INSERT INTO orders
WITH RECURSIVE n AS (SELECT 1 AS i UNION ALL SELECT i + 1 FROM n WHERE i < 10000)
SELECT i, REPEAT('m', 500) FROM n;

-- [2] Reproduce · run as lab_a · expect ERROR 1114
CREATE TEMPORARY TABLE work_orders (
  id INT,
  memo VARCHAR(500)
) ENGINE=MEMORY DEFAULT CHARSET=utf8mb4;
INSERT INTO work_orders SELECT id, memo FROM orders;
SELECT COUNT(*) AS copied FROM work_orders;

-- [3] Check the cause · run as lab_a
SELECT @@max_heap_table_size, @@default_tmp_storage_engine;
SELECT COUNT(*) AS row_count, SUM(LENGTH(memo)) AS memo_bytes FROM orders;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TEMPORARY TABLE work_orders (
  id INT,
  memo VARCHAR(500)
) DEFAULT CHARSET=utf8mb4;
INSERT INTO work_orders SELECT id, memo FROM orders;
SELECT COUNT(*) AS copied FROM work_orders;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1114 (HY000): The table 'work_orders' is full
+--------+
| copied |
+--------+
|   8320 |
+--------+
1 row in set (0.00 sec)
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 10000 rows affected (0.03 sec)
Records: 10000  Duplicates: 0  Warnings: 0

+--------+
| copied |
+--------+
|  10000 |
+--------+
1 row in set (0.00 sec)
```

## 3. A cache table built with CREATE TABLE ... ENGINE=MEMORY AS SELECT
<a id="3-create-table-as-select-into-memory"></a>

CREATE TABLE orders_cache ENGINE=MEMORY AS SELECT id, memo FROM orders failed with ERROR 1114. The message names the new table, orders_cache.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1114 · A cache table built with CREATE TABLE ... ENGINE=MEMORY AS SELECT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SET SESSION cte_max_recursion_depth = 20000;
CREATE TABLE orders (
  id INT PRIMARY KEY,
  memo VARCHAR(500)
) DEFAULT CHARSET=utf8mb4;
INSERT INTO orders
WITH RECURSIVE n AS (SELECT 1 AS i UNION ALL SELECT i + 1 FROM n WHERE i < 10000)
SELECT i, REPEAT('m', 500) FROM n;

-- [2] Reproduce · run as lab_a · expect ERROR 1114
CREATE TABLE orders_cache ENGINE=MEMORY
AS SELECT id, memo FROM orders;

-- [3] Check the cause · run as lab_a
SHOW TABLES LIKE 'orders_cache';
SELECT @@max_heap_table_size;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET SESSION max_heap_table_size = 64 * 1024 * 1024;
CREATE TABLE orders_cache ENGINE=MEMORY
AS SELECT id, memo FROM orders;
SELECT COUNT(*) AS cached FROM orders_cache;
```

Actual error output:

```
ERROR 1114 (HY000): The table 'orders_cache' is full
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 10000 rows affected (0.04 sec)
Records: 10000  Duplicates: 0  Warnings: 0

+--------+
| cached |
+--------+
|  10000 |
+--------+
1 row in set (0.00 sec)
```

## 4. Converting an InnoDB table with ALTER TABLE ... ENGINE=MEMORY
<a id="4-alter-innodb-table-to-memory"></a>

ALTER TABLE orders ENGINE=MEMORY failed with The table '#sql-…' is full. ALTER copies into a #sql-… work table, so the message does not show the real table name, and the number after it changed on every run.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1114 · Converting an InnoDB table with ALTER TABLE ... ENGINE=MEMORY
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SET SESSION cte_max_recursion_depth = 20000;
CREATE TABLE orders (
  id INT PRIMARY KEY,
  memo VARCHAR(500)
) DEFAULT CHARSET=utf8mb4;
INSERT INTO orders
WITH RECURSIVE n AS (SELECT 1 AS i UNION ALL SELECT i + 1 FROM n WHERE i < 10000)
SELECT i, REPEAT('m', 500) FROM n;

-- [2] Reproduce · run as lab_a · expect ERROR 1114
ALTER TABLE orders ENGINE=MEMORY;

-- [3] Check the cause · run as lab_a
SELECT table_name, engine
FROM information_schema.TABLES
WHERE table_schema = 'lab_a' AND table_name = 'orders';
SELECT COUNT(*) AS row_count, SUM(LENGTH(memo)) AS memo_bytes FROM orders;
SELECT @@max_heap_table_size;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET SESSION information_schema_stats_expiry = 0;
SET SESSION max_heap_table_size = 64 * 1024 * 1024;
ALTER TABLE orders ENGINE=MEMORY;
SELECT table_name, engine, table_rows, data_length, max_data_length
FROM information_schema.TABLES
WHERE table_schema = 'lab_a' AND table_name = 'orders';
```

Actual error output:

```
ERROR 1114 (HY000): The table '#sql-1_f0' is full
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 10000 rows affected (0.03 sec)
Records: 10000  Duplicates: 0  Warnings: 0

+------------+--------+------------+-------------+-----------------+
| TABLE_NAME | ENGINE | TABLE_ROWS | DATA_LENGTH | MAX_DATA_LENGTH |
+------------+--------+------------+-------------+-----------------+
| orders     | MEMORY |      10000 |    20337152 |        66283182 |
+------------+--------+------------+-------------+-----------------+
1 row in set (0.00 sec)
```

## 5. A long VARCHAR in a MEMORY table takes its full width in every row
<a id="5-varchar-stored-at-full-length"></a>

A MEMORY table with note VARCHAR(2000) utf8mb4 and a 1MB limit took only 130 of 1000 two-character 'ok' rows before ERROR 1114.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1114 · A long VARCHAR in a MEMORY table takes its full width in every row
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SET SESSION max_heap_table_size = 1024 * 1024;
CREATE TABLE sess_note (
  id INT PRIMARY KEY,
  note VARCHAR(2000)
) ENGINE=MEMORY DEFAULT CHARSET=utf8mb4;

-- [2] Reproduce · run as lab_a · expect ERROR 1114
INSERT INTO sess_note
WITH RECURSIVE n AS (SELECT 1 AS i UNION ALL SELECT i + 1 FROM n WHERE i < 1000)
SELECT i, 'ok' FROM n;

-- [3] Check the cause · run as lab_a
SET SESSION information_schema_stats_expiry = 0;
SELECT COUNT(*) AS row_count, MAX(LENGTH(note)) AS longest_note FROM sess_note;
SELECT table_rows, avg_row_length, data_length, max_data_length
FROM information_schema.TABLES
WHERE table_schema = 'lab_a' AND table_name = 'sess_note';

-- [4] Fix · run as lab_a
SET SESSION max_heap_table_size = 1024 * 1024;
DELETE FROM sess_note;
ALTER TABLE sess_note MODIFY note VARCHAR(50);

-- [5] After the fix · run as lab_a · expect no error
SET SESSION information_schema_stats_expiry = 0;
INSERT INTO sess_note
WITH RECURSIVE n AS (SELECT 1 AS i UNION ALL SELECT i + 1 FROM n WHERE i < 1000)
SELECT i, 'ok' FROM n;
SELECT table_rows, avg_row_length, data_length, max_data_length
FROM information_schema.TABLES
WHERE table_schema = 'lab_a' AND table_name = 'sess_note';
```

Actual error output:

```
ERROR 1114 (HY000): The table 'sess_note' is full
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1000 rows affected (0.01 sec)
Records: 1000  Duplicates: 0  Warnings: 0

+------------+----------------+-------------+-----------------+
| TABLE_ROWS | AVG_ROW_LENGTH | DATA_LENGTH | MAX_DATA_LENGTH |
+------------+----------------+-------------+-----------------+
|       1000 |            206 |      283472 |          930914 |
+------------+----------------+-------------+-----------------+
1 row in set (0.00 sec)
```

## 6. MAX_ROWS on the MEMORY table is too small
<a id="6-memory-table-max-rows"></a>

The table was created with MAX_ROWS=100. The load stopped with ERROR 1114 after 110 rows.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1114 · MAX_ROWS on the MEMORY table is too small
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE sess_cache (
  id INT PRIMARY KEY,
  payload VARCHAR(200)
) ENGINE=MEMORY MAX_ROWS=100;

-- [2] Reproduce · run as lab_a · expect ERROR 1114
INSERT INTO sess_cache
WITH RECURSIVE n AS (SELECT 1 AS i UNION ALL SELECT i + 1 FROM n WHERE i < 1000)
SELECT i, REPEAT('x', 200) FROM n;

-- [3] Check the cause · run as lab_a
SELECT table_name, engine, table_rows, max_data_length, create_options
FROM information_schema.TABLES
WHERE table_schema = 'lab_a' AND table_name = 'sess_cache';

-- [4] Fix · run as lab_a
ALTER TABLE sess_cache MAX_ROWS=100000;

-- [5] After the fix · run as lab_a · expect no error
SELECT COUNT(*) AS rows_left_from_failed_load FROM sess_cache;
DELETE FROM sess_cache;
INSERT INTO sess_cache
WITH RECURSIVE n AS (SELECT 1 AS i UNION ALL SELECT i + 1 FROM n WHERE i < 1000)
SELECT i, REPEAT('x', 200) FROM n;
SELECT COUNT(*) AS loaded FROM sess_cache;
```

Actual error output:

```
ERROR 1114 (HY000): The table 'sess_cache' is full
```

After the fix:

```
+----------------------------+
| rows_left_from_failed_load |
+----------------------------+
|                        110 |
+----------------------------+
1 row in set (0.00 sec)

Query OK, 110 rows affected (0.00 sec)

Query OK, 1000 rows affected (0.01 sec)
Records: 1000  Duplicates: 0  Warnings: 0

+--------+
| loaded |
+--------+
|   1000 |
+--------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1114](https://errorfixlab.96ssg.com/en/mysql-1114/). Outputs are copied from the verification run, not written by hand.
