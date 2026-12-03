# MySQL ERROR 1264 (22003): Out of range value for column

The number does not fit in the column's numeric type, so strict mode rejects the row.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1264/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1264/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1264/)

## Causes

1. [A TINYINT column receives a value above 127](#1-tinyint-too-small)
2. [DECIMAL(5,2) cannot hold 1250.00](#2-decimal-precision-too-small)
3. [A phone number stored in an INT column](#3-phone-number-in-int)
4. [A negative value in an INT UNSIGNED column](#4-negative-into-unsigned)

## 1. A TINYINT column receives a value above 127
<a id="1-tinyint-too-small"></a>

products.stock was TINYINT. Inserting stock 300 failed with Out of range value for column 'stock' at row 1.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1264 · A TINYINT column receives a value above 127
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, name VARCHAR(50), stock TINYINT);
INSERT INTO products VALUES (1, 'Pen', 100);

-- [2] Reproduce · run as lab_a · expect ERROR 1264
INSERT INTO products VALUES (2, 'Paper', 300);

-- [3] Check · run as lab_a
SELECT column_name, column_type FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'products' AND column_name = 'stock';

-- [4] Fix · run as lab_a
ALTER TABLE products MODIFY stock INT;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO products VALUES (2, 'Paper', 300);
SELECT * FROM products;
```

Actual error output:

```
ERROR 1264 (22003): Out of range value for column 'stock' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+-------+-------+
| id | name  | stock |
+----+-------+-------+
|  1 | Pen   |   100 |
|  2 | Paper |   300 |
+----+-------+-------+
2 rows in set (0.00 sec)
```

## 2. DECIMAL(5,2) cannot hold 1250.00
<a id="2-decimal-precision-too-small"></a>

DECIMAL(5,2) means 5 digits in total, 2 after the point, so the largest value is 999.99. 999.99 was stored, but 1250.00 failed with 1264 on column price.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1264 · DECIMAL(5,2) cannot hold 1250.00
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE prices (item_id INT PRIMARY KEY, price DECIMAL(5,2));
INSERT INTO prices VALUES (1, 999.99);

-- [2] Reproduce · run as lab_a · expect ERROR 1264
INSERT INTO prices VALUES (2, 1250.00);

-- [3] Fix · run as lab_a
ALTER TABLE prices MODIFY price DECIMAL(10,2);

-- [4] After the fix · run as lab_a · expect no error
INSERT INTO prices VALUES (2, 1250.00);
SELECT * FROM prices;
```

Actual error output:

```
ERROR 1264 (22003): Out of range value for column 'price' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+---------+---------+
| item_id | price   |
+---------+---------+
|       1 |  999.99 |
|       2 | 1250.00 |
+---------+---------+
2 rows in set (0.00 sec)
```

## 3. A phone number stored in an INT column
<a id="3-phone-number-in-int"></a>

customers.phone was INT. Inserting 821012345678 failed with 1264 because it is larger than the INT maximum.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1264 · A phone number stored in an INT column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50), phone INT);

-- [2] Reproduce · run as lab_a · expect ERROR 1264
INSERT INTO customers VALUES (1, 'Kim', 821012345678);

-- [3] Fix · run as lab_a
ALTER TABLE customers MODIFY phone VARCHAR(20);

-- [4] After the fix · run as lab_a · expect no error
INSERT INTO customers VALUES (1, 'Kim', '821012345678');
SELECT * FROM customers;
```

Actual error output:

```
ERROR 1264 (22003): Out of range value for column 'phone' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+------+--------------+
| id | name | phone        |
+----+------+--------------+
|  1 | Kim  | 821012345678 |
+----+------+--------------+
1 row in set (0.00 sec)
```

## 4. A negative value in an INT UNSIGNED column
<a id="4-negative-into-unsigned"></a>

stock_moves.qty was INT UNSIGNED. Inserting -5 (a stock decrease) failed with Out of range value for column 'qty'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1264 · A negative value in an INT UNSIGNED column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock_moves (id INT PRIMARY KEY, qty INT UNSIGNED);

-- [2] Reproduce · run as lab_a · expect ERROR 1264
INSERT INTO stock_moves VALUES (1, -5);

-- [3] Fix · run as lab_a
ALTER TABLE stock_moves MODIFY qty INT;

-- [4] After the fix · run as lab_a · expect no error
INSERT INTO stock_moves VALUES (1, -5);
SELECT * FROM stock_moves;
```

Actual error output:

```
ERROR 1264 (22003): Out of range value for column 'qty' at row 1
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+------+
| id | qty  |
+----+------+
|  1 |   -5 |
+----+------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1264](https://errorfixlab.96ssg.com/en/mysql-1264/). Outputs are copied from the verification run, not written by hand.
