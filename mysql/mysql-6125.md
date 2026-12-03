# MySQL ERROR 6125 (HY000): Failed to add the foreign key constraint. Missing unique key

The column the foreign key points to is not a PRIMARY KEY or UNIQUE key in the parent table.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-6125/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-6125/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-6125/)

## Causes

1. [The referenced column has no UNIQUE key](#1-no-unique-key)
2. [The FK references only part of a composite primary key](#2-part-of-composite-key)
3. [The parent column has an index, but not a UNIQUE one](#3-non-unique-index)

## 1. The referenced column has no UNIQUE key
<a id="1-no-unique-key"></a>

orders.customer_email points to customers.email, but customers only has its PRIMARY key on id. The index check shows that single row.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 6125 · The referenced column has no UNIQUE key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, email VARCHAR(100));

-- [2] Reproduce · run as lab_a · expect ERROR 6125
CREATE TABLE orders (id INT PRIMARY KEY, customer_email VARCHAR(100), FOREIGN KEY (customer_email) REFERENCES customers (email));

-- [3] Check · run as lab_a
SELECT index_name, column_name, non_unique FROM information_schema.statistics WHERE table_schema = 'lab_a' AND table_name = 'customers';

-- [4] Fix · run as lab_a
ALTER TABLE customers ADD UNIQUE KEY uk_customers_email (email);

-- [5] After the fix · run as lab_a · expect no error
CREATE TABLE orders (id INT PRIMARY KEY, customer_email VARCHAR(100), FOREIGN KEY (customer_email) REFERENCES customers (email));
```

Actual error output:

```
ERROR 6125 (HY000): Failed to add the foreign key constraint. Missing unique key for constraint 'orders_ibfk_1' in the referenced table 'customers'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
```

## 2. The FK references only part of a composite primary key
<a id="2-part-of-composite-key"></a>

order_lines has PRIMARY KEY (order_id, line_no). line_no alone is not unique (every order has line 1), so a foreign key on line_no only is rejected. The check shows line_no is the second column of PRIMARY.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 6125 · The FK references only part of a composite primary key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE order_lines (order_id INT, line_no INT, item VARCHAR(50), PRIMARY KEY (order_id, line_no));

-- [2] Reproduce · run as lab_a · expect ERROR 6125
CREATE TABLE shipments (id INT PRIMARY KEY, line_no INT, CONSTRAINT fk_ship_line FOREIGN KEY (line_no) REFERENCES order_lines (line_no));

-- [3] Check · run as lab_a
SELECT index_name, seq_in_index, column_name FROM information_schema.statistics WHERE table_schema = 'lab_a' AND table_name = 'order_lines' ORDER BY seq_in_index;

-- [4] After the fix · run as lab_a · expect no error
CREATE TABLE shipments (id INT PRIMARY KEY, order_id INT, line_no INT, CONSTRAINT fk_ship_line FOREIGN KEY (order_id, line_no) REFERENCES order_lines (order_id, line_no));
```

Actual error output:

```
ERROR 6125 (HY000): Failed to add the foreign key constraint. Missing unique key for constraint 'fk_ship_line' in the referenced table 'order_lines'
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)
```

## 3. The parent column has an index, but not a UNIQUE one
<a id="3-non-unique-index"></a>

products.sku has INDEX ix_products_sku (sku), a normal non-unique index. MySQL 8.4 still refuses the foreign key with 6125.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 6125 · The parent column has an index, but not a UNIQUE one
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, sku VARCHAR(20), INDEX ix_products_sku (sku));
INSERT INTO products VALUES (1, 'A-100'), (2, 'B-200');

-- [2] Reproduce · run as lab_a · expect ERROR 6125
CREATE TABLE stock (id INT PRIMARY KEY, sku VARCHAR(20), FOREIGN KEY (sku) REFERENCES products (sku));

-- [3] Check · run as lab_a
SELECT sku, COUNT(*) FROM products GROUP BY sku HAVING COUNT(*) > 1;

-- [4] Fix · run as lab_a
ALTER TABLE products DROP INDEX ix_products_sku, ADD UNIQUE KEY uk_products_sku (sku);

-- [5] After the fix · run as lab_a · expect no error
CREATE TABLE stock (id INT PRIMARY KEY, sku VARCHAR(20), FOREIGN KEY (sku) REFERENCES products (sku));
```

Actual error output:

```
ERROR 6125 (HY000): Failed to add the foreign key constraint. Missing unique key for constraint 'stock_ibfk_1' in the referenced table 'products'
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)
```

---
Source: [ErrorFixLab — 6125](https://errorfixlab.96ssg.com/en/mysql-6125/). Outputs are copied from the verification run, not written by hand.
