# MySQL ERROR 1166 (42000): Incorrect column name

The column name MySQL would create is invalid: longer than 64 characters or ending with a space.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1166/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1166/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1166/)

## Causes

1. [An expression without an alias in CREATE TABLE ... AS SELECT](#1-ctas-expression-without-alias)
2. [A column name ends with a space](#2-trailing-space-column-name)
3. [A view column alias is longer than 64 characters](#3-view-alias-too-long)

## 1. An expression without an alias in CREATE TABLE ... AS SELECT
<a id="1-ctas-expression-without-alias"></a>

CREATE TABLE customer_labels AS SELECT id, CONCAT(first_name, ' ', last_name, ' (', city, ')', ' - customer') FROM customers; failed. Without an alias, the expression text itself becomes the column name, and the message quotes it. CHAR_LENGTH of that text was 66.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1166 · An expression without an alias in CREATE TABLE ... AS SELECT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, first_name VARCHAR(20), last_name VARCHAR(20), city VARCHAR(20));
INSERT INTO customers VALUES (1, 'Minji', 'Kim', 'Seoul'), (2, 'Jun', 'Lee', 'Busan');

-- [2] Reproduce · run as lab_a · expect ERROR 1166
CREATE TABLE customer_labels AS
SELECT id, CONCAT(first_name, ' ', last_name, ' (', city, ')', ' - customer') FROM customers;

-- [3] Check · run as lab_a
SELECT CHAR_LENGTH('CONCAT(first_name, '' '', last_name, '' ('', city, '')'', '' - customer'')') AS expression_length;

-- [4] After the fix · run as lab_a · expect no error
CREATE TABLE customer_labels AS
SELECT id, CONCAT(first_name, ' ', last_name, ' (', city, ')', ' - customer') AS label FROM customers;
SELECT * FROM customer_labels;
```

Actual error output:

```
ERROR 1166 (42000): Incorrect column name 'CONCAT(first_name, ' ', last_name, ' (', city, ')', ' - customer')'
```

After the fix:

```
Query OK, 2 rows affected (0.02 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+------------------------------+
| id | label                        |
+----+------------------------------+
|  1 | Minji Kim (Seoul) - customer |
|  2 | Jun Lee (Busan) - customer   |
+----+------------------------------+
2 rows in set (0.00 sec)
```

## 2. A column name ends with a space
<a id="2-trailing-space-column-name"></a>

In CREATE TABLE upload_rows, the backtick-quoted column 'customer name ' has a space at the end, and the statement failed with Incorrect column name 'customer name '. Wrapping the name in brackets made the space visible: [customer name ] vs [customer name] after TRIM.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1166 · A column name ends with a space
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1166
CREATE TABLE upload_rows (
  `order_no` INT,
  `customer name ` VARCHAR(50)
);

-- [2] Check · run as lab_a
SELECT CONCAT('[', 'customer name ', ']') AS raw_name, CONCAT('[', TRIM('customer name '), ']') AS trimmed;

-- [3] After the fix · run as lab_a · expect no error
CREATE TABLE upload_rows (
  `order_no` INT,
  `customer_name` VARCHAR(50)
);
SHOW COLUMNS FROM upload_rows;
```

Actual error output:

```
ERROR 1166 (42000): Incorrect column name 'customer name '
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+---------------+-------------+------+-----+---------+-------+
| Field         | Type        | Null | Key | Default | Extra |
+---------------+-------------+------+-----+---------+-------+
| order_no      | int         | YES  |     | NULL    |       |
| customer_name | varchar(50) | YES  |     | NULL    |       |
+---------------+-------------+------+-----+---------+-------+
2 rows in set (0.01 sec)
```

## 3. A view column alias is longer than 64 characters
<a id="3-view-alias-too-long"></a>

CREATE VIEW order_summary AS SELECT SUM(amount) AS total_order_amount_including_tax_and_shipping_for_all_customers_2026 FROM orders; failed with ERROR 1166. The alias is 68 characters. It is a too-long name, but the error is 1166, not 1059.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1166 · A view column alias is longer than 64 characters
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT);
INSERT INTO orders VALUES (1, 1000), (2, 2500);

-- [2] Reproduce · run as lab_a · expect ERROR 1166
CREATE VIEW order_summary AS
SELECT SUM(amount) AS total_order_amount_including_tax_and_shipping_for_all_customers_2026 FROM orders;

-- [3] Check · run as lab_a
SELECT CHAR_LENGTH('total_order_amount_including_tax_and_shipping_for_all_customers_2026') AS alias_length;

-- [4] After the fix · run as lab_a · expect no error
CREATE VIEW order_summary AS
SELECT SUM(amount) AS total_order_amount FROM orders;
SELECT * FROM order_summary;
```

Actual error output:

```
ERROR 1166 (42000): Incorrect column name 'total_order_amount_including_tax_and_shipping_for_all_customers_2026'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+--------------------+
| total_order_amount |
+--------------------+
|               3500 |
+--------------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1166](https://errorfixlab.96ssg.com/en/mysql-1166/). Outputs are copied from the verification run, not written by hand.
