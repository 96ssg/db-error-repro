# MySQL ERROR 1114 (HY000): The table 'sess_cache' is full

The table reached its size limit. For a MEMORY table the limit is set when the table is created or altered.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1114/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1114/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1114/)

## Causes

1. [MEMORY table created while max_heap_table_size was small](#1-memory-table-max-heap-size)
2. [MAX_ROWS on the MEMORY table is too small](#2-memory-table-max-rows)

## 1. MEMORY table created while max_heap_table_size was small
<a id="1-memory-table-max-heap-size"></a>

The table was created in a session with max_heap_table_size = 65536. Loading 1000 rows stopped with ERROR 1114. MEMORY is not transactional, so the 70 rows inserted before the error stayed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1114 · MEMORY table created while max_heap_table_size was small
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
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

Query OK, 70 rows affected (0.00 sec)

Query OK, 1000 rows affected (0.01 sec)
Records: 1000  Duplicates: 0  Warnings: 0

+--------+
| loaded |
+--------+
|   1000 |
+--------+
1 row in set (0.00 sec)
```

## 2. MAX_ROWS on the MEMORY table is too small
<a id="2-memory-table-max-rows"></a>

The table was created with MAX_ROWS=100. The load stopped with ERROR 1114 after 110 rows.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1114 · MAX_ROWS on the MEMORY table is too small
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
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

Query OK, 1000 rows affected (0.00 sec)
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
