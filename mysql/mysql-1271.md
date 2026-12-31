# MySQL ERROR 1271 (HY000): Illegal mix of collations for operation 'UNION'

Strings combined by UNION, a long IN list or CASE have different collations, and MySQL cannot choose one.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-31

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1271/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1271/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1271/)

## Causes

1. [UNION with a table that still uses an old collation](#1-union-migrated-table)
2. [UNION ALL across databases with different default collations](#2-union-all-cross-database)
3. [The table was altered, but its columns kept the old collation](#3-only-the-table-default-was-changed)
4. [Only one of many selected columns differs](#4-one-column-out-of-several)
5. [CAST(... AS CHAR) in one branch](#5-cast-number-to-char)
6. [User variables in an IN list](#6-user-variables-in-an-in-list)
7. [IN list with columns of three or more collations plus a literal](#7-in-list-many-collations)
8. [COLLATE was added to ORDER BY instead of a branch](#8-collate-only-in-order-by)
9. [CREATE VIEW over a UNION](#9-create-view-over-a-union)
10. [INSERT ... SELECT with a UNION](#10-insert-select-with-a-union)
11. [EXCEPT or INTERSECT, although the message says UNION](#11-except-says-union)
12. [A JSON_TABLE column in one branch](#12-json-table-column)
13. [CONVERT(... USING utf8mb4) on a latin1 column](#13-latin1-column-converted)
14. [An ENUM column in one branch](#14-enum-column-in-a-union)
15. [A GROUP_CONCAT summary row](#15-group-concat-total-row)
16. [One search word compared with columns of two tables, 'kim' IN (a, b, ...)](#16-search-word-in-two-columns)
17. [CASE with several WHEN columns: operation 'case'](#17-case-with-several-when-columns)
18. [A procedure parameter as the first row of a UNION](#18-procedure-variable-in-a-union)

## 1. UNION with a table that still uses an old collation
<a id="1-union-migrated-table"></a>

customers uses the MySQL 8 default, utf8mb4_0900_ai_ci. old_customers has utf8mb4_general_ci, which is typical of tables brought over from an older server. A plain UNION of the two name columns fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1271 · UNION with a table that still uses an old collation
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (name VARCHAR(20)) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
CREATE TABLE old_customers (name VARCHAR(20)) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
INSERT INTO customers VALUES ('Kim'), ('Lee');
INSERT INTO old_customers VALUES ('Park'), ('Kim');

-- [2] Reproduce · run as lab_a · expect ERROR 1271
SELECT name FROM customers
UNION
SELECT name FROM old_customers;

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, collation_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND column_name = 'name' ORDER BY table_name;

-- [4] Fix · run as lab_a
ALTER TABLE old_customers CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;

-- [5] After the fix · run as lab_a · expect no error
SELECT name FROM customers
UNION
SELECT name FROM old_customers;
```

Actual error output:

```
ERROR 1271 (HY000): Illegal mix of collations for operation 'UNION'
```

After the fix:

```
+------+
| name |
+------+
| Kim  |
| Lee  |
| Park |
+------+
3 rows in set (0.00 sec)
```

## 2. UNION ALL across databases with different default collations
<a id="2-union-all-cross-database"></a>

The erp database was created with utf8mb4_unicode_ci, so its tables inherit it. A new table in lab_a uses the server default utf8mb4_0900_ai_ci. UNION ALL fails too; it is not only plain UNION.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1271 · UNION ALL across databases with different default collations
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE erp CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE TABLE erp.items (item_code VARCHAR(10) PRIMARY KEY);
INSERT INTO erp.items VALUES ('I01'), ('I02');
GRANT SELECT ON erp.* TO lab_a;

-- [2] Setup · run as lab_a
CREATE TABLE new_items (item_code VARCHAR(10) PRIMARY KEY);
INSERT INTO new_items VALUES ('I03');

-- [3] Reproduce · run as lab_a · expect ERROR 1271
SELECT item_code FROM erp.items
UNION ALL
SELECT item_code FROM new_items;

-- [4] Check the cause · run as lab_a
SELECT table_schema, table_name, table_collation FROM information_schema.tables WHERE table_name IN ('items', 'new_items') ORDER BY table_schema;

-- [5] Fix: run the corrected statement · run as lab_a · expect no error
SELECT item_code FROM erp.items
UNION ALL
SELECT item_code COLLATE utf8mb4_unicode_ci FROM new_items;
```

Actual error output:

```
ERROR 1271 (HY000): Illegal mix of collations for operation 'UNION'
```

After the fix:

```
+-----------+
| item_code |
+-----------+
| I01       |
| I02       |
| I03       |
+-----------+
3 rows in set (0.00 sec)
```

## 3. The table was altered, but its columns kept the old collation
<a id="3-only-the-table-default-was-changed"></a>

ALTER TABLE old_customers COLLATE utf8mb4_0900_ai_ci had already been run. That changes only the default for columns added later. The existing name column stayed utf8mb4_general_ci, so the UNION still failed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1271 · The table was altered, but its columns kept the old collation
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (name VARCHAR(20)) COLLATE utf8mb4_0900_ai_ci;
CREATE TABLE old_customers (name VARCHAR(20)) COLLATE utf8mb4_general_ci;
INSERT INTO customers VALUES ('Kim'), ('Lee');
INSERT INTO old_customers VALUES ('Park'), ('Kim');
ALTER TABLE old_customers COLLATE utf8mb4_0900_ai_ci;

-- [2] Reproduce · run as lab_a · expect ERROR 1271
SELECT name FROM customers
UNION
SELECT name FROM old_customers;

-- [3] Check the cause · run as lab_a
SELECT t.table_name, t.table_collation, c.collation_name AS column_collation
  FROM information_schema.tables t JOIN information_schema.columns c USING (table_schema, table_name)
 WHERE t.table_schema = 'lab_a' ORDER BY t.table_name;

-- [4] Fix · run as lab_a
ALTER TABLE old_customers CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;

-- [5] After the fix · run as lab_a · expect no error
SELECT name FROM customers
UNION
SELECT name FROM old_customers;
```

Actual error output:

```
ERROR 1271 (HY000): Illegal mix of collations for operation 'UNION'
```

After the fix:

```
+------+
| name |
+------+
| Kim  |
| Lee  |
| Park |
+------+
3 rows in set (0.00 sec)
```

## 4. Only one of many selected columns differs
<a id="4-one-column-out-of-several"></a>

The UNION selects sale_id, region and memo. Only memo has its own collation in sales_2025, but the message does not say which column it is.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1271 · Only one of many selected columns differs
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE sales_2025 (sale_id INT, region VARCHAR(10), memo VARCHAR(50) COLLATE utf8mb4_unicode_ci);
CREATE TABLE sales_2026 (sale_id INT, region VARCHAR(10), memo VARCHAR(50));
INSERT INTO sales_2025 VALUES (1, 'Seoul', 'gift');
INSERT INTO sales_2026 VALUES (2, 'Busan', 'rush');

-- [2] Reproduce · run as lab_a · expect ERROR 1271
SELECT sale_id, region, memo FROM sales_2025
UNION ALL
SELECT sale_id, region, memo FROM sales_2026;

-- [3] Check the cause · run as lab_a
SELECT a.column_name, a.collation_name AS sales_2025, b.collation_name AS sales_2026
  FROM information_schema.columns a JOIN information_schema.columns b USING (table_schema, column_name)
 WHERE a.table_schema = 'lab_a' AND a.table_name = 'sales_2025' AND b.table_name = 'sales_2026'
   AND a.collation_name <> b.collation_name;

-- [4] Fix · run as lab_a
ALTER TABLE sales_2025 MODIFY memo VARCHAR(50) COLLATE utf8mb4_0900_ai_ci;

-- [5] After the fix · run as lab_a · expect no error
SELECT sale_id, region, memo FROM sales_2025
UNION ALL
SELECT sale_id, region, memo FROM sales_2026;
```

Actual error output:

```
ERROR 1271 (HY000): Illegal mix of collations for operation 'UNION'
```

After the fix:

```
+---------+--------+------+
| sale_id | region | memo |
+---------+--------+------+
|       1 | Seoul  | gift |
|       2 | Busan  | rush |
+---------+--------+------+
2 rows in set (0.00 sec)
```

## 5. CAST(... AS CHAR) in one branch
<a id="5-cast-number-to-char"></a>

There is no second string column here. item_no is an INT, and CAST(item_no AS CHAR) gives a string in the collation of the connection, utf8mb4_0900_ai_ci. The old column is utf8mb4_general_ci.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1271 · CAST(... AS CHAR) in one branch
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE old_items (item_code VARCHAR(20)) COLLATE utf8mb4_general_ci;
CREATE TABLE new_items (item_no INT);
INSERT INTO old_items VALUES ('K-10');
INSERT INTO new_items VALUES (501);

-- [2] Reproduce · run as lab_a · expect ERROR 1271
SELECT item_code FROM old_items
UNION
SELECT CAST(item_no AS CHAR) FROM new_items;

-- [3] Check the cause · run as lab_a
SELECT COLLATION(item_code), COERCIBILITY(item_code) FROM old_items;
SELECT COLLATION(CAST(item_no AS CHAR)) AS cast_collation, COERCIBILITY(CAST(item_no AS CHAR)) AS cast_coercibility FROM new_items;
SELECT @@collation_connection;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT item_code FROM old_items
UNION
SELECT CAST(item_no AS CHAR) COLLATE utf8mb4_general_ci FROM new_items;
```

Actual error output:

```
ERROR 1271 (HY000): Illegal mix of collations for operation 'UNION'
```

After the fix:

```
+-----------+
| item_code |
+-----------+
| K-10      |
| 501       |
+-----------+
2 rows in set (0.00 sec)
```

## 6. User variables in an IN list
<a id="6-user-variables-in-an-in-list"></a>

status IN (@a, @b, @c) involves only one table. But a user variable takes the collation of the connection when it is set, and it counts as much as a column does.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1271 · User variables in an IN list
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE old_orders (order_no VARCHAR(20), status VARCHAR(10)) COLLATE utf8mb4_general_ci;
INSERT INTO old_orders VALUES ('A-1', 'PAID'), ('A-2', 'NEW'), ('A-3', 'SENT');

-- [2] Reproduce · run as lab_a · expect ERROR 1271
SET @a = 'PAID', @b = 'NEW', @c = 'HOLD';
SELECT order_no FROM old_orders WHERE status IN (@a, @b, @c);

-- [3] Check the cause · run as lab_a
SET @a = 'PAID';
SELECT COLLATION(@a), COERCIBILITY(@a), COLLATION(status), COERCIBILITY(status) FROM old_orders LIMIT 1;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET NAMES utf8mb4 COLLATE utf8mb4_general_ci;
SET @a = 'PAID', @b = 'NEW', @c = 'HOLD';
SELECT order_no FROM old_orders WHERE status IN (@a, @b, @c);
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1271 (HY000): Illegal mix of collations for operation ' IN '
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+----------+
| order_no |
+----------+
| A-1      |
| A-2      |
+----------+
2 rows in set (0.00 sec)
```

## 7. IN list with columns of three or more collations plus a literal
<a id="7-in-list-many-collations"></a>

a.login IN (b.login, c.login, 'admin') compares values from three collations and a literal. With this many items MySQL reports 1271 for operation ' IN '. With exactly three column collations it reports ERROR 1270 instead.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1271 · IN list with columns of three or more collations plus a literal
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE a_users (login VARCHAR(20)) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
CREATE TABLE b_users (login VARCHAR(20)) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
CREATE TABLE c_users (login VARCHAR(20)) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
INSERT INTO a_users VALUES ('kim'), ('lee');
INSERT INTO b_users VALUES ('kim');
INSERT INTO c_users VALUES ('park');

-- [2] Reproduce · run as lab_a · expect ERROR 1271
SELECT a.login FROM a_users a, b_users b, c_users c
 WHERE a.login IN (b.login, c.login, 'admin');

-- [3] Check the cause · run as lab_a
SELECT table_name, collation_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND column_name = 'login' ORDER BY table_name;

-- [4] Fix · run as lab_a
ALTER TABLE b_users CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
ALTER TABLE c_users CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;

-- [5] After the fix · run as lab_a · expect no error
SELECT a.login FROM a_users a, b_users b, c_users c
 WHERE a.login IN (b.login, c.login, 'admin');
```

Actual error output:

```
ERROR 1271 (HY000): Illegal mix of collations for operation ' IN '
```

After the fix:

```
+-------+
| login |
+-------+
| kim   |
+-------+
1 row in set (0.01 sec)
```

## 8. COLLATE was added to ORDER BY instead of a branch
<a id="8-collate-only-in-order-by"></a>

ORDER BY name COLLATE utf8mb4_general_ci sorts the finished result. The error comes earlier, when MySQL decides the type of the combined name column.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1271 · COLLATE was added to ORDER BY instead of a branch
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (name VARCHAR(20)) COLLATE utf8mb4_0900_ai_ci;
CREATE TABLE old_customers (name VARCHAR(20)) COLLATE utf8mb4_general_ci;
INSERT INTO customers VALUES ('Kim'), ('Lee');
INSERT INTO old_customers VALUES ('Park'), ('Kim');

-- [2] Reproduce · run as lab_a · expect ERROR 1271
SELECT name FROM customers
UNION
SELECT name FROM old_customers
ORDER BY name COLLATE utf8mb4_general_ci;

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, collation_name FROM information_schema.columns
 WHERE table_schema = 'lab_a' AND table_name IN ('customers', 'old_customers') AND collation_name IS NOT NULL
 ORDER BY table_name, ordinal_position;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT name COLLATE utf8mb4_general_ci AS name FROM customers
UNION
SELECT name FROM old_customers
ORDER BY name;
```

Actual error output:

```
ERROR 1271 (HY000): Illegal mix of collations for operation 'UNION'
```

After the fix:

```
+------+
| name |
+------+
| Kim  |
| Lee  |
| Park |
+------+
3 rows in set (0.00 sec)
```

## 9. CREATE VIEW over a UNION
<a id="9-create-view-over-a-union"></a>

The view was not created at all. The statement fails on the UNION inside it, so nothing is left behind to query.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1271 · CREATE VIEW over a UNION
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (name VARCHAR(20)) COLLATE utf8mb4_0900_ai_ci;
CREATE TABLE old_customers (name VARCHAR(20)) COLLATE utf8mb4_general_ci;
INSERT INTO customers VALUES ('Kim'), ('Lee');
INSERT INTO old_customers VALUES ('Park'), ('Kim');

-- [2] Reproduce · run as lab_a · expect ERROR 1271
CREATE VIEW all_customers AS
SELECT name FROM customers
UNION ALL
SELECT name FROM old_customers;

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, collation_name FROM information_schema.columns
 WHERE table_schema = 'lab_a' AND table_name IN ('customers', 'old_customers') AND collation_name IS NOT NULL
 ORDER BY table_name, ordinal_position;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE VIEW all_customers AS
SELECT name FROM customers
UNION ALL
SELECT name COLLATE utf8mb4_0900_ai_ci FROM old_customers;
SELECT name FROM all_customers ORDER BY name;
SELECT column_name, collation_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'all_customers';
```

Actual error output:

```
ERROR 1271 (HY000): Illegal mix of collations for operation 'UNION'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+------+
| name |
+------+
| Kim  |
| Kim  |
| Lee  |
| Park |
+------+
4 rows in set (0.00 sec)

+-------------+--------------------+
| COLUMN_NAME | COLLATION_NAME     |
+-------------+--------------------+
| name        | utf8mb4_0900_ai_ci |
+-------------+--------------------+
1 row in set (0.00 sec)
```

## 10. INSERT ... SELECT with a UNION
<a id="10-insert-select-with-a-union"></a>

The collation of the target table does not matter here. mailing.name is utf8mb4_unicode_ci, a third collation, and the INSERT works once the two SELECTs agree with each other.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1271 · INSERT ... SELECT with a UNION
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (name VARCHAR(20)) COLLATE utf8mb4_0900_ai_ci;
CREATE TABLE old_customers (name VARCHAR(20)) COLLATE utf8mb4_general_ci;
INSERT INTO customers VALUES ('Kim'), ('Lee');
INSERT INTO old_customers VALUES ('Park'), ('Kim');
CREATE TABLE mailing (name VARCHAR(20)) COLLATE utf8mb4_unicode_ci;

-- [2] Reproduce · run as lab_a · expect ERROR 1271
INSERT INTO mailing (name)
SELECT name FROM customers
UNION
SELECT name FROM old_customers;

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, collation_name FROM information_schema.columns
 WHERE table_schema = 'lab_a' AND table_name IN ('customers', 'old_customers', 'mailing') AND collation_name IS NOT NULL
 ORDER BY table_name, ordinal_position;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO mailing (name)
SELECT name FROM customers
UNION
SELECT name COLLATE utf8mb4_0900_ai_ci FROM old_customers;
SELECT name FROM mailing ORDER BY name;
```

Actual error output:

```
ERROR 1271 (HY000): Illegal mix of collations for operation 'UNION'
```

After the fix:

```
Query OK, 3 rows affected (0.01 sec)
Records: 3  Duplicates: 0  Warnings: 0

+------+
| name |
+------+
| Kim  |
| Lee  |
| Park |
+------+
3 rows in set (0.00 sec)
```

## 11. EXCEPT or INTERSECT, although the message says UNION
<a id="11-except-says-union"></a>

The query has no UNION. It uses EXCEPT to list old customers missing from the new table, and MySQL 8.4 still reports operation 'UNION'. INTERSECT gave the same text in a separate run.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1271 · EXCEPT or INTERSECT, although the message says UNION
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (name VARCHAR(20)) COLLATE utf8mb4_0900_ai_ci;
CREATE TABLE old_customers (name VARCHAR(20)) COLLATE utf8mb4_general_ci;
INSERT INTO customers VALUES ('Kim'), ('Lee');
INSERT INTO old_customers VALUES ('Park'), ('Kim');

-- [2] Reproduce · run as lab_a · expect ERROR 1271
SELECT name FROM old_customers
EXCEPT
SELECT name FROM customers;

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, collation_name FROM information_schema.columns
 WHERE table_schema = 'lab_a' AND table_name IN ('customers', 'old_customers') AND collation_name IS NOT NULL
 ORDER BY table_name, ordinal_position;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT name COLLATE utf8mb4_0900_ai_ci AS name FROM old_customers
EXCEPT
SELECT name FROM customers;
```

Actual error output:

```
ERROR 1271 (HY000): Illegal mix of collations for operation 'UNION'
```

After the fix:

```
+------+
| name |
+------+
| Park |
+------+
1 row in set (0.00 sec)
```

## 12. A JSON_TABLE column in one branch
<a id="12-json-table-column"></a>

order_no VARCHAR(20) PATH '$.no' does not mention a collation, so JSON_TABLE gave it utf8mb4_0900_ai_ci. The stored column is utf8mb4_general_ci.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1271 · A JSON_TABLE column in one branch
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE old_orders (order_no VARCHAR(20), status VARCHAR(10)) COLLATE utf8mb4_general_ci;
INSERT INTO old_orders VALUES ('A-1', 'PAID'), ('A-2', 'NEW'), ('A-3', 'SENT');

-- [2] Reproduce · run as lab_a · expect ERROR 1271
SELECT order_no FROM old_orders
UNION
SELECT order_no FROM JSON_TABLE('[{"no":"B-7"}]', '$[*]' COLUMNS (order_no VARCHAR(20) PATH '$.no')) j;

-- [3] Check the cause · run as lab_a
SELECT COLLATION(order_no) FROM old_orders LIMIT 1;
SELECT COLLATION(order_no) FROM JSON_TABLE('[{"no":"B-7"}]', '$[*]' COLUMNS (order_no VARCHAR(20) PATH '$.no')) j;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT order_no FROM old_orders
UNION
SELECT order_no FROM JSON_TABLE('[{"no":"B-7"}]', '$[*]' COLUMNS (order_no VARCHAR(20) COLLATE utf8mb4_general_ci PATH '$.no')) j;
```

Actual error output:

```
ERROR 1271 (HY000): Illegal mix of collations for operation 'UNION'
```

After the fix:

```
+----------+
| order_no |
+----------+
| A-1      |
| A-2      |
| A-3      |
| B-7      |
+----------+
4 rows in set (0.00 sec)
```

## 13. CONVERT(... USING utf8mb4) on a latin1 column
<a id="13-latin1-column-converted"></a>

The CONVERT was meant to help, and it caused the error. Its result has the default collation of utf8mb4, utf8mb4_0900_ai_ci, while users.login is utf8mb4_unicode_ci.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1271 · CONVERT(... USING utf8mb4) on a latin1 column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE legacy_users (login VARCHAR(20)) CHARACTER SET latin1;
CREATE TABLE users (login VARCHAR(20)) COLLATE utf8mb4_unicode_ci;
INSERT INTO legacy_users VALUES ('kim');
INSERT INTO users VALUES ('lee');

-- [2] Reproduce · run as lab_a · expect ERROR 1271
SELECT login FROM users
UNION
SELECT CONVERT(login USING utf8mb4) FROM legacy_users;

-- [3] Check the cause · run as lab_a
SELECT COLLATION(login) AS users_login FROM users;
SELECT COLLATION(login) AS legacy_login, COLLATION(CONVERT(login USING utf8mb4)) AS converted FROM legacy_users;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT login FROM users
UNION
SELECT login FROM legacy_users;
```

Actual error output:

```
ERROR 1271 (HY000): Illegal mix of collations for operation 'UNION'
```

After the fix:

```
+-------+
| login |
+-------+
| lee   |
| kim   |
+-------+
2 rows in set (0.00 sec)
```

## 14. An ENUM column in one branch
<a id="14-enum-column-in-a-union"></a>

ENUM looks like a list of codes, but it is a string type with a collation. old_orders.status was created as utf8mb4_general_ci, and it clashes with the VARCHAR status.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1271 · An ENUM column in one branch
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE old_orders (status ENUM('NEW','PAID')) COLLATE utf8mb4_general_ci;
CREATE TABLE orders (status VARCHAR(10));
INSERT INTO old_orders VALUES ('NEW');
INSERT INTO orders VALUES ('SENT');

-- [2] Reproduce · run as lab_a · expect ERROR 1271
SELECT status FROM orders
UNION
SELECT status FROM old_orders;

-- [3] Check the cause · run as lab_a
SELECT table_name, column_type, collation_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND column_name = 'status' ORDER BY table_name;

-- [4] Fix · run as lab_a
ALTER TABLE old_orders MODIFY status ENUM('NEW','PAID') COLLATE utf8mb4_0900_ai_ci;

-- [5] After the fix · run as lab_a · expect no error
SELECT status FROM orders
UNION
SELECT status FROM old_orders;
```

Actual error output:

```
ERROR 1271 (HY000): Illegal mix of collations for operation 'UNION'
```

After the fix:

```
+--------+
| status |
+--------+
| SENT   |
| NEW    |
+--------+
2 rows in set (0.00 sec)
```

## 15. A GROUP_CONCAT summary row
<a id="15-group-concat-total-row"></a>

The last row was meant to list all old names in one cell. GROUP_CONCAT keeps the collation of the column it reads, so the summary is utf8mb4_general_ci too.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1271 · A GROUP_CONCAT summary row
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (name VARCHAR(20)) COLLATE utf8mb4_0900_ai_ci;
CREATE TABLE old_customers (name VARCHAR(20)) COLLATE utf8mb4_general_ci;
INSERT INTO customers VALUES ('Kim'), ('Lee');
INSERT INTO old_customers VALUES ('Park'), ('Kim');

-- [2] Reproduce · run as lab_a · expect ERROR 1271
SELECT name FROM customers
UNION ALL
SELECT GROUP_CONCAT(name ORDER BY name) FROM old_customers;

-- [3] Check the cause · run as lab_a
SELECT COLLATION(name) AS plain FROM customers LIMIT 1;
SELECT COLLATION(GROUP_CONCAT(name)) AS list_collation, COERCIBILITY(GROUP_CONCAT(name)) AS list_coercibility FROM old_customers;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT name FROM customers
UNION ALL
SELECT GROUP_CONCAT(name ORDER BY name) COLLATE utf8mb4_0900_ai_ci FROM old_customers;
```

Actual error output:

```
ERROR 1271 (HY000): Illegal mix of collations for operation 'UNION'
```

After the fix:

```
+----------+
| name     |
+----------+
| Kim      |
| Lee      |
| Kim,Park |
+----------+
3 rows in set (0.00 sec)
```

## 16. One search word compared with columns of two tables, 'kim' IN (a, b, ...)
<a id="16-search-word-in-two-columns"></a>

'kim' IN (m.login, p.nickname, 'guest') is a short way to search two columns at once. All values in the list must share one collation, and these two columns do not.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1271 · One search word compared with columns of two tables, 'kim' IN (a, b, ...)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT, login VARCHAR(20)) COLLATE utf8mb4_0900_ai_ci;
CREATE TABLE profiles (id INT, nickname VARCHAR(20)) COLLATE utf8mb4_general_ci;
INSERT INTO members VALUES (1, 'kim'), (2, 'lee');
INSERT INTO profiles VALUES (1, 'tiger'), (2, 'kim');

-- [2] Reproduce · run as lab_a · expect ERROR 1271
SELECT m.id FROM members m JOIN profiles p ON p.id = m.id
 WHERE 'kim' IN (m.login, p.nickname, 'guest');

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, collation_name FROM information_schema.columns
 WHERE table_schema = 'lab_a' AND table_name IN ('members', 'profiles') AND collation_name IS NOT NULL
 ORDER BY table_name, ordinal_position;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT m.id FROM members m JOIN profiles p ON p.id = m.id
 WHERE m.login = 'kim' OR p.nickname = 'kim' ORDER BY m.id;
```

Actual error output:

```
ERROR 1271 (HY000): Illegal mix of collations for operation ' IN '
```

After the fix:

```
+------+
| id   |
+------+
|    1 |
|    2 |
+------+
2 rows in set (0.00 sec)
```

## 17. CASE with several WHEN columns: operation 'case'
<a id="17-case-with-several-when-columns"></a>

CASE p.method WHEN c.card ... WHEN c.bank ... WHEN c.point compares four columns together. The three code columns share a collation and method does not.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1271 · CASE with several WHEN columns: operation 'case'
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE payments (id INT, method VARCHAR(10)) COLLATE utf8mb4_0900_ai_ci;
CREATE TABLE codes (card VARCHAR(10), bank VARCHAR(10), point VARCHAR(10)) COLLATE utf8mb4_general_ci;
INSERT INTO payments VALUES (1, 'C'), (2, 'B');
INSERT INTO codes VALUES ('C', 'B', 'P');

-- [2] Reproduce · run as lab_a · expect ERROR 1271
SELECT p.id, CASE p.method WHEN c.card THEN 'Card' WHEN c.bank THEN 'Bank' WHEN c.point THEN 'Point' END AS method
  FROM payments p CROSS JOIN codes c;

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, collation_name FROM information_schema.columns
 WHERE table_schema = 'lab_a' AND table_name IN ('payments', 'codes') AND collation_name IS NOT NULL
 ORDER BY table_name, ordinal_position;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT p.id, CASE p.method COLLATE utf8mb4_general_ci WHEN c.card THEN 'Card' WHEN c.bank THEN 'Bank' WHEN c.point THEN 'Point' END AS method
  FROM payments p CROSS JOIN codes c ORDER BY p.id;
```

Actual error output:

```
ERROR 1271 (HY000): Illegal mix of collations for operation 'case'
```

After the fix:

```
+------+--------+
| id   | method |
+------+--------+
|    1 | Card   |
|    2 | Bank   |
+------+--------+
2 rows in set (0.00 sec)
```

## 18. A procedure parameter as the first row of a UNION
<a id="18-procedure-variable-in-a-union"></a>

menu_list puts its parameter, 'All', on top of the menu labels. p_first has no collation written, so it took the default of the database, utf8mb4_unicode_ci, while the table is utf8mb4_0900_ai_ci.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1271 · A procedure parameter as the first row of a UNION
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
ALTER DATABASE lab_a COLLATE utf8mb4_unicode_ci;

-- [2] Setup · run as lab_a
CREATE TABLE menus (label VARCHAR(20)) COLLATE utf8mb4_0900_ai_ci;
INSERT INTO menus VALUES ('Orders'), ('Stock');
DELIMITER //
CREATE PROCEDURE menu_list(IN p_first VARCHAR(20))
BEGIN
  SELECT p_first AS label UNION ALL SELECT label FROM menus;
END//
DELIMITER ;

-- [3] Reproduce · run as lab_a · expect ERROR 1271
CALL menu_list('All');

-- [4] Check the cause · run as lab_a
SELECT parameter_name, collation_name FROM information_schema.parameters WHERE specific_schema = 'lab_a' AND specific_name = 'menu_list';
SELECT table_name, column_name, collation_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'menus';
SELECT @@collation_database;

-- [5] Fix · run as lab_a
DROP PROCEDURE menu_list;
DELIMITER //
CREATE PROCEDURE menu_list(IN p_first VARCHAR(20) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci)
BEGIN
  SELECT p_first AS label UNION ALL SELECT label FROM menus;
END//
DELIMITER ;

-- [6] After the fix · run as lab_a · expect no error
CALL menu_list('All');
```

Actual error output:

```
ERROR 1271 (HY000): Illegal mix of collations for operation 'UNION'
```

After the fix:

```
+--------+
| label  |
+--------+
| All    |
| Orders |
| Stock  |
+--------+
3 rows in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

---
Source: [ErrorFixLab — 1271](https://errorfixlab.96ssg.com/en/mysql-1271/). Outputs are copied from the verification run, not written by hand.
