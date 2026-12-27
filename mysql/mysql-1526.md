# MySQL ERROR 1526 (HY000): Table has no partition for value

The partition key of a row falls outside every RANGE or LIST partition, so MySQL has nowhere to put the row.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-27

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1526/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1526/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1526/)

## Causes

1. [No partition for the new year](#1-range-partition-new-year)
2. [A new code is in no LIST partition](#2-list-partition-unknown-code)
3. [The LIST key is NULL](#3-null-in-list-partition)
4. [The value is a TO_DAYS() number such as 740361](#4-to-days-number-in-message)
5. [The value is a Unix timestamp such as 1798416000](#5-unix-timestamp-number-in-message)
6. [One wrong date stops a bulk load](#6-typo-year-in-bulk-load)
7. [An UPDATE moves the row past the last partition](#7-update-moves-row-out)
8. [A trigger writes to a partitioned log table](#8-trigger-writes-partitioned-log)
9. [Existing rows do not fit when partitioning a table](#9-partitioning-existing-table)
10. [REORGANIZE PARTITION left a value out and lost its rows](#10-reorganize-dropped-a-value)
11. ['kr' does not match 'KR' in a binary collation](#11-lowercase-code-binary-collation)

## 1. No partition for the new year
<a id="1-range-partition-new-year"></a>

sales has partitions up to 2026. The first sale dated 2027-01-01 has nowhere to go.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1526 · No partition for the new year
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-27
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE sales (sale_id INT NOT NULL, sold_on DATE NOT NULL, amount INT)
PARTITION BY RANGE (YEAR(sold_on)) (
  PARTITION p2025 VALUES LESS THAN (2026),
  PARTITION p2026 VALUES LESS THAN (2027)
);
INSERT INTO sales VALUES (1, '2026-12-31', 500);

-- [2] Reproduce · run as lab_a · expect ERROR 1526
INSERT INTO sales VALUES (2, '2027-01-01', 700);

-- [3] Check the cause · run as lab_a
SELECT partition_name, partition_description, table_rows
  FROM information_schema.partitions
 WHERE table_schema = 'lab_a' AND table_name = 'sales'
 ORDER BY partition_ordinal_position;

-- [4] Fix · run as lab_a
ALTER TABLE sales ADD PARTITION (PARTITION p2027 VALUES LESS THAN (2028));

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO sales VALUES (2, '2027-01-01', 700);
SELECT sale_id, sold_on, amount FROM sales PARTITION (p2027);
```

Actual error output:

```
ERROR 1526 (HY000): Table has no partition for value 2027
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+---------+------------+--------+
| sale_id | sold_on    | amount |
+---------+------------+--------+
|       2 | 2027-01-01 |    700 |
+---------+------------+--------+
1 row in set (0.00 sec)
```

## 2. A new code is in no LIST partition
<a id="2-list-partition-unknown-code"></a>

customers is split by country and knows only 'KR' and 'JP'. The US customer fails, and the message hides the value behind from column_list.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1526 · A new code is in no LIST partition
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-27
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (cust_id INT NOT NULL, country CHAR(2) NOT NULL)
PARTITION BY LIST COLUMNS (country) (
  PARTITION p_kr VALUES IN ('KR'),
  PARTITION p_jp VALUES IN ('JP')
);
INSERT INTO customers VALUES (1, 'KR'), (2, 'JP');

-- [2] Reproduce · run as lab_a · expect ERROR 1526
INSERT INTO customers VALUES (3, 'US');

-- [3] Check the cause · run as lab_a
SELECT partition_name, partition_description
  FROM information_schema.partitions
 WHERE table_schema = 'lab_a' AND table_name = 'customers';

-- [4] Fix · run as lab_a
ALTER TABLE customers ADD PARTITION (PARTITION p_us VALUES IN ('US'));

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO customers VALUES (3, 'US');
SELECT cust_id, country FROM customers PARTITION (p_us);
```

Actual error output:

```
ERROR 1526 (HY000): Table has no partition for value from column_list
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+---------+---------+
| cust_id | country |
+---------+---------+
|       3 | US      |
+---------+---------+
1 row in set (0.00 sec)
```

## 3. The LIST key is NULL
<a id="3-null-in-list-partition"></a>

The INSERT leaves region_id out, so it becomes NULL. LIST partitions take NULL only if it is listed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1526 · The LIST key is NULL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-27
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE tickets (ticket_id INT NOT NULL, region_id INT)
PARTITION BY LIST (region_id) (
  PARTITION p_east VALUES IN (1, 2),
  PARTITION p_west VALUES IN (3, 4)
);

-- [2] Reproduce · run as lab_a · expect ERROR 1526
INSERT INTO tickets (ticket_id) VALUES (501);

-- [3] Check the cause · run as lab_a
SELECT column_name, is_nullable, column_default FROM information_schema.columns
 WHERE table_schema = 'lab_a' AND table_name = 'tickets' ORDER BY ordinal_position;
SELECT partition_name, partition_description FROM information_schema.partitions
 WHERE table_schema = 'lab_a' AND table_name = 'tickets';

-- [4] Fix · run as lab_a
ALTER TABLE tickets ADD PARTITION (PARTITION p_none VALUES IN (NULL));

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO tickets (ticket_id) VALUES (501);
SELECT * FROM tickets PARTITION (p_none);
```

Actual error output:

```
ERROR 1526 (HY000): Table has no partition for value NULL
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+-----------+-----------+
| ticket_id | region_id |
+-----------+-----------+
|       501 |      NULL |
+-----------+-----------+
1 row in set (0.00 sec)
```

## 4. The value is a TO_DAYS() number such as 740361
<a id="4-to-days-number-in-message"></a>

The table is partitioned by TO_DAYS(seen_on), so the message shows the day number and not the date.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1526 · The value is a TO_DAYS() number such as 740361
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-27
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE access_log (id INT NOT NULL, seen_on DATE NOT NULL)
PARTITION BY RANGE (TO_DAYS(seen_on)) (
  PARTITION p202611 VALUES LESS THAN (TO_DAYS('2026-12-01')),
  PARTITION p202612 VALUES LESS THAN (TO_DAYS('2027-01-01'))
);

-- [2] Reproduce · run as lab_a · expect ERROR 1526
INSERT INTO access_log VALUES (1, '2027-01-15');

-- [3] Check the cause · run as lab_a
SELECT FROM_DAYS(740361) AS failed_value;
SELECT partition_name, partition_description, FROM_DAYS(partition_description) AS less_than
  FROM information_schema.partitions
 WHERE table_schema = 'lab_a' AND table_name = 'access_log';

-- [4] Fix · run as lab_a
ALTER TABLE access_log ADD PARTITION (PARTITION p202701 VALUES LESS THAN (TO_DAYS('2027-02-01')));

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO access_log VALUES (1, '2027-01-15');
SELECT * FROM access_log PARTITION (p202701);
```

Actual error output:

```
ERROR 1526 (HY000): Table has no partition for value 740361
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+------------+
| id | seen_on    |
+----+------------+
|  1 | 2027-01-15 |
+----+------------+
1 row in set (0.00 sec)
```

## 5. The value is a Unix timestamp such as 1798416000
<a id="5-unix-timestamp-number-in-message"></a>

Daily partitions on UNIX_TIMESTAMP(ts). The row is exactly midnight on December 28, and no partition exists for that day yet.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1526 · The value is a Unix timestamp such as 1798416000
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-27
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SET time_zone = '+00:00';
CREATE TABLE metrics (id INT NOT NULL, ts TIMESTAMP NOT NULL)
PARTITION BY RANGE (UNIX_TIMESTAMP(ts)) (
  PARTITION p1227 VALUES LESS THAN (UNIX_TIMESTAMP('2026-12-28 00:00:00'))
);

-- [2] Reproduce · run as lab_a · expect ERROR 1526
SET time_zone = '+00:00';
INSERT INTO metrics VALUES (1, '2026-12-28 00:00:00');

-- [3] Check the cause · run as lab_a
SET time_zone = '+00:00';
SELECT partition_name, partition_description, FROM_UNIXTIME(partition_description) AS less_than
  FROM information_schema.partitions
 WHERE table_schema = 'lab_a' AND table_name = 'metrics';

-- [4] Fix · run as lab_a
SET time_zone = '+00:00';
ALTER TABLE metrics ADD PARTITION (PARTITION p1228 VALUES LESS THAN (UNIX_TIMESTAMP('2026-12-29 00:00:00')));

-- [5] After the fix · run as lab_a · expect no error
SET time_zone = '+00:00';
INSERT INTO metrics VALUES (1, '2026-12-28 00:00:00');
SELECT * FROM metrics PARTITION (p1228);
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1526 (HY000): Table has no partition for value 1798416000
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.01 sec)

+----+---------------------+
| id | ts                  |
+----+---------------------+
|  1 | 2026-12-28 00:00:00 |
+----+---------------------+
1 row in set (0.00 sec)
```

## 6. One wrong date stops a bulk load
<a id="6-typo-year-in-bulk-load"></a>

INSERT … SELECT loads three rows, and one of them says 2206 instead of 2026.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1526 · One wrong date stops a bulk load
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-27
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE sales_import (sale_id INT, sold_on DATE);
INSERT INTO sales_import VALUES (1, '2026-03-02'), (2, '2206-03-03'), (3, '2026-03-04');
CREATE TABLE sales (sale_id INT, sold_on DATE NOT NULL)
PARTITION BY RANGE (YEAR(sold_on)) (
  PARTITION p2025 VALUES LESS THAN (2026),
  PARTITION p2026 VALUES LESS THAN (2027)
);

-- [2] Reproduce · run as lab_a · expect ERROR 1526
INSERT INTO sales SELECT sale_id, sold_on FROM sales_import;

-- [3] Check the cause · run as lab_a
SELECT sale_id, sold_on FROM sales_import WHERE YEAR(sold_on) >= 2027;
SELECT COUNT(*) AS rows_loaded FROM sales;

-- [4] Fix · run as lab_a
UPDATE sales_import SET sold_on = '2026-03-03' WHERE sale_id = 2;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO sales SELECT sale_id, sold_on FROM sales_import;
SELECT * FROM sales ORDER BY sale_id;
```

Actual error output:

```
ERROR 1526 (HY000): Table has no partition for value 2206
```

After the fix:

```
Query OK, 3 rows affected (0.01 sec)
Records: 3  Duplicates: 0  Warnings: 0

+---------+------------+
| sale_id | sold_on    |
+---------+------------+
|       1 | 2026-03-02 |
|       2 | 2026-03-03 |
|       3 | 2026-03-04 |
+---------+------------+
3 rows in set (0.00 sec)
```

## 7. An UPDATE moves the row past the last partition
<a id="7-update-moves-row-out"></a>

Extending contract 7 by one year changes its key from 2027 to 2028. The row would have to change partition, and there is none.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1526 · An UPDATE moves the row past the last partition
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-27
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE contracts (contract_id INT NOT NULL, ends_on DATE NOT NULL)
PARTITION BY RANGE (YEAR(ends_on)) (
  PARTITION p2026 VALUES LESS THAN (2027),
  PARTITION p2027 VALUES LESS THAN (2028)
);
INSERT INTO contracts VALUES (7, '2027-06-30');

-- [2] Reproduce · run as lab_a · expect ERROR 1526
UPDATE contracts SET ends_on = ends_on + INTERVAL 1 YEAR WHERE contract_id = 7;

-- [3] Check the cause · run as lab_a
SELECT contract_id, ends_on, YEAR(ends_on + INTERVAL 1 YEAR) AS new_key FROM contracts;
SELECT partition_name, partition_description FROM information_schema.partitions
 WHERE table_schema = 'lab_a' AND table_name = 'contracts';

-- [4] Fix · run as lab_a
ALTER TABLE contracts ADD PARTITION (PARTITION p_max VALUES LESS THAN MAXVALUE);

-- [5] After the fix · run as lab_a · expect no error
UPDATE contracts SET ends_on = ends_on + INTERVAL 1 YEAR WHERE contract_id = 7;
SELECT * FROM contracts PARTITION (p_max);
```

Actual error output:

```
ERROR 1526 (HY000): Table has no partition for value 2028
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+-------------+------------+
| contract_id | ends_on    |
+-------------+------------+
|           7 | 2028-06-30 |
+-------------+------------+
1 row in set (0.00 sec)
```

## 8. A trigger writes to a partitioned log table
<a id="8-trigger-writes-partitioned-log"></a>

orders is not partitioned, yet inserting an order fails. The message does not name the table, so it looks impossible.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1526 · A trigger writes to a partitioned log table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-27
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (order_id INT PRIMARY KEY, status VARCHAR(10));
CREATE TABLE order_log (order_id INT, logged_on DATE NOT NULL)
PARTITION BY RANGE (YEAR(logged_on)) (
  PARTITION p2024 VALUES LESS THAN (2025),
  PARTITION p2025 VALUES LESS THAN (2026)
);

-- [2] Setup · run as root
CREATE TRIGGER lab_a.orders_ai AFTER INSERT ON lab_a.orders FOR EACH ROW
  INSERT INTO order_log VALUES (NEW.order_id, '2026-01-02');

-- [3] Reproduce · run as lab_a · expect ERROR 1526
INSERT INTO orders VALUES (1001, 'NEW');

-- [4] Check the cause · run as lab_a
SELECT trigger_name, action_statement FROM information_schema.triggers
 WHERE event_object_schema = 'lab_a' AND event_object_table = 'orders';
SELECT table_name, MAX(partition_description + 0) AS upper_limit
  FROM information_schema.partitions
 WHERE table_schema = 'lab_a' AND partition_name IS NOT NULL GROUP BY table_name;

-- [5] Fix · run as lab_a
ALTER TABLE order_log ADD PARTITION (PARTITION p2026 VALUES LESS THAN (2027));

-- [6] After the fix · run as lab_a · expect no error
INSERT INTO orders VALUES (1001, 'NEW');
SELECT * FROM order_log;
```

Actual error output:

```
ERROR 1526 (HY000): Table has no partition for value 2026
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----------+------------+
| order_id | logged_on  |
+----------+------------+
|     1001 | 2026-01-02 |
+----------+------------+
1 row in set (0.00 sec)
```

## 9. Existing rows do not fit when partitioning a table
<a id="9-partitioning-existing-table"></a>

No row is being inserted. ALTER TABLE … PARTITION BY copies the existing rows, and one from 2027 fits nowhere.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1526 · Existing rows do not fit when partitioning a table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-27
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE payments (pay_id INT NOT NULL, paid_on DATE NOT NULL);
INSERT INTO payments VALUES (1, '2025-05-01'), (2, '2026-05-01'), (3, '2027-01-05');

-- [2] Reproduce · run as lab_a · expect ERROR 1526
ALTER TABLE payments PARTITION BY RANGE (YEAR(paid_on)) (
  PARTITION p2025 VALUES LESS THAN (2026),
  PARTITION p2026 VALUES LESS THAN (2027)
);

-- [3] Check the cause · run as lab_a
SELECT YEAR(paid_on) AS y, COUNT(*) FROM payments GROUP BY y ORDER BY y;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE payments PARTITION BY RANGE (YEAR(paid_on)) (
  PARTITION p2025 VALUES LESS THAN (2026),
  PARTITION p2026 VALUES LESS THAN (2027),
  PARTITION p_max VALUES LESS THAN MAXVALUE
);
SELECT pay_id, paid_on FROM payments PARTITION (p_max);
```

Actual error output:

```
ERROR 1526 (HY000): Table has no partition for value 2027
```

After the fix:

```
Query OK, 3 rows affected (0.09 sec)
Records: 3  Duplicates: 0  Warnings: 0

+--------+------------+
| pay_id | paid_on    |
+--------+------------+
|      3 | 2027-01-05 |
+--------+------------+
1 row in set (0.00 sec)
```

## 10. REORGANIZE PARTITION left a value out and lost its rows
<a id="10-reorganize-dropped-a-value"></a>

p_all held regions 1, 2 and 3. It was split into 1 and 2, and region 3 was forgotten. The ALTER said Query OK, SHOW WARNINGS was empty, and only the next insert for region 3 failed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1526 · REORGANIZE PARTITION left a value out and lost its rows
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-27
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stores (store_id INT NOT NULL, region_id INT NOT NULL)
PARTITION BY LIST (region_id) (
  PARTITION p_all VALUES IN (1, 2, 3)
);
INSERT INTO stores VALUES (10, 1), (20, 2), (30, 3);
SELECT COUNT(*) AS before_reorganize FROM stores;
ALTER TABLE stores REORGANIZE PARTITION p_all INTO (
  PARTITION p_east VALUES IN (1),
  PARTITION p_west VALUES IN (2)
);
SHOW WARNINGS;

-- [2] Reproduce · run as lab_a · expect ERROR 1526
INSERT INTO stores VALUES (31, 3);

-- [3] Check the cause · run as lab_a
SELECT partition_name, partition_description FROM information_schema.partitions
 WHERE table_schema = 'lab_a' AND table_name = 'stores';
SELECT * FROM stores ORDER BY store_id;

-- [4] Fix · run as lab_a
ALTER TABLE stores ADD PARTITION (PARTITION p_south VALUES IN (3));
INSERT INTO stores VALUES (30, 3);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO stores VALUES (31, 3);
SELECT * FROM stores ORDER BY store_id;
```

Actual error output:

```
ERROR 1526 (HY000): Table has no partition for value 3
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----------+-----------+
| store_id | region_id |
+----------+-----------+
|       10 |         1 |
|       20 |         2 |
|       30 |         3 |
|       31 |         3 |
+----------+-----------+
4 rows in set (0.00 sec)
```

## 11. 'kr' does not match 'KR' in a binary collation
<a id="11-lowercase-code-binary-collation"></a>

The partition for 'KR' exists, but the column uses utf8mb4_bin, where upper and lower case differ.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1526 · 'kr' does not match 'KR' in a binary collation
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-27
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (member_id INT NOT NULL, country VARCHAR(2) COLLATE utf8mb4_bin NOT NULL)
PARTITION BY LIST COLUMNS (country) (
  PARTITION p_kr VALUES IN ('KR'),
  PARTITION p_jp VALUES IN ('JP')
);

-- [2] Reproduce · run as lab_a · expect ERROR 1526
INSERT INTO members VALUES (1, 'kr');

-- [3] Check the cause · run as lab_a
SELECT column_name, collation_name FROM information_schema.columns
 WHERE table_schema = 'lab_a' AND table_name = 'members' AND column_name = 'country';
SELECT 'kr' = 'KR' COLLATE utf8mb4_bin AS same_in_bin, 'kr' = 'KR' COLLATE utf8mb4_0900_ai_ci AS same_in_ci;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO members VALUES (1, UPPER('kr'));
SELECT * FROM members PARTITION (p_kr);
```

Actual error output:

```
ERROR 1526 (HY000): Table has no partition for value from column_list
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+-----------+---------+
| member_id | country |
+-----------+---------+
|         1 | KR      |
+-----------+---------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1526](https://errorfixlab.96ssg.com/en/mysql-1526/). Outputs are copied from the verification run, not written by hand.
