# MySQL ERROR 1503 (HY000): A PRIMARY KEY must include all columns in the table's partitioning function

Every PRIMARY KEY and UNIQUE index of a partitioned table must contain all columns used for partitioning, and one of yours does not.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-27

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1503/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1503/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1503/)

## Causes

1. [CREATE TABLE: PRIMARY KEY (id), partitioned by YEAR(order_date)](#1-create-pk-without-partition-column)
2. [ALTER TABLE … PARTITION BY on a table that already has data](#2-alter-existing-table)
3. [ADD UNIQUE KEY on a partitioned table](#3-unique-key-on-partitioned-table)
4. [A UNIQUE column that must stay unique by itself](#4-email-unique-inline)
5. [PARTITION BY HASH on a column outside the key](#5-hash-by-other-column)
6. [The SUBPARTITION column is missing from the key](#6-subpartition-column-missing)
7. [Adding an AUTO_INCREMENT id to a partitioned table](#7-add-auto-increment-id)
8. [CREATE UNIQUE INDEX, but the message says PRIMARY KEY](#8-unique-index-says-primary-key)
9. [RANGE COLUMNS (yy, mm) with only yy in the key](#9-range-columns-two-columns)
10. [Partitioned by a generated column (ym)](#10-generated-month-column)
11. [The key has the column, but only a prefix: path(20)](#11-prefix-key-not-counted)
12. [Changing the partition column of an existing table](#12-repartition-by-new-column)

## 1. CREATE TABLE: PRIMARY KEY (id), partitioned by YEAR(order_date)
<a id="1-create-pk-without-partition-column"></a>

The table is split by order year, but the primary key is only id.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1503 · CREATE TABLE: PRIMARY KEY (id), partitioned by YEAR(order_date)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-27
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1503
CREATE TABLE orders (
  id INT AUTO_INCREMENT PRIMARY KEY,
  order_date DATE NOT NULL,
  amount INT
)
PARTITION BY RANGE (YEAR(order_date)) (
  PARTITION p2025 VALUES LESS THAN (2026),
  PARTITION p2026 VALUES LESS THAN (2027),
  PARTITION pmax  VALUES LESS THAN MAXVALUE
);

-- [2] Check the cause · run as lab_a
CREATE TABLE orders_check (
  id INT AUTO_INCREMENT PRIMARY KEY,
  order_date DATE NOT NULL,
  amount INT
);
SELECT index_name, seq_in_index, column_name FROM information_schema.statistics
 WHERE table_schema = 'lab_a' AND table_name = 'orders_check' ORDER BY index_name, seq_in_index;

-- [3] Fix · run as lab_a
CREATE TABLE orders (
  id INT AUTO_INCREMENT,
  order_date DATE NOT NULL,
  amount INT,
  PRIMARY KEY (id, order_date)
)
PARTITION BY RANGE (YEAR(order_date)) (
  PARTITION p2025 VALUES LESS THAN (2026),
  PARTITION p2026 VALUES LESS THAN (2027),
  PARTITION pmax  VALUES LESS THAN MAXVALUE
);

-- [4] After the fix · run as lab_a · expect no error
INSERT INTO orders (order_date, amount) VALUES ('2025-12-30', 100), ('2026-01-02', 200);
SELECT * FROM orders PARTITION (p2025);
SELECT * FROM orders PARTITION (p2026);
```

Actual error output:

```
ERROR 1503 (HY000): A PRIMARY KEY must include all columns in the table's partitioning function (prefixed columns are not considered).
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+------------+--------+
| id | order_date | amount |
+----+------------+--------+
|  1 | 2025-12-30 |    100 |
+----+------------+--------+
1 row in set (0.00 sec)

+----+------------+--------+
| id | order_date | amount |
+----+------------+--------+
|  2 | 2026-01-02 |    200 |
+----+------------+--------+
1 row in set (0.00 sec)
```

## 2. ALTER TABLE … PARTITION BY on a table that already has data
<a id="2-alter-existing-table"></a>

orders was created without partitions. Splitting it by year later runs into its old primary key.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1503 · ALTER TABLE … PARTITION BY on a table that already has data
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-27
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (
  id INT AUTO_INCREMENT PRIMARY KEY,
  order_date DATE NOT NULL,
  amount INT
);
INSERT INTO orders (order_date, amount) VALUES ('2025-11-03', 100), ('2026-01-15', 200);

-- [2] Reproduce · run as lab_a · expect ERROR 1503
ALTER TABLE orders
PARTITION BY RANGE (YEAR(order_date)) (
  PARTITION p2025 VALUES LESS THAN (2026),
  PARTITION p2026 VALUES LESS THAN (2027),
  PARTITION pmax  VALUES LESS THAN MAXVALUE
);

-- [3] Check the cause · run as lab_a
SELECT index_name, column_name, seq_in_index FROM information_schema.statistics
 WHERE table_schema = 'lab_a' AND table_name = 'orders' ORDER BY index_name, seq_in_index;

-- [4] Fix · run as lab_a
ALTER TABLE orders DROP PRIMARY KEY, ADD PRIMARY KEY (id, order_date);

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE orders
PARTITION BY RANGE (YEAR(order_date)) (
  PARTITION p2025 VALUES LESS THAN (2026),
  PARTITION p2026 VALUES LESS THAN (2027),
  PARTITION pmax  VALUES LESS THAN MAXVALUE
);
SELECT * FROM orders PARTITION (p2026);
```

Actual error output:

```
ERROR 1503 (HY000): A PRIMARY KEY must include all columns in the table's partitioning function (prefixed columns are not considered).
```

After the fix:

```
Query OK, 2 rows affected (0.20 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+------------+--------+
| id | order_date | amount |
+----+------------+--------+
|  2 | 2026-01-15 |    200 |
+----+------------+--------+
1 row in set (0.00 sec)
```

## 3. ADD UNIQUE KEY on a partitioned table
<a id="3-unique-key-on-partitioned-table"></a>

The primary key is fine here. The new unique key on order_no lacks the date, so the message starts with A UNIQUE INDEX.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1503 · ADD UNIQUE KEY on a partitioned table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-27
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (
  id INT AUTO_INCREMENT,
  order_no VARCHAR(20) NOT NULL,
  order_date DATE NOT NULL,
  PRIMARY KEY (id, order_date)
)
PARTITION BY RANGE (YEAR(order_date)) (
  PARTITION p2025 VALUES LESS THAN (2026),
  PARTITION p2026 VALUES LESS THAN (2027),
  PARTITION pmax  VALUES LESS THAN MAXVALUE
);

-- [2] Reproduce · run as lab_a · expect ERROR 1503
ALTER TABLE orders ADD UNIQUE KEY uk_order_no (order_no);

-- [3] Check the cause · run as lab_a
SELECT partition_expression FROM information_schema.partitions
 WHERE table_schema = 'lab_a' AND table_name = 'orders' LIMIT 1;

-- [4] Fix · run as lab_a
ALTER TABLE orders ADD UNIQUE KEY uk_order_no (order_no, order_date);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO orders (order_no, order_date) VALUES ('A-100', '2026-01-05');
INSERT INTO orders (order_no, order_date) VALUES ('A-100', '2026-01-06');
SELECT * FROM orders;
```

Actual error output:

```
ERROR 1503 (HY000): A UNIQUE INDEX must include all columns in the table's partitioning function (prefixed columns are not considered).
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

Query OK, 1 row affected (0.01 sec)

+----+----------+------------+
| id | order_no | order_date |
+----+----------+------------+
|  1 | A-100    | 2026-01-05 |
|  2 | A-100    | 2026-01-06 |
+----+----------+------------+
2 rows in set (0.00 sec)
```

## 4. A UNIQUE column that must stay unique by itself
<a id="4-email-unique-inline"></a>

joined is in the primary key, yet the table is refused. The cause is the word UNIQUE after email.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1503 · A UNIQUE column that must stay unique by itself
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-27
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1503
CREATE TABLE members (
  id INT AUTO_INCREMENT,
  email VARCHAR(50) NOT NULL UNIQUE,
  joined DATE NOT NULL,
  PRIMARY KEY (id, joined)
)
PARTITION BY RANGE COLUMNS (joined) (
  PARTITION p2026 VALUES LESS THAN ('2027-01-01'),
  PARTITION pmax  VALUES LESS THAN (MAXVALUE)
);

-- [2] Check the cause · run as lab_a
CREATE TABLE members_check (
  id INT AUTO_INCREMENT,
  email VARCHAR(50) NOT NULL UNIQUE,
  joined DATE NOT NULL,
  PRIMARY KEY (id, joined)
);
SELECT index_name, seq_in_index, column_name FROM information_schema.statistics
 WHERE table_schema = 'lab_a' AND table_name = 'members_check' ORDER BY index_name, seq_in_index;

-- [3] Fix · run as lab_a
CREATE TABLE members (
  id INT AUTO_INCREMENT,
  email VARCHAR(50) NOT NULL,
  joined DATE NOT NULL,
  PRIMARY KEY (id, joined),
  KEY ix_email (email)
)
PARTITION BY RANGE COLUMNS (joined) (
  PARTITION p2026 VALUES LESS THAN ('2027-01-01'),
  PARTITION pmax  VALUES LESS THAN (MAXVALUE)
);
CREATE TABLE member_emails (
  email VARCHAR(50) PRIMARY KEY,
  member_id INT NOT NULL
);

-- [4] After the fix · run as lab_a · expect no error
START TRANSACTION;
INSERT INTO members (email, joined) VALUES ('kim@example.com', '2026-12-28');
INSERT INTO member_emails VALUES ('kim@example.com', LAST_INSERT_ID());
COMMIT;
INSERT IGNORE INTO member_emails VALUES ('kim@example.com', 999);
SHOW WARNINGS;
SELECT m.id, m.email, m.joined FROM members m JOIN member_emails e ON e.member_id = m.id;
```

Actual error output:

```
ERROR 1503 (HY000): A UNIQUE INDEX must include all columns in the table's partitioning function (prefixed columns are not considered).
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected, 1 warning (0.00 sec)

+---------+------+-------------------------------------------------------------------+
| Level   | Code | Message                                                           |
+---------+------+-------------------------------------------------------------------+
| Warning | 1062 | Duplicate entry 'kim@example.com' for key 'member_emails.PRIMARY' |
+---------+------+-------------------------------------------------------------------+
1 row in set (0.00 sec)

+----+-----------------+------------+
| id | email           | joined     |
+----+-----------------+------------+
|  1 | kim@example.com | 2026-12-28 |
+----+-----------------+------------+
1 row in set (0.00 sec)
```

## 5. PARTITION BY HASH on a column outside the key
<a id="5-hash-by-other-column"></a>

Points are looked up by customer, so the table is hashed by customer_id. The key is point_id.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1503 · PARTITION BY HASH on a column outside the key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-27
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1503
CREATE TABLE points (
  point_id BIGINT PRIMARY KEY,
  customer_id INT NOT NULL,
  amount INT
)
PARTITION BY HASH (customer_id) PARTITIONS 4;

-- [2] Check the cause · run as lab_a
CREATE TABLE points_by_id (
  point_id BIGINT PRIMARY KEY,
  customer_id INT NOT NULL,
  amount INT
)
PARTITION BY HASH (point_id) PARTITIONS 4;
INSERT INTO points_by_id VALUES (1, 77, 10), (2, 77, 20), (3, 77, 30);
EXPLAIN SELECT * FROM points_by_id WHERE customer_id = 77;

-- [3] Fix · run as lab_a
CREATE TABLE points (
  point_id BIGINT,
  customer_id INT NOT NULL,
  amount INT,
  PRIMARY KEY (customer_id, point_id)
)
PARTITION BY HASH (customer_id) PARTITIONS 4;

-- [4] After the fix · run as lab_a · expect no error
INSERT INTO points VALUES (1, 77, 10), (2, 77, 20), (3, 77, 30);
EXPLAIN SELECT * FROM points WHERE customer_id = 77;
```

Actual error output:

```
ERROR 1503 (HY000): A PRIMARY KEY must include all columns in the table's partitioning function (prefixed columns are not considered).
```

After the fix:

```
Query OK, 3 rows affected (0.00 sec)
Records: 3  Duplicates: 0  Warnings: 0

+----+-------------+--------+------------+------+---------------+---------+---------+-------+------+----------+-------+
| id | select_type | table  | partitions | type | possible_keys | key     | key_len | ref   | rows | filtered | Extra |
+----+-------------+--------+------------+------+---------------+---------+---------+-------+------+----------+-------+
|  1 | SIMPLE      | points | p1         | ref  | PRIMARY       | PRIMARY | 4       | const |    3 |   100.00 | NULL  |
+----+-------------+--------+------------+------+---------------+---------+---------+-------+------+----------+-------+
1 row in set, 1 warning (0.00 sec)
```

## 6. The SUBPARTITION column is missing from the key
<a id="6-subpartition-column-missing"></a>

The key includes log_date, the partition column. The subpartitions use server_id, which is not in the key.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1503 · The SUBPARTITION column is missing from the key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-27
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1503
CREATE TABLE logs (
  log_id BIGINT,
  log_date DATE,
  server_id INT,
  PRIMARY KEY (log_id, log_date)
)
PARTITION BY RANGE (YEAR(log_date))
SUBPARTITION BY HASH (server_id) SUBPARTITIONS 2 (
  PARTITION p2026 VALUES LESS THAN (2027),
  PARTITION pmax  VALUES LESS THAN MAXVALUE
);

-- [2] Check the cause · run as lab_a
CREATE TABLE logs_range_only (
  log_id BIGINT,
  log_date DATE,
  server_id INT,
  PRIMARY KEY (log_id, log_date)
)
PARTITION BY RANGE (YEAR(log_date)) (
  PARTITION p2026 VALUES LESS THAN (2027),
  PARTITION pmax  VALUES LESS THAN MAXVALUE
);

-- [3] Fix · run as lab_a
CREATE TABLE logs (
  log_id BIGINT,
  log_date DATE,
  server_id INT,
  PRIMARY KEY (log_id, log_date, server_id)
)
PARTITION BY RANGE (YEAR(log_date))
SUBPARTITION BY HASH (server_id) SUBPARTITIONS 2 (
  PARTITION p2026 VALUES LESS THAN (2027),
  PARTITION pmax  VALUES LESS THAN MAXVALUE
);

-- [4] After the fix · run as lab_a · expect no error
INSERT INTO logs VALUES (1, '2026-12-28', 10), (2, '2026-12-28', 11);
SELECT partition_name, subpartition_name, partition_expression, subpartition_expression
  FROM information_schema.partitions WHERE table_schema = 'lab_a' AND table_name = 'logs';
```

Actual error output:

```
ERROR 1503 (HY000): A PRIMARY KEY must include all columns in the table's partitioning function (prefixed columns are not considered).
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----------------+-------------------+----------------------+-------------------------+
| PARTITION_NAME | SUBPARTITION_NAME | PARTITION_EXPRESSION | SUBPARTITION_EXPRESSION |
+----------------+-------------------+----------------------+-------------------------+
| p2026          | p2026sp0          | year(`log_date`)     | `server_id`             |
| p2026          | p2026sp1          | year(`log_date`)     | `server_id`             |
| pmax           | pmaxsp0           | year(`log_date`)     | `server_id`             |
| pmax           | pmaxsp1           | year(`log_date`)     | `server_id`             |
+----------------+-------------------+----------------------+-------------------------+
4 rows in set (0.00 sec)
```

## 7. Adding an AUTO_INCREMENT id to a partitioned table
<a id="7-add-auto-increment-id"></a>

access_log never had a key. ADD COLUMN id … PRIMARY KEY makes a key of id alone.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1503 · Adding an AUTO_INCREMENT id to a partitioned table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-27
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE access_log (
  logged_at DATETIME NOT NULL,
  url VARCHAR(50)
)
PARTITION BY RANGE COLUMNS (logged_at) (
  PARTITION p2026 VALUES LESS THAN ('2027-01-01'),
  PARTITION pmax  VALUES LESS THAN (MAXVALUE)
);
INSERT INTO access_log VALUES ('2026-12-27 10:00:00', '/home'), ('2026-12-28 09:30:00', '/login');

-- [2] Reproduce · run as lab_a · expect ERROR 1503
ALTER TABLE access_log ADD COLUMN id BIGINT AUTO_INCREMENT PRIMARY KEY FIRST;

-- [3] Check the cause · run as lab_a
SELECT partition_name, partition_method, partition_expression FROM information_schema.partitions
 WHERE table_schema = 'lab_a' AND table_name = 'access_log' ORDER BY partition_ordinal_position;
SELECT COUNT(*) AS key_columns FROM information_schema.statistics
 WHERE table_schema = 'lab_a' AND table_name = 'access_log';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE access_log
  ADD COLUMN id BIGINT AUTO_INCREMENT FIRST,
  ADD PRIMARY KEY (id, logged_at);
SELECT * FROM access_log ORDER BY id;
```

Actual error output:

```
ERROR 1503 (HY000): A PRIMARY KEY must include all columns in the table's partitioning function (prefixed columns are not considered).
```

After the fix:

```
Query OK, 0 rows affected (0.15 sec)
Records: 0  Duplicates: 0  Warnings: 0

+----+---------------------+--------+
| id | logged_at           | url    |
+----+---------------------+--------+
|  1 | 2026-12-27 10:00:00 | /home  |
|  2 | 2026-12-28 09:30:00 | /login |
+----+---------------------+--------+
2 rows in set (0.00 sec)
```

## 8. CREATE UNIQUE INDEX, but the message says PRIMARY KEY
<a id="8-unique-index-says-primary-key"></a>

The statement creates a unique index and the table has no primary key. The error still says A PRIMARY KEY must include ….

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1503 · CREATE UNIQUE INDEX, but the message says PRIMARY KEY
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-27
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE coupons (
  coupon_no INT NOT NULL,
  issued DATE NOT NULL
)
PARTITION BY RANGE COLUMNS (issued) (
  PARTITION p2026 VALUES LESS THAN ('2027-01-01'),
  PARTITION pmax  VALUES LESS THAN (MAXVALUE)
);

-- [2] Reproduce · run as lab_a · expect ERROR 1503
CREATE UNIQUE INDEX ux_coupon ON coupons (coupon_no);

-- [3] Check the cause · run as lab_a
SHOW CREATE TABLE coupons\G

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE UNIQUE INDEX ux_coupon ON coupons (coupon_no, issued);
SHOW INDEX FROM coupons;
```

Actual error output:

```
ERROR 1503 (HY000): A PRIMARY KEY must include all columns in the table's partitioning function (prefixed columns are not considered).
```

After the fix:

```
Query OK, 0 rows affected (0.16 sec)
Records: 0  Duplicates: 0  Warnings: 0

+---------+------------+-----------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
| Table   | Non_unique | Key_name  | Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
+---------+------------+-----------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
| coupons |          0 | ux_coupon |            1 | coupon_no   | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| coupons |          0 | ux_coupon |            2 | issued      | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
+---------+------------+-----------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
2 rows in set (0.01 sec)
```

## 9. RANGE COLUMNS (yy, mm) with only yy in the key
<a id="9-range-columns-two-columns"></a>

The partitions use year and month. The key has id and yy.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1503 · RANGE COLUMNS (yy, mm) with only yy in the key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-27
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1503
CREATE TABLE closing (
  id INT,
  yy INT,
  mm INT,
  amount INT,
  PRIMARY KEY (id, yy)
)
PARTITION BY RANGE COLUMNS (yy, mm) (
  PARTITION p202612 VALUES LESS THAN (2027, 1),
  PARTITION pmax    VALUES LESS THAN (MAXVALUE, MAXVALUE)
);

-- [2] Check the cause · run as lab_a
CREATE TABLE closing_by_year (
  id INT,
  yy INT,
  mm INT,
  amount INT,
  PRIMARY KEY (id, yy)
)
PARTITION BY RANGE COLUMNS (yy) (
  PARTITION p2026 VALUES LESS THAN (2027),
  PARTITION pmax  VALUES LESS THAN (MAXVALUE)
);

-- [3] Fix · run as lab_a
CREATE TABLE closing (
  id INT,
  yy INT,
  mm INT,
  amount INT,
  PRIMARY KEY (id, yy, mm)
)
PARTITION BY RANGE COLUMNS (yy, mm) (
  PARTITION p202612 VALUES LESS THAN (2027, 1),
  PARTITION pmax    VALUES LESS THAN (MAXVALUE, MAXVALUE)
);

-- [4] After the fix · run as lab_a · expect no error
INSERT INTO closing VALUES (1, 2026, 12, 500), (2, 2027, 1, 700);
SELECT * FROM closing PARTITION (p202612);
```

Actual error output:

```
ERROR 1503 (HY000): A PRIMARY KEY must include all columns in the table's partitioning function (prefixed columns are not considered).
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+------+----+--------+
| id | yy   | mm | amount |
+----+------+----+--------+
|  1 | 2026 | 12 |    500 |
+----+------+----+--------+
1 row in set (0.00 sec)
```

## 10. Partitioned by a generated column (ym)
<a id="10-generated-month-column"></a>

ym is calculated from billed_at, and billed_at is in the key. MySQL still wants ym itself.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1503 · Partitioned by a generated column (ym)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-27
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1503
CREATE TABLE bills (
  id INT,
  billed_at DATETIME NOT NULL,
  ym INT AS (YEAR(billed_at) * 100 + MONTH(billed_at)) STORED,
  PRIMARY KEY (id, billed_at)
)
PARTITION BY RANGE (ym) (
  PARTITION p202612 VALUES LESS THAN (202701),
  PARTITION pmax    VALUES LESS THAN MAXVALUE
);

-- [2] Check the cause · run as lab_a
CREATE TABLE bills_check (
  id INT,
  billed_at DATETIME NOT NULL,
  ym INT AS (YEAR(billed_at) * 100 + MONTH(billed_at)) STORED,
  PRIMARY KEY (id, billed_at)
);
SELECT column_name, extra, column_key FROM information_schema.columns
 WHERE table_schema = 'lab_a' AND table_name = 'bills_check' ORDER BY ordinal_position;

-- [3] Fix · run as lab_a
CREATE TABLE bills (
  id INT,
  billed_at DATETIME NOT NULL,
  ym INT AS (YEAR(billed_at) * 100 + MONTH(billed_at)) STORED,
  PRIMARY KEY (id, ym)
)
PARTITION BY RANGE (ym) (
  PARTITION p202612 VALUES LESS THAN (202701),
  PARTITION pmax    VALUES LESS THAN MAXVALUE
);

-- [4] After the fix · run as lab_a · expect no error
INSERT INTO bills (id, billed_at) VALUES (1, '2026-12-28 10:00:00'), (2, '2027-01-02 09:00:00');
SELECT * FROM bills PARTITION (p202612);
SELECT * FROM bills PARTITION (pmax);
```

Actual error output:

```
ERROR 1503 (HY000): A PRIMARY KEY must include all columns in the table's partitioning function (prefixed columns are not considered).
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+---------------------+--------+
| id | billed_at           | ym     |
+----+---------------------+--------+
|  1 | 2026-12-28 10:00:00 | 202612 |
+----+---------------------+--------+
1 row in set (0.00 sec)

+----+---------------------+--------+
| id | billed_at           | ym     |
+----+---------------------+--------+
|  2 | 2027-01-02 09:00:00 | 202701 |
+----+---------------------+--------+
1 row in set (0.00 sec)
```

## 11. The key has the column, but only a prefix: path(20)
<a id="11-prefix-key-not-counted"></a>

path looks present in the key. This is what prefixed columns are not considered in the message is about.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1503 · The key has the column, but only a prefix: path(20)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-27
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1503
CREATE TABLE pages (
  site_id INT,
  path VARCHAR(100),
  PRIMARY KEY (site_id, path(20))
)
PARTITION BY KEY (path) PARTITIONS 4;

-- [2] Check the cause · run as lab_a
CREATE TABLE pages_check (
  site_id INT,
  path VARCHAR(100),
  PRIMARY KEY (site_id, path(20))
);
SELECT column_name, sub_part FROM information_schema.statistics
 WHERE table_schema = 'lab_a' AND table_name = 'pages_check' ORDER BY seq_in_index;

-- [3] Fix · run as lab_a
CREATE TABLE pages (
  site_id INT,
  path VARCHAR(100),
  PRIMARY KEY (site_id, path)
)
PARTITION BY KEY (path) PARTITIONS 4;

-- [4] After the fix · run as lab_a · expect no error
INSERT INTO pages VALUES (1, '/ko/index.html'), (1, '/ja/index.html');
SELECT * FROM pages ORDER BY path;
```

Actual error output:

```
ERROR 1503 (HY000): A PRIMARY KEY must include all columns in the table's partitioning function (prefixed columns are not considered).
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+---------+----------------+
| site_id | path           |
+---------+----------------+
|       1 | /ja/index.html |
|       1 | /ko/index.html |
+---------+----------------+
2 rows in set (0.00 sec)
```

## 12. Changing the partition column of an existing table
<a id="12-repartition-by-new-column"></a>

shipments is already partitioned by date, with the date in the key. Now it should be hashed by warehouse_id.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1503 · Changing the partition column of an existing table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-27
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE shipments (
  ship_id INT,
  ship_date DATE,
  warehouse_id INT NOT NULL,
  PRIMARY KEY (ship_id, ship_date)
)
PARTITION BY RANGE COLUMNS (ship_date) (
  PARTITION p2026 VALUES LESS THAN ('2027-01-01'),
  PARTITION pmax  VALUES LESS THAN (MAXVALUE)
);
INSERT INTO shipments VALUES (1, '2026-12-27', 3), (2, '2026-12-28', 4);

-- [2] Reproduce · run as lab_a · expect ERROR 1503
ALTER TABLE shipments PARTITION BY HASH (warehouse_id) PARTITIONS 2;

-- [3] Check the cause · run as lab_a
SELECT partition_name, partition_method, partition_expression FROM information_schema.partitions
 WHERE table_schema = 'lab_a' AND table_name = 'shipments' ORDER BY partition_ordinal_position;
SELECT index_name, seq_in_index, column_name FROM information_schema.statistics
 WHERE table_schema = 'lab_a' AND table_name = 'shipments' ORDER BY index_name, seq_in_index;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE shipments
  DROP PRIMARY KEY,
  ADD PRIMARY KEY (ship_id, ship_date, warehouse_id)
  PARTITION BY HASH (warehouse_id) PARTITIONS 2;
SELECT partition_name, partition_method, partition_expression FROM information_schema.partitions
 WHERE table_schema = 'lab_a' AND table_name = 'shipments' ORDER BY partition_ordinal_position;
SELECT * FROM shipments ORDER BY ship_id;
```

Actual error output:

```
ERROR 1503 (HY000): A PRIMARY KEY must include all columns in the table's partitioning function (prefixed columns are not considered).
```

After the fix:

```
Query OK, 2 rows affected (0.07 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----------------+------------------+----------------------+
| PARTITION_NAME | PARTITION_METHOD | PARTITION_EXPRESSION |
+----------------+------------------+----------------------+
| p0             | HASH             | `warehouse_id`       |
| p1             | HASH             | `warehouse_id`       |
+----------------+------------------+----------------------+
2 rows in set (0.00 sec)

+---------+------------+--------------+
| ship_id | ship_date  | warehouse_id |
+---------+------------+--------------+
|       1 | 2026-12-27 |            3 |
|       2 | 2026-12-28 |            4 |
+---------+------------+--------------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1503](https://errorfixlab.96ssg.com/en/mysql-1503/). Outputs are copied from the verification run, not written by hand.
