# MySQL ERROR 1176 (42000): Key 'idx_cust' doesn't exist in table 'orders'

An index hint names an index that the table doesn't have.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1176/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1176/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1176/)

## Causes

1. [Typo in the index name in FORCE INDEX](#1-hint-name-typo)
2. [The index was dropped or replaced, but the query still has the old hint](#2-index-replaced)
3. [A column name used instead of the index name (primary key is PRIMARY)](#3-column-name-as-index)

## 1. Typo in the index name in FORCE INDEX
<a id="1-hint-name-typo"></a>

The query asked for FORCE INDEX (idx_cust), but the index on cust_id is called idx_orders_cust.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1176 · Typo in the index name in FORCE INDEX
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (order_id INT PRIMARY KEY, cust_id INT, created_at DATE, KEY idx_orders_cust (cust_id));
INSERT INTO orders VALUES (1, 10, '2026-11-01'), (2, 20, '2026-11-02'), (3, 10, '2026-11-03');

-- [2] Reproduce · run as lab_a · expect ERROR 1176
SELECT order_id FROM orders FORCE INDEX (idx_cust) WHERE cust_id = 10;

-- [3] Check the cause · run as lab_a
SELECT index_name, column_name FROM information_schema.statistics
 WHERE table_schema = DATABASE() AND table_name = 'orders'
 ORDER BY index_name, seq_in_index;

-- [4] Check · run as lab_a
EXPLAIN FORMAT=TREE SELECT order_id FROM orders FORCE INDEX (idx_orders_cust) WHERE cust_id = 10\G

-- [5] After the fix · run as lab_a · expect no error
SELECT order_id FROM orders FORCE INDEX (idx_orders_cust) WHERE cust_id = 10;
```

Actual error output:

```
ERROR 1176 (42000): Key 'idx_cust' doesn't exist in table 'orders'
```

After the fix:

```
+----------+
| order_id |
+----------+
|        1 |
|        3 |
+----------+
2 rows in set (0.00 sec)
```

## 2. The index was dropped or replaced, but the query still has the old hint
<a id="2-index-replaced"></a>

idx_orders_cust was replaced by a composite index ix_cust_created (cust_id, created_at). The application query still says USE INDEX (idx_orders_cust), so it fails right after the index change.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1176 · The index was dropped or replaced, but the query still has the old hint
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (order_id INT PRIMARY KEY, cust_id INT, created_at DATE, KEY idx_orders_cust (cust_id));
INSERT INTO orders VALUES (1, 10, '2026-11-01'), (2, 20, '2026-11-02'), (3, 10, '2026-11-03');
ALTER TABLE orders DROP INDEX idx_orders_cust, ADD INDEX ix_cust_created (cust_id, created_at);

-- [2] Reproduce · run as lab_a · expect ERROR 1176
SELECT order_id FROM orders USE INDEX (idx_orders_cust) WHERE cust_id = 10 ORDER BY created_at;

-- [3] Check the cause · run as lab_a
SELECT index_name, column_name FROM information_schema.statistics
 WHERE table_schema = DATABASE() AND table_name = 'orders'
 ORDER BY index_name, seq_in_index;

-- [4] Check · run as lab_a
EXPLAIN FORMAT=TREE SELECT order_id FROM orders WHERE cust_id = 10 ORDER BY created_at\G

-- [5] After the fix · run as lab_a · expect no error
SELECT order_id FROM orders WHERE cust_id = 10 ORDER BY created_at;
```

Actual error output:

```
ERROR 1176 (42000): Key 'idx_orders_cust' doesn't exist in table 'orders'
```

After the fix:

```
+----------+
| order_id |
+----------+
|        1 |
|        3 |
+----------+
2 rows in set (0.00 sec)
```

## 3. A column name used instead of the index name (primary key is PRIMARY)
<a id="3-column-name-as-index"></a>

FORCE INDEX (order_id) uses the column name. Hints take index names, and the primary key index is always named PRIMARY.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1176 · A column name used instead of the index name (primary key is PRIMARY)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (order_id INT PRIMARY KEY, cust_id INT, created_at DATE, KEY idx_orders_cust (cust_id));
INSERT INTO orders VALUES (1, 10, '2026-11-01'), (2, 20, '2026-11-02'), (3, 10, '2026-11-03');

-- [2] Reproduce · run as lab_a · expect ERROR 1176
SELECT order_id, cust_id FROM orders FORCE INDEX (order_id) WHERE order_id BETWEEN 1 AND 2;

-- [3] Check the cause · run as lab_a
SELECT index_name, column_name FROM information_schema.statistics
 WHERE table_schema = DATABASE() AND table_name = 'orders'
 ORDER BY index_name, seq_in_index;

-- [4] Check · run as lab_a
EXPLAIN FORMAT=TREE SELECT order_id, cust_id FROM orders FORCE INDEX (PRIMARY) WHERE order_id BETWEEN 1 AND 2\G

-- [5] After the fix · run as lab_a · expect no error
SELECT order_id, cust_id FROM orders FORCE INDEX (PRIMARY) WHERE order_id BETWEEN 1 AND 2;
```

Actual error output:

```
ERROR 1176 (42000): Key 'order_id' doesn't exist in table 'orders'
```

After the fix:

```
+----------+---------+
| order_id | cust_id |
+----------+---------+
|        1 |      10 |
|        2 |      20 |
+----------+---------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1176](https://errorfixlab.96ssg.com/en/mysql-1176/). Outputs are copied from the verification run, not written by hand.
