# MySQL ERROR 1290 (HY000): The MySQL server is running with the --secure-file-priv option

A server option forbids this statement: files outside the secure_file_priv folder, or writes while read_only is on.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1290/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1290/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1290/)

## Causes

1. [SELECT ... INTO OUTFILE to a path outside secure_file_priv](#1-outfile-outside-secure-dir)
2. [LOAD DATA INFILE from a path outside secure_file_priv](#2-load-data-outside-secure-dir)
3. [INSERT on a server where read_only is ON](#3-read-only-server)

## 1. SELECT ... INTO OUTFILE to a path outside secure_file_priv
<a id="1-outfile-outside-secure-dir"></a>

Exporting with INTO OUTFILE '/tmp/orders.csv' failed with ERROR 1290. SELECT @@secure_file_priv returned /var/lib/mysql-files/, the only folder the server may write to.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1290 · SELECT ... INTO OUTFILE to a path outside secure_file_priv
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
\! rm -f /var/lib/mysql-files/orders.csv
CREATE DATABASE shop;
CREATE TABLE shop.orders (order_id INT PRIMARY KEY, status VARCHAR(10));
INSERT INTO shop.orders VALUES (1, 'NEW'), (2, 'PAID');

-- [2] Reproduce · run as root · expect ERROR 1290
SELECT order_id, status FROM shop.orders
INTO OUTFILE '/tmp/orders.csv' FIELDS TERMINATED BY ',';

-- [3] Check · run as root
SELECT @@secure_file_priv;

-- [4] After the fix · run as root · expect no error
SELECT order_id, status FROM shop.orders
INTO OUTFILE '/var/lib/mysql-files/orders.csv' FIELDS TERMINATED BY ',';
\! rm -f /var/lib/mysql-files/orders.csv
```

Actual error output:

```
ERROR 1290 (HY000): The MySQL server is running with the --secure-file-priv option so it cannot execute this statement
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
```

## 2. LOAD DATA INFILE from a path outside secure_file_priv
<a id="2-load-data-outside-secure-dir"></a>

LOAD DATA INFILE '/tmp/orders.csv' failed with the same message. Loading the file from /var/lib/mysql-files/orders.csv read 2 records into orders_copy (Skipped: 0, Warnings: 0).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1290 · LOAD DATA INFILE from a path outside secure_file_priv
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
\! rm -f /var/lib/mysql-files/orders.csv
CREATE DATABASE shop;
CREATE TABLE shop.orders (order_id INT PRIMARY KEY, status VARCHAR(10));
CREATE TABLE shop.orders_copy LIKE shop.orders;
INSERT INTO shop.orders VALUES (1, 'NEW'), (2, 'PAID');
SELECT order_id, status FROM shop.orders INTO OUTFILE '/var/lib/mysql-files/orders.csv' FIELDS TERMINATED BY ',';

-- [2] Reproduce · run as root · expect ERROR 1290
LOAD DATA INFILE '/tmp/orders.csv' INTO TABLE shop.orders_copy FIELDS TERMINATED BY ',';

-- [3] Check · run as root
SELECT @@secure_file_priv;

-- [4] After the fix · run as root · expect no error
LOAD DATA INFILE '/var/lib/mysql-files/orders.csv' INTO TABLE shop.orders_copy FIELDS TERMINATED BY ',';
SELECT order_id, status FROM shop.orders_copy;
\! rm -f /var/lib/mysql-files/orders.csv
```

Actual error output:

```
ERROR 1290 (HY000): The MySQL server is running with the --secure-file-priv option so it cannot execute this statement
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Deleted: 0  Skipped: 0  Warnings: 0

+----------+--------+
| order_id | status |
+----------+--------+
|        1 | NEW    |
|        2 | PAID   |
+----------+--------+
2 rows in set (0.00 sec)
```

## 3. INSERT on a server where read_only is ON
<a id="3-read-only-server"></a>

With SET GLOBAL read_only = ON, an INSERT by the normal user lab_a failed with ERROR 1290, this time naming the --read-only option. SELECT @@read_only, @@super_read_only returned 1 and 0.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1290 · INSERT on a server where read_only is ON
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (order_id INT PRIMARY KEY, status VARCHAR(10));

-- [2] Setup · run as root
SET GLOBAL read_only = ON;

-- [3] Reproduce · run as lab_a · expect ERROR 1290
INSERT INTO orders VALUES (1, 'NEW');

-- [4] Check · run as root
SELECT @@read_only, @@super_read_only;

-- [5] Fix · run as root
SET GLOBAL read_only = OFF;

-- [6] After the fix · run as lab_a · expect no error
INSERT INTO orders VALUES (1, 'NEW');
SELECT order_id, status FROM orders;
```

Actual error output:

```
ERROR 1290 (HY000): The MySQL server is running with the --read-only option so it cannot execute this statement
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----------+--------+
| order_id | status |
+----------+--------+
|        1 | NEW    |
+----------+--------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1290](https://errorfixlab.96ssg.com/en/mysql-1290/). Outputs are copied from the verification run, not written by hand.
