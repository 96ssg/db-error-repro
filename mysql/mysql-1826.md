# MySQL ERROR 1826 (HY000): Duplicate foreign key constraint name

Foreign key names must be unique in the whole database, not just in one table.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-26

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1826/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1826/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1826/)

## Causes

1. [Another table already uses the same FK name](#1-same-fk-name-other-table)
2. [A migration adds the same FK a second time](#2-migration-adds-fk-again)
3. [DROP and ADD with the same name in one ALTER TABLE](#3-drop-and-add-in-one-alter)
4. [A table renamed to orders_old still owns the name](#4-renamed-old-table-keeps-name)
5. [The names differ only in upper and lower case](#5-name-differs-only-in-case)
6. [An unnamed foreign key gets a name that is already used](#6-auto-name-already-taken)
7. [RENAME TABLE moves a table into a database that has the name](#7-rename-table-into-other-database)

## 1. Another table already uses the same FK name
<a id="1-same-fk-name-other-table"></a>

orders has a foreign key named fk_cust. A new table invoices was created with CONSTRAINT fk_cust as well, and MySQL rejected it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1826 · Another table already uses the same FK name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE orders (
  id INT PRIMARY KEY,
  cust_id INT,
  CONSTRAINT fk_cust FOREIGN KEY (cust_id) REFERENCES customers (id)
);

-- [2] Reproduce · run as lab_a · expect ERROR 1826
CREATE TABLE invoices (
  id INT PRIMARY KEY,
  cust_id INT,
  CONSTRAINT fk_cust FOREIGN KEY (cust_id) REFERENCES customers (id)
);

-- [3] Check the cause · run as lab_a
SELECT table_name, constraint_name FROM information_schema.table_constraints
WHERE constraint_schema = 'lab_a' AND constraint_type = 'FOREIGN KEY';

-- [4] Fix · run as lab_a
CREATE TABLE invoices (
  id INT PRIMARY KEY,
  cust_id INT,
  CONSTRAINT fk_invoices_cust FOREIGN KEY (cust_id) REFERENCES customers (id)
);

-- [5] After the fix · run as lab_a · expect no error
SELECT table_name, constraint_name FROM information_schema.table_constraints
WHERE constraint_schema = 'lab_a' AND constraint_type = 'FOREIGN KEY'
ORDER BY table_name;
```

Actual error output:

```
ERROR 1826 (HY000): Duplicate foreign key constraint name 'fk_cust'
```

After the fix:

```
+------------+------------------+
| TABLE_NAME | CONSTRAINT_NAME  |
+------------+------------------+
| invoices   | fk_invoices_cust |
| orders     | fk_cust          |
+------------+------------------+
2 rows in set (0.00 sec)
```

## 2. A migration adds the same FK a second time
<a id="2-migration-adds-fk-again"></a>

fk_orders_cust was already on orders. Running the same ALTER TABLE ... ADD CONSTRAINT fk_orders_cust again, for example to add ON DELETE CASCADE, gave ERROR 1826.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1826 · A migration adds the same FK a second time
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE orders (id INT PRIMARY KEY, cust_id INT);
ALTER TABLE orders ADD CONSTRAINT fk_orders_cust FOREIGN KEY (cust_id) REFERENCES customers (id);

-- [2] Reproduce · run as lab_a · expect ERROR 1826
ALTER TABLE orders ADD CONSTRAINT fk_orders_cust FOREIGN KEY (cust_id) REFERENCES customers (id);

-- [3] Check the cause · run as lab_a
SELECT constraint_name, table_name, referenced_table_name
FROM information_schema.referential_constraints
WHERE constraint_schema = 'lab_a';

-- [4] Fix · run as lab_a
ALTER TABLE orders DROP FOREIGN KEY fk_orders_cust;
ALTER TABLE orders ADD CONSTRAINT fk_orders_cust FOREIGN KEY (cust_id) REFERENCES customers (id) ON DELETE CASCADE;

-- [5] After the fix · run as lab_a · expect no error
SELECT constraint_name, delete_rule FROM information_schema.referential_constraints
WHERE constraint_schema = 'lab_a';
```

Actual error output:

```
ERROR 1826 (HY000): Duplicate foreign key constraint name 'fk_orders_cust'
```

After the fix:

```
+-----------------+-------------+
| CONSTRAINT_NAME | DELETE_RULE |
+-----------------+-------------+
| fk_orders_cust  | CASCADE     |
+-----------------+-------------+
1 row in set (0.00 sec)
```

## 3. DROP and ADD with the same name in one ALTER TABLE
<a id="3-drop-and-add-in-one-alter"></a>

Putting DROP FOREIGN KEY and ADD CONSTRAINT in one statement looks safe, but MySQL still sees fk_orders_cust as taken and rejects the whole statement.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1826 · DROP and ADD with the same name in one ALTER TABLE
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE orders (
  id INT PRIMARY KEY,
  cust_id INT,
  CONSTRAINT fk_orders_cust FOREIGN KEY (cust_id) REFERENCES customers (id)
);

-- [2] Reproduce · run as lab_a · expect ERROR 1826
ALTER TABLE orders
  DROP FOREIGN KEY fk_orders_cust,
  ADD CONSTRAINT fk_orders_cust FOREIGN KEY (cust_id) REFERENCES customers (id) ON DELETE CASCADE;

-- [3] Check the cause · run as lab_a
SELECT constraint_name, delete_rule FROM information_schema.referential_constraints
WHERE constraint_schema = 'lab_a';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE orders
  DROP FOREIGN KEY fk_orders_cust,
  ADD CONSTRAINT fk_orders_cust_cascade FOREIGN KEY (cust_id) REFERENCES customers (id) ON DELETE CASCADE;
SELECT constraint_name, delete_rule FROM information_schema.referential_constraints
WHERE constraint_schema = 'lab_a';
```

Actual error output:

```
ERROR 1826 (HY000): Duplicate foreign key constraint name 'fk_orders_cust'
```

After the fix:

```
Query OK, 0 rows affected (0.04 sec)
Records: 0  Duplicates: 0  Warnings: 0

+------------------------+-------------+
| CONSTRAINT_NAME        | DELETE_RULE |
+------------------------+-------------+
| fk_orders_cust_cascade | CASCADE     |
+------------------------+-------------+
1 row in set (0.00 sec)
```

## 4. A table renamed to orders_old still owns the name
<a id="4-renamed-old-table-keeps-name"></a>

orders was renamed to orders_old and then created again from the same script. The rename did not change the foreign key name.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1826 · A table renamed to orders_old still owns the name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE orders (
  id INT PRIMARY KEY,
  cust_id INT,
  CONSTRAINT fk_orders_cust FOREIGN KEY (cust_id) REFERENCES customers (id)
);
RENAME TABLE orders TO orders_old;

-- [2] Reproduce · run as lab_a · expect ERROR 1826
CREATE TABLE orders (
  id BIGINT PRIMARY KEY,
  cust_id INT,
  CONSTRAINT fk_orders_cust FOREIGN KEY (cust_id) REFERENCES customers (id)
);

-- [3] Check the cause · run as lab_a
SELECT table_name, constraint_name FROM information_schema.table_constraints
WHERE constraint_schema = 'lab_a' AND constraint_type = 'FOREIGN KEY'
ORDER BY table_name;

-- [4] Fix · run as lab_a
ALTER TABLE orders_old DROP FOREIGN KEY fk_orders_cust;

-- [5] After the fix · run as lab_a · expect no error
CREATE TABLE orders (
  id BIGINT PRIMARY KEY,
  cust_id INT,
  CONSTRAINT fk_orders_cust FOREIGN KEY (cust_id) REFERENCES customers (id)
);
SELECT table_name, constraint_name FROM information_schema.table_constraints
WHERE constraint_schema = 'lab_a' AND constraint_type = 'FOREIGN KEY'
ORDER BY table_name;
```

Actual error output:

```
ERROR 1826 (HY000): Duplicate foreign key constraint name 'fk_orders_cust'
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

+------------+-----------------+
| TABLE_NAME | CONSTRAINT_NAME |
+------------+-----------------+
| orders     | fk_orders_cust  |
+------------+-----------------+
1 row in set (0.00 sec)
```

## 5. The names differ only in upper and lower case
<a id="5-name-differs-only-in-case"></a>

FK_Customer and fk_customer count as the same name, although they belong to different tables.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1826 · The names differ only in upper and lower case
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE orders (
  id INT PRIMARY KEY,
  cust_id INT,
  CONSTRAINT fk_customer FOREIGN KEY (cust_id) REFERENCES customers (id)
);
CREATE TABLE refunds (id INT PRIMARY KEY, cust_id INT);

-- [2] Reproduce · run as lab_a · expect ERROR 1826
ALTER TABLE refunds ADD CONSTRAINT FK_Customer FOREIGN KEY (cust_id) REFERENCES customers (id);

-- [3] Check the cause · run as lab_a
SELECT table_name, constraint_name FROM information_schema.referential_constraints
WHERE constraint_schema = 'lab_a' AND LOWER(constraint_name) = LOWER('FK_Customer');

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE refunds ADD CONSTRAINT fk_refunds_customer FOREIGN KEY (cust_id) REFERENCES customers (id);
SELECT table_name, constraint_name FROM information_schema.table_constraints
WHERE constraint_schema = 'lab_a' AND constraint_type = 'FOREIGN KEY'
ORDER BY table_name;
```

Actual error output:

```
ERROR 1826 (HY000): Duplicate foreign key constraint name 'FK_Customer'
```

After the fix:

```
Query OK, 0 rows affected (0.04 sec)
Records: 0  Duplicates: 0  Warnings: 0

+------------+---------------------+
| TABLE_NAME | CONSTRAINT_NAME     |
+------------+---------------------+
| orders     | fk_customer         |
| refunds    | fk_refunds_customer |
+------------+---------------------+
2 rows in set (0.00 sec)
```

## 6. An unnamed foreign key gets a name that is already used
<a id="6-auto-name-already-taken"></a>

The CREATE TABLE for orders has no constraint name at all. MySQL generates orders_ibfk_1, and that exact name was given to a key on payments by hand.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1826 · An unnamed foreign key gets a name that is already used
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE payments (
  id INT PRIMARY KEY,
  cust_id INT,
  CONSTRAINT orders_ibfk_1 FOREIGN KEY (cust_id) REFERENCES customers (id)
);

-- [2] Reproduce · run as lab_a · expect ERROR 1826
CREATE TABLE orders (
  id INT PRIMARY KEY,
  cust_id INT,
  FOREIGN KEY (cust_id) REFERENCES customers (id)
);

-- [3] Check the cause · run as lab_a
SELECT table_name, constraint_name FROM information_schema.table_constraints
WHERE constraint_schema = 'lab_a' AND constraint_type = 'FOREIGN KEY'
ORDER BY table_name;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE orders (
  id INT PRIMARY KEY,
  cust_id INT,
  CONSTRAINT fk_orders_cust FOREIGN KEY (cust_id) REFERENCES customers (id)
);
SELECT table_name, constraint_name FROM information_schema.table_constraints
WHERE constraint_schema = 'lab_a' AND constraint_type = 'FOREIGN KEY'
ORDER BY table_name;
```

Actual error output:

```
ERROR 1826 (HY000): Duplicate foreign key constraint name 'orders_ibfk_1'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+------------+-----------------+
| TABLE_NAME | CONSTRAINT_NAME |
+------------+-----------------+
| orders     | fk_orders_cust  |
| payments   | orders_ibfk_1   |
+------------+-----------------+
2 rows in set (0.01 sec)
```

## 7. RENAME TABLE moves a table into a database that has the name
<a id="7-rename-table-into-other-database"></a>

archive.invoices and shop.orders both use fk_cust. That is fine while they are in different databases, but moving invoices into shop fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1826 · RENAME TABLE moves a table into a database that has the name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-26
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE DATABASE archive;
CREATE TABLE shop.customers (id INT PRIMARY KEY);
CREATE TABLE shop.orders (id INT PRIMARY KEY, cust_id INT,
  CONSTRAINT fk_cust FOREIGN KEY (cust_id) REFERENCES shop.customers (id));
CREATE TABLE archive.invoices (id INT PRIMARY KEY, cust_id INT,
  CONSTRAINT fk_cust FOREIGN KEY (cust_id) REFERENCES shop.customers (id));

-- [2] Reproduce · run as root · expect ERROR 1826
RENAME TABLE archive.invoices TO shop.invoices;

-- [3] Check the cause · run as root
SELECT constraint_schema, table_name, constraint_name
FROM information_schema.referential_constraints
WHERE constraint_schema IN ('shop', 'archive') ORDER BY constraint_schema;

-- [4] Fix · run as root
ALTER TABLE archive.invoices DROP FOREIGN KEY fk_cust;
ALTER TABLE archive.invoices ADD CONSTRAINT fk_invoices_cust FOREIGN KEY (cust_id) REFERENCES shop.customers (id);

-- [5] After the fix · run as root · expect no error
RENAME TABLE archive.invoices TO shop.invoices;
SELECT constraint_schema, table_name, constraint_name
FROM information_schema.referential_constraints
WHERE constraint_schema IN ('shop', 'archive') ORDER BY table_name;
```

Actual error output:

```
ERROR 1826 (HY000): Duplicate foreign key constraint name 'fk_cust'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+-------------------+------------+------------------+
| CONSTRAINT_SCHEMA | TABLE_NAME | CONSTRAINT_NAME  |
+-------------------+------------+------------------+
| shop              | invoices   | fk_invoices_cust |
| shop              | orders     | fk_cust          |
+-------------------+------------+------------------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1826](https://errorfixlab.96ssg.com/en/mysql-1826/). Outputs are copied from the verification run, not written by hand.
