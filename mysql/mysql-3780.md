# MySQL ERROR 3780 (HY000): Referencing column and referenced column in foreign key constraint are incompatible

The child column and the parent column of the foreign key have different types (size, signedness or character set).

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-3780/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-3780/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-3780/)

## Causes

1. [INT child column referencing a BIGINT primary key](#1-int-vs-bigint)
2. [Signed INT referencing an INT UNSIGNED primary key](#2-unsigned-mismatch)
3. [String columns with different character sets (old latin1 table, new utf8mb4 table)](#3-charset-mismatch)

## 1. INT child column referencing a BIGINT primary key
<a id="1-int-vs-bigint"></a>

customers.id is BIGINT AUTO_INCREMENT, but orders.customer_id was created as INT. Adding the FK with ALTER TABLE fails. The check shows bigint and int side by side.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3780 · INT child column referencing a BIGINT primary key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id BIGINT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT);

-- [2] Reproduce · run as lab_a · expect ERROR 3780
ALTER TABLE orders ADD CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id);

-- [3] Check · run as lab_a
SELECT table_name, column_name, column_type FROM information_schema.columns WHERE table_schema = 'lab_a' AND ((table_name = 'customers' AND column_name = 'id') OR (table_name = 'orders' AND column_name = 'customer_id'));

-- [4] Fix · run as lab_a
ALTER TABLE orders MODIFY customer_id BIGINT;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE orders ADD CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id);
```

Actual error output:

```
ERROR 3780 (HY000): Referencing column 'customer_id' and referenced column 'id' in foreign key constraint 'fk_orders_customer' are incompatible.
```

After the fix:

```
Query OK, 0 rows affected (0.04 sec)
Records: 0  Duplicates: 0  Warnings: 0
```

## 2. Signed INT referencing an INT UNSIGNED primary key
<a id="2-unsigned-mismatch"></a>

categories.id is int unsigned, and the new products.category_id is plain INT. Both are 4-byte integers, but signed and unsigned are different types for a foreign key.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3780 · Signed INT referencing an INT UNSIGNED primary key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE categories (id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY, name VARCHAR(50));

-- [2] Reproduce · run as lab_a · expect ERROR 3780
CREATE TABLE products (id INT PRIMARY KEY, category_id INT, FOREIGN KEY (category_id) REFERENCES categories (id));

-- [3] Check · run as lab_a
SELECT column_name, column_type FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'categories' AND column_name = 'id';

-- [4] After the fix · run as lab_a · expect no error
CREATE TABLE products (id INT PRIMARY KEY, category_id INT UNSIGNED, FOREIGN KEY (category_id) REFERENCES categories (id));
```

Actual error output:

```
ERROR 3780 (HY000): Referencing column 'category_id' and referenced column 'id' in foreign key constraint 'products_ibfk_1' are incompatible.
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)
```

## 3. String columns with different character sets (old latin1 table, new utf8mb4 table)
<a id="3-charset-mismatch"></a>

depts was created with DEFAULT CHARSET = latin1, as in an old database. The new emps table gets the database default, utf8mb4 / utf8mb4_0900_ai_ci. Both columns are VARCHAR(10), but the character sets differ, so the FK is rejected.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3780 · String columns with different character sets (old latin1 table, new utf8mb4 table)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE depts (code VARCHAR(10) PRIMARY KEY, name VARCHAR(50)) DEFAULT CHARSET = latin1;

-- [2] Reproduce · run as lab_a · expect ERROR 3780
CREATE TABLE emps (id INT PRIMARY KEY, dept_code VARCHAR(10), FOREIGN KEY (dept_code) REFERENCES depts (code));

-- [3] Check · run as lab_a
SELECT table_name, character_set_name, collation_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'depts' AND column_name = 'code';
SELECT @@character_set_database, @@collation_database;

-- [4] Fix · run as lab_a
ALTER TABLE depts CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;

-- [5] After the fix · run as lab_a · expect no error
CREATE TABLE emps (id INT PRIMARY KEY, dept_code VARCHAR(10), FOREIGN KEY (dept_code) REFERENCES depts (code));
```

Actual error output:

```
ERROR 3780 (HY000): Referencing column 'dept_code' and referenced column 'code' in foreign key constraint 'emps_ibfk_1' are incompatible.
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
```

---
Source: [ErrorFixLab — 3780](https://errorfixlab.96ssg.com/en/mysql-3780/). Outputs are copied from the verification run, not written by hand.
