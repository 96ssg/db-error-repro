# MySQL ERROR 1075 (42000): Incorrect table definition; there can be only one auto column and it must be defined as a key

The AUTO_INCREMENT column is not (or would no longer be) the first column of any index.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1075/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1075/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1075/)

## Causes

1. [AUTO_INCREMENT in CREATE TABLE without PRIMARY KEY](#1-auto-increment-without-key)
2. [ALTER TABLE MODIFY ... AUTO_INCREMENT on a column with no key](#2-modify-add-auto-increment-to-non-key)
3. [Moving the primary key off the AUTO_INCREMENT column](#3-drop-primary-key-of-auto-column)

## 1. AUTO_INCREMENT in CREATE TABLE without PRIMARY KEY
<a id="1-auto-increment-without-key"></a>

CREATE TABLE orders (id INT AUTO_INCREMENT, order_no VARCHAR(20), amount DECIMAL(10,2)) failed with ERROR 1075. The id column had AUTO_INCREMENT but no key.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1075 · AUTO_INCREMENT in CREATE TABLE without PRIMARY KEY
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1075
CREATE TABLE orders (id INT AUTO_INCREMENT, order_no VARCHAR(20), amount DECIMAL(10,2));

-- [2] Fix · run as lab_a
CREATE TABLE orders (id INT AUTO_INCREMENT PRIMARY KEY, order_no VARCHAR(20), amount DECIMAL(10,2));

-- [3] After the fix · run as lab_a · expect no error
INSERT INTO orders (order_no, amount) VALUES ('A-001', 100.00), ('A-002', 70.00);
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1075 (42000): Incorrect table definition; there can be only one auto column and it must be defined as a key
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+----------+--------+
| id | order_no | amount |
+----+----------+--------+
|  1 | A-001    | 100.00 |
|  2 | A-002    |  70.00 |
+----+----------+--------+
2 rows in set (0.00 sec)
```

## 2. ALTER TABLE MODIFY ... AUTO_INCREMENT on a column with no key
<a id="2-modify-add-auto-increment-to-non-key"></a>

customers had id INT NOT NULL but no key. ALTER TABLE customers MODIFY id INT NOT NULL AUTO_INCREMENT failed with 1075.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1075 · ALTER TABLE MODIFY ... AUTO_INCREMENT on a column with no key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT NOT NULL, name VARCHAR(50));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');

-- [2] Reproduce · run as lab_a · expect ERROR 1075
ALTER TABLE customers MODIFY id INT NOT NULL AUTO_INCREMENT;

-- [3] Check · run as lab_a
SHOW KEYS FROM customers;

-- [4] Fix · run as lab_a
ALTER TABLE customers MODIFY id INT NOT NULL AUTO_INCREMENT PRIMARY KEY;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO customers (name) VALUES ('Park');
SELECT * FROM customers;
```

Actual error output:

```
ERROR 1075 (42000): Incorrect table definition; there can be only one auto column and it must be defined as a key
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+------+
| id | name |
+----+------+
|  1 | Kim  |
|  2 | Lee  |
|  3 | Park |
+----+------+
3 rows in set (0.00 sec)
```

## 3. Moving the primary key off the AUTO_INCREMENT column
<a id="3-drop-primary-key-of-auto-column"></a>

order_items.id was AUTO_INCREMENT PRIMARY KEY. Changing the primary key to (order_id, line_no) with ALTER TABLE order_items DROP PRIMARY KEY, ADD PRIMARY KEY (order_id, line_no) failed with 1075, because id would be left without a key.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1075 · Moving the primary key off the AUTO_INCREMENT column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE order_items (id INT AUTO_INCREMENT PRIMARY KEY, order_id INT NOT NULL, line_no INT NOT NULL);
INSERT INTO order_items (order_id, line_no) VALUES (10, 1), (10, 2), (11, 1);

-- [2] Reproduce · run as lab_a · expect ERROR 1075
ALTER TABLE order_items DROP PRIMARY KEY, ADD PRIMARY KEY (order_id, line_no);

-- [3] Fix · run as lab_a
ALTER TABLE order_items DROP PRIMARY KEY, ADD PRIMARY KEY (order_id, line_no), ADD UNIQUE KEY uk_order_items_id (id);

-- [4] After the fix · run as lab_a · expect no error
INSERT INTO order_items (order_id, line_no) VALUES (11, 2);
SHOW KEYS FROM order_items;
```

Actual error output:

```
ERROR 1075 (42000): Incorrect table definition; there can be only one auto column and it must be defined as a key
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+-------------+------------+-------------------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
| Table       | Non_unique | Key_name          | Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
+-------------+------------+-------------------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
| order_items |          0 | PRIMARY           |            1 | order_id    | A         |           2 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| order_items |          0 | PRIMARY           |            2 | line_no     | A         |           3 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| order_items |          0 | uk_order_items_id |            1 | id          | A         |           3 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
+-------------+------------+-------------------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
3 rows in set (0.01 sec)
```

---
Source: [ErrorFixLab — 1075](https://errorfixlab.96ssg.com/en/mysql-1075/). Outputs are copied from the verification run, not written by hand.
