# MySQL ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column

sql_safe_updates is on, and the UPDATE or DELETE has no WHERE condition that can use a key (index).

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1175/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1175/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1175/)

## Causes

1. [UPDATE with WHERE on a column that has no index](#1-update-non-key-where)
2. [DELETE FROM table with no WHERE](#2-delete-all-rows)
3. [WHERE DATE(created_at) = ... on an indexed column](#3-function-on-indexed-column)
4. [An indexed string column is compared to an unquoted number](#4-string-column-compared-to-number)

## 1. UPDATE with WHERE on a column that has no index
<a id="1-update-non-key-where"></a>

name has no index, so WHERE name = 'kim' cannot use a key. It matches only one row, but safe update mode does not look at that.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1175 · UPDATE with WHERE on a column that has no index
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, name VARCHAR(20), status VARCHAR(10));
INSERT INTO users VALUES (1, 'kim', 'active'), (2, 'lee', 'active');

-- [2] Reproduce · run as lab_a · expect ERROR 1175
SET SESSION sql_safe_updates = 1;
UPDATE users SET status = 'locked' WHERE name = 'kim';

-- [3] Check · run as lab_a
SELECT id, name, status FROM users WHERE name = 'kim';

-- [4] After the fix · run as lab_a · expect no error
SET SESSION sql_safe_updates = 1;
UPDATE users SET status = 'locked' WHERE id = 1;
SELECT * FROM users;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column.
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+------+--------+
| id | name | status |
+----+------+--------+
|  1 | kim  | locked |
|  2 | lee  | active |
+----+------+--------+
2 rows in set (0.00 sec)
```

## 2. DELETE FROM table with no WHERE
<a id="2-delete-all-rows"></a>

Clearing a work table with DELETE FROM temp_import; has no WHERE at all, which is exactly what safe update mode blocks.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1175 · DELETE FROM table with no WHERE
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE temp_import (id INT PRIMARY KEY, line VARCHAR(100));
INSERT INTO temp_import VALUES (1, 'a'), (2, 'b'), (3, 'c');

-- [2] Reproduce · run as lab_a · expect ERROR 1175
SET SESSION sql_safe_updates = 1;
DELETE FROM temp_import;

-- [3] Check · run as lab_a
SELECT @@SESSION.sql_safe_updates AS session_value, @@GLOBAL.sql_safe_updates AS global_value;

-- [4] After the fix · run as lab_a · expect no error
SET SESSION sql_safe_updates = 1;
SET SESSION sql_safe_updates = 0;
DELETE FROM temp_import;
SET SESSION sql_safe_updates = 1;
SELECT COUNT(*) FROM temp_import;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column.
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 3 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+----------+
| COUNT(*) |
+----------+
|        0 |
+----------+
1 row in set (0.00 sec)
```

## 3. WHERE DATE(created_at) = ... on an indexed column
<a id="3-function-on-indexed-column"></a>

created_at has an index (idx_created), but wrapping it in DATE() means the index cannot be used, so it counts as a WHERE without a key.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1175 · WHERE DATE(created_at) = ... on an indexed column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, created_at DATETIME, status VARCHAR(10), KEY idx_created (created_at));
INSERT INTO orders VALUES (1, '2026-11-01 09:00:00', 'new'), (2, '2026-11-02 10:00:00', 'new');

-- [2] Reproduce · run as lab_a · expect ERROR 1175
SET SESSION sql_safe_updates = 1;
UPDATE orders SET status = 'closed' WHERE DATE(created_at) = '2026-11-01';

-- [3] Check · run as lab_a
SHOW INDEX FROM orders;

-- [4] After the fix · run as lab_a · expect no error
SET SESSION sql_safe_updates = 1;
UPDATE orders SET status = 'closed'
WHERE created_at >= '2026-11-01' AND created_at < '2026-11-02';
SELECT * FROM orders;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column.
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+---------------------+--------+
| id | created_at          | status |
+----+---------------------+--------+
|  1 | 2026-11-01 09:00:00 | closed |
|  2 | 2026-11-02 10:00:00 | new    |
+----+---------------------+--------+
2 rows in set (0.00 sec)
```

## 4. An indexed string column is compared to an unquoted number
<a id="4-string-column-compared-to-number"></a>

phone is VARCHAR(20) with the index idx_phone, but WHERE phone = 01012345678 compares it to a number without quotes, and the UPDATE failed with 1175. The 8.4 message spells out why: Cannot use range access on index 'idx_phone' due to type or collation conversion on field 'phone'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1175 · An indexed string column is compared to an unquoted number
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, phone VARCHAR(20), status VARCHAR(10), KEY idx_phone (phone));
INSERT INTO members VALUES (1, '01012345678', 'active'), (2, '01098765432', 'active');

-- [2] Reproduce · run as lab_a · expect ERROR 1175
SET SESSION sql_safe_updates = 1;
UPDATE members SET status = 'blocked' WHERE phone = 01012345678;

-- [3] Check the cause · run as lab_a
EXPLAIN SELECT * FROM members WHERE phone = 01012345678;
EXPLAIN SELECT * FROM members WHERE phone = '01012345678';

-- [4] Check · run as lab_a
SELECT column_name, data_type FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'members' AND column_name = 'phone';

-- [5] After the fix · run as lab_a · expect no error
SET SESSION sql_safe_updates = 1;
UPDATE members SET status = 'blocked' WHERE phone = '01012345678';
SELECT * FROM members ORDER BY id;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column. Cannot use range access on index 'idx_phone' due to type or collation conversion on field 'phone'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+-------------+---------+
| id | phone       | status  |
+----+-------------+---------+
|  1 | 01012345678 | blocked |
|  2 | 01098765432 | active  |
+----+-------------+---------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1175](https://errorfixlab.96ssg.com/en/mysql-1175/). Outputs are copied from the verification run, not written by hand.
