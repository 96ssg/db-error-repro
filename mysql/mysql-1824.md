# MySQL ERROR 1824 (HY000): Failed to open the referenced table

The table named after REFERENCES does not exist where MySQL is looking for it.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1824/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1824/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1824/)

## Causes

1. [Typo in the parent table name](#1-parent-name-typo)
2. [The parent table is in another database](#2-parent-in-other-database)
3. [Creating the child table before the parent (dump or script order)](#3-child-created-before-parent)

## 1. Typo in the parent table name
<a id="1-parent-name-typo"></a>

The parent table is customers, but the foreign key says REFERENCES customer (id). The error shows the wrong name: 'customer'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1824 · Typo in the parent table name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50));

-- [2] Reproduce · run as lab_a · expect ERROR 1824
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT,
  FOREIGN KEY (customer_id) REFERENCES customer (id));

-- [3] Check · run as lab_a
SHOW TABLES LIKE 'customer%';

-- [4] After the fix · run as lab_a · expect no error
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT,
  FOREIGN KEY (customer_id) REFERENCES customers (id));
```

Actual error output:

```
ERROR 1824 (HY000): Failed to open the referenced table 'customer'
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)
```

## 2. The parent table is in another database
<a id="2-parent-in-other-database"></a>

customers exists only in master_db. Writing REFERENCES customers (id) while connected to lab_a looks for lab_a.customers, so it is not found.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1824 · The parent table is in another database
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE master_db;
CREATE TABLE master_db.customers (id INT PRIMARY KEY, name VARCHAR(50));
GRANT REFERENCES ON master_db.* TO lab_a;

-- [2] Reproduce · run as lab_a · expect ERROR 1824
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT,
  FOREIGN KEY (customer_id) REFERENCES customers (id));

-- [3] Check · run as lab_a
SELECT table_schema, table_name FROM information_schema.tables WHERE table_name = 'customers';

-- [4] After the fix · run as lab_a · expect no error
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT,
  FOREIGN KEY (customer_id) REFERENCES master_db.customers (id));
```

Actual error output:

```
ERROR 1824 (HY000): Failed to open the referenced table 'customers'
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)
```

## 3. Creating the child table before the parent (dump or script order)
<a id="3-child-created-before-parent"></a>

In a script that creates orders before customers, the foreign key points to a table that does not exist yet. SHOW TABLES returns an empty set.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1824 · Creating the child table before the parent (dump or script order)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1824
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT,
  CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id));

-- [2] Check · run as lab_a
SHOW TABLES;

-- [3] After the fix · run as lab_a · expect no error
SET FOREIGN_KEY_CHECKS = 0;
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT,
  CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id));
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50));
SET FOREIGN_KEY_CHECKS = 1;
SELECT constraint_name, referenced_table_name FROM information_schema.referential_constraints WHERE constraint_schema = 'lab_a';
```

Actual error output:

```
ERROR 1824 (HY000): Failed to open the referenced table 'customers'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.02 sec)

Query OK, 0 rows affected (0.02 sec)

Query OK, 0 rows affected (0.00 sec)

+--------------------+-----------------------+
| CONSTRAINT_NAME    | REFERENCED_TABLE_NAME |
+--------------------+-----------------------+
| fk_orders_customer | customers             |
+--------------------+-----------------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1824](https://errorfixlab.96ssg.com/en/mysql-1824/). Outputs are copied from the verification run, not written by hand.
