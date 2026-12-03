# MySQL ERROR 1138 (22004): Invalid use of NULL value

ALTER TABLE tried to make a column NOT NULL while some rows still have NULL in it.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1138/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1138/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1138/)

## Causes

1. [MODIFY column NOT NULL while NULL rows exist](#1-modify-not-null-with-nulls)
2. [ADD PRIMARY KEY on a column with NULL](#2-add-primary-key-with-nulls)

## 1. MODIFY column NOT NULL while NULL rows exist
<a id="1-modify-not-null-with-nulls"></a>

customers.phone had NULL for Lee and Park. ALTER TABLE customers MODIFY phone VARCHAR(20) NOT NULL failed with ERROR 1138.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1138 · MODIFY column NOT NULL while NULL rows exist
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(30), phone VARCHAR(20));
INSERT INTO customers VALUES (1, 'Kim', '010-1111-2222'), (2, 'Lee', NULL), (3, 'Park', NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1138
ALTER TABLE customers MODIFY phone VARCHAR(20) NOT NULL;

-- [3] Check · run as lab_a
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

## 2. ADD PRIMARY KEY on a column with NULL
<a id="2-add-primary-key-with-nulls"></a>

Primary key columns are always NOT NULL. order_items had a row with line_no NULL (order 101, paper), so ALTER TABLE order_items ADD PRIMARY KEY (order_id, line_no) failed with ERROR 1138.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1138 · ADD PRIMARY KEY on a column with NULL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE order_items (order_id INT, line_no INT, item VARCHAR(20));
INSERT INTO order_items VALUES (100, 1, 'pen'), (100, 2, 'ink'), (101, NULL, 'paper');

-- [2] Reproduce · run as lab_a · expect ERROR 1138
ALTER TABLE order_items ADD PRIMARY KEY (order_id, line_no);

-- [3] Check · run as lab_a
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
Query OK, 0 rows affected (0.03 sec)
Records: 0  Duplicates: 0  Warnings: 0

+-------------+------------+----------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
| Table       | Non_unique | Key_name | Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
+-------------+------------+----------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
| order_items |          0 | PRIMARY  |            1 | order_id    | A         |           2 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| order_items |          0 | PRIMARY  |            2 | line_no     | A         |           3 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
+-------------+------------+----------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1138](https://errorfixlab.96ssg.com/en/mysql-1138/). Outputs are copied from the verification run, not written by hand.
