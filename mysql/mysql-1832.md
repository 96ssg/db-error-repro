# MySQL ERROR 1832 (HY000): Cannot change column 'customer_id': used in a foreign key constraint

ALTER TABLE tried to change a child column that has a foreign key on it, in a way MySQL will not do while the key exists.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1832/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1832/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1832/)

## Causes

1. [Adding NOT NULL in a session without strict mode](#1-not-null-without-strict-mode)
2. [NOT NULL and another column's type change in one ALTER](#2-not-null-plus-type-change-in-one-alter)
3. [Adding NOT NULL and a new foreign key together](#3-not-null-while-adding-another-key)
4. [Widening a child VARCHAR past 63 characters](#4-varchar-longer-than-63)
5. [AUTO_INCREMENT on a one-to-one table that shares its parent's id](#5-auto-increment-on-a-shared-key)
6. [The parent was already changed, the child still has the old size](#6-child-left-behind-after-parent-change)
7. [Changing a CHAR(36) UUID column to VARCHAR(36)](#7-char-uuid-to-varchar)
8. [New ENUM value inserted between existing ones](#8-enum-value-added-in-the-middle)
9. [Shrinking VARCHAR(255) to VARCHAR(2)](#9-shorten-varchar)
10. [The column belongs to two foreign keys](#10-column-in-two-foreign-keys)
11. [Widening parent_code in a table that references itself](#11-self-referencing-parent-code)
12. [Changing DATETIME to DATETIME(6)](#12-datetime-to-microseconds)
13. [The script says ALGORITHM=COPY](#13-script-forces-algorithm-copy)

## 1. Adding NOT NULL in a session without strict mode
<a id="1-not-null-without-strict-mode"></a>

The same ALTER passes on one server and fails on another. This session has sql_mode set to NO_ENGINE_SUBSTITUTION only. Without strict mode, MySQL could silently turn NULL into 0, so it refuses the change on a foreign key column, even when no row holds a NULL.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1832 · Adding NOT NULL in a session without strict mode
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT NOT NULL PRIMARY KEY, name VARCHAR(30));
CREATE TABLE orders (id INT NOT NULL PRIMARY KEY, customer_id INT, amount INT,
  CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO orders VALUES (10, 1, 5000), (11, 2, 7000);

-- [2] Reproduce · run as lab_a · expect ERROR 1832
SET SESSION sql_mode = 'NO_ENGINE_SUBSTITUTION';
ALTER TABLE orders MODIFY customer_id INT NOT NULL;

-- [3] Check the cause · run as lab_a
SET SESSION sql_mode = 'NO_ENGINE_SUBSTITUTION';
SELECT @@SESSION.sql_mode AS session_mode, @@SESSION.sql_mode LIKE '%STRICT%' AS is_strict,
       (SELECT COUNT(*) FROM orders WHERE customer_id IS NULL) AS null_rows;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET SESSION sql_mode = 'STRICT_TRANS_TABLES,NO_ENGINE_SUBSTITUTION';
ALTER TABLE orders MODIFY customer_id INT NOT NULL;
SHOW CREATE TABLE orders\G
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1832 (HY000): Cannot change column 'customer_id': used in a foreign key constraint 'fk_orders_customer'
```

After the fix:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

Query OK, 0 rows affected (0.05 sec)
Records: 0  Duplicates: 0  Warnings: 0

*************************** 1. row ***************************
       Table: orders
Create Table: CREATE TABLE `orders` (
  `id` int NOT NULL,
  `customer_id` int NOT NULL,
  `amount` int DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `fk_orders_customer` (`customer_id`),
  CONSTRAINT `fk_orders_customer` FOREIGN KEY (`customer_id`) REFERENCES `customers` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci
1 row in set (0.00 sec)
```

## 2. NOT NULL and another column's type change in one ALTER
<a id="2-not-null-plus-type-change-in-one-alter"></a>

The error points at customer_id, but the obstacle is the line next to it: amount DECIMAL(12,2). A type change makes the whole ALTER run as a table copy, and a table copy cannot add NOT NULL to a foreign key column.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1832 · NOT NULL and another column's type change in one ALTER
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT NOT NULL PRIMARY KEY, name VARCHAR(30));
CREATE TABLE orders (id INT NOT NULL PRIMARY KEY, customer_id INT, amount INT,
  CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO orders VALUES (10, 1, 5000), (11, 2, 7000);

-- [2] Reproduce · run as lab_a · expect ERROR 1832
ALTER TABLE orders
  MODIFY customer_id INT NOT NULL,
  MODIFY amount DECIMAL(12,2);

-- [3] Check the cause · run as lab_a
SELECT column_name, column_type, is_nullable
  FROM information_schema.columns
 WHERE table_schema = 'lab_a' AND table_name = 'orders' AND column_name IN ('customer_id', 'amount')
 ORDER BY ordinal_position;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE orders MODIFY customer_id INT NOT NULL;
ALTER TABLE orders MODIFY amount DECIMAL(12,2);
SHOW COLUMNS FROM orders;
SELECT constraint_name, referenced_table_name
  FROM information_schema.referential_constraints
 WHERE constraint_schema = 'lab_a' AND table_name = 'orders';
```

Actual error output:

```
ERROR 1832 (HY000): Cannot change column 'customer_id': used in a foreign key constraint 'fk_orders_customer'
```

After the fix:

```
Query OK, 0 rows affected (0.04 sec)
Records: 0  Duplicates: 0  Warnings: 0

Query OK, 2 rows affected (0.05 sec)
Records: 2  Duplicates: 0  Warnings: 0

+-------------+---------------+------+-----+---------+-------+
| Field       | Type          | Null | Key | Default | Extra |
+-------------+---------------+------+-----+---------+-------+
| id          | int           | NO   | PRI | NULL    |       |
| customer_id | int           | NO   | MUL | NULL    |       |
| amount      | decimal(12,2) | YES  |     | NULL    |       |
+-------------+---------------+------+-----+---------+-------+
3 rows in set (0.00 sec)

+--------------------+-----------------------+
| CONSTRAINT_NAME    | REFERENCED_TABLE_NAME |
+--------------------+-----------------------+
| fk_orders_customer | customers             |
+--------------------+-----------------------+
1 row in set (0.00 sec)
```

## 3. Adding NOT NULL and a new foreign key together
<a id="3-not-null-while-adding-another-key"></a>

While adding a foreign key on store_id, the ALTER also sets customer_id to NOT NULL. Adding a foreign key runs as a table copy as well, so the change to customer_id is refused. The key in the message is the existing fk_orders_customer, not the one you are adding.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1832 · Adding NOT NULL and a new foreign key together
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT NOT NULL PRIMARY KEY, name VARCHAR(30));
CREATE TABLE stores (id INT NOT NULL PRIMARY KEY, name VARCHAR(30));
CREATE TABLE orders (id INT NOT NULL PRIMARY KEY, customer_id INT, store_id INT,
  CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id));
INSERT INTO customers VALUES (1, 'Kim');
INSERT INTO stores VALUES (7, 'Busan');
INSERT INTO orders VALUES (10, 1, 7);

-- [2] Reproduce · run as lab_a · expect ERROR 1832
ALTER TABLE orders
  MODIFY customer_id INT NOT NULL,
  ADD CONSTRAINT fk_orders_store FOREIGN KEY (store_id) REFERENCES stores (id);

-- [3] Check the cause · run as lab_a
SELECT constraint_name, column_name, referenced_table_name, referenced_column_name
  FROM information_schema.key_column_usage
 WHERE table_schema = 'lab_a' AND table_name = 'orders' AND referenced_table_name IS NOT NULL;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE orders MODIFY customer_id INT NOT NULL;
ALTER TABLE orders ADD CONSTRAINT fk_orders_store FOREIGN KEY (store_id) REFERENCES stores (id);
SELECT constraint_name, column_name, referenced_table_name
  FROM information_schema.key_column_usage
 WHERE table_schema = 'lab_a' AND table_name = 'orders' AND referenced_table_name IS NOT NULL
 ORDER BY constraint_name;
```

Actual error output:

```
ERROR 1832 (HY000): Cannot change column 'customer_id': used in a foreign key constraint 'fk_orders_customer'
```

After the fix:

```
Query OK, 0 rows affected (0.04 sec)
Records: 0  Duplicates: 0  Warnings: 0

Query OK, 1 row affected (0.04 sec)
Records: 1  Duplicates: 0  Warnings: 0

+--------------------+-------------+-----------------------+
| CONSTRAINT_NAME    | COLUMN_NAME | REFERENCED_TABLE_NAME |
+--------------------+-------------+-----------------------+
| fk_orders_customer | customer_id | customers             |
| fk_orders_store    | store_id    | stores                |
+--------------------+-------------+-----------------------+
2 rows in set (0.00 sec)
```

## 4. Widening a child VARCHAR past 63 characters
<a id="4-varchar-longer-than-63"></a>

The parent products.sku holds 100 characters and cart_items.sku only 40, so an 80-character product cannot go into a cart. In utf8mb4, 100 characters can take 400 bytes. Past 255 bytes MySQL stores the length differently, and the foreign key blocks that. Up to 63 characters (252 bytes) worked with the key in place.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1832 · Widening a child VARCHAR past 63 characters
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (sku VARCHAR(100) NOT NULL PRIMARY KEY, name VARCHAR(30));
CREATE TABLE cart_items (id INT NOT NULL PRIMARY KEY, sku VARCHAR(40), qty INT,
  CONSTRAINT fk_cart_sku FOREIGN KEY (sku) REFERENCES products (sku));
INSERT INTO products VALUES ('A-100', 'Desk'), (REPEAT('X', 80), 'Bundle');
INSERT INTO cart_items VALUES (1, 'A-100', 2);

-- [2] Reproduce · run as lab_a · expect ERROR 1832
ALTER TABLE cart_items MODIFY sku VARCHAR(100);

-- [3] Check the cause · run as lab_a
SELECT table_name, column_type, character_octet_length
  FROM information_schema.columns
 WHERE table_schema = 'lab_a' AND column_name = 'sku'
 ORDER BY table_name;

-- [4] Fix · run as lab_a
ALTER TABLE cart_items
  DROP FOREIGN KEY fk_cart_sku,
  MODIFY sku VARCHAR(100),
  ADD CONSTRAINT fk_cart_items_sku FOREIGN KEY (sku) REFERENCES products (sku);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO cart_items VALUES (2, REPEAT('X', 80), 1);
SELECT c.id, p.name, CHAR_LENGTH(c.sku) AS sku_length
  FROM cart_items c JOIN products p ON p.sku = c.sku ORDER BY c.id;
```

Actual error output:

```
ERROR 1832 (HY000): Cannot change column 'sku': used in a foreign key constraint 'fk_cart_sku'
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+--------+------------+
| id | name   | sku_length |
+----+--------+------------+
|  1 | Desk   |          5 |
|  2 | Bundle |         80 |
+----+--------+------------+
2 rows in set (0.00 sec)
```

## 5. AUTO_INCREMENT on a one-to-one table that shares its parent's id
<a id="5-auto-increment-on-a-shared-key"></a>

profiles.user_id is the primary key and also a foreign key to users.id. The number has to come from users. If profiles counted on its own, a profile could end up on somebody else's account.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1832 · AUTO_INCREMENT on a one-to-one table that shares its parent's id
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT NOT NULL AUTO_INCREMENT PRIMARY KEY, email VARCHAR(50));
CREATE TABLE profiles (user_id INT NOT NULL PRIMARY KEY, nickname VARCHAR(30),
  CONSTRAINT fk_profiles_user FOREIGN KEY (user_id) REFERENCES users (id));
INSERT INTO users (email) VALUES ('kim@example.com'), ('lee@example.com'), ('park@example.com');
INSERT INTO profiles VALUES (3, 'park');

-- [2] Reproduce · run as lab_a · expect ERROR 1832
ALTER TABLE profiles MODIFY user_id INT NOT NULL AUTO_INCREMENT;

-- [3] Check the cause · run as lab_a
SELECT c.table_name, c.column_name, c.column_key, c.extra, k.referenced_table_name
  FROM information_schema.columns c
  LEFT JOIN information_schema.key_column_usage k
    ON k.table_schema = c.table_schema AND k.table_name = c.table_name
   AND k.column_name = c.column_name AND k.referenced_table_name IS NOT NULL
 WHERE c.table_schema = 'lab_a' AND c.column_key = 'PRI'
 ORDER BY c.table_name;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO users (email) VALUES ('choi@example.com');
INSERT INTO profiles VALUES (LAST_INSERT_ID(), 'choi');
SELECT u.id, u.email, p.nickname FROM users u JOIN profiles p ON p.user_id = u.id ORDER BY u.id;
```

Actual error output:

```
ERROR 1832 (HY000): Cannot change column 'user_id': used in a foreign key constraint 'fk_profiles_user'
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.01 sec)

+----+------------------+----------+
| id | email            | nickname |
+----+------------------+----------+
|  3 | park@example.com | park     |
|  4 | choi@example.com | choi     |
+----+------------------+----------+
2 rows in set (0.00 sec)
```

## 6. The parent was already changed, the child still has the old size
<a id="6-child-left-behind-after-parent-change"></a>

Someone widened accounts.acct_no to 10 digits with foreign_key_checks = 0 and left payments.acct_no at 5. Account 100000 exists but cannot receive a payment, and widening the child now raises 1832.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1832 · The parent was already changed, the child still has the old size
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE accounts (acct_no DECIMAL(5,0) NOT NULL PRIMARY KEY, owner VARCHAR(30));
CREATE TABLE payments (id INT NOT NULL PRIMARY KEY, acct_no DECIMAL(5,0), amount INT,
  CONSTRAINT fk_payments_acct FOREIGN KEY (acct_no) REFERENCES accounts (acct_no));
INSERT INTO accounts VALUES (99999, 'Kim');
INSERT INTO payments VALUES (1, 99999, 300);
SET foreign_key_checks = 0;
ALTER TABLE accounts MODIFY acct_no DECIMAL(10,0) NOT NULL;
SET foreign_key_checks = 1;
INSERT INTO accounts VALUES (100000, 'Lee');

-- [2] Reproduce · run as lab_a · expect ERROR 1832
ALTER TABLE payments MODIFY acct_no DECIMAL(10,0);

-- [3] Check the cause · run as lab_a
SELECT k.constraint_name, k.table_name AS child_table, c.column_type AS child_type,
       k.referenced_table_name AS parent_table, p.column_type AS parent_type
  FROM information_schema.key_column_usage k
  JOIN information_schema.columns c ON c.table_schema = k.table_schema
   AND c.table_name = k.table_name AND c.column_name = k.column_name
  JOIN information_schema.columns p ON p.table_schema = k.referenced_table_schema
   AND p.table_name = k.referenced_table_name AND p.column_name = k.referenced_column_name
 WHERE k.table_schema = 'lab_a';

-- [4] Fix · run as lab_a
SET foreign_key_checks = 0;
ALTER TABLE payments MODIFY acct_no DECIMAL(10,0);
SET foreign_key_checks = 1;
SELECT COUNT(*) AS orphan_rows
  FROM payments c LEFT JOIN accounts p ON p.acct_no = c.acct_no
 WHERE c.acct_no IS NOT NULL AND p.acct_no IS NULL;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO payments VALUES (2, 100000, 500);
SELECT p.id, a.acct_no, a.owner, p.amount FROM payments p JOIN accounts a ON a.acct_no = p.acct_no ORDER BY p.id;
```

Actual error output:

```
ERROR 1832 (HY000): Cannot change column 'acct_no': used in a foreign key constraint 'fk_payments_acct'
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+---------+-------+--------+
| id | acct_no | owner | amount |
+----+---------+-------+--------+
|  1 |   99999 | Kim   |    300 |
|  2 |  100000 | Lee   |    500 |
+----+---------+-------+--------+
2 rows in set (0.00 sec)
```

## 7. Changing a CHAR(36) UUID column to VARCHAR(36)
<a id="7-char-uuid-to-varchar"></a>

The length is 36 either way, but CHAR to VARCHAR is a type change and is refused. It can slip into a generated ALTER when the model declares the UUID as a plain string.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1832 · Changing a CHAR(36) UUID column to VARCHAR(36)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE devices (uuid CHAR(36) NOT NULL PRIMARY KEY, name VARCHAR(30));
CREATE TABLE readings (id INT NOT NULL PRIMARY KEY, device_uuid CHAR(36), value INT,
  CONSTRAINT fk_readings_device FOREIGN KEY (device_uuid) REFERENCES devices (uuid));
INSERT INTO devices VALUES ('3f2b8c1e-0d4a-4c55-9b1e-7a6d5c4b3a21', 'Boiler');
INSERT INTO readings VALUES (1, '3f2b8c1e-0d4a-4c55-9b1e-7a6d5c4b3a21', 71);

-- [2] Reproduce · run as lab_a · expect ERROR 1832
ALTER TABLE readings MODIFY device_uuid VARCHAR(36);

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, column_type, collation_name
  FROM information_schema.columns
 WHERE table_schema = 'lab_a' AND column_name IN ('uuid', 'device_uuid')
 ORDER BY table_name;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE readings MODIFY device_uuid CHAR(36) NOT NULL COMMENT 'devices.uuid';
SELECT r.id, d.name, r.value FROM readings r JOIN devices d ON d.uuid = r.device_uuid;
```

Actual error output:

```
ERROR 1832 (HY000): Cannot change column 'device_uuid': used in a foreign key constraint 'fk_readings_device'
```

After the fix:

```
Query OK, 0 rows affected (0.05 sec)
Records: 0  Duplicates: 0  Warnings: 0

+----+--------+-------+
| id | name   | value |
+----+--------+-------+
|  1 | Boiler |    71 |
+----+--------+-------+
1 row in set (0.00 sec)
```

## 8. New ENUM value inserted between existing ones
<a id="8-enum-value-added-in-the-middle"></a>

Putting team between free and pro moves pro from number 2 to 3. Stored rows would have to be rewritten, so the foreign key blocks it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1832 · New ENUM value inserted between existing ones
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE plans (code ENUM('free','pro') NOT NULL PRIMARY KEY, price INT);
CREATE TABLE members (id INT NOT NULL PRIMARY KEY, plan ENUM('free','pro'),
  CONSTRAINT fk_members_plan FOREIGN KEY (plan) REFERENCES plans (code));
INSERT INTO plans VALUES ('free', 0), ('pro', 20);
INSERT INTO members VALUES (1, 'pro');

-- [2] Reproduce · run as lab_a · expect ERROR 1832
ALTER TABLE members MODIFY plan ENUM('free','team','pro');

-- [3] Check the cause · run as lab_a
SELECT id, plan, plan + 0 AS stored_number FROM members;

-- [4] Fix · run as lab_a
ALTER TABLE plans MODIFY code ENUM('free','pro','team') NOT NULL;
ALTER TABLE members MODIFY plan ENUM('free','pro','team');

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO plans VALUES ('team', 50);
INSERT INTO members VALUES (2, 'team');
SELECT id, plan, plan + 0 AS stored_number FROM members ORDER BY id;
```

Actual error output:

```
ERROR 1832 (HY000): Cannot change column 'plan': used in a foreign key constraint 'fk_members_plan'
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

+----+------+---------------+
| id | plan | stored_number |
+----+------+---------------+
|  1 | pro  |             2 |
|  2 | team |             3 |
+----+------+---------------+
2 rows in set (0.00 sec)
```

## 9. Shrinking VARCHAR(255) to VARCHAR(2)
<a id="9-shorten-varchar"></a>

An ORM default created the country code as VARCHAR(255). Every value is two characters long, and shrinking still fails, because MySQL has to copy the table and check each value.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1832 · Shrinking VARCHAR(255) to VARCHAR(2)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE countries (code VARCHAR(2) NOT NULL PRIMARY KEY, name VARCHAR(30));
CREATE TABLE addresses (id INT NOT NULL PRIMARY KEY, country_code VARCHAR(255),
  CONSTRAINT fk_addresses_country FOREIGN KEY (country_code) REFERENCES countries (code));
INSERT INTO countries VALUES ('KR', 'Korea'), ('JP', 'Japan');
INSERT INTO addresses VALUES (1, 'KR'), (2, 'JP');

-- [2] Reproduce · run as lab_a · expect ERROR 1832
ALTER TABLE addresses MODIFY country_code VARCHAR(2);

-- [3] Check the cause · run as lab_a
SELECT MAX(CHAR_LENGTH(country_code)) AS longest_value,
       (SELECT column_type FROM information_schema.columns
         WHERE table_schema = 'lab_a' AND table_name = 'addresses' AND column_name = 'country_code') AS column_type
  FROM addresses;

-- [4] Fix · run as lab_a
ALTER TABLE addresses DROP FOREIGN KEY fk_addresses_country;
ALTER TABLE addresses MODIFY country_code VARCHAR(2);
ALTER TABLE addresses ADD CONSTRAINT fk_addresses_country
  FOREIGN KEY (country_code) REFERENCES countries (code);

-- [5] After the fix · run as lab_a · expect no error
SHOW COLUMNS FROM addresses LIKE 'country_code';
INSERT INTO addresses VALUES (3, 'KR');
SELECT a.id, c.name FROM addresses a JOIN countries c ON c.code = a.country_code ORDER BY a.id;
```

Actual error output:

```
ERROR 1832 (HY000): Cannot change column 'country_code': used in a foreign key constraint 'fk_addresses_country'
```

After the fix:

```
+--------------+------------+------+-----+---------+-------+
| Field        | Type       | Null | Key | Default | Extra |
+--------------+------------+------+-----+---------+-------+
| country_code | varchar(2) | YES  | MUL | NULL    |       |
+--------------+------------+------+-----+---------+-------+
1 row in set (0.00 sec)

Query OK, 1 row affected (0.01 sec)

+----+-------+
| id | name  |
+----+-------+
|  1 | Korea |
|  2 | Japan |
|  3 | Korea |
+----+-------+
3 rows in set (0.00 sec)
```

## 10. The column belongs to two foreign keys
<a id="10-column-in-two-foreign-keys"></a>

stock.tenant_code references tenants, and together with warehouse_no it is also part of a composite key to warehouses. The message mentions only fk_stock_tenant.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1832 · The column belongs to two foreign keys
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE tenants (code VARCHAR(80) NOT NULL PRIMARY KEY, name VARCHAR(30));
CREATE TABLE warehouses (tenant_code VARCHAR(80) NOT NULL, no INT NOT NULL, PRIMARY KEY (tenant_code, no));
CREATE TABLE stock (id INT NOT NULL PRIMARY KEY, tenant_code VARCHAR(20) NOT NULL, warehouse_no INT,
  CONSTRAINT fk_stock_tenant FOREIGN KEY (tenant_code) REFERENCES tenants (code),
  CONSTRAINT fk_stock_warehouse FOREIGN KEY (tenant_code, warehouse_no) REFERENCES warehouses (tenant_code, no));
INSERT INTO tenants VALUES ('acme', 'Acme'), ('north-region-logistics-partner', 'North');
INSERT INTO warehouses VALUES ('acme', 1), ('north-region-logistics-partner', 1);
INSERT INTO stock VALUES (1, 'acme', 1);

-- [2] Reproduce · run as lab_a · expect ERROR 1832
ALTER TABLE stock MODIFY tenant_code VARCHAR(80) NOT NULL;

-- [3] Check the cause · run as lab_a
SELECT constraint_name, GROUP_CONCAT(column_name ORDER BY ordinal_position) AS columns_in_key, referenced_table_name
  FROM information_schema.key_column_usage
 WHERE table_schema = 'lab_a' AND table_name = 'stock' AND referenced_table_name IS NOT NULL
 GROUP BY constraint_name, referenced_table_name
 ORDER BY constraint_name;

-- [4] Fix · run as lab_a
ALTER TABLE stock
  DROP FOREIGN KEY fk_stock_tenant,
  DROP FOREIGN KEY fk_stock_warehouse,
  MODIFY tenant_code VARCHAR(80) NOT NULL;
ALTER TABLE stock
  ADD CONSTRAINT fk_stock_tenant FOREIGN KEY (tenant_code) REFERENCES tenants (code),
  ADD CONSTRAINT fk_stock_warehouse FOREIGN KEY (tenant_code, warehouse_no) REFERENCES warehouses (tenant_code, no);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO stock VALUES (2, 'north-region-logistics-partner', 1);
SELECT s.id, t.name, s.warehouse_no FROM stock s JOIN tenants t ON t.code = s.tenant_code ORDER BY s.id;
```

Actual error output:

```
ERROR 1832 (HY000): Cannot change column 'tenant_code': used in a foreign key constraint 'fk_stock_tenant'
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+-------+--------------+
| id | name  | warehouse_no |
+----+-------+--------------+
|  1 | Acme  |            1 |
|  2 | North |            1 |
+----+-------+--------------+
2 rows in set (0.00 sec)
```

## 11. Widening parent_code in a table that references itself
<a id="11-self-referencing-parent-code"></a>

departments.parent_code points at code in the same table. Changing only parent_code gives 1832. Changing both columns in one ALTER gave 1833 for code instead.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1832 · Widening parent_code in a table that references itself
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE departments (code VARCHAR(20) NOT NULL PRIMARY KEY, parent_code VARCHAR(20),
  CONSTRAINT fk_departments_parent FOREIGN KEY (parent_code) REFERENCES departments (code));
INSERT INTO departments VALUES ('HQ', NULL), ('SALES', 'HQ');

-- [2] Reproduce · run as lab_a · expect ERROR 1832
ALTER TABLE departments MODIFY parent_code VARCHAR(80);

-- [3] Check the cause · run as lab_a
SELECT constraint_name, table_name, column_name, referenced_table_name, referenced_column_name
  FROM information_schema.key_column_usage
 WHERE table_schema = 'lab_a' AND referenced_table_name = 'departments';

-- [4] Fix · run as lab_a
ALTER TABLE departments
  DROP FOREIGN KEY fk_departments_parent,
  MODIFY code VARCHAR(80) NOT NULL,
  MODIFY parent_code VARCHAR(80);
ALTER TABLE departments ADD CONSTRAINT fk_departments_parent
  FOREIGN KEY (parent_code) REFERENCES departments (code);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO departments VALUES (REPEAT('D', 70), 'SALES');
INSERT INTO departments VALUES ('TEAM-1', REPEAT('D', 70));
SELECT LEFT(code, 10) AS code, CHAR_LENGTH(parent_code) AS parent_length FROM departments ORDER BY code;
```

Actual error output:

```
ERROR 1832 (HY000): Cannot change column 'parent_code': used in a foreign key constraint 'fk_departments_parent'
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

Query OK, 1 row affected (0.00 sec)

+------------+---------------+
| code       | parent_length |
+------------+---------------+
| DDDDDDDDDD |             5 |
| HQ         |          NULL |
| SALES      |             2 |
| TEAM-1     |            70 |
+------------+---------------+
4 rows in set (0.00 sec)
```

## 12. Changing DATETIME to DATETIME(6)
<a id="12-datetime-to-microseconds"></a>

Quote lines reference a price version by product and valid_from. Going to DATETIME(6) for fractional seconds changes the storage size and is refused.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1832 · Changing DATETIME to DATETIME(6)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE price_versions (product_id INT NOT NULL, valid_from DATETIME NOT NULL, price INT,
  PRIMARY KEY (product_id, valid_from));
CREATE TABLE quote_lines (id INT NOT NULL PRIMARY KEY, product_id INT, valid_from DATETIME,
  CONSTRAINT fk_quote_price FOREIGN KEY (product_id, valid_from) REFERENCES price_versions (product_id, valid_from));
INSERT INTO price_versions VALUES (1, '2026-01-01 00:00:00', 900);
INSERT INTO quote_lines VALUES (1, 1, '2026-01-01 00:00:00');

-- [2] Reproduce · run as lab_a · expect ERROR 1832
ALTER TABLE quote_lines MODIFY valid_from DATETIME(6);

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, column_type, datetime_precision
  FROM information_schema.columns
 WHERE table_schema = 'lab_a' AND column_name = 'valid_from'
 ORDER BY table_name;

-- [4] Fix · run as lab_a
ALTER TABLE quote_lines DROP FOREIGN KEY fk_quote_price;
ALTER TABLE price_versions MODIFY valid_from DATETIME(6) NOT NULL;
ALTER TABLE quote_lines MODIFY valid_from DATETIME(6);
ALTER TABLE quote_lines ADD CONSTRAINT fk_quote_price
  FOREIGN KEY (product_id, valid_from) REFERENCES price_versions (product_id, valid_from);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO price_versions VALUES (1, '2026-06-01 09:00:00.250000', 950);
INSERT INTO quote_lines VALUES (2, 1, '2026-06-01 09:00:00.250000');
SELECT q.id, q.valid_from, v.price FROM quote_lines q
  JOIN price_versions v USING (product_id, valid_from) ORDER BY q.id;
```

Actual error output:

```
ERROR 1832 (HY000): Cannot change column 'valid_from': used in a foreign key constraint 'fk_quote_price'
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

Query OK, 1 row affected (0.00 sec)

+----+----------------------------+-------+
| id | valid_from                 | price |
+----+----------------------------+-------+
|  1 | 2026-01-01 00:00:00.000000 |   900 |
|  2 | 2026-06-01 09:00:00.250000 |   950 |
+----+----------------------------+-------+
2 rows in set (0.00 sec)
```

## 13. The script says ALGORITHM=COPY
<a id="13-script-forces-algorithm-copy"></a>

Strict mode is on and there are no NULLs, yet customer_id INT NOT NULL fails. The ALGORITHM=COPY at the end forces a table copy.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1832 · The script says ALGORITHM=COPY
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT NOT NULL PRIMARY KEY, name VARCHAR(30));
CREATE TABLE orders (id INT NOT NULL PRIMARY KEY, customer_id INT, amount INT,
  CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO orders VALUES (10, 1, 5000), (11, 2, 7000);

-- [2] Reproduce · run as lab_a · expect ERROR 1832
ALTER TABLE orders MODIFY customer_id INT NOT NULL, ALGORITHM=COPY;

-- [3] Check the cause · run as lab_a
SELECT @@SESSION.sql_mode LIKE '%STRICT%' AS is_strict, @@SESSION.old_alter_table AS old_alter_table,
       (SELECT COUNT(*) FROM orders WHERE customer_id IS NULL) AS null_rows;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE orders MODIFY customer_id INT NOT NULL, ALGORITHM=INPLACE, LOCK=NONE;
SHOW COLUMNS FROM orders LIKE 'customer_id';
```

Actual error output:

```
ERROR 1832 (HY000): Cannot change column 'customer_id': used in a foreign key constraint 'fk_orders_customer'
```

After the fix:

```
Query OK, 0 rows affected (0.05 sec)
Records: 0  Duplicates: 0  Warnings: 0

+-------------+------+------+-----+---------+-------+
| Field       | Type | Null | Key | Default | Extra |
+-------------+------+------+-----+---------+-------+
| customer_id | int  | NO   | MUL | NULL    |       |
+-------------+------+------+-----+---------+-------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1832](https://errorfixlab.96ssg.com/en/mysql-1832/). Outputs are copied from the verification run, not written by hand.
