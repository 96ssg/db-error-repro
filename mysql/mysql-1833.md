# MySQL ERROR 1833 (HY000): Cannot change column 'id': used in a foreign key constraint

ALTER TABLE tried to change a column that a foreign key in another table points at.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1833/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1833/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1833/)

## Causes

1. [Adding AUTO_INCREMENT to a primary key that a foreign key references](#1-add-auto-increment-to-parent-pk)
2. [Two child tables reference the key, but the message names one](#2-several-tables-reference-the-key)
3. [MODIFY to add a comment dropped AUTO_INCREMENT by accident](#3-modify-left-out-auto-increment)
4. [VARCHAR(63) was fine, VARCHAR(64) fails](#4-varchar-longer-than-63)
5. [A DECIMAL(5,0) account number has run out of digits](#5-decimal-key-needs-more-digits)
6. [A new ENUM value was placed between the existing ones](#6-enum-value-added-in-the-middle)
7. [The table references itself (parent_id)](#7-self-referencing-table)
8. [The parent has a row with id 0](#8-row-with-id-zero)
9. [The child table is in another database](#9-child-table-in-another-database)
10. [CHAR(5) code changed to VARCHAR(10)](#10-char-code-to-varchar)
11. [VARCHAR(50) cut down to VARCHAR(20)](#11-shorten-varchar-key)

## 1. Adding AUTO_INCREMENT to a primary key that a foreign key references
<a id="1-add-auto-increment-to-parent-pk"></a>

customers.id was created as a plain INT, and orders.customer_id already points at it through fk_orders_customer. Adding AUTO_INCREMENT rebuilds the table, which MySQL refuses while the foreign key is there.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1833 · Adding AUTO_INCREMENT to a primary key that a foreign key references
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT NOT NULL PRIMARY KEY, name VARCHAR(30));
CREATE TABLE orders (
  id INT NOT NULL PRIMARY KEY,
  customer_id INT,
  CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id)
);
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO orders VALUES (10, 1), (11, 2);

-- [2] Reproduce · run as lab_a · expect ERROR 1833
ALTER TABLE customers MODIFY id INT NOT NULL AUTO_INCREMENT;

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, constraint_name, referenced_table_name, referenced_column_name
  FROM information_schema.key_column_usage
 WHERE table_schema = 'lab_a' AND referenced_table_name = 'customers';

-- [4] Fix · run as lab_a
ALTER TABLE orders DROP FOREIGN KEY fk_orders_customer;
ALTER TABLE customers MODIFY id INT NOT NULL AUTO_INCREMENT;
ALTER TABLE orders ADD CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO customers (name) VALUES ('Park');
SELECT id, name FROM customers ORDER BY id;
```

Actual error output:

```
ERROR 1833 (HY000): Cannot change column 'id': used in a foreign key constraint 'fk_orders_customer' of table 'lab_a.orders'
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

## 2. Two child tables reference the key, but the message names one
<a id="2-several-tables-reference-the-key"></a>

Fix the key named in the message and the next ALTER fails on the other child. List them all first. The query below writes the DROP statements and also shows the rules you have to restore.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1833 · Two child tables reference the key, but the message names one
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT NOT NULL PRIMARY KEY, name VARCHAR(30));
CREATE TABLE orders (id INT NOT NULL PRIMARY KEY, customer_id INT,
  CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id));
CREATE TABLE addresses (id INT NOT NULL PRIMARY KEY, customer_id INT,
  CONSTRAINT fk_addresses_customer FOREIGN KEY (customer_id) REFERENCES customers (id) ON DELETE CASCADE);
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO orders VALUES (10, 1);
INSERT INTO addresses VALUES (100, 2);

-- [2] Reproduce · run as lab_a · expect ERROR 1833
ALTER TABLE customers MODIFY id INT NOT NULL AUTO_INCREMENT;

-- [3] Check the cause · run as lab_a
SELECT CONCAT('ALTER TABLE ', k.table_name, ' DROP FOREIGN KEY ', k.constraint_name, ';') AS drop_first,
       CONCAT('ON DELETE ', r.delete_rule, ' ON UPDATE ', r.update_rule) AS rules_to_keep
  FROM information_schema.key_column_usage k
  JOIN information_schema.referential_constraints r
    ON r.constraint_schema = k.constraint_schema AND r.constraint_name = k.constraint_name
 WHERE k.referenced_table_schema = 'lab_a' AND k.referenced_table_name = 'customers'
 ORDER BY k.table_name;

-- [4] Fix · run as lab_a
ALTER TABLE addresses DROP FOREIGN KEY fk_addresses_customer;
ALTER TABLE orders DROP FOREIGN KEY fk_orders_customer;
ALTER TABLE customers MODIFY id INT NOT NULL AUTO_INCREMENT;
ALTER TABLE orders ADD CONSTRAINT fk_orders_customer
  FOREIGN KEY (customer_id) REFERENCES customers (id);
ALTER TABLE addresses ADD CONSTRAINT fk_addresses_customer
  FOREIGN KEY (customer_id) REFERENCES customers (id) ON DELETE CASCADE;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO customers (name) VALUES ('Park');
SELECT id, name FROM customers ORDER BY id;
SELECT table_name, constraint_name, delete_rule
  FROM information_schema.referential_constraints
 WHERE constraint_schema = 'lab_a' ORDER BY table_name;
```

Actual error output:

```
ERROR 1833 (HY000): Cannot change column 'id': used in a foreign key constraint 'fk_orders_customer' of table 'lab_a.orders'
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

+------------+-----------------------+-------------+
| TABLE_NAME | CONSTRAINT_NAME       | DELETE_RULE |
+------------+-----------------------+-------------+
| addresses  | fk_addresses_customer | CASCADE     |
| orders     | fk_orders_customer    | NO ACTION   |
+------------+-----------------------+-------------+
2 rows in set (0.00 sec)
```

## 3. MODIFY to add a comment dropped AUTO_INCREMENT by accident
<a id="3-modify-left-out-auto-increment"></a>

The goal was only a column comment. But MODIFY replaces the whole definition, so leaving out AUTO_INCREMENT asks MySQL to remove it, and that needs a rebuild.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1833 · MODIFY to add a comment dropped AUTO_INCREMENT by accident
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT NOT NULL AUTO_INCREMENT PRIMARY KEY, name VARCHAR(30));
CREATE TABLE orders (id INT NOT NULL PRIMARY KEY, customer_id INT,
  CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id));
INSERT INTO customers (name) VALUES ('Kim');
INSERT INTO orders VALUES (10, 1);

-- [2] Reproduce · run as lab_a · expect ERROR 1833
ALTER TABLE customers MODIFY id INT NOT NULL COMMENT 'customer number';

-- [3] Check the cause · run as lab_a
SELECT column_name, column_type, is_nullable, extra
  FROM information_schema.columns
 WHERE table_schema = 'lab_a' AND table_name = 'customers' AND column_name = 'id';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE customers MODIFY id INT NOT NULL AUTO_INCREMENT COMMENT 'customer number';
INSERT INTO customers (name) VALUES ('Lee');
SELECT id, name FROM customers ORDER BY id;
```

Actual error output:

```
ERROR 1833 (HY000): Cannot change column 'id': used in a foreign key constraint 'fk_orders_customer' of table 'lab_a.orders'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0

Query OK, 1 row affected (0.00 sec)

+----+------+
| id | name |
+----+------+
|  1 | Kim  |
|  2 | Lee  |
+----+------+
2 rows in set (0.00 sec)
```

## 4. VARCHAR(63) was fine, VARCHAR(64) fails
<a id="4-varchar-longer-than-63"></a>

Growing sku from 20 to 63 worked with the foreign key in place (last setup step). One character more failed. In utf8mb4 a character takes up to 4 bytes, so 64 characters are 256 bytes, and the length no longer fits in one byte. The column storage changes and the table must be rebuilt.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1833 · VARCHAR(63) was fine, VARCHAR(64) fails
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (sku VARCHAR(20) NOT NULL PRIMARY KEY, name VARCHAR(30));
CREATE TABLE stock (id INT NOT NULL PRIMARY KEY, sku VARCHAR(20), qty INT,
  CONSTRAINT fk_stock_sku FOREIGN KEY (sku) REFERENCES products (sku));
INSERT INTO products VALUES ('A-100', 'Desk');
INSERT INTO stock VALUES (1, 'A-100', 5);
ALTER TABLE products MODIFY sku VARCHAR(63) NOT NULL;

-- [2] Reproduce · run as lab_a · expect ERROR 1833
ALTER TABLE products MODIFY sku VARCHAR(64) NOT NULL;

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, character_set_name, character_maximum_length, character_octet_length
  FROM information_schema.columns
 WHERE table_schema = 'lab_a' AND column_name = 'sku'
 ORDER BY table_name;

-- [4] Fix · run as lab_a
ALTER TABLE stock DROP FOREIGN KEY fk_stock_sku;
ALTER TABLE products MODIFY sku VARCHAR(64) NOT NULL;
ALTER TABLE stock MODIFY sku VARCHAR(64),
  ADD CONSTRAINT fk_stock_sku FOREIGN KEY (sku) REFERENCES products (sku);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO products VALUES (REPEAT('X', 64), 'Long code');
INSERT INTO stock VALUES (2, REPEAT('X', 64), 1);
SELECT p.name, CHAR_LENGTH(s.sku) AS sku_length, s.qty
  FROM stock s JOIN products p ON p.sku = s.sku ORDER BY s.id;
```

Actual error output:

```
ERROR 1833 (HY000): Cannot change column 'sku': used in a foreign key constraint 'fk_stock_sku' of table 'lab_a.stock'
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.01 sec)

+-----------+------------+------+
| name      | sku_length | qty  |
+-----------+------------+------+
| Desk      |          5 |    5 |
| Long code |         64 |    1 |
+-----------+------------+------+
2 rows in set (0.00 sec)
```

## 5. A DECIMAL(5,0) account number has run out of digits
<a id="5-decimal-key-needs-more-digits"></a>

99999 is taken, so the key needs more digits. Changing accounts.acct_no to DECIMAL(10,0) fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1833 · A DECIMAL(5,0) account number has run out of digits
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE accounts (acct_no DECIMAL(5,0) NOT NULL PRIMARY KEY, owner VARCHAR(30));
CREATE TABLE payments (id INT NOT NULL PRIMARY KEY, acct_no DECIMAL(5,0), amount INT,
  CONSTRAINT fk_payments_acct FOREIGN KEY (acct_no) REFERENCES accounts (acct_no));
INSERT INTO accounts VALUES (99999, 'Kim');
INSERT INTO payments VALUES (1, 99999, 500);

-- [2] Reproduce · run as lab_a · expect ERROR 1833
ALTER TABLE accounts MODIFY acct_no DECIMAL(10,0) NOT NULL;

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, column_type, is_nullable
  FROM information_schema.columns
 WHERE table_schema = 'lab_a' AND column_name = 'acct_no'
 ORDER BY table_name;

-- [4] Fix · run as lab_a
SET foreign_key_checks = 0;
ALTER TABLE accounts MODIFY acct_no DECIMAL(10,0) NOT NULL;
ALTER TABLE payments MODIFY acct_no DECIMAL(10,0);
SET foreign_key_checks = 1;

-- [5] After the fix · run as lab_a · expect no error
SELECT table_name, column_name, column_type, is_nullable
  FROM information_schema.columns
 WHERE table_schema = 'lab_a' AND column_name = 'acct_no'
 ORDER BY table_name;
INSERT INTO accounts VALUES (100000, 'Lee');
INSERT INTO payments VALUES (2, 100000, 700);
SELECT p.id, p.acct_no, a.owner FROM payments p JOIN accounts a ON a.acct_no = p.acct_no ORDER BY p.id;
SELECT constraint_name, table_name, referenced_table_name
  FROM information_schema.referential_constraints
 WHERE constraint_schema = 'lab_a';
```

Actual error output:

```
ERROR 1833 (HY000): Cannot change column 'acct_no': used in a foreign key constraint 'fk_payments_acct' of table 'lab_a.payments'
```

After the fix:

```
+------------+-------------+---------------+-------------+
| TABLE_NAME | COLUMN_NAME | COLUMN_TYPE   | IS_NULLABLE |
+------------+-------------+---------------+-------------+
| accounts   | acct_no     | decimal(10,0) | NO          |
| payments   | acct_no     | decimal(10,0) | YES         |
+------------+-------------+---------------+-------------+
2 rows in set (0.00 sec)

Query OK, 1 row affected (0.01 sec)

Query OK, 1 row affected (0.00 sec)

+----+---------+-------+
| id | acct_no | owner |
+----+---------+-------+
|  1 |   99999 | Kim   |
|  2 |  100000 | Lee   |
+----+---------+-------+
2 rows in set (0.00 sec)

+------------------+------------+-----------------------+
| CONSTRAINT_NAME  | TABLE_NAME | REFERENCED_TABLE_NAME |
+------------------+------------+-----------------------+
| fk_payments_acct | payments   | accounts              |
+------------------+------------+-----------------------+
1 row in set (0.00 sec)
```

## 6. A new ENUM value was placed between the existing ones
<a id="6-enum-value-added-in-the-middle"></a>

ENUM values are stored as numbers. Putting plus between basic and pro would turn pro from 2 into 3, so existing rows need rewriting.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1833 · A new ENUM value was placed between the existing ones
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE plans (plan ENUM('basic', 'pro') NOT NULL PRIMARY KEY, price INT);
CREATE TABLE subscriptions (id INT NOT NULL PRIMARY KEY, plan ENUM('basic', 'pro'),
  CONSTRAINT fk_subscriptions_plan FOREIGN KEY (plan) REFERENCES plans (plan));
INSERT INTO plans VALUES ('basic', 10), ('pro', 30);
INSERT INTO subscriptions VALUES (1, 'pro');

-- [2] Reproduce · run as lab_a · expect ERROR 1833
ALTER TABLE plans MODIFY plan ENUM('basic', 'plus', 'pro') NOT NULL;

-- [3] Check the cause · run as lab_a
SELECT plan, plan + 0 AS stored_number FROM plans ORDER BY plan;
SELECT id, plan, plan + 0 AS stored_number FROM subscriptions;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE plans MODIFY plan ENUM('basic', 'pro', 'plus') NOT NULL;
ALTER TABLE subscriptions MODIFY plan ENUM('basic', 'pro', 'plus');
INSERT INTO plans VALUES ('plus', 20);
INSERT INTO subscriptions VALUES (2, 'plus');
SELECT s.id, s.plan, p.price FROM subscriptions s JOIN plans p ON p.plan = s.plan ORDER BY s.id;
```

Actual error output:

```
ERROR 1833 (HY000): Cannot change column 'plan': used in a foreign key constraint 'fk_subscriptions_plan' of table 'lab_a.subscriptions'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0

Query OK, 0 rows affected (0.00 sec)
Records: 0  Duplicates: 0  Warnings: 0

Query OK, 1 row affected (0.01 sec)

Query OK, 1 row affected (0.00 sec)

+----+------+-------+
| id | plan | price |
+----+------+-------+
|  1 | pro  |    30 |
|  2 | plus |    20 |
+----+------+-------+
2 rows in set (0.00 sec)
```

## 7. The table references itself (parent_id)
<a id="7-self-referencing-table"></a>

The table named in the message is categories, the same one you are altering. Its own parent_id key blocks the change.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1833 · The table references itself (parent_id)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE categories (id INT NOT NULL PRIMARY KEY, name VARCHAR(30), parent_id INT,
  CONSTRAINT fk_categories_parent FOREIGN KEY (parent_id) REFERENCES categories (id));
INSERT INTO categories VALUES (1, 'Furniture', NULL), (2, 'Desks', 1);

-- [2] Reproduce · run as lab_a · expect ERROR 1833
ALTER TABLE categories MODIFY id INT NOT NULL AUTO_INCREMENT;

-- [3] Check the cause · run as lab_a
SELECT table_schema, table_name, column_name, constraint_name
  FROM information_schema.key_column_usage
 WHERE referenced_table_schema = 'lab_a' AND referenced_table_name = 'categories'
 ORDER BY table_schema, table_name;

-- [4] Fix · run as lab_a
ALTER TABLE categories
  DROP FOREIGN KEY fk_categories_parent,
  MODIFY id INT NOT NULL AUTO_INCREMENT;
ALTER TABLE categories
  ADD CONSTRAINT fk_categories_parent FOREIGN KEY (parent_id) REFERENCES categories (id);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO categories (name, parent_id) VALUES ('Chairs', 1);
SELECT id, name, parent_id FROM categories ORDER BY id;
```

Actual error output:

```
ERROR 1833 (HY000): Cannot change column 'id': used in a foreign key constraint 'fk_categories_parent' of table 'lab_a.categories'
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+-----------+-----------+
| id | name      | parent_id |
+----+-----------+-----------+
|  1 | Furniture |      NULL |
|  2 | Desks     |         1 |
|  3 | Chairs    |         1 |
+----+-----------+-----------+
3 rows in set (0.00 sec)
```

## 8. The parent has a row with id 0
<a id="8-row-with-id-zero"></a>

Guest orders point at customer 0. AUTO_INCREMENT treats 0 as "give me the next number", so after the foreign key is out of the way the rebuild tries to renumber that row. In a separate run without the setting below it stopped with error 1062, ALTER TABLE causes auto_increment resequencing.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1833 · The parent has a row with id 0
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT NOT NULL PRIMARY KEY, name VARCHAR(30));
CREATE TABLE orders (id INT NOT NULL PRIMARY KEY, customer_id INT,
  CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id));
INSERT INTO customers VALUES (0, 'Guest'), (1, 'Kim');
INSERT INTO orders VALUES (10, 0), (11, 1);

-- [2] Reproduce · run as lab_a · expect ERROR 1833
ALTER TABLE customers MODIFY id INT NOT NULL AUTO_INCREMENT;

-- [3] Check the cause · run as lab_a
SELECT c.id, c.name, COUNT(o.id) AS orders
  FROM customers c LEFT JOIN orders o ON o.customer_id = c.id
 GROUP BY c.id, c.name ORDER BY c.id;
SELECT @@sql_mode LIKE '%NO_AUTO_VALUE_ON_ZERO%' AS zero_is_kept;

-- [4] Fix · run as lab_a
SET SESSION sql_mode = CONCAT(@@sql_mode, ',NO_AUTO_VALUE_ON_ZERO');
ALTER TABLE orders DROP FOREIGN KEY fk_orders_customer;
ALTER TABLE customers MODIFY id INT NOT NULL AUTO_INCREMENT;
ALTER TABLE orders ADD CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO customers (name) VALUES ('Lee');
SELECT id, name FROM customers ORDER BY id;
```

Actual error output:

```
ERROR 1833 (HY000): Cannot change column 'id': used in a foreign key constraint 'fk_orders_customer' of table 'lab_a.orders'
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+-------+
| id | name  |
+----+-------+
|  0 | Guest |
|  1 | Kim   |
|  2 | Lee   |
+----+-------+
3 rows in set (0.00 sec)
```

## 9. The child table is in another database
<a id="9-child-table-in-another-database"></a>

Looking through shop finds no foreign key on customers. The message ends with 'billing.invoices': the part before the dot is the database.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1833 · The child table is in another database
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE DATABASE billing;
CREATE TABLE shop.customers (id INT NOT NULL PRIMARY KEY, name VARCHAR(30));
CREATE TABLE billing.invoices (id INT NOT NULL PRIMARY KEY, customer_id INT,
  CONSTRAINT fk_invoices_customer FOREIGN KEY (customer_id) REFERENCES shop.customers (id));
INSERT INTO shop.customers VALUES (1, 'Kim');
INSERT INTO billing.invoices VALUES (500, 1);

-- [2] Reproduce · run as root · expect ERROR 1833
ALTER TABLE shop.customers MODIFY id INT NOT NULL AUTO_INCREMENT;

-- [3] Check the cause · run as root
SELECT COUNT(*) AS found_in_shop
  FROM information_schema.key_column_usage
 WHERE table_schema = 'shop' AND referenced_table_name = 'customers';
SELECT table_schema, table_name, column_name, constraint_name
  FROM information_schema.key_column_usage
 WHERE referenced_table_schema = 'shop' AND referenced_table_name = 'customers'
 ORDER BY table_schema, table_name;

-- [4] Fix · run as root
ALTER TABLE billing.invoices DROP FOREIGN KEY fk_invoices_customer;
ALTER TABLE shop.customers MODIFY id INT NOT NULL AUTO_INCREMENT;
ALTER TABLE billing.invoices ADD CONSTRAINT fk_invoices_customer
  FOREIGN KEY (customer_id) REFERENCES shop.customers (id);

-- [5] After the fix · run as root · expect no error
INSERT INTO shop.customers (name) VALUES ('Lee');
SELECT id, name FROM shop.customers ORDER BY id;
```

Actual error output:

```
ERROR 1833 (HY000): Cannot change column 'id': used in a foreign key constraint 'fk_invoices_customer' of table 'billing.invoices'
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+------+
| id | name |
+----+------+
|  1 | Kim  |
|  2 | Lee  |
+----+------+
2 rows in set (0.00 sec)
```

## 10. CHAR(5) code changed to VARCHAR(10)
<a id="10-char-code-to-varchar"></a>

New warehouse codes such as SEL-WEST do not fit in 5 characters. CHAR to VARCHAR is a type change, so the short length does not help here.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1833 · CHAR(5) code changed to VARCHAR(10)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE warehouses (code CHAR(5) NOT NULL PRIMARY KEY, city VARCHAR(30));
CREATE TABLE shelves (id INT NOT NULL PRIMARY KEY, code CHAR(5),
  CONSTRAINT fk_shelves_code FOREIGN KEY (code) REFERENCES warehouses (code));
INSERT INTO warehouses VALUES ('SEL', 'Seoul');
INSERT INTO shelves VALUES (1, 'SEL');

-- [2] Reproduce · run as lab_a · expect ERROR 1833
ALTER TABLE warehouses MODIFY code VARCHAR(10) NOT NULL;

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, column_type, is_nullable
  FROM information_schema.columns
 WHERE table_schema = 'lab_a' AND column_name = 'code'
 ORDER BY table_name;

-- [4] Fix · run as lab_a
ALTER TABLE shelves DROP FOREIGN KEY fk_shelves_code;
ALTER TABLE warehouses MODIFY code VARCHAR(10) NOT NULL;
ALTER TABLE shelves MODIFY code VARCHAR(10),
  ADD CONSTRAINT fk_shelves_code FOREIGN KEY (code) REFERENCES warehouses (code);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO warehouses VALUES ('SEL-WEST', 'Incheon');
INSERT INTO shelves VALUES (2, 'SEL-WEST');
SELECT s.id, s.code, w.city FROM shelves s JOIN warehouses w ON w.code = s.code ORDER BY s.id;
```

Actual error output:

```
ERROR 1833 (HY000): Cannot change column 'code': used in a foreign key constraint 'fk_shelves_code' of table 'lab_a.shelves'
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.01 sec)

+----+----------+---------+
| id | code     | city    |
+----+----------+---------+
|  1 | SEL      | Seoul   |
|  2 | SEL-WEST | Incheon |
+----+----------+---------+
2 rows in set (0.00 sec)
```

## 11. VARCHAR(50) cut down to VARCHAR(20)
<a id="11-shorten-varchar-key"></a>

Shortening fails even when every value would fit: the longest card number has 8 characters. MySQL has to rebuild the table to check the values.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1833 · VARCHAR(50) cut down to VARCHAR(20)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT NOT NULL PRIMARY KEY, card_no VARCHAR(50) NOT NULL, UNIQUE KEY uk_members_card (card_no));
CREATE TABLE visits (id INT NOT NULL PRIMARY KEY, card_no VARCHAR(50),
  CONSTRAINT fk_visits_card FOREIGN KEY (card_no) REFERENCES members (card_no));
INSERT INTO members VALUES (1, 'C-001'), (2, 'C-000002');
INSERT INTO visits VALUES (1, 'C-001');

-- [2] Reproduce · run as lab_a · expect ERROR 1833
ALTER TABLE members MODIFY card_no VARCHAR(20) NOT NULL;

-- [3] Check the cause · run as lab_a
SELECT (SELECT MAX(CHAR_LENGTH(card_no)) FROM members) AS longest_in_members,
       (SELECT MAX(CHAR_LENGTH(card_no)) FROM visits) AS longest_in_visits;

-- [4] Fix · run as lab_a
ALTER TABLE visits DROP FOREIGN KEY fk_visits_card;
ALTER TABLE members MODIFY card_no VARCHAR(20) NOT NULL;
ALTER TABLE visits MODIFY card_no VARCHAR(20),
  ADD CONSTRAINT fk_visits_card FOREIGN KEY (card_no) REFERENCES members (card_no);

-- [5] After the fix · run as lab_a · expect no error
SELECT table_name, column_name, column_type, is_nullable
  FROM information_schema.columns
 WHERE table_schema = 'lab_a' AND column_name = 'card_no'
 ORDER BY table_name;
SELECT v.id, v.card_no, m.id AS member_id FROM visits v JOIN members m ON m.card_no = v.card_no;
```

Actual error output:

```
ERROR 1833 (HY000): Cannot change column 'card_no': used in a foreign key constraint 'fk_visits_card' of table 'lab_a.visits'
```

After the fix:

```
+------------+-------------+-------------+-------------+
| TABLE_NAME | COLUMN_NAME | COLUMN_TYPE | IS_NULLABLE |
+------------+-------------+-------------+-------------+
| members    | card_no     | varchar(20) | NO          |
| visits     | card_no     | varchar(20) | YES         |
+------------+-------------+-------------+-------------+
2 rows in set (0.00 sec)

+----+---------+-----------+
| id | card_no | member_id |
+----+---------+-----------+
|  1 | C-001   |         1 |
+----+---------+-----------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1833](https://errorfixlab.96ssg.com/en/mysql-1833/). Outputs are copied from the verification run, not written by hand.
