# MySQL ERROR 3734 (HY000): Failed to add the foreign key constraint. Missing column

The column after REFERENCES parent(...) does not exist in that parent table.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-3734/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-3734/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-3734/)

## Causes

1. [Parent key is id, not customer_id](#1-wrong-parent-column-name)
2. [A users table in the current database is not the one you meant](#2-same-table-name-other-database)

## 1. Parent key is id, not customer_id
<a id="1-wrong-parent-column-name"></a>

orders.customer_id was linked with REFERENCES customer (customer_id), copying the child's column name. The parent's key is id, so it failed: Missing column 'customer_id' ... in the referenced table 'customer'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3734 · Parent key is id, not customer_id
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customer (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE orders (order_id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));

-- [2] Reproduce · run as lab_a · expect ERROR 3734
ALTER TABLE orders ADD CONSTRAINT fk_orders_customer
  FOREIGN KEY (customer_id) REFERENCES customer (customer_id);

-- [3] Check the cause · run as lab_a
SELECT column_name, column_key FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'customer' ORDER BY ordinal_position;

-- [4] Fix · run as lab_a
ALTER TABLE orders ADD CONSTRAINT fk_orders_customer
  FOREIGN KEY (customer_id) REFERENCES customer (id);

-- [5] After the fix · run as lab_a · expect no error
SELECT constraint_name, referenced_table_name, referenced_column_name
FROM information_schema.key_column_usage
WHERE table_schema = DATABASE() AND table_name = 'orders' AND referenced_table_name IS NOT NULL;
```

Actual error output:

```
ERROR 3734 (HY000): Failed to add the foreign key constraint. Missing column 'customer_id' for constraint 'fk_orders_customer' in the referenced table 'customer'
```

After the fix:

```
+--------------------+-----------------------+------------------------+
| CONSTRAINT_NAME    | REFERENCED_TABLE_NAME | REFERENCED_COLUMN_NAME |
+--------------------+-----------------------+------------------------+
| fk_orders_customer | customer              | id                     |
+--------------------+-----------------------+------------------------+
1 row in set (0.00 sec)
```

## 2. A users table in the current database is not the one you meant
<a id="2-same-table-name-other-database"></a>

The real users live in auth.users (user_id), but shop also had an old users (id, nickname). In shop, REFERENCES users (user_id) picked shop.users and failed with Missing column 'user_id' ... 'users'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3734 · A users table in the current database is not the one you meant
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE auth;
CREATE TABLE auth.users (user_id INT PRIMARY KEY, email VARCHAR(100));
CREATE DATABASE shop;
CREATE TABLE shop.users (id INT PRIMARY KEY, nickname VARCHAR(50));
CREATE TABLE shop.cart (cart_id INT PRIMARY KEY, user_id INT);

-- [2] Reproduce · run as root · expect ERROR 3734
USE shop;
ALTER TABLE cart ADD CONSTRAINT fk_cart_user
  FOREIGN KEY (user_id) REFERENCES users (user_id);

-- [3] Check the cause · run as root
SELECT table_schema, table_name, column_name FROM information_schema.columns
WHERE table_name = 'users' AND table_schema IN ('auth', 'shop')
ORDER BY table_schema, ordinal_position;

-- [4] Fix · run as root
USE shop;
ALTER TABLE cart ADD CONSTRAINT fk_cart_user
  FOREIGN KEY (user_id) REFERENCES auth.users (user_id);

-- [5] After the fix · run as root · expect no error
SELECT constraint_name, referenced_table_schema, referenced_table_name, referenced_column_name
FROM information_schema.key_column_usage
WHERE table_schema = 'shop' AND table_name = 'cart' AND referenced_table_name IS NOT NULL;
```

Actual error output:

```
ERROR 3734 (HY000): Failed to add the foreign key constraint. Missing column 'user_id' for constraint 'fk_cart_user' in the referenced table 'users'
```

After the fix:

```
+-----------------+-------------------------+-----------------------+------------------------+
| CONSTRAINT_NAME | REFERENCED_TABLE_SCHEMA | REFERENCED_TABLE_NAME | REFERENCED_COLUMN_NAME |
+-----------------+-------------------------+-----------------------+------------------------+
| fk_cart_user    | auth                    | users                 | user_id                |
+-----------------+-------------------------+-----------------------+------------------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 3734](https://errorfixlab.96ssg.com/en/mysql-3734/). Outputs are copied from the verification run, not written by hand.
