# MySQL ERROR 1506 (HY000): Foreign keys are not yet supported in conjunction with partitioning

One table is partitioned and also takes part in a foreign key, as the child or as the parent. MySQL 8.4 does not allow both.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-28

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1506/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1506/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1506/)

## Causes

1. [ALTER TABLE … PARTITION BY on a table with a foreign key](#1-partition-table-that-has-foreign-key)
2. [CREATE TABLE with FOREIGN KEY and PARTITION BY together](#2-create-table-with-both)
3. [Partitioning a parent table that others reference](#3-other-table-references-it)
4. [Adding a foreign key to a table that is already partitioned](#4-add-foreign-key-to-partitioned-table)
5. [A new table references a partitioned parent](#5-new-table-references-partitioned-parent)
6. [SET foreign_key_checks = 0 does not help](#6-foreign-key-checks-off)
7. [Import with checks off: the child table came first](#7-parent-created-after-child)
8. [A table that references itself (comments, categories)](#8-table-references-itself)
9. [Keep the foreign key, partition only the history](#9-archive-only-old-rows)
10. [Partitions are required: replace the check with triggers](#10-triggers-instead-of-foreign-key)

## 1. ALTER TABLE … PARTITION BY on a table with a foreign key
<a id="1-partition-table-that-has-foreign-key"></a>

orders points to customers, and splitting it by year fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1506 · ALTER TABLE … PARTITION BY on a table with a foreign key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-28
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE orders (
  id INT, order_date DATE, customer_id INT, PRIMARY KEY (id, order_date),
  CONSTRAINT orders_customer_fk FOREIGN KEY (customer_id) REFERENCES customers (id)
);
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO orders VALUES (10, '2025-11-03', 1), (11, '2026-02-14', 2);

-- [2] Reproduce · run as lab_a · expect ERROR 1506
ALTER TABLE orders PARTITION BY RANGE (YEAR(order_date)) (
  PARTITION p2025 VALUES LESS THAN (2026),
  PARTITION p2026 VALUES LESS THAN (2027)
);

-- [3] Check the cause · run as lab_a
SELECT table_name, constraint_name, column_name, referenced_table_name
  FROM information_schema.key_column_usage
 WHERE table_schema = DATABASE() AND table_name = 'orders' AND referenced_table_name IS NOT NULL;

-- [4] Fix · run as lab_a
ALTER TABLE orders DROP FOREIGN KEY orders_customer_fk;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE orders PARTITION BY RANGE (YEAR(order_date)) (
  PARTITION p2025 VALUES LESS THAN (2026),
  PARTITION p2026 VALUES LESS THAN (2027)
);
SELECT id, order_date, customer_id FROM orders PARTITION (p2025);
SHOW INDEX FROM orders WHERE Key_name = 'orders_customer_fk';
SELECT o.id, o.customer_id FROM orders o LEFT JOIN customers c ON c.id = o.customer_id
 WHERE o.customer_id IS NOT NULL AND c.id IS NULL;
```

Actual error output:

```
ERROR 1506 (HY000): Foreign keys are not yet supported in conjunction with partitioning
```

After the fix:

```
Query OK, 2 rows affected (0.06 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+------------+-------------+
| id | order_date | customer_id |
+----+------------+-------------+
| 10 | 2025-11-03 |           1 |
+----+------------+-------------+
1 row in set (0.00 sec)

+--------+------------+--------------------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
| Table  | Non_unique | Key_name           | Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
+--------+------------+--------------------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
| orders |          1 | orders_customer_fk |            1 | customer_id | A         |           2 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
+--------+------------+--------------------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
1 row in set (0.00 sec)

Empty set (0.00 sec)
```

## 2. CREATE TABLE with FOREIGN KEY and PARTITION BY together
<a id="2-create-table-with-both"></a>

Both clauses are in one CREATE TABLE, and the statement is refused.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1506 · CREATE TABLE with FOREIGN KEY and PARTITION BY together
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-28
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));

-- [2] Reproduce · run as lab_a · expect ERROR 1506
CREATE TABLE orders (
  id INT, order_date DATE, customer_id INT, PRIMARY KEY (id, order_date),
  CONSTRAINT orders_customer_fk FOREIGN KEY (customer_id) REFERENCES customers (id)
) PARTITION BY RANGE (YEAR(order_date)) (
  PARTITION p2025 VALUES LESS THAN (2026),
  PARTITION p2026 VALUES LESS THAN (2027)
);

-- [3] Check the cause · run as lab_a
SHOW TABLES LIKE 'orders';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE orders (
  id INT, order_date DATE, customer_id INT, PRIMARY KEY (id, order_date),
  KEY orders_customer_ix (customer_id)
) PARTITION BY RANGE (YEAR(order_date)) (
  PARTITION p2025 VALUES LESS THAN (2026),
  PARTITION p2026 VALUES LESS THAN (2027)
);
SHOW TABLES LIKE 'orders';
```

Actual error output:

```
ERROR 1506 (HY000): Foreign keys are not yet supported in conjunction with partitioning
```

After the fix:

```
Query OK, 0 rows affected (0.03 sec)

+--------------------------+
| Tables_in_lab_a (orders) |
+--------------------------+
| orders                   |
+--------------------------+
1 row in set (0.00 sec)
```

## 3. Partitioning a parent table that others reference
<a id="3-other-table-references-it"></a>

orders has no foreign key of its own. order_items references it, and that is enough.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1506 · Partitioning a parent table that others reference
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-28
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT);
CREATE TABLE order_items (
  id INT PRIMARY KEY, order_id INT,
  CONSTRAINT order_items_order_fk FOREIGN KEY (order_id) REFERENCES orders (id)
);

-- [2] Reproduce · run as lab_a · expect ERROR 1506
ALTER TABLE orders PARTITION BY HASH (id) PARTITIONS 4;

-- [3] Check the cause · run as lab_a
SELECT table_name, constraint_name, column_name, referenced_table_name
  FROM information_schema.key_column_usage
 WHERE table_schema = DATABASE() AND table_name = 'orders' AND referenced_table_name IS NOT NULL;
SELECT table_name, constraint_name, column_name, referenced_table_name
  FROM information_schema.key_column_usage
 WHERE table_schema = DATABASE() AND referenced_table_name = 'orders' AND referenced_table_name IS NOT NULL;

-- [4] Fix · run as lab_a
ALTER TABLE order_items DROP FOREIGN KEY order_items_order_fk;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE orders PARTITION BY HASH (id) PARTITIONS 4;
SELECT partition_name, partition_method, partition_expression
  FROM information_schema.partitions
 WHERE table_schema = DATABASE() AND table_name = 'orders';
```

Actual error output:

```
ERROR 1506 (HY000): Foreign keys are not yet supported in conjunction with partitioning
```

After the fix:

```
Query OK, 0 rows affected (0.09 sec)
Records: 0  Duplicates: 0  Warnings: 0

+----------------+------------------+----------------------+
| PARTITION_NAME | PARTITION_METHOD | PARTITION_EXPRESSION |
+----------------+------------------+----------------------+
| p3             | HASH             | `id`                 |
| p2             | HASH             | `id`                 |
| p1             | HASH             | `id`                 |
| p0             | HASH             | `id`                 |
+----------------+------------------+----------------------+
4 rows in set (0.00 sec)
```

## 4. Adding a foreign key to a table that is already partitioned
<a id="4-add-foreign-key-to-partitioned-table"></a>

payments was created with four hash partitions. The foreign key came later.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1506 · Adding a foreign key to a table that is already partitioned
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-28
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE payments (id INT PRIMARY KEY, customer_id INT, amount INT) PARTITION BY HASH (id) PARTITIONS 4;
INSERT INTO customers VALUES (1, 'Kim');
INSERT INTO payments VALUES (100, 1, 5000);

-- [2] Reproduce · run as lab_a · expect ERROR 1506
ALTER TABLE payments ADD CONSTRAINT payments_customer_fk FOREIGN KEY (customer_id) REFERENCES customers (id);

-- [3] Check the cause · run as lab_a
SELECT partition_name, partition_method, partition_expression
  FROM information_schema.partitions
 WHERE table_schema = DATABASE() AND table_name = 'payments';

-- [4] Fix · run as lab_a
ALTER TABLE payments REMOVE PARTITIONING;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE payments ADD CONSTRAINT payments_customer_fk FOREIGN KEY (customer_id) REFERENCES customers (id);
SELECT table_name, constraint_name, column_name, referenced_table_name
  FROM information_schema.key_column_usage
 WHERE table_schema = DATABASE() AND table_name = 'payments' AND referenced_table_name IS NOT NULL;
```

Actual error output:

```
ERROR 1506 (HY000): Foreign keys are not yet supported in conjunction with partitioning
```

After the fix:

```
Query OK, 1 row affected (0.05 sec)
Records: 1  Duplicates: 0  Warnings: 0

+------------+----------------------+-------------+-----------------------+
| TABLE_NAME | CONSTRAINT_NAME      | COLUMN_NAME | REFERENCED_TABLE_NAME |
+------------+----------------------+-------------+-----------------------+
| payments   | payments_customer_fk | customer_id | customers             |
+------------+----------------------+-------------+-----------------------+
1 row in set (0.00 sec)
```

## 5. A new table references a partitioned parent
<a id="5-new-table-references-partitioned-parent"></a>

reviews is an ordinary table. The partitions are on products, the table it points to.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1506 · A new table references a partitioned parent
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-28
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, name VARCHAR(20)) PARTITION BY HASH (id) PARTITIONS 4;
INSERT INTO products VALUES (1, 'Bolt');

-- [2] Reproduce · run as lab_a · expect ERROR 1506
CREATE TABLE reviews (
  id INT PRIMARY KEY, product_id INT,
  CONSTRAINT reviews_product_fk FOREIGN KEY (product_id) REFERENCES products (id)
);

-- [3] Check the cause · run as lab_a
SELECT partition_name, partition_method, partition_expression
  FROM information_schema.partitions
 WHERE table_schema = DATABASE() AND table_name = 'products';

-- [4] Fix · run as lab_a
ALTER TABLE products REMOVE PARTITIONING;

-- [5] After the fix · run as lab_a · expect no error
CREATE TABLE reviews (
  id INT PRIMARY KEY, product_id INT,
  CONSTRAINT reviews_product_fk FOREIGN KEY (product_id) REFERENCES products (id)
);
SELECT table_name, constraint_name, column_name, referenced_table_name
  FROM information_schema.key_column_usage
 WHERE table_schema = DATABASE() AND table_name = 'reviews' AND referenced_table_name IS NOT NULL;
```

Actual error output:

```
ERROR 1506 (HY000): Foreign keys are not yet supported in conjunction with partitioning
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

+------------+--------------------+-------------+-----------------------+
| TABLE_NAME | CONSTRAINT_NAME    | COLUMN_NAME | REFERENCED_TABLE_NAME |
+------------+--------------------+-------------+-----------------------+
| reviews    | reviews_product_fk | product_id  | products              |
+------------+--------------------+-------------+-----------------------+
1 row in set (0.00 sec)
```

## 6. SET foreign_key_checks = 0 does not help
<a id="6-foreign-key-checks-off"></a>

Turning the checks off is a common first try. The SET succeeds and the ALTER still fails with 1506.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1506 · SET foreign_key_checks = 0 does not help
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-28
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE invoices (
  id INT PRIMARY KEY, customer_id INT,
  CONSTRAINT invoices_customer_fk FOREIGN KEY (customer_id) REFERENCES customers (id)
);

-- [2] Reproduce · run as lab_a · expect ERROR 1506
SET foreign_key_checks = 0;
ALTER TABLE invoices PARTITION BY HASH (id) PARTITIONS 4;

-- [3] Check the cause · run as lab_a
SELECT table_name, constraint_name, column_name, referenced_table_name
  FROM information_schema.key_column_usage
 WHERE table_schema = DATABASE() AND table_name = 'invoices' AND referenced_table_name IS NOT NULL;

-- [4] Fix · run as lab_a
ALTER TABLE invoices DROP FOREIGN KEY invoices_customer_fk;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE invoices PARTITION BY HASH (id) PARTITIONS 4;
SELECT partition_name, partition_method, partition_expression
  FROM information_schema.partitions
 WHERE table_schema = DATABASE() AND table_name = 'invoices';
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1506 (HY000): Foreign keys are not yet supported in conjunction with partitioning
```

After the fix:

```
Query OK, 0 rows affected (0.10 sec)
Records: 0  Duplicates: 0  Warnings: 0

+----------------+------------------+----------------------+
| PARTITION_NAME | PARTITION_METHOD | PARTITION_EXPRESSION |
+----------------+------------------+----------------------+
| p3             | HASH             | `id`                 |
| p2             | HASH             | `id`                 |
| p1             | HASH             | `id`                 |
| p0             | HASH             | `id`                 |
+----------------+------------------+----------------------+
4 rows in set (0.00 sec)
```

## 7. Import with checks off: the child table came first
<a id="7-parent-created-after-child"></a>

With foreign_key_checks = 0, shipments was created before its parent existed. The error appears later, on warehouses, whose own statement has no foreign key.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1506 · Import with checks off: the child table came first
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-28
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SET foreign_key_checks = 0;
CREATE TABLE shipments (
  id INT PRIMARY KEY, warehouse_id INT,
  CONSTRAINT shipments_warehouse_fk FOREIGN KEY (warehouse_id) REFERENCES warehouses (id)
);

-- [2] Reproduce · run as lab_a · expect ERROR 1506
CREATE TABLE warehouses (id INT PRIMARY KEY, city VARCHAR(20)) PARTITION BY HASH (id) PARTITIONS 2;

-- [3] Check the cause · run as lab_a
SELECT table_name, constraint_name, column_name, referenced_table_name
  FROM information_schema.key_column_usage
 WHERE table_schema = DATABASE() AND referenced_table_name = 'warehouses' AND referenced_table_name IS NOT NULL;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE warehouses (id INT PRIMARY KEY, city VARCHAR(20));
SHOW TABLES;
```

Actual error output:

```
ERROR 1506 (HY000): Foreign keys are not yet supported in conjunction with partitioning
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

+-----------------+
| Tables_in_lab_a |
+-----------------+
| shipments       |
| warehouses      |
+-----------------+
2 rows in set (0.00 sec)
```

## 8. A table that references itself (comments, categories)
<a id="8-table-references-itself"></a>

parent_id points to id in the same table. A self-reference is a foreign key like any other.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1506 · A table that references itself (comments, categories)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-28
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE comments (
  id INT PRIMARY KEY, parent_id INT, body VARCHAR(20),
  CONSTRAINT comments_parent_fk FOREIGN KEY (parent_id) REFERENCES comments (id)
);
INSERT INTO comments VALUES (1, NULL, 'Question'), (2, 1, 'Answer');

-- [2] Reproduce · run as lab_a · expect ERROR 1506
ALTER TABLE comments PARTITION BY HASH (id) PARTITIONS 4;

-- [3] Check the cause · run as lab_a
SELECT table_name, constraint_name, column_name, referenced_table_name
  FROM information_schema.key_column_usage
 WHERE table_schema = DATABASE() AND table_name = 'comments' AND referenced_table_name IS NOT NULL;

-- [4] Fix · run as lab_a
ALTER TABLE comments DROP FOREIGN KEY comments_parent_fk;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE comments PARTITION BY HASH (id) PARTITIONS 4;
SELECT c.id, c.body, p.body AS reply_to FROM comments c LEFT JOIN comments p ON p.id = c.parent_id ORDER BY c.id;
```

Actual error output:

```
ERROR 1506 (HY000): Foreign keys are not yet supported in conjunction with partitioning
```

After the fix:

```
Query OK, 2 rows affected (0.09 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+----------+----------+
| id | body     | reply_to |
+----+----------+----------+
|  1 | Question | NULL     |
|  2 | Answer   | Question |
+----+----------+----------+
2 rows in set (0.00 sec)
```

## 9. Keep the foreign key, partition only the history
<a id="9-archive-only-old-rows"></a>

Partitions were wanted for old orders. The live table does not need them.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1506 · Keep the foreign key, partition only the history
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-28
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE orders (
  id INT, order_date DATE, customer_id INT, PRIMARY KEY (id, order_date),
  CONSTRAINT orders_customer_fk FOREIGN KEY (customer_id) REFERENCES customers (id)
);
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO orders VALUES (10, '2025-11-03', 1), (11, '2026-02-14', 2), (12, '2026-05-20', 1);

-- [2] Reproduce · run as lab_a · expect ERROR 1506
ALTER TABLE orders PARTITION BY RANGE (YEAR(order_date)) (
  PARTITION p2025 VALUES LESS THAN (2026),
  PARTITION p2026 VALUES LESS THAN (2027)
);

-- [3] Check the cause · run as lab_a
SELECT YEAR(order_date) AS order_year, COUNT(*) AS cnt FROM orders GROUP BY YEAR(order_date);

-- [4] Fix · run as lab_a
CREATE TABLE orders_history LIKE orders;
SHOW CREATE TABLE orders_history\G

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE orders_history PARTITION BY RANGE (YEAR(order_date)) (
  PARTITION p2025 VALUES LESS THAN (2026),
  PARTITION p2026 VALUES LESS THAN (2027)
);
START TRANSACTION;
INSERT INTO orders_history SELECT * FROM orders WHERE order_date < '2026-01-01';
DELETE FROM orders WHERE order_date < '2026-01-01';
COMMIT;
SELECT id, order_date FROM orders ORDER BY id;
SELECT id, order_date FROM orders_history PARTITION (p2025);
```

Actual error output:

```
ERROR 1506 (HY000): Foreign keys are not yet supported in conjunction with partitioning
```

After the fix:

```
Query OK, 0 rows affected (0.06 sec)
Records: 0  Duplicates: 0  Warnings: 0

Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Records: 1  Duplicates: 0  Warnings: 0

Query OK, 1 row affected (0.00 sec)

Query OK, 0 rows affected (0.01 sec)

+----+------------+
| id | order_date |
+----+------------+
| 11 | 2026-02-14 |
| 12 | 2026-05-20 |
+----+------------+
2 rows in set (0.00 sec)

+----+------------+
| id | order_date |
+----+------------+
| 10 | 2025-11-03 |
+----+------------+
1 row in set (0.00 sec)
```

## 10. Partitions are required: replace the check with triggers
<a id="10-triggers-instead-of-foreign-key"></a>

If the table must be partitioned and bad customer numbers must still be refused, triggers can do part of the job.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1506 · Partitions are required: replace the check with triggers
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-28
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE visits (
  id INT PRIMARY KEY, customer_id INT NOT NULL,
  CONSTRAINT visits_customer_fk FOREIGN KEY (customer_id) REFERENCES customers (id)
);
INSERT INTO customers VALUES (1, 'Kim');
INSERT INTO visits VALUES (500, 1);

-- [2] Reproduce · run as lab_a · expect ERROR 1506
ALTER TABLE visits PARTITION BY HASH (id) PARTITIONS 4;

-- [3] Check the cause · run as lab_a
SELECT constraint_name, update_rule, delete_rule, referenced_table_name
  FROM information_schema.referential_constraints
 WHERE constraint_schema = DATABASE() AND table_name = 'visits';

-- [4] Fix · run as lab_a
ALTER TABLE visits DROP FOREIGN KEY visits_customer_fk;

-- [5] Fix · run as root
USE lab_a;
DELIMITER //
CREATE TRIGGER visits_customer_check BEFORE INSERT ON visits FOR EACH ROW
BEGIN
  IF NOT EXISTS (SELECT 1 FROM customers WHERE id = NEW.customer_id) THEN
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'visits.customer_id not found in customers';
  END IF;
END//
CREATE TRIGGER customers_visits_check BEFORE DELETE ON customers FOR EACH ROW
BEGIN
  IF EXISTS (SELECT 1 FROM visits WHERE customer_id = OLD.id) THEN
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'customer still has visits';
  END IF;
END//
DELIMITER ;

-- [6] After the fix · run as lab_a · expect no error
ALTER TABLE visits PARTITION BY HASH (id) PARTITIONS 4;
DELIMITER //
CREATE PROCEDURE try_both()
BEGIN
  DECLARE CONTINUE HANDLER FOR SQLSTATE '45000'
  BEGIN
    GET DIAGNOSTICS CONDITION 1 @msg = MESSAGE_TEXT;
    SELECT @msg AS blocked;
  END;
  INSERT INTO visits VALUES (501, 99);
  DELETE FROM customers WHERE id = 1;
END//
DELIMITER ;
CALL try_both();
SELECT id, customer_id FROM visits;
```

Actual error output:

```
ERROR 1506 (HY000): Foreign keys are not yet supported in conjunction with partitioning
```

After the fix:

```
Query OK, 1 row affected (0.10 sec)
Records: 1  Duplicates: 0  Warnings: 0

Query OK, 0 rows affected (0.00 sec)

+-------------------------------------------+
| blocked                                   |
+-------------------------------------------+
| visits.customer_id not found in customers |
+-------------------------------------------+
1 row in set (0.00 sec)

+---------------------------+
| blocked                   |
+---------------------------+
| customer still has visits |
+---------------------------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+-----+-------------+
| id  | customer_id |
+-----+-------------+
| 500 |           1 |
+-----+-------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1506](https://errorfixlab.96ssg.com/en/mysql-1506/). Outputs are copied from the verification run, not written by hand.
