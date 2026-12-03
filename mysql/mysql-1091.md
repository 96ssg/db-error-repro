# MySQL ERROR 1091 (42000): Can't DROP 'fax'; check that column/key exists

The column, index or foreign key named in ALTER TABLE ... DROP does not exist under that name.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1091/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1091/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1091/)

## Causes

1. [ALTER TABLE ... DROP COLUMN run a second time](#1-drop-column-twice)
2. [DROP INDEX with a guessed name](#2-drop-index-wrong-name)
3. [DROP FOREIGN KEY with a guessed name](#3-drop-foreign-key-wrong-name)

## 1. ALTER TABLE ... DROP COLUMN run a second time
<a id="1-drop-column-twice"></a>

fax was already dropped, and the same script ran again.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1091 · ALTER TABLE ... DROP COLUMN run a second time
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, name VARCHAR(50), fax VARCHAR(20));
ALTER TABLE users DROP COLUMN fax;

-- [2] Reproduce · run as lab_a · expect ERROR 1091
ALTER TABLE users DROP COLUMN fax;

-- [3] Check · run as lab_a
SELECT COLUMN_NAME FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'users' ORDER BY ORDINAL_POSITION;

-- [4] After the fix · run as lab_a · expect no error
SET @ddl = IF((SELECT COUNT(*) FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'users' AND COLUMN_NAME = 'fax') > 0,
  'ALTER TABLE users DROP COLUMN fax',
  'SELECT ''fax already dropped'' AS msg');
PREPARE stmt FROM @ddl;
EXECUTE stmt;
DEALLOCATE PREPARE stmt;
```

Actual error output:

```
ERROR 1091 (42000): Can't DROP 'fax'; check that column/key exists
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
Statement prepared

+---------------------+
| msg                 |
+---------------------+
| fax already dropped |
+---------------------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 2. DROP INDEX with a guessed name
<a id="2-drop-index-wrong-name"></a>

The UNIQUE was declared without a name (UNIQUE (email)), so MySQL named the index after the column: email. There is no index uk_members_email.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1091 · DROP INDEX with a guessed name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, email VARCHAR(100), UNIQUE (email));

-- [2] Reproduce · run as lab_a · expect ERROR 1091
ALTER TABLE members DROP INDEX uk_members_email;

-- [3] Check · run as lab_a
SELECT INDEX_NAME, COLUMN_NAME, NON_UNIQUE FROM information_schema.STATISTICS WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'members';

-- [4] After the fix · run as lab_a · expect no error
ALTER TABLE members DROP INDEX email;
```

Actual error output:

```
ERROR 1091 (42000): Can't DROP 'uk_members_email'; check that column/key exists
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0
```

## 3. DROP FOREIGN KEY with a guessed name
<a id="3-drop-foreign-key-wrong-name"></a>

The foreign key was declared without CONSTRAINT name, so MySQL named it orders_ibfk_1 (table name + _ibfk_ + number).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1091 · DROP FOREIGN KEY with a guessed name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY);
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, FOREIGN KEY (customer_id) REFERENCES customers (id));

-- [2] Reproduce · run as lab_a · expect ERROR 1091
ALTER TABLE orders DROP FOREIGN KEY fk_orders_customer;

-- [3] Check · run as lab_a
SELECT CONSTRAINT_NAME, CONSTRAINT_TYPE FROM information_schema.TABLE_CONSTRAINTS WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'orders';

-- [4] After the fix · run as lab_a · expect no error
ALTER TABLE orders DROP FOREIGN KEY orders_ibfk_1;
SHOW CREATE TABLE orders\G
```

Actual error output:

```
ERROR 1091 (42000): Can't DROP 'fk_orders_customer'; check that column/key exists
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0

*************************** 1. row ***************************
       Table: orders
Create Table: CREATE TABLE `orders` (
  `id` int NOT NULL,
  `customer_id` int DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `customer_id` (`customer_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1091](https://errorfixlab.96ssg.com/en/mysql-1091/). Outputs are copied from the verification run, not written by hand.
