# MySQL ERROR 1411 (HY000): Incorrect datetime value for function str_to_date

STR_TO_DATE could not read the text with the given format, and strict mode turned that into an error on INSERT.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1411/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1411/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1411/)

## Causes

1. [The format string does not match the data](#1-format-mismatch)
2. [A staging table has rows in another format](#2-mixed-formats-in-staging)
3. [Empty strings for dates that are not known yet](#3-empty-string)

## 1. The format string does not match the data
<a id="1-format-mismatch"></a>

The data was 01/12/2026 (day/month/year), but the format was '%Y-%m-%d'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1411 · The format string does not match the data
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, order_date DATE);

-- [2] Reproduce · run as lab_a · expect ERROR 1411
INSERT INTO orders VALUES (1, STR_TO_DATE('01/12/2026', '%Y-%m-%d'));

-- [3] Check the cause · run as lab_a
SELECT STR_TO_DATE('01/12/2026', '%Y-%m-%d') AS wrong_format,
       STR_TO_DATE('01/12/2026', '%d/%m/%Y') AS right_format;

-- [4] Fix · run as lab_a
INSERT INTO orders VALUES (1, STR_TO_DATE('01/12/2026', '%d/%m/%Y'));

-- [5] After the fix · run as lab_a · expect no error
SELECT id, order_date FROM orders;
```

Actual error output:

```
ERROR 1411 (HY000): Incorrect datetime value: '01/12/2026' for function str_to_date
```

After the fix:

```
+----+------------+
| id | order_date |
+----+------------+
|  1 | 2026-12-01 |
+----+------------+
1 row in set (0.00 sec)
```

## 2. A staging table has rows in another format
<a id="2-mixed-formats-in-staging"></a>

INSERT ... SELECT from the staging table failed on one row, 2026/12/02, while the others were YYYY-MM-DD. None of the three rows were inserted.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1411 · A staging table has rows in another format
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, order_date DATE);
CREATE TABLE stage_orders (id INT PRIMARY KEY, date_txt VARCHAR(20));
INSERT INTO stage_orders VALUES (1, '2026-12-01'), (2, '2026/12/02'), (3, '2026-12-03');

-- [2] Reproduce · run as lab_a · expect ERROR 1411
INSERT INTO orders SELECT id, STR_TO_DATE(date_txt, '%Y-%m-%d') FROM stage_orders;

-- [3] Check the cause · run as lab_a
SELECT id, date_txt FROM stage_orders WHERE date_txt NOT REGEXP '^[0-9]{4}-[0-9]{2}-[0-9]{2}$';

-- [4] Fix · run as lab_a
UPDATE stage_orders SET date_txt = REPLACE(date_txt, '/', '-') WHERE date_txt LIKE '%/%';

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO orders SELECT id, STR_TO_DATE(date_txt, '%Y-%m-%d') FROM stage_orders;
SELECT id, order_date FROM orders ORDER BY id;
```

Actual error output:

```
ERROR 1411 (HY000): Incorrect datetime value: '2026/12/02' for function str_to_date
```

After the fix:

```
Query OK, 3 rows affected (0.00 sec)
Records: 3  Duplicates: 0  Warnings: 0

+----+------------+
| id | order_date |
+----+------------+
|  1 | 2026-12-01 |
|  2 | 2026-12-02 |
|  3 | 2026-12-03 |
+----+------------+
3 rows in set (0.00 sec)
```

## 3. Empty strings for dates that are not known yet
<a id="3-empty-string"></a>

The ship date for id 2 was '' (empty string, not NULL). STR_TO_DATE('', ...) raised 1411.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1411 · Empty strings for dates that are not known yet
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE shipments (id INT PRIMARY KEY, shipped_on DATE NULL);
CREATE TABLE stage_shipments (id INT PRIMARY KEY, ship_txt VARCHAR(20));
INSERT INTO stage_shipments VALUES (1, '2026-12-01'), (2, '');

-- [2] Reproduce · run as lab_a · expect ERROR 1411
INSERT INTO shipments SELECT id, STR_TO_DATE(ship_txt, '%Y-%m-%d') FROM stage_shipments;

-- [3] Check the cause · run as lab_a
SELECT id, ship_txt, LENGTH(ship_txt) AS len FROM stage_shipments ORDER BY id;

-- [4] Check · run as lab_a
SELECT id, STR_TO_DATE(NULLIF(ship_txt, ''), '%Y-%m-%d') AS shipped_on FROM stage_shipments ORDER BY id;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO shipments SELECT id, STR_TO_DATE(NULLIF(ship_txt, ''), '%Y-%m-%d') FROM stage_shipments;
SELECT id, shipped_on FROM shipments ORDER BY id;
```

Actual error output:

```
ERROR 1411 (HY000): Incorrect datetime value: '' for function str_to_date
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+------------+
| id | shipped_on |
+----+------------+
|  1 | 2026-12-01 |
|  2 | NULL       |
+----+------------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1411](https://errorfixlab.96ssg.com/en/mysql-1411/). Outputs are copied from the verification run, not written by hand.
