# MySQL ERROR 1068 (42000): Multiple primary key defined

The statement would give the table a second primary key; a table can have only one.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1068/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1068/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1068/)

## Causes

1. [PRIMARY KEY written on two columns in CREATE TABLE](#1-primary-key-on-two-columns)
2. [ALTER TABLE MODIFY id ... AUTO_INCREMENT PRIMARY KEY when id is already the key](#2-modify-column-with-primary-key-again)
3. [ADD PRIMARY KEY on a table that already has one](#3-add-primary-key-when-one-exists)

## 1. PRIMARY KEY written on two columns in CREATE TABLE
<a id="1-primary-key-on-two-columns"></a>

CREATE TABLE order_items (order_id INT PRIMARY KEY, line_no INT PRIMARY KEY, ...) failed with Multiple primary key defined. Each column-level PRIMARY KEY is a separate key.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1068 · PRIMARY KEY written on two columns in CREATE TABLE
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1068
CREATE TABLE order_items (order_id INT PRIMARY KEY, line_no INT PRIMARY KEY, product VARCHAR(50));

-- [2] Fix · run as lab_a
CREATE TABLE order_items (order_id INT, line_no INT, product VARCHAR(50), PRIMARY KEY (order_id, line_no));

-- [3] After the fix · run as lab_a · expect no error
SELECT constraint_name, column_name, ordinal_position FROM information_schema.key_column_usage WHERE table_schema = 'lab_a' AND table_name = 'order_items' ORDER BY ordinal_position;
```

Actual error output:

```
ERROR 1068 (42000): Multiple primary key defined
```

After the fix:

```
+-----------------+-------------+------------------+
| CONSTRAINT_NAME | COLUMN_NAME | ORDINAL_POSITION |
+-----------------+-------------+------------------+
| PRIMARY         | order_id    |                1 |
| PRIMARY         | line_no     |                2 |
+-----------------+-------------+------------------+
2 rows in set (0.00 sec)
```

## 2. ALTER TABLE MODIFY id ... AUTO_INCREMENT PRIMARY KEY when id is already the key
<a id="2-modify-column-with-primary-key-again"></a>

customers.id was already the primary key. Adding AUTO_INCREMENT with ALTER TABLE customers MODIFY id INT NOT NULL AUTO_INCREMENT PRIMARY KEY failed with 1068, because PRIMARY KEY in MODIFY asks for a new key.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1068 · ALTER TABLE MODIFY id ... AUTO_INCREMENT PRIMARY KEY when id is already the key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT NOT NULL PRIMARY KEY, name VARCHAR(50));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');

-- [2] Reproduce · run as lab_a · expect ERROR 1068
ALTER TABLE customers MODIFY id INT NOT NULL AUTO_INCREMENT PRIMARY KEY;

-- [3] Check · run as lab_a
SHOW KEYS FROM customers WHERE Key_name = 'PRIMARY';

-- [4] Fix · run as lab_a
ALTER TABLE customers MODIFY id INT NOT NULL AUTO_INCREMENT;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO customers (name) VALUES ('Park');
SELECT * FROM customers;
```

Actual error output:

```
ERROR 1068 (42000): Multiple primary key defined
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+------+
| id | name |
+----+------+
|  1 | Kim  |
|  2 | Lee  |
|  3 | Park |
+----+------+
3 rows in set (0.00 sec)
```

## 3. ADD PRIMARY KEY on a table that already has one
<a id="3-add-primary-key-when-one-exists"></a>

order_items had a primary key on id. ALTER TABLE order_items ADD PRIMARY KEY (order_id, line_no) failed with 1068.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1068 · ADD PRIMARY KEY on a table that already has one
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE order_items (id INT NOT NULL PRIMARY KEY, order_id INT NOT NULL, line_no INT NOT NULL);
INSERT INTO order_items VALUES (1, 10, 1), (2, 10, 2), (3, 11, 1);

-- [2] Reproduce · run as lab_a · expect ERROR 1068
ALTER TABLE order_items ADD PRIMARY KEY (order_id, line_no);

-- [3] Check · run as lab_a
SHOW KEYS FROM order_items WHERE Key_name = 'PRIMARY';

-- [4] Fix · run as lab_a
ALTER TABLE order_items DROP PRIMARY KEY, ADD PRIMARY KEY (order_id, line_no);

-- [5] After the fix · run as lab_a · expect no error
SELECT column_name, seq_in_index FROM information_schema.statistics WHERE table_schema = 'lab_a' AND table_name = 'order_items' AND index_name = 'PRIMARY' ORDER BY seq_in_index;
```

Actual error output:

```
ERROR 1068 (42000): Multiple primary key defined
```

After the fix:

```
+-------------+--------------+
| COLUMN_NAME | SEQ_IN_INDEX |
+-------------+--------------+
| order_id    |            1 |
| line_no     |            2 |
+-------------+--------------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1068](https://errorfixlab.96ssg.com/en/mysql-1068/). Outputs are copied from the verification run, not written by hand.
