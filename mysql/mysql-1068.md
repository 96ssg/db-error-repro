# MySQL ERROR 1068 (42000): Multiple primary key defined

The statement defines a primary key the table already has, or defines two at once.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-31

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1068/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1068/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1068/)

## Causes

1. [PRIMARY KEY written after two columns](#1-primary-key-on-two-columns)
2. [Adding AUTO_INCREMENT with MODIFY ... PRIMARY KEY](#2-modify-column-with-primary-key-again)
3. [Changing the key columns with ADD PRIMARY KEY only](#3-add-primary-key-when-one-exists)
4. [An import or migration script ran a second time](#4-import-script-run-twice)
5. [The word KEY after a column means PRIMARY KEY](#5-key-alone-means-primary-key)
6. [The same key declared on the column and again at the end](#6-on-the-column-and-at-the-end)
7. [Two PRIMARY KEY (...) lines in one CREATE TABLE](#7-two-primary-key-clauses)
8. [A foreign key column was marked PRIMARY KEY](#8-foreign-key-column-marked-primary)
9. [Adding an id column to a table keyed by something else](#9-add-an-auto-increment-id)
10. [Renaming the key column with CHANGE ... PRIMARY KEY](#10-rename-with-change-column)
11. [Two MODIFY ... PRIMARY KEY in one ALTER](#11-two-modify-clauses)
12. [DROP PRIMARY KEY failed one line earlier](#12-drop-primary-key-had-failed)
13. [One bad clause cancelled the whole ALTER](#13-other-changes-in-the-same-alter)
14. [A different constraint name does not allow a second key](#14-another-constraint-name)
15. [CREATE TABLE ... LIKE copied the primary key](#15-create-table-like-copied-the-key)
16. [Adding the partition column to the primary key](#16-partition-column-added-to-the-key)
17. [A procedure works once, then fails in the same session](#17-temporary-table-kept-between-calls)
18. [MySQL added an invisible primary key by itself](#18-generated-invisible-primary-key)
19. [SHOW KEYS is empty, but the key exists](#19-invisible-key-hidden-from-show-keys)

## 1. PRIMARY KEY written after two columns
<a id="1-primary-key-on-two-columns"></a>

order_id INT PRIMARY KEY, line_no INT PRIMARY KEY asks for two separate keys. A key made of two columns is written once, after the columns: PRIMARY KEY (order_id, line_no). key_column_usage then lists both columns under the one key named PRIMARY.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1068 · PRIMARY KEY written after two columns
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1068
CREATE TABLE order_items (order_id INT PRIMARY KEY, line_no INT PRIMARY KEY, product VARCHAR(50));

-- [2] Fix · run as lab_a
CREATE TABLE order_items (order_id INT, line_no INT, product VARCHAR(50), PRIMARY KEY (order_id, line_no));

-- [3] After the fix · run as lab_a · expect no error
SELECT constraint_name, column_name, ordinal_position FROM information_schema.key_column_usage WHERE table_schema = 'lab_a' AND table_name = 'order_items' ORDER BY ordinal_position;
```

Actual error output:

```
ERROR 1068 (42000): Multiple primary key defined
```

After the fix:

```
+-----------------+-------------+------------------+
| CONSTRAINT_NAME | COLUMN_NAME | ORDINAL_POSITION |
+-----------------+-------------+------------------+
| PRIMARY         | order_id    |                1 |
| PRIMARY         | line_no     |                2 |
+-----------------+-------------+------------------+
2 rows in set (0.00 sec)
```

## 2. Adding AUTO_INCREMENT with MODIFY ... PRIMARY KEY
<a id="2-modify-column-with-primary-key-again"></a>

customers.id was already the key, and repeating PRIMARY KEY in MODIFY asks for another one. MODIFY keeps the existing key even if you do not mention it, so leave those two words out. After that, Park was inserted without an id and got 3.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1068 · Adding AUTO_INCREMENT with MODIFY ... PRIMARY KEY
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT NOT NULL PRIMARY KEY, name VARCHAR(50));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');

-- [2] Reproduce · run as lab_a · expect ERROR 1068
ALTER TABLE customers MODIFY id INT NOT NULL AUTO_INCREMENT PRIMARY KEY;

-- [3] Check the cause · run as lab_a
SELECT column_name, seq_in_index FROM information_schema.statistics WHERE table_schema = 'lab_a' AND table_name = 'customers' AND index_name = 'PRIMARY' ORDER BY seq_in_index;

-- [4] Fix · run as lab_a
ALTER TABLE customers MODIFY id INT NOT NULL AUTO_INCREMENT;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO customers (name) VALUES ('Park');
SELECT * FROM customers;
```

Actual error output:

```
ERROR 1068 (42000): Multiple primary key defined
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+------+
| id | name |
+----+------+
|  1 | Kim  |
|  2 | Lee  |
|  3 | Park |
+----+------+
3 rows in set (0.00 sec)
```

## 3. Changing the key columns with ADD PRIMARY KEY only
<a id="3-add-primary-key-when-one-exists"></a>

order_items had its key on id. ADD PRIMARY KEY does not replace it, so the old key has to go in the same statement: DROP PRIMARY KEY, ADD PRIMARY KEY (order_id, line_no).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1068 · Changing the key columns with ADD PRIMARY KEY only
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE order_items (id INT NOT NULL PRIMARY KEY, order_id INT NOT NULL, line_no INT NOT NULL);
INSERT INTO order_items VALUES (1, 10, 1), (2, 10, 2), (3, 11, 1);

-- [2] Reproduce · run as lab_a · expect ERROR 1068
ALTER TABLE order_items ADD PRIMARY KEY (order_id, line_no);

-- [3] Check the cause · run as lab_a
SELECT column_name, seq_in_index FROM information_schema.statistics WHERE table_schema = 'lab_a' AND table_name = 'order_items' AND index_name = 'PRIMARY' ORDER BY seq_in_index;

-- [4] Fix · run as lab_a
ALTER TABLE order_items DROP PRIMARY KEY, ADD PRIMARY KEY (order_id, line_no);

-- [5] After the fix · run as lab_a · expect no error
SELECT column_name, seq_in_index FROM information_schema.statistics WHERE table_schema = 'lab_a' AND table_name = 'order_items' AND index_name = 'PRIMARY' ORDER BY seq_in_index;
```

Actual error output:

```
ERROR 1068 (42000): Multiple primary key defined
```

After the fix:

```
+-------------+--------------+
| COLUMN_NAME | SEQ_IN_INDEX |
+-------------+--------------+
| order_id    |            1 |
| line_no     |            2 |
+-------------+--------------+
2 rows in set (0.00 sec)
```

## 4. An import or migration script ran a second time
<a id="4-import-script-run-twice"></a>

CREATE TABLE IF NOT EXISTS skipped the existing table with a warning, but the ALTER after it has no such guard and failed. Put the key inside CREATE TABLE and the script can be repeated. If the ALTER must stay, build it only when information_schema shows no primary key; here the generated statement was DO 0, which does nothing.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1068 · An import or migration script ran a second time
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT NOT NULL, customer_id INT);
ALTER TABLE orders ADD PRIMARY KEY (id);

-- [2] Reproduce · run as lab_a · expect ERROR 1068
CREATE TABLE IF NOT EXISTS orders (id INT NOT NULL, customer_id INT);
ALTER TABLE orders ADD PRIMARY KEY (id);

-- [3] Check the cause · run as lab_a
SELECT constraint_name, constraint_type FROM information_schema.table_constraints WHERE table_schema = 'lab_a' AND table_name = 'orders';

-- [4] Fix · run as lab_a
SET @sql = IF((SELECT COUNT(*) FROM information_schema.table_constraints WHERE table_schema = DATABASE() AND table_name = 'orders' AND constraint_type = 'PRIMARY KEY') = 0, 'ALTER TABLE orders ADD PRIMARY KEY (id)', 'DO 0');
SELECT @sql;
PREPARE stmt FROM @sql;
EXECUTE stmt;
DEALLOCATE PREPARE stmt;

-- [5] After the fix · run as lab_a · expect no error
CREATE TABLE IF NOT EXISTS orders (id INT NOT NULL PRIMARY KEY, customer_id INT);
SELECT column_name, seq_in_index FROM information_schema.statistics WHERE table_schema = 'lab_a' AND table_name = 'orders' AND index_name = 'PRIMARY' ORDER BY seq_in_index;
```

Actual error output:

```
Query OK, 0 rows affected, 1 warning (0.01 sec)

ERROR 1068 (42000): Multiple primary key defined
```

After the fix:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

+-------------+--------------+
| COLUMN_NAME | SEQ_IN_INDEX |
+-------------+--------------+
| id          |            1 |
+-------------+--------------+
1 row in set (0.00 sec)
```

## 5. The word KEY after a column means PRIMARY KEY
<a id="5-key-alone-means-primary-key"></a>

PRIMARY KEY appears only once in this SQL, yet MySQL counts two. After a column, KEY on its own is short for PRIMARY KEY, not for an index. UNIQUE KEY gave code its own unique index.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1068 · The word KEY after a column means PRIMARY KEY
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1068
CREATE TABLE products (id INT PRIMARY KEY, code VARCHAR(20) KEY);

-- [2] Check the cause · run as lab_a
CREATE TABLE key_check (code VARCHAR(20) KEY);
SHOW CREATE TABLE key_check\G

-- [3] Fix · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, code VARCHAR(20) UNIQUE KEY);

-- [4] After the fix · run as lab_a · expect no error
SELECT index_name, column_name, non_unique FROM information_schema.statistics WHERE table_schema = 'lab_a' AND table_name = 'products';
```

Actual error output:

```
ERROR 1068 (42000): Multiple primary key defined
```

After the fix:

```
+------------+-------------+------------+
| INDEX_NAME | COLUMN_NAME | NON_UNIQUE |
+------------+-------------+------------+
| code       | code        |          0 |
| PRIMARY    | id          |          0 |
+------------+-------------+------------+
2 rows in set (0.00 sec)
```

## 6. The same key declared on the column and again at the end
<a id="6-on-the-column-and-at-the-end"></a>

Both declarations point at id, but MySQL still counts two keys. It does not merge them. Keep one: here the one at the end stayed and AUTO_INCREMENT still worked.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1068 · The same key declared on the column and again at the end
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1068
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  email VARCHAR(100),
  PRIMARY KEY (id)
);

-- [2] Fix · run as lab_a
CREATE TABLE users (
  id INT AUTO_INCREMENT,
  email VARCHAR(100),
  PRIMARY KEY (id)
);

-- [3] After the fix · run as lab_a · expect no error
SELECT column_name, seq_in_index FROM information_schema.statistics WHERE table_schema = 'lab_a' AND table_name = 'users' AND index_name = 'PRIMARY' ORDER BY seq_in_index;
```

Actual error output:

```
ERROR 1068 (42000): Multiple primary key defined
```

After the fix:

```
+-------------+--------------+
| COLUMN_NAME | SEQ_IN_INDEX |
+-------------+--------------+
| id          |            1 |
+-------------+--------------+
1 row in set (0.00 sec)
```

## 7. Two PRIMARY KEY (...) lines in one CREATE TABLE
<a id="7-two-primary-key-clauses"></a>

One line for student_id and one for course_id is two keys. A join table needs the pair to be unique: PRIMARY KEY (student_id, course_id). Student 1 could then take courses 10 and 20, and student 2 could also take 10.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1068 · Two PRIMARY KEY (...) lines in one CREATE TABLE
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1068
CREATE TABLE enrollments (
  student_id INT,
  course_id INT,
  PRIMARY KEY (student_id),
  PRIMARY KEY (course_id)
);

-- [2] Fix · run as lab_a
CREATE TABLE enrollments (
  student_id INT,
  course_id INT,
  PRIMARY KEY (student_id, course_id)
);

-- [3] After the fix · run as lab_a · expect no error
INSERT INTO enrollments VALUES (1, 10), (1, 20), (2, 10);
SELECT * FROM enrollments;
```

Actual error output:

```
ERROR 1068 (42000): Multiple primary key defined
```

After the fix:

```
Query OK, 3 rows affected (0.00 sec)
Records: 3  Duplicates: 0  Warnings: 0

+------------+-----------+
| student_id | course_id |
+------------+-----------+
|          1 |        10 |
|          1 |        20 |
|          2 |        10 |
+------------+-----------+
3 rows in set (0.00 sec)
```

## 8. A foreign key column was marked PRIMARY KEY
<a id="8-foreign-key-column-marked-primary"></a>

order_id is the primary key of orders, not of payments. In payments it only needs a FOREIGN KEY. After the change, two payments for order 1 went in, which a primary key on order_id would not have allowed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1068 · A foreign key column was marked PRIMARY KEY
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY);
INSERT INTO orders VALUES (1);

-- [2] Reproduce · run as lab_a · expect ERROR 1068
CREATE TABLE payments (
  id INT PRIMARY KEY,
  order_id INT PRIMARY KEY REFERENCES orders (id)
);

-- [3] Fix · run as lab_a
CREATE TABLE payments (
  id INT PRIMARY KEY,
  order_id INT NOT NULL,
  FOREIGN KEY (order_id) REFERENCES orders (id)
);

-- [4] After the fix · run as lab_a · expect no error
INSERT INTO payments VALUES (100, 1), (101, 1);
SELECT constraint_name, column_name, referenced_table_name FROM information_schema.key_column_usage WHERE table_schema = 'lab_a' AND table_name = 'payments';
```

Actual error output:

```
ERROR 1068 (42000): Multiple primary key defined
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+-----------------+-------------+-----------------------+
| CONSTRAINT_NAME | COLUMN_NAME | REFERENCED_TABLE_NAME |
+-----------------+-------------+-----------------------+
| PRIMARY         | id          | NULL                  |
| payments_ibfk_1 | order_id    | orders                |
+-----------------+-------------+-----------------------+
2 rows in set (0.00 sec)
```

## 9. Adding an id column to a table keyed by something else
<a id="9-add-an-auto-increment-id"></a>

users was keyed by email, so ADD COLUMN id INT AUTO_INCREMENT PRIMARY KEY asked for a second key. One ALTER can drop the old key, add id and keep email unique. The two existing rows were numbered 1 and 2.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1068 · Adding an id column to a table keyed by something else
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (email VARCHAR(100) PRIMARY KEY, name VARCHAR(50));
INSERT INTO users VALUES ('a@example.com', 'Kim'), ('b@example.com', 'Lee');

-- [2] Reproduce · run as lab_a · expect ERROR 1068
ALTER TABLE users ADD COLUMN id INT AUTO_INCREMENT PRIMARY KEY FIRST;

-- [3] Check the cause · run as lab_a
SELECT column_name, seq_in_index FROM information_schema.statistics WHERE table_schema = 'lab_a' AND table_name = 'users' AND index_name = 'PRIMARY' ORDER BY seq_in_index;

-- [4] Fix · run as lab_a
ALTER TABLE users DROP PRIMARY KEY, ADD COLUMN id INT AUTO_INCREMENT PRIMARY KEY FIRST, ADD UNIQUE KEY uq_users_email (email);

-- [5] After the fix · run as lab_a · expect no error
SELECT * FROM users ORDER BY id;
```

Actual error output:

```
ERROR 1068 (42000): Multiple primary key defined
```

After the fix:

```
+----+---------------+------+
| id | email         | name |
+----+---------------+------+
|  1 | a@example.com | Kim  |
|  2 | b@example.com | Lee  |
+----+---------------+------+
2 rows in set (0.00 sec)
```

## 10. Renaming the key column with CHANGE ... PRIMARY KEY
<a id="10-rename-with-change-column"></a>

CHANGE wants the full column definition, so it is tempting to copy PRIMARY KEY along with it. Leave it out. CHANGE customer_no customer_id INT NOT NULL renamed the column, and the key followed to the new name.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1068 · Renaming the key column with CHANGE ... PRIMARY KEY
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (customer_no INT PRIMARY KEY, name VARCHAR(50));

-- [2] Reproduce · run as lab_a · expect ERROR 1068
ALTER TABLE customers CHANGE customer_no customer_id INT PRIMARY KEY;

-- [3] Check the cause · run as lab_a
SELECT column_name, seq_in_index FROM information_schema.statistics WHERE table_schema = 'lab_a' AND table_name = 'customers' AND index_name = 'PRIMARY' ORDER BY seq_in_index;

-- [4] Fix · run as lab_a
ALTER TABLE customers CHANGE customer_no customer_id INT NOT NULL;

-- [5] After the fix · run as lab_a · expect no error
SELECT column_name, seq_in_index FROM information_schema.statistics WHERE table_schema = 'lab_a' AND table_name = 'customers' AND index_name = 'PRIMARY' ORDER BY seq_in_index;
```

Actual error output:

```
ERROR 1068 (42000): Multiple primary key defined
```

After the fix:

```
+-------------+--------------+
| COLUMN_NAME | SEQ_IN_INDEX |
+-------------+--------------+
| customer_id |            1 |
+-------------+--------------+
1 row in set (0.00 sec)
```

## 11. Two MODIFY ... PRIMARY KEY in one ALTER
<a id="11-two-modify-clauses"></a>

stock had no primary key at all, so "already exists" is not the problem. The statement itself defines two. ADD PRIMARY KEY (warehouse_id, product_id) makes one key from both columns.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1068 · Two MODIFY ... PRIMARY KEY in one ALTER
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock (warehouse_id INT, product_id INT, qty INT);
INSERT INTO stock VALUES (1, 10, 5), (1, 20, 7);

-- [2] Reproduce · run as lab_a · expect ERROR 1068
ALTER TABLE stock
  MODIFY warehouse_id INT PRIMARY KEY,
  MODIFY product_id INT PRIMARY KEY;

-- [3] Check the cause · run as lab_a
SELECT COUNT(*) AS primary_key_columns FROM information_schema.statistics WHERE table_schema = 'lab_a' AND table_name = 'stock' AND index_name = 'PRIMARY';
SELECT warehouse_id, product_id, COUNT(*) FROM stock GROUP BY warehouse_id, product_id HAVING COUNT(*) > 1;

-- [4] Fix · run as lab_a
ALTER TABLE stock ADD PRIMARY KEY (warehouse_id, product_id);

-- [5] After the fix · run as lab_a · expect no error
SELECT column_name, seq_in_index FROM information_schema.statistics WHERE table_schema = 'lab_a' AND table_name = 'stock' AND index_name = 'PRIMARY' ORDER BY seq_in_index;
```

Actual error output:

```
ERROR 1068 (42000): Multiple primary key defined
```

After the fix:

```
+--------------+--------------+
| COLUMN_NAME  | SEQ_IN_INDEX |
+--------------+--------------+
| warehouse_id |            1 |
| product_id   |            2 |
+--------------+--------------+
2 rows in set (0.00 sec)
```

## 12. DROP PRIMARY KEY failed one line earlier
<a id="12-drop-primary-key-had-failed"></a>

The first error is 1075: an AUTO_INCREMENT column must be a key, so the key on id could not be dropped. The key stayed, and the ADD after it failed with 1068. Do it all in one ALTER and give id a UNIQUE key. The next device still got id 3.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1068 · DROP PRIMARY KEY failed one line earlier
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE devices (id INT NOT NULL AUTO_INCREMENT PRIMARY KEY, serial_no CHAR(8) NOT NULL);
INSERT INTO devices (serial_no) VALUES ('AA000001'), ('AA000002');

-- [2] Reproduce · run as lab_a · expect ERROR 1068
ALTER TABLE devices DROP PRIMARY KEY;
ALTER TABLE devices ADD PRIMARY KEY (serial_no);

-- [3] Check the cause · run as lab_a
SELECT column_name, column_key, extra FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'devices' ORDER BY ordinal_position;

-- [4] Fix · run as lab_a
ALTER TABLE devices DROP PRIMARY KEY, ADD PRIMARY KEY (serial_no), ADD UNIQUE KEY uq_devices_id (id);

-- [5] After the fix · run as lab_a · expect no error
SELECT index_name, column_name FROM information_schema.statistics WHERE table_schema = 'lab_a' AND table_name = 'devices';
INSERT INTO devices (serial_no) VALUES ('AA000003');
SELECT * FROM devices ORDER BY id;
```

Actual error output:

```
ERROR 1075 (42000): Incorrect table definition; there can be only one auto column and it must be defined as a key
ERROR 1068 (42000): Multiple primary key defined
```

After the fix:

```
+---------------+-------------+
| INDEX_NAME    | COLUMN_NAME |
+---------------+-------------+
| PRIMARY       | serial_no   |
| uq_devices_id | id          |
+---------------+-------------+
2 rows in set (0.00 sec)

Query OK, 1 row affected (0.01 sec)

+----+-----------+
| id | serial_no |
+----+-----------+
|  1 | AA000001  |
|  2 | AA000002  |
|  3 | AA000003  |
+----+-----------+
3 rows in set (0.00 sec)
```

## 13. One bad clause cancelled the whole ALTER
<a id="13-other-changes-in-the-same-alter"></a>

The ALTER also added a status column and an index. Neither was created, because one ALTER TABLE succeeds or fails as a whole. Without ADD PRIMARY KEY (id) the other two went through.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1068 · One bad clause cancelled the whole ALTER
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT NOT NULL PRIMARY KEY, customer_id INT);

-- [2] Reproduce · run as lab_a · expect ERROR 1068
ALTER TABLE orders
  ADD COLUMN status VARCHAR(10),
  ADD KEY idx_customer (customer_id),
  ADD PRIMARY KEY (id);

-- [3] Check the cause · run as lab_a
SHOW CREATE TABLE orders\G

-- [4] Fix · run as lab_a
ALTER TABLE orders
  ADD COLUMN status VARCHAR(10),
  ADD KEY idx_customer (customer_id);

-- [5] After the fix · run as lab_a · expect no error
SHOW CREATE TABLE orders\G
```

Actual error output:

```
ERROR 1068 (42000): Multiple primary key defined
```

After the fix:

```
*************************** 1. row ***************************
       Table: orders
Create Table: CREATE TABLE `orders` (
  `id` int NOT NULL,
  `customer_id` int DEFAULT NULL,
  `status` varchar(10) DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `idx_customer` (`customer_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci
1 row in set (0.00 sec)
```

## 14. A different constraint name does not allow a second key
<a id="14-another-constraint-name"></a>

The names pk_invoices and pk_invoices_no differ, but the limit is one key per table, not one per name. If the goal is to stop duplicate invoice numbers, use UNIQUE. A table can have several of those.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1068 · A different constraint name does not allow a second key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE invoices (id INT NOT NULL, invoice_no CHAR(6) NOT NULL, CONSTRAINT pk_invoices PRIMARY KEY (id));
INSERT INTO invoices VALUES (1, 'A-0001');

-- [2] Reproduce · run as lab_a · expect ERROR 1068
ALTER TABLE invoices ADD CONSTRAINT pk_invoices_no PRIMARY KEY (invoice_no);

-- [3] Check the cause · run as lab_a
SELECT constraint_name, constraint_type FROM information_schema.table_constraints WHERE table_schema = 'lab_a' AND table_name = 'invoices';

-- [4] Fix · run as lab_a
ALTER TABLE invoices ADD CONSTRAINT uq_invoices_no UNIQUE (invoice_no);

-- [5] After the fix · run as lab_a · expect no error
SELECT constraint_name, constraint_type FROM information_schema.table_constraints WHERE table_schema = 'lab_a' AND table_name = 'invoices' ORDER BY constraint_name;
```

Actual error output:

```
ERROR 1068 (42000): Multiple primary key defined
```

After the fix:

```
+-----------------+-----------------+
| CONSTRAINT_NAME | CONSTRAINT_TYPE |
+-----------------+-----------------+
| PRIMARY         | PRIMARY KEY     |
| uq_invoices_no  | UNIQUE          |
+-----------------+-----------------+
2 rows in set (0.00 sec)
```

## 15. CREATE TABLE ... LIKE copied the primary key
<a id="15-create-table-like-copied-the-key"></a>

orders_archive never had an ADD PRIMARY KEY, yet it has a key on id: LIKE copies indexes too. Replace it with (id, archived_on). The archive then held order 1 twice, once per date.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1068 · CREATE TABLE ... LIKE copied the primary key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT NOT NULL PRIMARY KEY, amount INT);
CREATE TABLE orders_archive LIKE orders;
ALTER TABLE orders_archive ADD COLUMN archived_on DATE NOT NULL;

-- [2] Reproduce · run as lab_a · expect ERROR 1068
ALTER TABLE orders_archive ADD PRIMARY KEY (id, archived_on);

-- [3] Check the cause · run as lab_a
SELECT column_name, seq_in_index FROM information_schema.statistics WHERE table_schema = 'lab_a' AND table_name = 'orders_archive' AND index_name = 'PRIMARY' ORDER BY seq_in_index;

-- [4] Fix · run as lab_a
ALTER TABLE orders_archive DROP PRIMARY KEY, ADD PRIMARY KEY (id, archived_on);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO orders_archive VALUES (1, 100, '2026-12-01'), (1, 120, '2027-01-01');
SELECT * FROM orders_archive;
```

Actual error output:

```
ERROR 1068 (42000): Multiple primary key defined
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+--------+-------------+
| id | amount | archived_on |
+----+--------+-------------+
|  1 |    100 | 2026-12-01  |
|  1 |    120 | 2027-01-01  |
+----+--------+-------------+
2 rows in set (0.00 sec)
```

## 16. Adding the partition column to the primary key
<a id="16-partition-column-added-to-the-key"></a>

To partition access_log by date, logged_on has to be part of the primary key. ADD PRIMARY KEY does not extend the existing key. Replace it with (id, logged_on). The partitioning then succeeded, and p2026 held the row from 2026-12-31.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1068 · Adding the partition column to the primary key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE access_log (id INT NOT NULL AUTO_INCREMENT PRIMARY KEY, logged_on DATE NOT NULL, url VARCHAR(100));
INSERT INTO access_log (logged_on, url) VALUES ('2026-12-31', '/a'), ('2027-01-01', '/b');

-- [2] Reproduce · run as lab_a · expect ERROR 1068
ALTER TABLE access_log ADD PRIMARY KEY (id, logged_on);

-- [3] Check the cause · run as lab_a
SELECT column_name, seq_in_index FROM information_schema.statistics WHERE table_schema = 'lab_a' AND table_name = 'access_log' AND index_name = 'PRIMARY' ORDER BY seq_in_index;

-- [4] Fix · run as lab_a
ALTER TABLE access_log DROP PRIMARY KEY, ADD PRIMARY KEY (id, logged_on);

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE access_log PARTITION BY RANGE COLUMNS (logged_on) (
  PARTITION p2026 VALUES LESS THAN ('2027-01-01'),
  PARTITION pmax VALUES LESS THAN (MAXVALUE)
);
SELECT * FROM access_log PARTITION (p2026);
```

Actual error output:

```
ERROR 1068 (42000): Multiple primary key defined
```

After the fix:

```
Query OK, 2 rows affected (0.05 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+------------+------+
| id | logged_on  | url  |
+----+------------+------+
|  1 | 2026-12-31 | /a   |
+----+------------+------+
1 row in set (0.00 sec)
```

## 17. A procedure works once, then fails in the same session
<a id="17-temporary-table-kept-between-calls"></a>

The first CALL returned totals. The temporary table lives until the connection ends, so the second CALL skipped CREATE ... IF NOT EXISTS and tried to add the key again. Dropping the temporary table first and defining the key inside CREATE let both calls run.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1068 · A procedure works once, then fails in the same session
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (customer_id INT, amount INT);
INSERT INTO orders VALUES (1, 100), (1, 50), (2, 70);
DELIMITER //
CREATE PROCEDURE customer_totals()
BEGIN
  CREATE TEMPORARY TABLE IF NOT EXISTS totals (customer_id INT NOT NULL, amount INT);
  ALTER TABLE totals ADD PRIMARY KEY (customer_id);
  INSERT INTO totals SELECT customer_id, SUM(amount) FROM orders GROUP BY customer_id;
  SELECT * FROM totals;
END//
DELIMITER ;

-- [2] Reproduce · run as lab_a · expect ERROR 1068
CALL customer_totals();
CALL customer_totals();

-- [3] Check the cause · run as lab_a
CALL customer_totals();
SHOW CREATE TABLE totals\G

-- [4] Fix · run as lab_a
DROP PROCEDURE customer_totals;
DELIMITER //
CREATE PROCEDURE customer_totals()
BEGIN
  DROP TEMPORARY TABLE IF EXISTS totals;
  CREATE TEMPORARY TABLE totals (customer_id INT NOT NULL PRIMARY KEY, amount INT);
  INSERT INTO totals SELECT customer_id, SUM(amount) FROM orders GROUP BY customer_id;
  SELECT * FROM totals;
END//
DELIMITER ;

-- [5] After the fix · run as lab_a · expect no error
CALL customer_totals();
CALL customer_totals();
```

Actual error output:

```
+-------------+--------+
| customer_id | amount |
+-------------+--------+
|           1 |    150 |
|           2 |     70 |
+-------------+--------+
2 rows in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

ERROR 1068 (42000): Multiple primary key defined
```

After the fix:

```
+-------------+--------+
| customer_id | amount |
+-------------+--------+
|           1 |    150 |
|           2 |     70 |
+-------------+--------+
2 rows in set (0.01 sec)

Query OK, 0 rows affected (0.01 sec)

+-------------+--------+
| customer_id | amount |
+-------------+--------+
|           1 |    150 |
|           2 |     70 |
+-------------+--------+
2 rows in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 18. MySQL added an invisible primary key by itself
<a id="18-generated-invisible-primary-key"></a>

countries was created without a key, and SELECT * shows only code and name. With sql_generate_invisible_primary_key on, MySQL had added a hidden my_row_id column as the key. Drop the key and that column together, then add yours.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1068 · MySQL added an invisible primary key by itself
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
USE lab_a;
SET sql_generate_invisible_primary_key = ON;
CREATE TABLE countries (code CHAR(2) NOT NULL, name VARCHAR(50));
INSERT INTO countries VALUES ('KR', 'Korea'), ('JP', 'Japan');

-- [2] Reproduce · run as lab_a · expect ERROR 1068
SELECT * FROM countries;
ALTER TABLE countries ADD PRIMARY KEY (code);

-- [3] Check the cause · run as lab_a
SHOW CREATE TABLE countries\G

-- [4] Fix · run as lab_a
ALTER TABLE countries DROP PRIMARY KEY, DROP COLUMN my_row_id, ADD PRIMARY KEY (code);

-- [5] After the fix · run as lab_a · expect no error
SHOW CREATE TABLE countries\G
```

Actual error output:

```
+------+-------+
| code | name  |
+------+-------+
| KR   | Korea |
| JP   | Japan |
+------+-------+
2 rows in set (0.00 sec)

ERROR 1068 (42000): Multiple primary key defined
```

After the fix:

```
*************************** 1. row ***************************
       Table: countries
Create Table: CREATE TABLE `countries` (
  `code` char(2) NOT NULL,
  `name` varchar(50) DEFAULT NULL,
  PRIMARY KEY (`code`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci
1 row in set (0.00 sec)
```

## 19. SHOW KEYS is empty, but the key exists
<a id="19-invisible-key-hidden-from-show-keys"></a>

This is the most confusing version: SHOW KEYS returns nothing and ADD PRIMARY KEY still says there is one. show_gipk_in_create_table_and_information_schema was off, which hides the generated key from SHOW and information_schema. If you only need code to be unique, keep the hidden key and add a UNIQUE key.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1068 · SHOW KEYS is empty, but the key exists
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
USE lab_a;
SET sql_generate_invisible_primary_key = ON;
CREATE TABLE countries (code CHAR(2) NOT NULL, name VARCHAR(50));

-- [2] Reproduce · run as lab_a · expect ERROR 1068
SET show_gipk_in_create_table_and_information_schema = OFF;
SHOW KEYS FROM countries;
ALTER TABLE countries ADD PRIMARY KEY (code);

-- [3] Check the cause · run as lab_a
SET show_gipk_in_create_table_and_information_schema = OFF;
SHOW KEYS FROM countries;
SET show_gipk_in_create_table_and_information_schema = ON;
SELECT column_name, seq_in_index FROM information_schema.statistics WHERE table_schema = 'lab_a' AND table_name = 'countries' AND index_name = 'PRIMARY' ORDER BY seq_in_index;

-- [4] Fix · run as lab_a
ALTER TABLE countries ADD UNIQUE KEY uq_countries_code (code);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO countries VALUES ('KR', 'Korea');
SELECT my_row_id, code, name FROM countries;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

Empty set (0.00 sec)

ERROR 1068 (42000): Multiple primary key defined
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+-----------+------+-------+
| my_row_id | code | name  |
+-----------+------+-------+
|         1 | KR   | Korea |
+-----------+------+-------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1068](https://errorfixlab.96ssg.com/en/mysql-1068/). Outputs are copied from the verification run, not written by hand.
