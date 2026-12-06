# MySQL ERROR 1072 (42000): Key column 'customer_id' doesn't exist in table

An index or key definition names a column that is not in the table.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1072/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1072/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1072/)

## Causes

1. [Wrong column name in CREATE INDEX](#1-index-column-typo)
2. [PRIMARY KEY on a column not in the column list](#2-primary-key-column-not-defined)
3. [Migration adds the index before the column](#3-index-before-add-column)

## 1. Wrong column name in CREATE INDEX
<a id="1-index-column-typo"></a>

The table has cust_id, but the index was written with customer_id.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1072 · Wrong column name in CREATE INDEX
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, cust_id INT, ordered_at DATETIME);

-- [2] Reproduce · run as lab_a · expect ERROR 1072
CREATE INDEX ix_orders_cust ON orders (customer_id);

-- [3] Check the cause · run as lab_a
SELECT column_name FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'orders' ORDER BY ordinal_position;

-- [4] Fix · run as lab_a
CREATE INDEX ix_orders_cust ON orders (cust_id);

-- [5] After the fix · run as lab_a · expect no error
SHOW INDEX FROM orders WHERE Key_name = 'ix_orders_cust';
```

Actual error output:

```
ERROR 1072 (42000): Key column 'customer_id' doesn't exist in table
```

After the fix:

```
+--------+------------+----------------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
| Table  | Non_unique | Key_name       | Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
+--------+------------+----------------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
| orders |          1 | ix_orders_cust |            1 | cust_id     | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
+--------+------------+----------------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
1 row in set (0.00 sec)
```

## 2. PRIMARY KEY on a column not in the column list
<a id="2-primary-key-column-not-defined"></a>

The column is named id, but PRIMARY KEY (item_id) refers to item_id.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1072 · PRIMARY KEY on a column not in the column list
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1072
CREATE TABLE items (id INT, name VARCHAR(50), PRIMARY KEY (item_id));

-- [2] Fix · run as lab_a
CREATE TABLE items (item_id INT, name VARCHAR(50), PRIMARY KEY (item_id));

-- [3] After the fix · run as lab_a · expect no error
SHOW INDEX FROM items;
```

Actual error output:

```
ERROR 1072 (42000): Key column 'item_id' doesn't exist in table
```

After the fix:

```
+-------+------------+----------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
| Table | Non_unique | Key_name | Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
+-------+------------+----------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
| items |          0 | PRIMARY  |            1 | item_id     | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
+-------+------------+----------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
1 row in set (0.00 sec)
```

## 3. Migration adds the index before the column
<a id="3-index-before-add-column"></a>

ADD INDEX ... (status) runs before status is added, so the column does not exist yet.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1072 · Migration adds the index before the column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, cust_id INT);

-- [2] Reproduce · run as lab_a · expect ERROR 1072
ALTER TABLE orders ADD INDEX ix_orders_status (status);

-- [3] Fix · run as lab_a
ALTER TABLE orders ADD COLUMN status VARCHAR(10), ADD INDEX ix_orders_status (status);

-- [4] After the fix · run as lab_a · expect no error
SHOW INDEX FROM orders WHERE Key_name = 'ix_orders_status';
```

Actual error output:

```
ERROR 1072 (42000): Key column 'status' doesn't exist in table
```

After the fix:

```
+--------+------------+------------------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
| Table  | Non_unique | Key_name         | Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
+--------+------------+------------------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
| orders |          1 | ix_orders_status |            1 | status      | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
+--------+------------+------------------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1072](https://errorfixlab.96ssg.com/en/mysql-1072/). Outputs are copied from the verification run, not written by hand.
