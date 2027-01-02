# MySQL ERROR 3734 (HY000): Failed to add the foreign key constraint. Missing column

The column after REFERENCES parent(...) does not exist in that parent table.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2027-01-02

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-3734/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-3734/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-3734/)

## Causes

1. [Parent key is id, not customer_id](#1-wrong-parent-column-name)
2. [The SQL uses customerId from the code, the column is customer_id](#2-camel-case-name-from-the-code)
3. [An earlier migration renamed id to product_id](#3-renamed-by-an-earlier-migration)
4. [The script that adds dept_code to the parent has not run yet](#4-parent-column-comes-in-a-later-script)
5. [A users table in the current database is not the one you meant](#5-same-table-name-other-database)
6. [Both user and users exist, and the SQL names the wrong one](#6-singular-and-plural-tables)
7. [Member and member are two tables on this server](#7-table-names-differ-only-in-case)
8. [CREATE TABLE IF NOT EXISTS kept the old parent table](#8-if-not-exists-kept-the-old-table)
9. [The foreign key includes tenant_id, the parent has no tenant_id](#9-tenant-id-missing-in-the-parent)
10. [A tree table points to category_id, but its own key is id](#10-self-reference-with-the-wrong-key)
11. [One ALTER TABLE renames id and still references id](#11-rename-and-foreign-key-in-one-alter)
12. [The foreign key was added to the parent instead of the child](#12-foreign-key-written-on-the-parent)
13. [Several unnamed foreign keys: orders_ibfk_2 is the second one](#13-second-foreign-key-without-a-name)
14. [customer.id in one pair of backticks is read as a column name](#14-table-name-inside-the-backticks)
15. [The parent column has an invisible character at the end](#15-hidden-character-in-the-column-name)
16. [CREATE TABLE ... AS SELECT named the column UPPER(region_code)](#16-column-named-after-an-expression)
17. [The email column was moved out of customer](#17-column-moved-to-another-table)
18. [Only a temporary table with the same name has the column](#18-temporary-table-has-the-column)
19. [foreign_key_checks = 0 does not skip this check](#19-foreign-key-checks-off-does-not-help)
20. [The parent was dropped and recreated with a different key](#20-parent-recreated-with-another-key)
21. [RENAME TABLE put a new table in place of the parent](#21-new-table-swapped-in-by-rename)

## 1. Parent key is id, not customer_id
<a id="1-wrong-parent-column-name"></a>

orders.customer_id was linked with REFERENCES customer (customer_id), copying the child's column name. The parent's key is id, so it failed: Missing column 'customer_id' ... in the referenced table 'customer'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3734 · Parent key is id, not customer_id
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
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

## 2. The SQL uses customerId from the code, the column is customer_id
<a id="2-camel-case-name-from-the-code"></a>

REFERENCES customer (customerId) uses the field name from the application code. MySQL ignores upper and lower case in column names, but the underscore counts, so customerId and customer_id are two different names.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3734 · The SQL uses customerId from the code, the column is customer_id
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customer (customer_id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE coupon (coupon_id INT PRIMARY KEY, customer_id INT);

-- [2] Reproduce · run as lab_a · expect ERROR 3734
ALTER TABLE coupon ADD CONSTRAINT fk_coupon_customer
  FOREIGN KEY (customer_id) REFERENCES customer (customerId);

-- [3] Check the cause · run as lab_a
SELECT column_name, REPLACE(LOWER(column_name), '_', '') = LOWER('customerId') AS same_without_underscore
FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'customer' ORDER BY ordinal_position;

-- [4] Fix · run as lab_a
ALTER TABLE coupon ADD CONSTRAINT fk_coupon_customer
  FOREIGN KEY (customer_id) REFERENCES customer (customer_id);

-- [5] After the fix · run as lab_a · expect no error
SELECT constraint_name, column_name, referenced_table_name, referenced_column_name
FROM information_schema.key_column_usage
WHERE table_schema = DATABASE() AND table_name IN ('coupon') AND referenced_table_name IS NOT NULL
ORDER BY constraint_name, ordinal_position;
```

Actual error output:

```
ERROR 3734 (HY000): Failed to add the foreign key constraint. Missing column 'customerId' for constraint 'fk_coupon_customer' in the referenced table 'customer'
```

After the fix:

```
+--------------------+-------------+-----------------------+------------------------+
| CONSTRAINT_NAME    | COLUMN_NAME | REFERENCED_TABLE_NAME | REFERENCED_COLUMN_NAME |
+--------------------+-------------+-----------------------+------------------------+
| fk_coupon_customer | customer_id | customer              | customer_id            |
+--------------------+-------------+-----------------------+------------------------+
1 row in set (0.00 sec)
```

## 3. An earlier migration renamed id to product_id
<a id="3-renamed-by-an-earlier-migration"></a>

product.id became product_id in an earlier script, and the new script for review still says REFERENCES product (id). The older foreign key on order_item keeps working because MySQL updated it during the rename, so nothing looked broken until now.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3734 · An earlier migration renamed id to product_id
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE product (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE order_item (item_id INT PRIMARY KEY, product_id INT,
  CONSTRAINT fk_item_product FOREIGN KEY (product_id) REFERENCES product (id));
ALTER TABLE product RENAME COLUMN id TO product_id;
CREATE TABLE review (review_id INT PRIMARY KEY, product_id INT);

-- [2] Reproduce · run as lab_a · expect ERROR 3734
ALTER TABLE review ADD CONSTRAINT fk_review_product
  FOREIGN KEY (product_id) REFERENCES product (id);

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, column_key FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name IN ('product')
ORDER BY table_name, ordinal_position;
SELECT constraint_name, column_name, referenced_table_name, referenced_column_name
FROM information_schema.key_column_usage
WHERE table_schema = DATABASE() AND table_name IN ('order_item') AND referenced_table_name IS NOT NULL
ORDER BY constraint_name, ordinal_position;

-- [4] Fix · run as lab_a
ALTER TABLE review ADD CONSTRAINT fk_review_product
  FOREIGN KEY (product_id) REFERENCES product (product_id);

-- [5] After the fix · run as lab_a · expect no error
SELECT constraint_name, column_name, referenced_table_name, referenced_column_name
FROM information_schema.key_column_usage
WHERE table_schema = DATABASE() AND table_name IN ('order_item', 'review') AND referenced_table_name IS NOT NULL
ORDER BY constraint_name, ordinal_position;
```

Actual error output:

```
ERROR 3734 (HY000): Failed to add the foreign key constraint. Missing column 'id' for constraint 'fk_review_product' in the referenced table 'product'
```

After the fix:

```
+-------------------+-------------+-----------------------+------------------------+
| CONSTRAINT_NAME   | COLUMN_NAME | REFERENCED_TABLE_NAME | REFERENCED_COLUMN_NAME |
+-------------------+-------------+-----------------------+------------------------+
| fk_item_product   | product_id  | product               | product_id             |
| fk_review_product | product_id  | product               | product_id             |
+-------------------+-------------+-----------------------+------------------------+
2 rows in set (0.01 sec)
```

## 4. The script that adds dept_code to the parent has not run yet
<a id="4-parent-column-comes-in-a-later-script"></a>

emp.dept_code exists, but dept still has only dept_id and name. The scripts ran in the wrong order: the foreign key came before the parent column.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3734 · The script that adds dept_code to the parent has not run yet
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE dept (dept_id INT PRIMARY KEY, name VARCHAR(50));
INSERT INTO dept VALUES (1, 'Sales'), (2, 'Purchasing');
CREATE TABLE emp (emp_id INT PRIMARY KEY, dept_code VARCHAR(10));

-- [2] Reproduce · run as lab_a · expect ERROR 3734
ALTER TABLE emp ADD CONSTRAINT fk_emp_dept
  FOREIGN KEY (dept_code) REFERENCES dept (dept_code);

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, column_key FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name IN ('dept', 'emp')
ORDER BY table_name, ordinal_position;

-- [4] Fix · run as lab_a
ALTER TABLE dept ADD COLUMN dept_code VARCHAR(10);
UPDATE dept SET dept_code = CONCAT('D', dept_id);
ALTER TABLE dept MODIFY dept_code VARCHAR(10) NOT NULL, ADD UNIQUE KEY uk_dept_code (dept_code);
ALTER TABLE emp ADD CONSTRAINT fk_emp_dept
  FOREIGN KEY (dept_code) REFERENCES dept (dept_code);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO emp VALUES (100, 'D1');
SELECT constraint_name, column_name, referenced_table_name, referenced_column_name
FROM information_schema.key_column_usage
WHERE table_schema = DATABASE() AND table_name IN ('emp') AND referenced_table_name IS NOT NULL
ORDER BY constraint_name, ordinal_position;
```

Actual error output:

```
ERROR 3734 (HY000): Failed to add the foreign key constraint. Missing column 'dept_code' for constraint 'fk_emp_dept' in the referenced table 'dept'
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+-----------------+-------------+-----------------------+------------------------+
| CONSTRAINT_NAME | COLUMN_NAME | REFERENCED_TABLE_NAME | REFERENCED_COLUMN_NAME |
+-----------------+-------------+-----------------------+------------------------+
| fk_emp_dept     | dept_code   | dept                  | dept_code              |
+-----------------+-------------+-----------------------+------------------------+
1 row in set (0.00 sec)
```

## 5. A users table in the current database is not the one you meant
<a id="5-same-table-name-other-database"></a>

The real users live in auth.users (user_id), but shop also had an old users (id, nickname). In shop, REFERENCES users (user_id) picked shop.users and failed with Missing column 'user_id' ... 'users'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3734 · A users table in the current database is not the one you meant
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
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

## 6. Both user and users exist, and the SQL names the wrong one
<a id="6-singular-and-plural-tables"></a>

An old user (user_no, login) was never removed and the application uses users (id, email). One missing letter, REFERENCES user (id), sends MySQL to the old table.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3734 · Both user and users exist, and the SQL names the wrong one
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE user (user_no INT PRIMARY KEY, login VARCHAR(50));
CREATE TABLE users (id INT PRIMARY KEY, email VARCHAR(100));
CREATE TABLE post (post_id INT PRIMARY KEY, user_id INT);

-- [2] Reproduce · run as lab_a · expect ERROR 3734
ALTER TABLE post ADD CONSTRAINT fk_post_user
  FOREIGN KEY (user_id) REFERENCES user (id);

-- [3] Check the cause · run as lab_a
SELECT table_name, GROUP_CONCAT(column_name ORDER BY ordinal_position) AS all_columns
FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name LIKE 'user%' GROUP BY table_name;

-- [4] Fix · run as lab_a
ALTER TABLE post ADD CONSTRAINT fk_post_user
  FOREIGN KEY (user_id) REFERENCES users (id);

-- [5] After the fix · run as lab_a · expect no error
SELECT constraint_name, column_name, referenced_table_name, referenced_column_name
FROM information_schema.key_column_usage
WHERE table_schema = DATABASE() AND table_name IN ('post') AND referenced_table_name IS NOT NULL
ORDER BY constraint_name, ordinal_position;
```

Actual error output:

```
ERROR 3734 (HY000): Failed to add the foreign key constraint. Missing column 'id' for constraint 'fk_post_user' in the referenced table 'user'
```

After the fix:

```
+-----------------+-------------+-----------------------+------------------------+
| CONSTRAINT_NAME | COLUMN_NAME | REFERENCED_TABLE_NAME | REFERENCED_COLUMN_NAME |
+-----------------+-------------+-----------------------+------------------------+
| fk_post_user    | user_id     | users                 | id                     |
+-----------------+-------------+-----------------------+------------------------+
1 row in set (0.00 sec)
```

## 7. Member and member are two tables on this server
<a id="7-table-names-differ-only-in-case"></a>

With lower_case_table_names = 0, Member (member_no) and member (id) can exist side by side. REFERENCES Member (id) opens the capitalised one, which has no id.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3734 · Member and member are two tables on this server
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE Member (member_no INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE member (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE point_log (log_id INT PRIMARY KEY, member_id INT);

-- [2] Reproduce · run as lab_a · expect ERROR 3734
ALTER TABLE point_log ADD CONSTRAINT fk_point_member
  FOREIGN KEY (member_id) REFERENCES Member (id);

-- [3] Check the cause · run as lab_a
SHOW VARIABLES LIKE 'lower_case_table_names';
SELECT table_name, column_name FROM information_schema.columns
WHERE table_schema = DATABASE() AND LOWER(table_name) = 'member' AND column_key = 'PRI'
ORDER BY column_name;

-- [4] Fix · run as lab_a
ALTER TABLE point_log ADD CONSTRAINT fk_point_member
  FOREIGN KEY (member_id) REFERENCES member (id);

-- [5] After the fix · run as lab_a · expect no error
SELECT constraint_name, column_name, referenced_table_name, referenced_column_name
FROM information_schema.key_column_usage
WHERE table_schema = DATABASE() AND table_name IN ('point_log') AND referenced_table_name IS NOT NULL
ORDER BY constraint_name, ordinal_position;
```

Actual error output:

```
ERROR 3734 (HY000): Failed to add the foreign key constraint. Missing column 'id' for constraint 'fk_point_member' in the referenced table 'Member'
```

After the fix:

```
+-----------------+-------------+-----------------------+------------------------+
| CONSTRAINT_NAME | COLUMN_NAME | REFERENCED_TABLE_NAME | REFERENCED_COLUMN_NAME |
+-----------------+-------------+-----------------------+------------------------+
| fk_point_member | member_id   | member                | id                     |
+-----------------+-------------+-----------------------+------------------------+
1 row in set (0.00 sec)
```

## 8. CREATE TABLE IF NOT EXISTS kept the old parent table
<a id="8-if-not-exists-kept-the-old-table"></a>

The script defines warehouse with id, but a warehouse with wh_no already existed. IF NOT EXISTS skipped the statement with only a note, Table 'warehouse' already exists, and the next CREATE TABLE failed on the missing id.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3734 · CREATE TABLE IF NOT EXISTS kept the old parent table
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE warehouse (wh_no INT PRIMARY KEY, city VARCHAR(50));
INSERT INTO warehouse VALUES (1, 'Busan'), (2, 'Incheon');
CREATE TABLE IF NOT EXISTS warehouse (id INT PRIMARY KEY, city VARCHAR(50));
SHOW WARNINGS;

-- [2] Reproduce · run as lab_a · expect ERROR 3734
CREATE TABLE stock (stock_id INT PRIMARY KEY, warehouse_id INT,
  CONSTRAINT fk_stock_warehouse FOREIGN KEY (warehouse_id) REFERENCES warehouse (id));

-- [3] Check the cause · run as lab_a
SELECT column_name, column_key FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'warehouse' ORDER BY ordinal_position;
SELECT COUNT(*) AS rows_in_old_table FROM warehouse;

-- [4] Fix · run as lab_a
ALTER TABLE warehouse RENAME COLUMN wh_no TO id;
CREATE TABLE stock (stock_id INT PRIMARY KEY, warehouse_id INT,
  CONSTRAINT fk_stock_warehouse FOREIGN KEY (warehouse_id) REFERENCES warehouse (id));

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO stock VALUES (10, 1);
SELECT constraint_name, column_name, referenced_table_name, referenced_column_name
FROM information_schema.key_column_usage
WHERE table_schema = DATABASE() AND table_name IN ('stock') AND referenced_table_name IS NOT NULL
ORDER BY constraint_name, ordinal_position;
```

Actual error output:

```
ERROR 3734 (HY000): Failed to add the foreign key constraint. Missing column 'id' for constraint 'fk_stock_warehouse' in the referenced table 'warehouse'
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+--------------------+--------------+-----------------------+------------------------+
| CONSTRAINT_NAME    | COLUMN_NAME  | REFERENCED_TABLE_NAME | REFERENCED_COLUMN_NAME |
+--------------------+--------------+-----------------------+------------------------+
| fk_stock_warehouse | warehouse_id | warehouse             | id                     |
+--------------------+--------------+-----------------------+------------------------+
1 row in set (0.00 sec)
```

## 9. The foreign key includes tenant_id, the parent has no tenant_id
<a id="9-tenant-id-missing-in-the-parent"></a>

invoice was split by tenant and its foreign key became (tenant_id, customer_id). customer was not changed, so the first column of the pair is missing there. With a multi-column key the message names only the missing column.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3734 · The foreign key includes tenant_id, the parent has no tenant_id
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customer (customer_id INT PRIMARY KEY, name VARCHAR(50));
INSERT INTO customer VALUES (1, 'Kim'), (2, 'Sato');
CREATE TABLE invoice (tenant_id INT NOT NULL, invoice_id INT NOT NULL, customer_id INT,
  PRIMARY KEY (tenant_id, invoice_id));

-- [2] Reproduce · run as lab_a · expect ERROR 3734
ALTER TABLE invoice ADD CONSTRAINT fk_invoice_customer
  FOREIGN KEY (tenant_id, customer_id) REFERENCES customer (tenant_id, customer_id);

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, column_key FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name IN ('customer', 'invoice')
ORDER BY table_name, ordinal_position;

-- [4] Fix · run as lab_a
ALTER TABLE customer ADD COLUMN tenant_id INT NOT NULL DEFAULT 1 FIRST,
  ADD UNIQUE KEY uk_customer_tenant (tenant_id, customer_id);
ALTER TABLE invoice ADD CONSTRAINT fk_invoice_customer
  FOREIGN KEY (tenant_id, customer_id) REFERENCES customer (tenant_id, customer_id);

-- [5] After the fix · run as lab_a · expect no error
SELECT constraint_name, column_name, referenced_table_name, referenced_column_name
FROM information_schema.key_column_usage
WHERE table_schema = DATABASE() AND table_name IN ('invoice') AND referenced_table_name IS NOT NULL
ORDER BY constraint_name, ordinal_position;
```

Actual error output:

```
ERROR 3734 (HY000): Failed to add the foreign key constraint. Missing column 'tenant_id' for constraint 'fk_invoice_customer' in the referenced table 'customer'
```

After the fix:

```
+---------------------+-------------+-----------------------+------------------------+
| CONSTRAINT_NAME     | COLUMN_NAME | REFERENCED_TABLE_NAME | REFERENCED_COLUMN_NAME |
+---------------------+-------------+-----------------------+------------------------+
| fk_invoice_customer | tenant_id   | customer              | tenant_id              |
| fk_invoice_customer | customer_id | customer              | customer_id            |
+---------------------+-------------+-----------------------+------------------------+
2 rows in set (0.00 sec)
```

## 10. A tree table points to category_id, but its own key is id
<a id="10-self-reference-with-the-wrong-key"></a>

parent_id refers to the same table, and REFERENCES category (category_id) names a column that is not in the CREATE TABLE being run. Referenced table and new table are the same one here, so look a few lines up in your own statement.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3734 · A tree table points to category_id, but its own key is id
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SELECT DATABASE();

-- [2] Reproduce · run as lab_a · expect ERROR 3734
CREATE TABLE category (
  id INT PRIMARY KEY,
  name VARCHAR(50),
  parent_id INT,
  CONSTRAINT fk_category_parent FOREIGN KEY (parent_id) REFERENCES category (category_id)
);

-- [3] Check the cause · run as lab_a
SELECT COUNT(*) AS category_tables FROM information_schema.tables
WHERE table_schema = DATABASE() AND table_name = 'category';

-- [4] Fix · run as lab_a
CREATE TABLE category (
  id INT PRIMARY KEY,
  name VARCHAR(50),
  parent_id INT,
  CONSTRAINT fk_category_parent FOREIGN KEY (parent_id) REFERENCES category (id)
);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO category VALUES (1, 'Food', NULL), (2, 'Fruit', 1);
SELECT c.name, p.name AS parent FROM category c LEFT JOIN category p ON p.id = c.parent_id ORDER BY c.id;
```

Actual error output:

```
ERROR 3734 (HY000): Failed to add the foreign key constraint. Missing column 'category_id' for constraint 'fk_category_parent' in the referenced table 'category'
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+-------+--------+
| name  | parent |
+-------+--------+
| Food  | NULL   |
| Fruit | Food   |
+-------+--------+
2 rows in set (0.00 sec)
```

## 11. One ALTER TABLE renames id and still references id
<a id="11-rename-and-foreign-key-in-one-alter"></a>

The statement renames id to emp_id and adds a foreign key to employee (id). MySQL checks the foreign key against the table as it will look after the ALTER, where id no longer exists.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3734 · One ALTER TABLE renames id and still references id
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE employee (id INT PRIMARY KEY, name VARCHAR(50), manager_id INT);

-- [2] Reproduce · run as lab_a · expect ERROR 3734
ALTER TABLE employee
  RENAME COLUMN id TO emp_id,
  ADD CONSTRAINT fk_employee_manager FOREIGN KEY (manager_id) REFERENCES employee (id);

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, column_key FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name IN ('employee')
ORDER BY table_name, ordinal_position;

-- [4] Fix · run as lab_a
ALTER TABLE employee
  RENAME COLUMN id TO emp_id,
  ADD CONSTRAINT fk_employee_manager FOREIGN KEY (manager_id) REFERENCES employee (emp_id);

-- [5] After the fix · run as lab_a · expect no error
SELECT constraint_name, column_name, referenced_table_name, referenced_column_name
FROM information_schema.key_column_usage
WHERE table_schema = DATABASE() AND table_name IN ('employee') AND referenced_table_name IS NOT NULL
ORDER BY constraint_name, ordinal_position;
```

Actual error output:

```
ERROR 3734 (HY000): Failed to add the foreign key constraint. Missing column 'id' for constraint 'fk_employee_manager' in the referenced table 'employee'
```

After the fix:

```
+---------------------+-------------+-----------------------+------------------------+
| CONSTRAINT_NAME     | COLUMN_NAME | REFERENCED_TABLE_NAME | REFERENCED_COLUMN_NAME |
+---------------------+-------------+-----------------------+------------------------+
| fk_employee_manager | manager_id  | employee              | emp_id                 |
+---------------------+-------------+-----------------------+------------------------+
1 row in set (0.00 sec)
```

## 12. The foreign key was added to the parent instead of the child
<a id="12-foreign-key-written-on-the-parent"></a>

One customer has many orders, so the foreign key belongs on orders. Here it was written the other way round: ALTER TABLE customer ... REFERENCES orders (id). The message calls orders the referenced table, which is the sign that the direction is reversed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3734 · The foreign key was added to the parent instead of the child
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customer (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE orders (order_id INT PRIMARY KEY, customer_id INT);

-- [2] Reproduce · run as lab_a · expect ERROR 3734
ALTER TABLE customer ADD CONSTRAINT fk_customer_orders
  FOREIGN KEY (id) REFERENCES orders (id);

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, column_key FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name IN ('customer', 'orders')
ORDER BY table_name, ordinal_position;

-- [4] Fix · run as lab_a
ALTER TABLE orders ADD CONSTRAINT fk_orders_customer
  FOREIGN KEY (customer_id) REFERENCES customer (id);

-- [5] After the fix · run as lab_a · expect no error
SELECT constraint_name, column_name, referenced_table_name, referenced_column_name
FROM information_schema.key_column_usage
WHERE table_schema = DATABASE() AND table_name IN ('customer', 'orders') AND referenced_table_name IS NOT NULL
ORDER BY constraint_name, ordinal_position;
```

Actual error output:

```
ERROR 3734 (HY000): Failed to add the foreign key constraint. Missing column 'id' for constraint 'fk_customer_orders' in the referenced table 'orders'
```

After the fix:

```
+--------------------+-------------+-----------------------+------------------------+
| CONSTRAINT_NAME    | COLUMN_NAME | REFERENCED_TABLE_NAME | REFERENCED_COLUMN_NAME |
+--------------------+-------------+-----------------------+------------------------+
| fk_orders_customer | customer_id | customer              | id                     |
+--------------------+-------------+-----------------------+------------------------+
1 row in set (0.00 sec)
```

## 13. Several unnamed foreign keys: orders_ibfk_2 is the second one
<a id="13-second-foreign-key-without-a-name"></a>

The CREATE TABLE has three foreign keys without names, so MySQL numbers them. orders_ibfk_2 is the second FOREIGN KEY line, store_id, and referenced table 'store' confirms it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3734 · Several unnamed foreign keys: orders_ibfk_2 is the second one
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customer (id INT PRIMARY KEY);
CREATE TABLE store (store_no INT PRIMARY KEY);
CREATE TABLE coupon (id INT PRIMARY KEY);

-- [2] Reproduce · run as lab_a · expect ERROR 3734
CREATE TABLE orders (
  id INT PRIMARY KEY,
  customer_id INT,
  store_id INT,
  coupon_id INT,
  FOREIGN KEY (customer_id) REFERENCES customer (id),
  FOREIGN KEY (store_id) REFERENCES store (id),
  FOREIGN KEY (coupon_id) REFERENCES coupon (id)
);

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name AS primary_key FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name IN ('customer', 'store', 'coupon') AND column_key = 'PRI';
SHOW TABLES LIKE 'orders';

-- [4] Fix · run as lab_a
CREATE TABLE orders (
  id INT PRIMARY KEY,
  customer_id INT,
  store_id INT,
  coupon_id INT,
  CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customer (id),
  CONSTRAINT fk_orders_store FOREIGN KEY (store_id) REFERENCES store (store_no),
  CONSTRAINT fk_orders_coupon FOREIGN KEY (coupon_id) REFERENCES coupon (id)
);

-- [5] After the fix · run as lab_a · expect no error
SELECT constraint_name, column_name, referenced_table_name, referenced_column_name
FROM information_schema.key_column_usage
WHERE table_schema = DATABASE() AND table_name IN ('orders') AND referenced_table_name IS NOT NULL
ORDER BY constraint_name, ordinal_position;
```

Actual error output:

```
ERROR 3734 (HY000): Failed to add the foreign key constraint. Missing column 'id' for constraint 'orders_ibfk_2' in the referenced table 'store'
```

After the fix:

```
+--------------------+-------------+-----------------------+------------------------+
| CONSTRAINT_NAME    | COLUMN_NAME | REFERENCED_TABLE_NAME | REFERENCED_COLUMN_NAME |
+--------------------+-------------+-----------------------+------------------------+
| fk_orders_coupon   | coupon_id   | coupon                | id                     |
| fk_orders_customer | customer_id | customer              | id                     |
| fk_orders_store    | store_id    | store                 | store_no               |
+--------------------+-------------+-----------------------+------------------------+
3 rows in set (0.00 sec)
```

## 14. customer.id in one pair of backticks is read as a column name
<a id="14-table-name-inside-the-backticks"></a>

Everything between two backticks is one name, dot included. MySQL looked for a column literally called customer.id.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3734 · customer.id in one pair of backticks is read as a column name
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customer (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE address (address_id INT PRIMARY KEY, customer_id INT);

-- [2] Reproduce · run as lab_a · expect ERROR 3734
ALTER TABLE address ADD CONSTRAINT fk_address_customer
  FOREIGN KEY (customer_id) REFERENCES customer (`customer.id`);

-- [3] Check the cause · run as lab_a
SELECT column_name, column_name = 'customer.id' AS matches_the_message
FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'customer' ORDER BY ordinal_position;

-- [4] Fix · run as lab_a
ALTER TABLE address ADD CONSTRAINT fk_address_customer
  FOREIGN KEY (customer_id) REFERENCES `customer` (`id`);

-- [5] After the fix · run as lab_a · expect no error
SELECT constraint_name, column_name, referenced_table_name, referenced_column_name
FROM information_schema.key_column_usage
WHERE table_schema = DATABASE() AND table_name IN ('address') AND referenced_table_name IS NOT NULL
ORDER BY constraint_name, ordinal_position;
```

Actual error output:

```
ERROR 3734 (HY000): Failed to add the foreign key constraint. Missing column 'customer.id' for constraint 'fk_address_customer' in the referenced table 'customer'
```

After the fix:

```
+---------------------+-------------+-----------------------+------------------------+
| CONSTRAINT_NAME     | COLUMN_NAME | REFERENCED_TABLE_NAME | REFERENCED_COLUMN_NAME |
+---------------------+-------------+-----------------------+------------------------+
| fk_address_customer | customer_id | customer              | id                     |
+---------------------+-------------+-----------------------+------------------------+
1 row in set (0.00 sec)
```

## 15. The parent column has an invisible character at the end
<a id="15-hidden-character-in-the-column-name"></a>

The column list shows item_code, and the message says item_code is missing. The parent was created from text copied out of a document, and a non-breaking space came along at the end of the name.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3734 · The parent column has an invisible character at the end
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE item (`item_code ` VARCHAR(20) PRIMARY KEY, name VARCHAR(50));
CREATE TABLE barcode (barcode VARCHAR(20) PRIMARY KEY, item_code VARCHAR(20));

-- [2] Reproduce · run as lab_a · expect ERROR 3734
ALTER TABLE barcode ADD CONSTRAINT fk_barcode_item
  FOREIGN KEY (item_code) REFERENCES item (item_code);

-- [3] Check the cause · run as lab_a
SELECT column_name, CHAR_LENGTH(column_name) AS chars, HEX(column_name) AS hex
FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'item' ORDER BY ordinal_position;

-- [4] Fix · run as lab_a
ALTER TABLE item RENAME COLUMN `item_code ` TO item_code;
ALTER TABLE barcode ADD CONSTRAINT fk_barcode_item
  FOREIGN KEY (item_code) REFERENCES item (item_code);

-- [5] After the fix · run as lab_a · expect no error
SELECT column_name, CHAR_LENGTH(column_name) AS chars FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'item' ORDER BY ordinal_position;
SELECT constraint_name, column_name, referenced_table_name, referenced_column_name
FROM information_schema.key_column_usage
WHERE table_schema = DATABASE() AND table_name IN ('barcode') AND referenced_table_name IS NOT NULL
ORDER BY constraint_name, ordinal_position;
```

Actual error output:

```
ERROR 3734 (HY000): Failed to add the foreign key constraint. Missing column 'item_code' for constraint 'fk_barcode_item' in the referenced table 'item'
```

After the fix:

```
+-------------+-------+
| COLUMN_NAME | chars |
+-------------+-------+
| item_code   |     9 |
| name        |     4 |
+-------------+-------+
2 rows in set (0.00 sec)

+-----------------+-------------+-----------------------+------------------------+
| CONSTRAINT_NAME | COLUMN_NAME | REFERENCED_TABLE_NAME | REFERENCED_COLUMN_NAME |
+-----------------+-------------+-----------------------+------------------------+
| fk_barcode_item | item_code   | item                  | item_code              |
+-----------------+-------------+-----------------------+------------------------+
1 row in set (0.00 sec)
```

## 16. CREATE TABLE ... AS SELECT named the column UPPER(region_code)
<a id="16-column-named-after-an-expression"></a>

region was built with SELECT DISTINCT UPPER(region_code) and no alias, so the expression itself became the column name. There is no column called region_code.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3734 · CREATE TABLE ... AS SELECT named the column UPPER(region_code)
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE sales (sale_id INT PRIMARY KEY, region_code VARCHAR(10));
INSERT INTO sales VALUES (1, 'KR'), (2, 'JP'), (3, 'KR');
CREATE TABLE region AS SELECT DISTINCT UPPER(region_code) FROM sales;

-- [2] Reproduce · run as lab_a · expect ERROR 3734
ALTER TABLE sales ADD CONSTRAINT fk_sales_region
  FOREIGN KEY (region_code) REFERENCES region (region_code);

-- [3] Check the cause · run as lab_a
SHOW COLUMNS FROM region;

-- [4] Fix · run as lab_a
ALTER TABLE region RENAME COLUMN `UPPER(region_code)` TO region_code;
ALTER TABLE region ADD PRIMARY KEY (region_code);
ALTER TABLE sales ADD CONSTRAINT fk_sales_region
  FOREIGN KEY (region_code) REFERENCES region (region_code);

-- [5] After the fix · run as lab_a · expect no error
SELECT constraint_name, column_name, referenced_table_name, referenced_column_name
FROM information_schema.key_column_usage
WHERE table_schema = DATABASE() AND table_name IN ('sales') AND referenced_table_name IS NOT NULL
ORDER BY constraint_name, ordinal_position;
```

Actual error output:

```
ERROR 3734 (HY000): Failed to add the foreign key constraint. Missing column 'region_code' for constraint 'fk_sales_region' in the referenced table 'region'
```

After the fix:

```
+-----------------+-------------+-----------------------+------------------------+
| CONSTRAINT_NAME | COLUMN_NAME | REFERENCED_TABLE_NAME | REFERENCED_COLUMN_NAME |
+-----------------+-------------+-----------------------+------------------------+
| fk_sales_region | region_code | region                | region_code            |
+-----------------+-------------+-----------------------+------------------------+
1 row in set (0.00 sec)
```

## 17. The email column was moved out of customer
<a id="17-column-moved-to-another-table"></a>

customer.email was moved to customer_contact and dropped from customer. The newsletter script was written before that and still references the old place.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3734 · The email column was moved out of customer
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customer (id INT PRIMARY KEY, email VARCHAR(100) UNIQUE);
CREATE TABLE customer_contact (customer_id INT PRIMARY KEY, email VARCHAR(100) UNIQUE);
INSERT INTO customer VALUES (1, 'kim@shop.example');
INSERT INTO customer_contact SELECT id, email FROM customer;
ALTER TABLE customer DROP COLUMN email;
CREATE TABLE newsletter (email VARCHAR(100) PRIMARY KEY, sent_at DATE);

-- [2] Reproduce · run as lab_a · expect ERROR 3734
ALTER TABLE newsletter ADD CONSTRAINT fk_newsletter_email
  FOREIGN KEY (email) REFERENCES customer (email);

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, column_key FROM information_schema.columns
WHERE table_schema = DATABASE() AND column_name = 'email' ORDER BY table_name;

-- [4] Fix · run as lab_a
ALTER TABLE newsletter ADD CONSTRAINT fk_newsletter_email
  FOREIGN KEY (email) REFERENCES customer_contact (email);

-- [5] After the fix · run as lab_a · expect no error
SELECT constraint_name, column_name, referenced_table_name, referenced_column_name
FROM information_schema.key_column_usage
WHERE table_schema = DATABASE() AND table_name IN ('newsletter') AND referenced_table_name IS NOT NULL
ORDER BY constraint_name, ordinal_position;
```

Actual error output:

```
ERROR 3734 (HY000): Failed to add the foreign key constraint. Missing column 'email' for constraint 'fk_newsletter_email' in the referenced table 'customer'
```

After the fix:

```
+---------------------+-------------+-----------------------+------------------------+
| CONSTRAINT_NAME     | COLUMN_NAME | REFERENCED_TABLE_NAME | REFERENCED_COLUMN_NAME |
+---------------------+-------------+-----------------------+------------------------+
| fk_newsletter_email | email       | customer_contact      | email                  |
+---------------------+-------------+-----------------------+------------------------+
1 row in set (0.00 sec)
```

## 18. Only a temporary table with the same name has the column
<a id="18-temporary-table-has-the-column"></a>

The session created a TEMPORARY table carrier with carrier_code. SELECT carrier_code FROM carrier works in that session, but the foreign key is checked against the permanent carrier, which has no such column.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3734 · Only a temporary table with the same name has the column
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE carrier (id INT PRIMARY KEY, name VARCHAR(50));
INSERT INTO carrier VALUES (1, 'Hanjin'), (2, 'Yamato');
CREATE TABLE shipment (shipment_id INT PRIMARY KEY, carrier_code VARCHAR(10));

-- [2] Reproduce · run as lab_a · expect ERROR 3734
CREATE TEMPORARY TABLE carrier (carrier_code VARCHAR(10) PRIMARY KEY, name VARCHAR(50));
SELECT carrier_code FROM carrier;
ALTER TABLE shipment ADD CONSTRAINT fk_shipment_carrier
  FOREIGN KEY (carrier_code) REFERENCES carrier (carrier_code);

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, column_key FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name IN ('carrier')
ORDER BY table_name, ordinal_position;

-- [4] Fix · run as lab_a
ALTER TABLE carrier ADD COLUMN carrier_code VARCHAR(10);
UPDATE carrier SET carrier_code = UPPER(LEFT(name, 3));
ALTER TABLE carrier ADD UNIQUE KEY uk_carrier_code (carrier_code);
ALTER TABLE shipment ADD CONSTRAINT fk_shipment_carrier
  FOREIGN KEY (carrier_code) REFERENCES carrier (carrier_code);

-- [5] After the fix · run as lab_a · expect no error
SELECT * FROM carrier ORDER BY id;
SELECT constraint_name, column_name, referenced_table_name, referenced_column_name
FROM information_schema.key_column_usage
WHERE table_schema = DATABASE() AND table_name IN ('shipment') AND referenced_table_name IS NOT NULL
ORDER BY constraint_name, ordinal_position;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

Empty set (0.00 sec)

ERROR 3734 (HY000): Failed to add the foreign key constraint. Missing column 'carrier_code' for constraint 'fk_shipment_carrier' in the referenced table 'carrier'
```

After the fix:

```
+----+--------+--------------+
| id | name   | carrier_code |
+----+--------+--------------+
|  1 | Hanjin | HAN          |
|  2 | Yamato | YAM          |
+----+--------+--------------+
2 rows in set (0.00 sec)

+---------------------+--------------+-----------------------+------------------------+
| CONSTRAINT_NAME     | COLUMN_NAME  | REFERENCED_TABLE_NAME | REFERENCED_COLUMN_NAME |
+---------------------+--------------+-----------------------+------------------------+
| fk_shipment_carrier | carrier_code | carrier               | carrier_code           |
+---------------------+--------------+-----------------------+------------------------+
1 row in set (0.00 sec)
```

## 19. foreign_key_checks = 0 does not skip this check
<a id="19-foreign-key-checks-off-does-not-help"></a>

Turning the checks off is common advice for foreign key errors. In this test SET foreign_key_checks = 0 succeeded and the ALTER TABLE still failed with 3734, because supplier exists and has no supplier_id.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3734 · foreign_key_checks = 0 does not skip this check
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE supplier (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE purchase (purchase_id INT PRIMARY KEY, supplier_id INT);

-- [2] Reproduce · run as lab_a · expect ERROR 3734
SET foreign_key_checks = 0;
ALTER TABLE purchase ADD CONSTRAINT fk_purchase_supplier
  FOREIGN KEY (supplier_id) REFERENCES supplier (supplier_id);

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, column_key FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name IN ('supplier')
ORDER BY table_name, ordinal_position;

-- [4] Fix · run as lab_a
ALTER TABLE purchase ADD CONSTRAINT fk_purchase_supplier
  FOREIGN KEY (supplier_id) REFERENCES supplier (id);

-- [5] After the fix · run as lab_a · expect no error
SELECT constraint_name, column_name, referenced_table_name, referenced_column_name
FROM information_schema.key_column_usage
WHERE table_schema = DATABASE() AND table_name IN ('purchase') AND referenced_table_name IS NOT NULL
ORDER BY constraint_name, ordinal_position;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 3734 (HY000): Failed to add the foreign key constraint. Missing column 'supplier_id' for constraint 'fk_purchase_supplier' in the referenced table 'supplier'
```

After the fix:

```
+----------------------+-------------+-----------------------+------------------------+
| CONSTRAINT_NAME      | COLUMN_NAME | REFERENCED_TABLE_NAME | REFERENCED_COLUMN_NAME |
+----------------------+-------------+-----------------------+------------------------+
| fk_purchase_supplier | supplier_id | supplier              | id                     |
+----------------------+-------------+-----------------------+------------------------+
1 row in set (0.00 sec)
```

## 20. The parent was dropped and recreated with a different key
<a id="20-parent-recreated-with-another-key"></a>

This CREATE TABLE has no foreign key at all. customer was dropped with the checks off, and orders kept its foreign key to customer (id). The new customer has customer_id, so the waiting foreign key does not fit. With the checks on, the same statement gave ERROR 1215 Cannot add foreign key constraint, without naming the column.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3734 · The parent was dropped and recreated with a different key
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customer (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE orders (order_id INT PRIMARY KEY, customer_id INT,
  CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customer (id));
SET foreign_key_checks = 0;
DROP TABLE customer;

-- [2] Reproduce · run as lab_a · expect ERROR 3734
SET foreign_key_checks = 0;
CREATE TABLE customer (customer_id INT PRIMARY KEY, name VARCHAR(50));

-- [3] Check the cause · run as lab_a
SELECT table_name, constraint_name, column_name, referenced_column_name
FROM information_schema.key_column_usage
WHERE table_schema = DATABASE() AND referenced_table_name = 'customer';
SHOW TABLES;

-- [4] Fix · run as lab_a
ALTER TABLE orders DROP FOREIGN KEY fk_orders_customer;
CREATE TABLE customer (customer_id INT PRIMARY KEY, name VARCHAR(50));
ALTER TABLE orders ADD CONSTRAINT fk_orders_customer
  FOREIGN KEY (customer_id) REFERENCES customer (customer_id);

-- [5] After the fix · run as lab_a · expect no error
SELECT constraint_name, column_name, referenced_table_name, referenced_column_name
FROM information_schema.key_column_usage
WHERE table_schema = DATABASE() AND table_name IN ('orders') AND referenced_table_name IS NOT NULL
ORDER BY constraint_name, ordinal_position;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 3734 (HY000): Failed to add the foreign key constraint. Missing column 'id' for constraint 'fk_orders_customer' in the referenced table 'customer'
```

After the fix:

```
+--------------------+-------------+-----------------------+------------------------+
| CONSTRAINT_NAME    | COLUMN_NAME | REFERENCED_TABLE_NAME | REFERENCED_COLUMN_NAME |
+--------------------+-------------+-----------------------+------------------------+
| fk_orders_customer | customer_id | customer              | customer_id            |
+--------------------+-------------+-----------------------+------------------------+
1 row in set (0.00 sec)
```

## 21. RENAME TABLE put a new table in place of the parent
<a id="21-new-table-swapped-in-by-rename"></a>

The rebuilt product_new uses product_id, while price still has a foreign key to product (id). With the checks off, the final RENAME TABLE fails with 3734. With them on, the same RENAME gave ERROR 1025 and errno: 150.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3734 · RENAME TABLE put a new table in place of the parent
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE product (id INT PRIMARY KEY, name VARCHAR(50));
INSERT INTO product VALUES (1, 'Keyboard');
CREATE TABLE price (price_id INT PRIMARY KEY, product_id INT, amount INT,
  CONSTRAINT fk_price_product FOREIGN KEY (product_id) REFERENCES product (id));
CREATE TABLE product_new (product_id INT PRIMARY KEY, name VARCHAR(100));
INSERT INTO product_new SELECT id, name FROM product;
SET foreign_key_checks = 0;
DROP TABLE product;

-- [2] Reproduce · run as lab_a · expect ERROR 3734
SET foreign_key_checks = 0;
RENAME TABLE product_new TO product;

-- [3] Check the cause · run as lab_a
SELECT table_name, constraint_name, referenced_table_name, referenced_column_name
FROM information_schema.key_column_usage
WHERE table_schema = DATABASE() AND referenced_table_name = 'product';
SELECT table_name, column_name, column_key FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name IN ('product_new')
ORDER BY table_name, ordinal_position;

-- [4] Fix · run as lab_a
ALTER TABLE price DROP FOREIGN KEY fk_price_product;
RENAME TABLE product_new TO product;
ALTER TABLE price ADD CONSTRAINT fk_price_product
  FOREIGN KEY (product_id) REFERENCES product (product_id);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO price VALUES (1, 1, 30000);
SELECT constraint_name, column_name, referenced_table_name, referenced_column_name
FROM information_schema.key_column_usage
WHERE table_schema = DATABASE() AND table_name IN ('price') AND referenced_table_name IS NOT NULL
ORDER BY constraint_name, ordinal_position;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 3734 (HY000): Failed to add the foreign key constraint. Missing column 'id' for constraint 'fk_price_product' in the referenced table 'product'
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+------------------+-------------+-----------------------+------------------------+
| CONSTRAINT_NAME  | COLUMN_NAME | REFERENCED_TABLE_NAME | REFERENCED_COLUMN_NAME |
+------------------+-------------+-----------------------+------------------------+
| fk_price_product | product_id  | product               | product_id             |
+------------------+-------------+-----------------------+------------------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 3734](https://errorfixlab.96ssg.com/en/mysql-3734/). Outputs are copied from the verification run, not written by hand.
