# MySQL ERROR 1829 (HY000): Cannot drop column 'id': needed in a foreign key constraint 'fk_orders_customer' of table 'orders'

A foreign key in the table named at the end of the message references the column you are trying to drop.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-31

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1829/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1829/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1829/)

## Causes

1. [Another table's foreign key references the column](#1-drop-referenced-column)
2. [You dropped one foreign key and the error came back with another table](#2-several-tables-reference-it)
3. [SET foreign_key_checks = 0 does not get around it](#3-foreign-key-checks-off)
4. [The referencing table is in a different database](#4-child-in-another-database)
5. [A parent_id column in the same table references it](#5-category-tree-points-to-itself)
6. [Retiring an old code column that a foreign key still uses](#6-replace-old-key-column)
7. [Switching the primary key from an integer to a UUID](#7-replace-int-id-with-uuid)
8. [The column is only one part of a two-column foreign key](#8-tenant-column-in-a-composite-key)
9. [After a rename swap, the foreign key followed the old table](#9-old-table-kept-after-a-rename-swap)
10. [An empty test table still has a foreign key](#10-forgotten-empty-test-table)
11. [One referenced column stops the whole cleanup ALTER](#11-one-bad-column-in-a-cleanup-alter)
12. [The foreign key references a column that is not unique](#12-reference-to-a-non-unique-column)

## 1. Another table's foreign key references the column
<a id="1-drop-referenced-column"></a>

orders.customer_id has a foreign key to customers.id. Dropping customers.id would leave that key pointing at nothing, so MySQL refuses.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1829 · Another table's foreign key references the column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id));
INSERT INTO customers VALUES (1, 'Kim');
INSERT INTO orders VALUES (10, 1);

-- [2] Reproduce · run as lab_a · expect ERROR 1829
ALTER TABLE customers DROP COLUMN id;

-- [3] Check the cause · run as lab_a
SELECT table_name, constraint_name, column_name, referenced_column_name FROM information_schema.key_column_usage WHERE referenced_table_schema = 'lab_a' AND referenced_table_name = 'customers';

-- [4] Fix · run as lab_a
ALTER TABLE orders DROP FOREIGN KEY fk_orders_customer;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE customers DROP COLUMN id;
SHOW COLUMNS FROM customers;
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1829 (HY000): Cannot drop column 'id': needed in a foreign key constraint 'fk_orders_customer' of table 'orders'
```

After the fix:

```
Query OK, 1 row affected (0.04 sec)
Records: 1  Duplicates: 0  Warnings: 0

+-------+-------------+------+-----+---------+-------+
| Field | Type        | Null | Key | Default | Extra |
+-------+-------------+------+-----+---------+-------+
| name  | varchar(20) | YES  |     | NULL    |       |
+-------+-------------+------+-----+---------+-------+
1 row in set (0.00 sec)

+----+-------------+
| id | customer_id |
+----+-------------+
| 10 |           1 |
+----+-------------+
1 row in set (0.00 sec)
```

## 2. You dropped one foreign key and the error came back with another table
<a id="2-several-tables-reference-it"></a>

customers.id was referenced by three tables. The key on coupons was already gone, yet the ALTER still failed, this time naming orders. reviews has a key too, but the message never mentions it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1829 · You dropped one foreign key and the error came back with another table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id));
CREATE TABLE coupons (id INT PRIMARY KEY, customer_id INT, CONSTRAINT fk_coupons_customer FOREIGN KEY (customer_id) REFERENCES customers (id));
CREATE TABLE reviews (id INT PRIMARY KEY, writer_id INT, CONSTRAINT fk_reviews_writer FOREIGN KEY (writer_id) REFERENCES customers (id));
ALTER TABLE coupons DROP FOREIGN KEY fk_coupons_customer;

-- [2] Reproduce · run as lab_a · expect ERROR 1829
ALTER TABLE customers DROP COLUMN id;

-- [3] Check the cause · run as lab_a
SELECT CONCAT('ALTER TABLE ', table_schema, '.', table_name, ' DROP FOREIGN KEY ', constraint_name, ';') AS run_this FROM information_schema.referential_constraints r JOIN information_schema.key_column_usage k USING (constraint_schema, constraint_name, table_name) WHERE k.referenced_table_schema = 'lab_a' AND k.referenced_table_name = 'customers' ORDER BY table_name;

-- [4] Fix · run as lab_a
ALTER TABLE lab_a.orders DROP FOREIGN KEY fk_orders_customer;
ALTER TABLE lab_a.reviews DROP FOREIGN KEY fk_reviews_writer;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE customers DROP COLUMN id;
```

Actual error output:

```
ERROR 1829 (HY000): Cannot drop column 'id': needed in a foreign key constraint 'fk_orders_customer' of table 'orders'
```

After the fix:

```
Query OK, 0 rows affected (0.04 sec)
Records: 0  Duplicates: 0  Warnings: 0
```

## 3. SET foreign_key_checks = 0 does not get around it
<a id="3-foreign-key-checks-off"></a>

Turning the checks off is a common trick for loading data or dropping tables in any order. Here SET foreign_key_checks = 0 succeeded and the very next DROP COLUMN still failed with 1829.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1829 · SET foreign_key_checks = 0 does not get around it
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE teams (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE players (id INT PRIMARY KEY, team_id INT, CONSTRAINT fk_players_team FOREIGN KEY (team_id) REFERENCES teams (id));

-- [2] Reproduce · run as lab_a · expect ERROR 1829
SET foreign_key_checks = 0;
ALTER TABLE teams DROP COLUMN id;

-- [3] Check the cause · run as lab_a
SELECT table_name, constraint_name, referenced_table_name, delete_rule FROM information_schema.referential_constraints WHERE constraint_schema = 'lab_a';

-- [4] Fix · run as lab_a
ALTER TABLE players DROP FOREIGN KEY fk_players_team;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE teams DROP COLUMN id;
SHOW COLUMNS FROM teams;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1829 (HY000): Cannot drop column 'id': needed in a foreign key constraint 'fk_players_team' of table 'players'
```

After the fix:

```
Query OK, 0 rows affected (0.03 sec)
Records: 0  Duplicates: 0  Warnings: 0

+-------+-------------+------+-----+---------+-------+
| Field | Type        | Null | Key | Default | Extra |
+-------+-------------+------+-----+---------+-------+
| name  | varchar(20) | YES  |     | NULL    |       |
+-------+-------------+------+-----+---------+-------+
1 row in set (0.00 sec)
```

## 4. The referencing table is in a different database
<a id="4-child-in-another-database"></a>

The message says of table 'item_stats', but there is no item_stats in lab_a. The table lives in the report database, and the message does not print that.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1829 · The referencing table is in a different database
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE report;
CREATE TABLE lab_a.items (id INT PRIMARY KEY, code VARCHAR(10));
CREATE TABLE report.item_stats (id INT PRIMARY KEY, item_id INT, CONSTRAINT fk_stats_item FOREIGN KEY (item_id) REFERENCES lab_a.items (id));

-- [2] Reproduce · run as lab_a · expect ERROR 1829
ALTER TABLE items DROP COLUMN id;

-- [3] Check the cause · run as root
SELECT table_schema, table_name, constraint_name, column_name, referenced_column_name FROM information_schema.key_column_usage WHERE referenced_table_schema = 'lab_a' AND referenced_table_name = 'items' ORDER BY table_schema, table_name;

-- [4] Fix · run as root
ALTER TABLE report.item_stats DROP FOREIGN KEY fk_stats_item;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE items DROP COLUMN id;
```

Actual error output:

```
ERROR 1829 (HY000): Cannot drop column 'id': needed in a foreign key constraint 'fk_stats_item' of table 'item_stats'
```

After the fix:

```
Query OK, 0 rows affected (0.03 sec)
Records: 0  Duplicates: 0  Warnings: 0
```

## 5. A parent_id column in the same table references it
<a id="5-category-tree-points-to-itself"></a>

In a category tree, parent_id references id of the same table. The table named in the message is the very table you are altering.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1829 · A parent_id column in the same table references it
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE category (id INT PRIMARY KEY, parent_id INT, path VARCHAR(50) NOT NULL, CONSTRAINT fk_category_parent FOREIGN KEY (parent_id) REFERENCES category (id));
INSERT INTO category VALUES (1, NULL, 'food'), (2, 1, 'food/fruit');

-- [2] Reproduce · run as lab_a · expect ERROR 1829
ALTER TABLE category DROP COLUMN id;

-- [3] Check the cause · run as lab_a
SELECT table_schema, table_name, constraint_name, column_name, referenced_column_name FROM information_schema.key_column_usage WHERE referenced_table_schema = 'lab_a' AND referenced_table_name = 'category' ORDER BY table_schema, table_name;

-- [4] Fix · run as lab_a
ALTER TABLE category DROP FOREIGN KEY fk_category_parent;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE category DROP COLUMN id, DROP COLUMN parent_id, ADD PRIMARY KEY (path);
SELECT * FROM category;
```

Actual error output:

```
ERROR 1829 (HY000): Cannot drop column 'id': needed in a foreign key constraint 'fk_category_parent' of table 'category'
```

After the fix:

```
Query OK, 0 rows affected (0.04 sec)
Records: 0  Duplicates: 0  Warnings: 0

+------------+
| path       |
+------------+
| food       |
| food/fruit |
+------------+
2 rows in set (0.00 sec)
```

## 6. Retiring an old code column that a foreign key still uses
<a id="6-replace-old-key-column"></a>

stock was being moved from products.old_code to products.id. The new product_id values were filled in, but the foreign key was still on the old code.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1829 · Retiring an old code column that a foreign key still uses
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, old_code VARCHAR(10) NOT NULL, name VARCHAR(20), UNIQUE KEY uk_products_old_code (old_code));
CREATE TABLE stock (id INT PRIMARY KEY, product_code VARCHAR(10), product_id INT, qty INT, CONSTRAINT fk_stock_product_code FOREIGN KEY (product_code) REFERENCES products (old_code));
INSERT INTO products VALUES (1, 'P-001', 'Pen');
INSERT INTO stock VALUES (100, 'P-001', NULL, 5);
UPDATE stock s JOIN products p ON p.old_code = s.product_code SET s.product_id = p.id;

-- [2] Reproduce · run as lab_a · expect ERROR 1829
ALTER TABLE products DROP COLUMN old_code;

-- [3] Check the cause · run as lab_a
SELECT table_name, constraint_name, column_name, referenced_column_name FROM information_schema.key_column_usage WHERE referenced_table_schema = 'lab_a' AND referenced_table_name = 'products';

-- [4] Fix · run as lab_a
ALTER TABLE stock DROP FOREIGN KEY fk_stock_product_code, ADD CONSTRAINT fk_stock_product FOREIGN KEY (product_id) REFERENCES products (id);

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE products DROP COLUMN old_code;
ALTER TABLE stock DROP COLUMN product_code;
SELECT s.id, p.name, s.qty FROM stock s JOIN products p ON p.id = s.product_id;
```

Actual error output:

```
ERROR 1829 (HY000): Cannot drop column 'old_code': needed in a foreign key constraint 'fk_stock_product_code' of table 'stock'
```

After the fix:

```
Query OK, 0 rows affected (0.03 sec)
Records: 0  Duplicates: 0  Warnings: 0

Query OK, 0 rows affected (0.04 sec)
Records: 0  Duplicates: 0  Warnings: 0

+-----+------+------+
| id  | name | qty  |
+-----+------+------+
| 100 | Pen  |    5 |
+-----+------+------+
1 row in set (0.00 sec)
```

## 7. Switching the primary key from an integer to a UUID
<a id="7-replace-int-id-with-uuid"></a>

users already had a uid column, so the ALTER tried to drop id and make uid the primary key in one step. posts.user_id still referenced id.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1829 · Switching the primary key from an integer to a UUID
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, uid CHAR(36) NOT NULL, name VARCHAR(20));
CREATE TABLE posts (id INT PRIMARY KEY, user_id INT, title VARCHAR(20), CONSTRAINT fk_posts_user FOREIGN KEY (user_id) REFERENCES users (id));
INSERT INTO users VALUES (1, '11111111-aaaa-4aaa-8aaa-111111111111', 'Kim'), (2, '22222222-bbbb-4bbb-8bbb-222222222222', 'Lee');
INSERT INTO posts VALUES (10, 1, 'hello'), (11, 2, 'notes');

-- [2] Reproduce · run as lab_a · expect ERROR 1829
ALTER TABLE users DROP PRIMARY KEY, DROP COLUMN id, ADD PRIMARY KEY (uid);

-- [3] Check the cause · run as lab_a
SELECT table_schema, table_name, constraint_name, column_name, referenced_column_name FROM information_schema.key_column_usage WHERE referenced_table_schema = 'lab_a' AND referenced_table_name = 'users' ORDER BY table_schema, table_name;

-- [4] Fix · run as lab_a
ALTER TABLE posts ADD COLUMN user_uid CHAR(36);
UPDATE posts p JOIN users u ON u.id = p.user_id SET p.user_uid = u.uid;
ALTER TABLE posts DROP FOREIGN KEY fk_posts_user;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE users DROP PRIMARY KEY, DROP COLUMN id, ADD PRIMARY KEY (uid);
ALTER TABLE posts DROP COLUMN user_id, ADD CONSTRAINT fk_posts_user_uid FOREIGN KEY (user_uid) REFERENCES users (uid);
SELECT p.id, p.title, u.name FROM posts p JOIN users u ON u.uid = p.user_uid ORDER BY p.id;
```

Actual error output:

```
ERROR 1829 (HY000): Cannot drop column 'id': needed in a foreign key constraint 'fk_posts_user' of table 'posts'
```

After the fix:

```
Query OK, 0 rows affected (0.04 sec)
Records: 0  Duplicates: 0  Warnings: 0

Query OK, 2 rows affected (0.04 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+-------+------+
| id | title | name |
+----+-------+------+
| 10 | hello | Kim  |
| 11 | notes | Lee  |
+----+-------+------+
2 rows in set (0.00 sec)
```

## 8. The column is only one part of a two-column foreign key
<a id="8-tenant-column-in-a-composite-key"></a>

invoice_lines references (tenant_id, invoice_no) together. Dropping tenant_id alone breaks the whole key, so it is blocked as well.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1829 · The column is only one part of a two-column foreign key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE invoices (tenant_id INT, invoice_no INT, total INT, PRIMARY KEY (tenant_id, invoice_no));
CREATE TABLE invoice_lines (id INT PRIMARY KEY, tenant_id INT, invoice_no INT, amount INT, CONSTRAINT fk_lines_invoice FOREIGN KEY (tenant_id, invoice_no) REFERENCES invoices (tenant_id, invoice_no));
INSERT INTO invoices VALUES (1, 1001, 300), (1, 1002, 500);
INSERT INTO invoice_lines VALUES (1, 1, 1001, 300), (2, 1, 1002, 500);

-- [2] Reproduce · run as lab_a · expect ERROR 1829
ALTER TABLE invoices DROP COLUMN tenant_id;

-- [3] Check the cause · run as lab_a
SELECT constraint_name, ordinal_position, column_name, referenced_column_name FROM information_schema.key_column_usage WHERE table_schema = 'lab_a' AND referenced_table_name = 'invoices' ORDER BY ordinal_position;
SELECT invoice_no, COUNT(*) AS cnt FROM invoices GROUP BY invoice_no HAVING COUNT(*) > 1;

-- [4] Fix · run as lab_a
ALTER TABLE invoice_lines DROP FOREIGN KEY fk_lines_invoice;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE invoices DROP COLUMN tenant_id;
ALTER TABLE invoice_lines DROP COLUMN tenant_id, ADD CONSTRAINT fk_lines_invoice_no FOREIGN KEY (invoice_no) REFERENCES invoices (invoice_no);
SHOW COLUMNS FROM invoices;
```

Actual error output:

```
ERROR 1829 (HY000): Cannot drop column 'tenant_id': needed in a foreign key constraint 'fk_lines_invoice' of table 'invoice_lines'
```

After the fix:

```
Query OK, 0 rows affected (0.04 sec)
Records: 0  Duplicates: 0  Warnings: 0

Query OK, 2 rows affected (0.05 sec)
Records: 2  Duplicates: 0  Warnings: 0

+------------+------+------+-----+---------+-------+
| Field      | Type | Null | Key | Default | Extra |
+------------+------+------+-----+---------+-------+
| invoice_no | int  | NO   | PRI | NULL    |       |
| total      | int  | YES  |     | NULL    |       |
+------------+------+------+-----+---------+-------+
2 rows in set (0.00 sec)
```

## 9. After a rename swap, the foreign key followed the old table
<a id="9-old-table-kept-after-a-rename-swap"></a>

customers was replaced by renaming: the old one became customers_old and a new copy took its name. Cleaning up customers_old failed because of orders.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1829 · After a rename swap, the foreign key followed the old table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id));
INSERT INTO customers VALUES (1, 'Kim');
INSERT INTO orders VALUES (10, 1);
CREATE TABLE customers_new (id INT PRIMARY KEY, name VARCHAR(100));
INSERT INTO customers_new SELECT * FROM customers;
RENAME TABLE customers TO customers_old, customers_new TO customers;

-- [2] Reproduce · run as lab_a · expect ERROR 1829
ALTER TABLE customers_old DROP COLUMN id;

-- [3] Check the cause · run as lab_a
SELECT table_name, constraint_name, referenced_table_name FROM information_schema.referential_constraints WHERE constraint_schema = 'lab_a';

-- [4] Fix · run as lab_a
ALTER TABLE orders DROP FOREIGN KEY fk_orders_customer, ADD CONSTRAINT fk_orders_customer_new FOREIGN KEY (customer_id) REFERENCES customers (id);

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE customers_old DROP COLUMN id;
SELECT table_name, constraint_name, referenced_table_name FROM information_schema.referential_constraints WHERE constraint_schema = 'lab_a';
```

Actual error output:

```
ERROR 1829 (HY000): Cannot drop column 'id': needed in a foreign key constraint 'fk_orders_customer' of table 'orders'
```

After the fix:

```
Query OK, 1 row affected (0.04 sec)
Records: 1  Duplicates: 0  Warnings: 0

+------------+------------------------+-----------------------+
| TABLE_NAME | CONSTRAINT_NAME        | REFERENCED_TABLE_NAME |
+------------+------------------------+-----------------------+
| orders     | fk_orders_customer_new | customers             |
+------------+------------------------+-----------------------+
1 row in set (0.00 sec)
```

## 10. An empty test table still has a foreign key
<a id="10-forgotten-empty-test-table"></a>

coupon_use_test has no rows. MySQL looks at the definition of the key and not at the data, so an empty table blocks the drop just the same.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1829 · An empty test table still has a foreign key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE coupons (id INT PRIMARY KEY, code VARCHAR(10));
CREATE TABLE coupon_use_test (id INT PRIMARY KEY, coupon_id INT, CONSTRAINT fk_use_test_coupon FOREIGN KEY (coupon_id) REFERENCES coupons (id));

-- [2] Reproduce · run as lab_a · expect ERROR 1829
ALTER TABLE coupons DROP COLUMN id;

-- [3] Check the cause · run as lab_a
SELECT COUNT(*) AS row_count FROM coupon_use_test;
SELECT table_name, create_time FROM information_schema.tables WHERE table_schema = 'lab_a' AND table_name = 'coupon_use_test' AND create_time IS NOT NULL;

-- [4] Fix · run as lab_a
DROP TABLE coupon_use_test;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE coupons DROP COLUMN id;
```

Actual error output:

```
ERROR 1829 (HY000): Cannot drop column 'id': needed in a foreign key constraint 'fk_use_test_coupon' of table 'coupon_use_test'
```

After the fix:

```
Query OK, 0 rows affected (0.04 sec)
Records: 0  Duplicates: 0  Warnings: 0
```

## 11. One referenced column stops the whole cleanup ALTER
<a id="11-one-bad-column-in-a-cleanup-alter"></a>

The ALTER dropped three columns at once. Only region_code is referenced, but fax and memo were not dropped either.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1829 · One referenced column stops the whole cleanup ALTER
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stores (id INT PRIMARY KEY, name VARCHAR(20), fax VARCHAR(20), region_code VARCHAR(5) NOT NULL, memo VARCHAR(50), UNIQUE KEY uk_stores_region (region_code));
CREATE TABLE sales (id INT PRIMARY KEY, region_code VARCHAR(5), CONSTRAINT fk_sales_region FOREIGN KEY (region_code) REFERENCES stores (region_code));

-- [2] Reproduce · run as lab_a · expect ERROR 1829
ALTER TABLE stores DROP COLUMN fax, DROP COLUMN region_code, DROP COLUMN memo;

-- [3] Check the cause · run as lab_a
SHOW COLUMNS FROM stores;
SELECT table_name, constraint_name, referenced_column_name FROM information_schema.key_column_usage WHERE referenced_table_schema = 'lab_a' AND referenced_table_name = 'stores';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE stores DROP COLUMN fax, DROP COLUMN memo;
SHOW COLUMNS FROM stores;
```

Actual error output:

```
ERROR 1829 (HY000): Cannot drop column 'region_code': needed in a foreign key constraint 'fk_sales_region' of table 'sales'
```

After the fix:

```
Query OK, 0 rows affected (0.12 sec)
Records: 0  Duplicates: 0  Warnings: 0

+-------------+-------------+------+-----+---------+-------+
| Field       | Type        | Null | Key | Default | Extra |
+-------------+-------------+------+-----+---------+-------+
| id          | int         | NO   | PRI | NULL    |       |
| name        | varchar(20) | YES  |     | NULL    |       |
| region_code | varchar(5)  | NO   | UNI | NULL    |       |
+-------------+-------------+------+-----+---------+-------+
3 rows in set (0.00 sec)
```

## 12. The foreign key references a column that is not unique
<a id="12-reference-to-a-non-unique-column"></a>

payments.currency references rates.currency, which only has an ordinary index. MySQL 8.4 rejects new keys like this by default. We created it with restrict_fk_on_non_standard_key turned off, to stand in for a schema that already had one.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1829 · The foreign key references a column that is not unique
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SET SESSION restrict_fk_on_non_standard_key = OFF;
CREATE TABLE lab_a.rates (id INT PRIMARY KEY, currency CHAR(3), rate_date DATE, KEY ix_rates_currency (currency));
CREATE TABLE lab_a.payments (id INT PRIMARY KEY, currency CHAR(3), CONSTRAINT fk_payments_currency FOREIGN KEY (currency) REFERENCES lab_a.rates (currency));

-- [2] Reproduce · run as lab_a · expect ERROR 1829
ALTER TABLE rates DROP COLUMN currency;

-- [3] Check the cause · run as lab_a
SELECT index_name, column_name, non_unique FROM information_schema.statistics WHERE table_schema = 'lab_a' AND table_name = 'rates' ORDER BY index_name;
SELECT table_name, constraint_name, unique_constraint_name FROM information_schema.referential_constraints WHERE constraint_schema = 'lab_a';

-- [4] Fix · run as lab_a
ALTER TABLE payments DROP FOREIGN KEY fk_payments_currency;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE rates DROP COLUMN currency;
SHOW COLUMNS FROM rates;
```

Actual error output:

```
ERROR 1829 (HY000): Cannot drop column 'currency': needed in a foreign key constraint 'fk_payments_currency' of table 'payments'
```

After the fix:

```
Query OK, 0 rows affected (0.03 sec)
Records: 0  Duplicates: 0  Warnings: 0

+-----------+------+------+-----+---------+-------+
| Field     | Type | Null | Key | Default | Extra |
+-----------+------+------+-----+---------+-------+
| id        | int  | NO   | PRI | NULL    |       |
| rate_date | date | YES  |     | NULL    |       |
+-----------+------+------+-----+---------+-------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1829](https://errorfixlab.96ssg.com/en/mysql-1829/). Outputs are copied from the verification run, not written by hand.
