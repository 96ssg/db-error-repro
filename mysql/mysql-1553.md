# MySQL ERROR 1553 (HY000): Cannot drop index: needed in a foreign key constraint

A foreign key needs an index on its columns, and the index you are dropping is the one it uses.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1553/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1553/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1553/)

## Causes

1. [Dropping the index MySQL created for the foreign key](#1-drop-fk-index)
2. [Dropping a composite index the foreign key is using](#2-replace-composite-index)
3. [Dropping the parent's unique key that a child references](#3-drop-parent-unique-key)

## 1. Dropping the index MySQL created for the foreign key
<a id="1-drop-fk-index"></a>

When you add a foreign key without an index, MySQL creates one with the constraint's name, here fk_orders_customer. Dropping that index while the foreign key exists fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1553 · Dropping the index MySQL created for the foreign key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT,
  CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id));

-- [2] Reproduce · run as lab_a · expect ERROR 1553
ALTER TABLE orders DROP INDEX fk_orders_customer;

-- [3] Check · run as lab_a
SELECT index_name, column_name FROM information_schema.statistics WHERE table_schema = 'lab_a' AND table_name = 'orders' ORDER BY index_name;

-- [4] Fix · run as lab_a
ALTER TABLE orders DROP FOREIGN KEY fk_orders_customer;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE orders DROP INDEX fk_orders_customer;
```

Actual error output:

```
ERROR 1553 (HY000): Cannot drop index 'fk_orders_customer': needed in a foreign key constraint
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0
```

## 2. Dropping a composite index the foreign key is using
<a id="2-replace-composite-index"></a>

idx_cust_date (customer_id, order_date) starts with customer_id, so the foreign key uses it and MySQL did not create a separate one. Dropping it to replace it with another index gives 1553.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1553 · Dropping a composite index the foreign key is using
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, order_date DATE,
  KEY idx_cust_date (customer_id, order_date),
  CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id));

-- [2] Reproduce · run as lab_a · expect ERROR 1553
ALTER TABLE orders DROP INDEX idx_cust_date;

-- [3] Fix · run as lab_a
CREATE INDEX idx_customer ON orders (customer_id);

-- [4] After the fix · run as lab_a · expect no error
ALTER TABLE orders DROP INDEX idx_cust_date;
SELECT index_name, column_name FROM information_schema.statistics WHERE table_schema = 'lab_a' AND table_name = 'orders' ORDER BY index_name;
```

Actual error output:

```
ERROR 1553 (HY000): Cannot drop index 'idx_cust_date': needed in a foreign key constraint
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0

+--------------+-------------+
| INDEX_NAME   | COLUMN_NAME |
+--------------+-------------+
| idx_customer | customer_id |
| PRIMARY      | id          |
+--------------+-------------+
2 rows in set (0.00 sec)
```

## 3. Dropping the parent's unique key that a child references
<a id="3-drop-parent-unique-key"></a>

login_log.email references users.email, which is backed by the unique key uq_email. 1553 also applies on the parent side, so ALTER TABLE users DROP INDEX uq_email fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1553 · Dropping the parent's unique key that a child references
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, email VARCHAR(100), UNIQUE KEY uq_email (email));
CREATE TABLE login_log (id INT PRIMARY KEY, email VARCHAR(100),
  CONSTRAINT fk_log_email FOREIGN KEY (email) REFERENCES users (email));

-- [2] Reproduce · run as lab_a · expect ERROR 1553
ALTER TABLE users DROP INDEX uq_email;

-- [3] Check · run as lab_a
SELECT table_name, constraint_name, referenced_column_name FROM information_schema.key_column_usage WHERE referenced_table_name = 'users';

-- [4] Fix · run as lab_a
ALTER TABLE login_log DROP FOREIGN KEY fk_log_email;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE users DROP INDEX uq_email;
```

Actual error output:

```
ERROR 1553 (HY000): Cannot drop index 'uq_email': needed in a foreign key constraint
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0
```

---
Source: [ErrorFixLab — 1553](https://errorfixlab.96ssg.com/en/mysql-1553/). Outputs are copied from the verification run, not written by hand.
