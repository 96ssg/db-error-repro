# MySQL ERROR 1071 (42000): Specified key was too long

The index key is longer in bytes than InnoDB allows (3072 bytes, or 767 with ROW_FORMAT=COMPACT).

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1071/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1071/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1071/)

## Causes

1. [Index on a long utf8mb4 VARCHAR column](#1-utf8mb4-varchar-too-long)
2. [A multi-column key adds up past 3072 bytes](#2-composite-index-too-long)
3. [ROW_FORMAT=COMPACT limits the key to 767 bytes](#3-row-format-compact-767)
4. [CONVERT TO CHARACTER SET utf8mb4 on a utf8mb3 table](#4-convert-utf8mb3-to-utf8mb4)

## 1. Index on a long utf8mb4 VARCHAR column
<a id="1-utf8mb4-varchar-too-long"></a>

pages.url is VARCHAR(1000) in utf8mb4. CREATE INDEX ix_pages_url ON pages (url) failed with max key length is 3072 bytes.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1071 · Index on a long utf8mb4 VARCHAR column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE pages (id INT PRIMARY KEY, url VARCHAR(1000)) DEFAULT CHARSET=utf8mb4;

-- [2] Reproduce · run as lab_a · expect ERROR 1071
CREATE INDEX ix_pages_url ON pages (url);

-- [3] Check · run as lab_a
SELECT column_name, character_maximum_length, character_octet_length FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'pages' AND column_name = 'url';

-- [4] After the fix · run as lab_a · expect no error
CREATE INDEX ix_pages_url ON pages (url(255));
SHOW INDEX FROM pages WHERE Key_name = 'ix_pages_url';
```

Actual error output:

```
ERROR 1071 (42000): Specified key was too long; max key length is 3072 bytes
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0

+-------+------------+--------------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
| Table | Non_unique | Key_name     | Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
+-------+------------+--------------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
| pages |          1 | ix_pages_url |            1 | url         | A         |           0 |      255 |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
+-------+------------+--------------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
1 row in set (0.00 sec)
```

## 2. A multi-column key adds up past 3072 bytes
<a id="2-composite-index-too-long"></a>

city and street are each VARCHAR(500) utf8mb4 (2000 bytes each). Each column alone is under the limit, but ADD UNIQUE KEY uk_city_street (city, street) is 4000 bytes and failed with 1071.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1071 · A multi-column key adds up past 3072 bytes
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE addresses (id INT PRIMARY KEY, city VARCHAR(500), street VARCHAR(500)) DEFAULT CHARSET=utf8mb4;

-- [2] Reproduce · run as lab_a · expect ERROR 1071
ALTER TABLE addresses ADD UNIQUE KEY uk_city_street (city, street);

-- [3] Fix · run as lab_a
ALTER TABLE addresses MODIFY city VARCHAR(100), MODIFY street VARCHAR(300);

-- [4] After the fix · run as lab_a · expect no error
ALTER TABLE addresses ADD UNIQUE KEY uk_city_street (city, street);
```

Actual error output:

```
ERROR 1071 (42000): Specified key was too long; max key length is 3072 bytes
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0
```

## 3. ROW_FORMAT=COMPACT limits the key to 767 bytes
<a id="3-row-format-compact-767"></a>

CREATE TABLE users (... email VARCHAR(255) NOT NULL UNIQUE) DEFAULT CHARSET=utf8mb4 ROW_FORMAT=COMPACT failed with max key length is 767 bytes. 255 characters × 4 bytes is 1020 bytes.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1071 · ROW_FORMAT=COMPACT limits the key to 767 bytes
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1071
CREATE TABLE users (id INT PRIMARY KEY, email VARCHAR(255) NOT NULL UNIQUE) DEFAULT CHARSET=utf8mb4 ROW_FORMAT=COMPACT;

-- [2] Check · run as lab_a
SELECT @@innodb_default_row_format;

-- [3] After the fix · run as lab_a · expect no error
CREATE TABLE users (id INT PRIMARY KEY, email VARCHAR(255) NOT NULL UNIQUE) DEFAULT CHARSET=utf8mb4 ROW_FORMAT=DYNAMIC;
SELECT row_format FROM information_schema.tables WHERE table_schema = 'lab_a' AND table_name = 'users';
```

Actual error output:

```
ERROR 1071 (42000): Specified key was too long; max key length is 767 bytes
```

After the fix:

```
Query OK, 0 rows affected (0.03 sec)

+------------+
| ROW_FORMAT |
+------------+
| Dynamic    |
+------------+
1 row in set (0.00 sec)
```

## 4. CONVERT TO CHARACTER SET utf8mb4 on a utf8mb3 table
<a id="4-convert-utf8mb3-to-utf8mb4"></a>

In utf8mb3 the indexed VARCHAR(1024) is 1024 × 3 = 3072 bytes, so the index fit. ALTER TABLE tags CONVERT TO CHARACTER SET utf8mb4 counts 4 bytes per character and fails with max key length is 3072 bytes.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1071 · CONVERT TO CHARACTER SET utf8mb4 on a utf8mb3 table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE tags (id INT PRIMARY KEY, name VARCHAR(1024), KEY ix_name (name)) DEFAULT CHARSET=utf8mb3;

-- [2] Reproduce · run as lab_a · expect ERROR 1071
ALTER TABLE tags CONVERT TO CHARACTER SET utf8mb4;

-- [3] Fix · run as lab_a
ALTER TABLE tags DROP INDEX ix_name, ADD INDEX ix_name (name(768));

-- [4] After the fix · run as lab_a · expect no error
ALTER TABLE tags CONVERT TO CHARACTER SET utf8mb4;
SELECT column_name, character_set_name, character_octet_length FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'tags' AND column_name = 'name';
```

Actual error output:

```
ERROR 1071 (42000): Specified key was too long; max key length is 3072 bytes
```

After the fix:

```
Query OK, 0 rows affected (0.04 sec)
Records: 0  Duplicates: 0  Warnings: 0

+-------------+--------------------+------------------------+
| COLUMN_NAME | CHARACTER_SET_NAME | CHARACTER_OCTET_LENGTH |
+-------------+--------------------+------------------------+
| name        | utf8mb4            |                   4096 |
+-------------+--------------------+------------------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1071](https://errorfixlab.96ssg.com/en/mysql-1071/). Outputs are copied from the verification run, not written by hand.
