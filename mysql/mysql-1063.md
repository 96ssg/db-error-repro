# MySQL ERROR 1063 (42000): Incorrect column specifier for column 'order_no'

AUTO_INCREMENT was put on a column whose type cannot auto-increment (VARCHAR, DECIMAL).

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1063/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1063/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1063/)

## Causes

1. [AUTO_INCREMENT on a VARCHAR order number](#1-auto-increment-on-varchar)
2. [ALTER TABLE MODIFY to VARCHAR while keeping AUTO_INCREMENT](#2-modify-keeps-auto-increment)
3. [AUTO_INCREMENT on a DECIMAL column](#3-auto-increment-on-decimal)

## 1. AUTO_INCREMENT on a VARCHAR order number
<a id="1-auto-increment-on-varchar"></a>

order_no VARCHAR(20) AUTO_INCREMENT was meant to produce numbers like ORD-000001. MySQL rejected it with ERROR 1063 and created no table.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1063 · AUTO_INCREMENT on a VARCHAR order number
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1063
CREATE TABLE orders (
  order_no VARCHAR(20) AUTO_INCREMENT PRIMARY KEY,
  customer VARCHAR(20)
);

-- [2] Check · run as lab_a
SHOW TABLES LIKE 'orders';

-- [3] After the fix · run as lab_a · expect no error
CREATE TABLE orders (
  id INT AUTO_INCREMENT PRIMARY KEY,
  order_no VARCHAR(20) UNIQUE,
  customer VARCHAR(20)
);
INSERT INTO orders (customer) VALUES ('kim');
UPDATE orders SET order_no = CONCAT('ORD-', LPAD(id, 6, '0')) WHERE id = LAST_INSERT_ID();
SELECT id, order_no, customer FROM orders;
```

Actual error output:

```
ERROR 1063 (42000): Incorrect column specifier for column 'order_no'
```

After the fix:

```
Query OK, 0 rows affected (0.03 sec)

Query OK, 1 row affected (0.01 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+------------+----------+
| id | order_no   | customer |
+----+------------+----------+
|  1 | ORD-000001 | kim      |
+----+------------+----------+
1 row in set (0.00 sec)
```

## 2. ALTER TABLE MODIFY to VARCHAR while keeping AUTO_INCREMENT
<a id="2-modify-keeps-auto-increment"></a>

To switch members.id to UUIDs, MODIFY id VARCHAR(36) AUTO_INCREMENT was run. The type changed but the option stayed, so ERROR 1063.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1063 · ALTER TABLE MODIFY to VARCHAR while keeping AUTO_INCREMENT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(20));
INSERT INTO members (name) VALUES ('kim'), ('lee');

-- [2] Reproduce · run as lab_a · expect ERROR 1063
ALTER TABLE members MODIFY id VARCHAR(36) AUTO_INCREMENT;

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE, EXTRA FROM information_schema.COLUMNS
WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'members';

-- [4] Fix · run as lab_a
ALTER TABLE members MODIFY id VARCHAR(36);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO members (id, name) VALUES (UUID(), 'park');
SELECT COLUMN_NAME, COLUMN_TYPE, EXTRA FROM information_schema.COLUMNS
WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'members';
SELECT COUNT(*) AS member_rows FROM members;
```

Actual error output:

```
ERROR 1063 (42000): Incorrect column specifier for column 'id'
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+-------------+-------------+-------+
| COLUMN_NAME | COLUMN_TYPE | EXTRA |
+-------------+-------------+-------+
| id          | varchar(36) |       |
| name        | varchar(20) |       |
+-------------+-------------+-------+
2 rows in set (0.00 sec)

+-------------+
| member_rows |
+-------------+
|           3 |
+-------------+
1 row in set (0.00 sec)
```

## 3. AUTO_INCREMENT on a DECIMAL column
<a id="3-auto-increment-on-decimal"></a>

invoice_id DECIMAL(12,0) AUTO_INCREMENT failed with ERROR 1063 even though the scale is 0.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1063 · AUTO_INCREMENT on a DECIMAL column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1063
CREATE TABLE invoices (
  invoice_id DECIMAL(12,0) AUTO_INCREMENT PRIMARY KEY,
  amount DECIMAL(12,2)
);

-- [2] Check · run as lab_a
SHOW TABLES LIKE 'invoices';

-- [3] After the fix · run as lab_a · expect no error
CREATE TABLE invoices (
  invoice_id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  amount DECIMAL(12,2)
);
INSERT INTO invoices (amount) VALUES (15000.00);
SELECT invoice_id, amount FROM invoices;
```

Actual error output:

```
ERROR 1063 (42000): Incorrect column specifier for column 'invoice_id'
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

Query OK, 1 row affected (0.00 sec)

+------------+----------+
| invoice_id | amount   |
+------------+----------+
|          1 | 15000.00 |
+------------+----------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1063](https://errorfixlab.96ssg.com/en/mysql-1063/). Outputs are copied from the verification run, not written by hand.
