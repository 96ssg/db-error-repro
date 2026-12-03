# MySQL ERROR 1118 (42000): Row size too large

The declared column sizes of a row exceed MySQL's 65535-byte limit or InnoDB's 8126-byte limit.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1118/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1118/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1118/)

## Causes

1. [Total VARCHAR size over 65535 bytes in CREATE TABLE](#1-varchar-total-over-65535)
2. [ALTER TABLE ADD COLUMN pushes the row over 65535 bytes](#2-alter-add-column)
3. [Many CHAR columns over InnoDB's 8126-byte row limit](#3-innodb-8126-char-columns)
4. [CREATE TABLE works, but filling the row with UPDATE or INSERT fails (> 8126)](#4-insert-full-row-varchar)

## 1. Total VARCHAR size over 65535 bytes in CREATE TABLE
<a id="1-varchar-total-over-65535"></a>

Four VARCHAR(5000) columns in utf8mb4 add up to 4 × 5000 × 4 = 80000 bytes, over 65535. CREATE TABLE survey fails with The maximum row size for the used table type, not counting BLOBs, is 65535.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1118 · Total VARCHAR size over 65535 bytes in CREATE TABLE
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1118
CREATE TABLE survey (
  id INT PRIMARY KEY,
  answer01 VARCHAR(5000),
  answer02 VARCHAR(5000),
  answer03 VARCHAR(5000),
  answer04 VARCHAR(5000)
);

-- [2] Check · run as lab_a
SELECT 4 * 5000 * 4 AS varchar_bytes_utf8mb4;

-- [3] After the fix · run as lab_a · expect no error
CREATE TABLE survey (
  id INT PRIMARY KEY,
  answer01 TEXT,
  answer02 TEXT,
  answer03 TEXT,
  answer04 TEXT
);
SELECT column_name, data_type FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'survey' ORDER BY ordinal_position;
```

Actual error output:

```
ERROR 1118 (42000): Row size too large. The maximum row size for the used table type, not counting BLOBs, is 65535. This includes storage overhead, check the manual. You have to change some columns to TEXT or BLOBs
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+-------------+-----------+
| COLUMN_NAME | DATA_TYPE |
+-------------+-----------+
| id          | int       |
| answer01    | text      |
| answer02    | text      |
| answer03    | text      |
| answer04    | text      |
+-------------+-----------+
5 rows in set (0.01 sec)
```

## 2. ALTER TABLE ADD COLUMN pushes the row over 65535 bytes
<a id="2-alter-add-column"></a>

The notice table already has three VARCHAR(5000) columns, 20000 bytes each in utf8mb4 (60000 total). ALTER TABLE notice ADD COLUMN body3 VARCHAR(5000) would add 20000 more and fails with the 65535 message.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1118 · ALTER TABLE ADD COLUMN pushes the row over 65535 bytes
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE notice (
  id INT PRIMARY KEY,
  title VARCHAR(5000),
  body1 VARCHAR(5000),
  body2 VARCHAR(5000)
);

-- [2] Reproduce · run as lab_a · expect ERROR 1118
ALTER TABLE notice ADD COLUMN body3 VARCHAR(5000);

-- [3] Check · run as lab_a
SELECT column_name, column_type, character_maximum_length * 4 AS max_bytes FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'notice' ORDER BY ordinal_position;

-- [4] After the fix · run as lab_a · expect no error
ALTER TABLE notice ADD COLUMN body3 TEXT;
SHOW CREATE TABLE notice\G
```

Actual error output:

```
ERROR 1118 (42000): Row size too large. The maximum row size for the used table type, not counting BLOBs, is 65535. This includes storage overhead, check the manual. You have to change some columns to TEXT or BLOBs
```

After the fix:

```
Query OK, 0 rows affected (0.03 sec)
Records: 0  Duplicates: 0  Warnings: 0

*************************** 1. row ***************************
       Table: notice
Create Table: CREATE TABLE `notice` (
  `id` int NOT NULL,
  `title` varchar(5000) DEFAULT NULL,
  `body1` varchar(5000) DEFAULT NULL,
  `body2` varchar(5000) DEFAULT NULL,
  `body3` text,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci
1 row in set (0.00 sec)
```

## 3. Many CHAR columns over InnoDB's 8126-byte row limit
<a id="3-innodb-8126-char-columns"></a>

Forty CHAR(255) columns in latin1 are 10200 bytes, under 65535, but InnoDB rejects them with Row size too large (> 8126). Changing some columns to TEXT or BLOB may help. This message has only an English version.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1118 · Many CHAR columns over InnoDB's 8126-byte row limit
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1118
CREATE TABLE item_attr (
  id INT PRIMARY KEY,
  attr01 CHAR(255),
  attr02 CHAR(255),
  attr03 CHAR(255),
  attr04 CHAR(255),
  attr05 CHAR(255),
  attr06 CHAR(255),
  attr07 CHAR(255),
  attr08 CHAR(255),
  attr09 CHAR(255),
  attr10 CHAR(255),
  attr11 CHAR(255),
  attr12 CHAR(255),
  attr13 CHAR(255),
  attr14 CHAR(255),
  attr15 CHAR(255),
  attr16 CHAR(255),
  attr17 CHAR(255),
  attr18 CHAR(255),
  attr19 CHAR(255),
  attr20 CHAR(255),
  attr21 CHAR(255),
  attr22 CHAR(255),
  attr23 CHAR(255),
  attr24 CHAR(255),
  attr25 CHAR(255),
  attr26 CHAR(255),
  attr27 CHAR(255),
  attr28 CHAR(255),
  attr29 CHAR(255),
  attr30 CHAR(255),
  attr31 CHAR(255),
  attr32 CHAR(255),
  attr33 CHAR(255),
  attr34 CHAR(255),
  attr35 CHAR(255),
  attr36 CHAR(255),
  attr37 CHAR(255),
  attr38 CHAR(255),
  attr39 CHAR(255),
  attr40 CHAR(255)
) CHARACTER SET latin1;

-- [2] Check · run as lab_a
SELECT @@innodb_page_size AS page_size, @@innodb_default_row_format AS row_format, @@innodb_strict_mode AS strict_mode;

-- [3] After the fix · run as lab_a · expect no error
CREATE TABLE item_attr (
  id INT PRIMARY KEY,
  attr01 TEXT,
  attr02 TEXT,
  attr03 TEXT,
  attr04 TEXT,
  attr05 TEXT,
  attr06 TEXT,
  attr07 TEXT,
  attr08 TEXT,
  attr09 TEXT,
  attr10 TEXT,
  attr11 TEXT,
  attr12 TEXT,
  attr13 TEXT,
  attr14 TEXT,
  attr15 TEXT,
  attr16 TEXT,
  attr17 TEXT,
  attr18 TEXT,
  attr19 TEXT,
  attr20 TEXT,
  attr21 TEXT,
  attr22 TEXT,
  attr23 TEXT,
  attr24 TEXT,
  attr25 TEXT,
  attr26 TEXT,
  attr27 TEXT,
  attr28 TEXT,
  attr29 TEXT,
  attr30 TEXT,
  attr31 TEXT,
  attr32 TEXT,
  attr33 TEXT,
  attr34 TEXT,
  attr35 TEXT,
  attr36 TEXT,
  attr37 TEXT,
  attr38 TEXT,
  attr39 TEXT,
  attr40 TEXT
) CHARACTER SET latin1;
INSERT INTO item_attr VALUES (1, REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255), REPEAT('x', 255));
SELECT id, LENGTH(attr01) AS len01, LENGTH(attr40) AS len40 FROM item_attr;
```

Actual error output:

```
ERROR 1118 (42000): Row size too large (> 8126). Changing some columns to TEXT or BLOB may help. In current row format, BLOB prefix of 0 bytes is stored inline.
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

Query OK, 1 row affected (0.02 sec)

+----+-------+-------+
| id | len01 | len40 |
+----+-------+-------+
|  1 |   255 |   255 |
+----+-------+-------+
1 row in set (0.00 sec)
```

## 4. CREATE TABLE works, but filling the row with UPDATE or INSERT fails (> 8126)
<a id="4-insert-full-row-varchar"></a>

A latin1 table with 40 VARCHAR(255) columns was created without any error, and a row with only attr01 = 'red' went in. Filling every column with 255 characters (UPDATE ... SET attr01 = REPEAT('x', 255), ...) then failed with Row size too large (> 8126). The table's row format was Dynamic.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1118 · CREATE TABLE works, but filling the row with UPDATE or INSERT fails (> 8126)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE item_attr (
  id INT PRIMARY KEY,
  attr01 VARCHAR(255),
  attr02 VARCHAR(255),
  attr03 VARCHAR(255),
  attr04 VARCHAR(255),
  attr05 VARCHAR(255),
  attr06 VARCHAR(255),
  attr07 VARCHAR(255),
  attr08 VARCHAR(255),
  attr09 VARCHAR(255),
  attr10 VARCHAR(255),
  attr11 VARCHAR(255),
  attr12 VARCHAR(255),
  attr13 VARCHAR(255),
  attr14 VARCHAR(255),
  attr15 VARCHAR(255),
  attr16 VARCHAR(255),
  attr17 VARCHAR(255),
  attr18 VARCHAR(255),
  attr19 VARCHAR(255),
  attr20 VARCHAR(255),
  attr21 VARCHAR(255),
  attr22 VARCHAR(255),
  attr23 VARCHAR(255),
  attr24 VARCHAR(255),
  attr25 VARCHAR(255),
  attr26 VARCHAR(255),
  attr27 VARCHAR(255),
  attr28 VARCHAR(255),
  attr29 VARCHAR(255),
  attr30 VARCHAR(255),
  attr31 VARCHAR(255),
  attr32 VARCHAR(255),
  attr33 VARCHAR(255),
  attr34 VARCHAR(255),
  attr35 VARCHAR(255),
  attr36 VARCHAR(255),
  attr37 VARCHAR(255),
  attr38 VARCHAR(255),
  attr39 VARCHAR(255),
  attr40 VARCHAR(255)
) CHARACTER SET latin1;
INSERT INTO item_attr (id, attr01) VALUES (1, 'red');

-- [2] Reproduce · run as lab_a · expect ERROR 1118
UPDATE item_attr SET attr01 = REPEAT('x', 255), attr02 = REPEAT('x', 255), attr03 = REPEAT('x', 255), attr04 = REPEAT('x', 255), attr05 = REPEAT('x', 255), attr06 = REPEAT('x', 255), attr07 = REPEAT('x', 255), attr08 = REPEAT('x', 255), attr09 = REPEAT('x', 255), attr10 = REPEAT('x', 255), attr11 = REPEAT('x', 255), attr12 = REPEAT('x', 255), attr13 = REPEAT('x', 255), attr14 = REPEAT('x', 255), attr15 = REPEAT('x', 255), attr16 = REPEAT('x', 255), attr17 = REPEAT('x', 255), attr18 = REPEAT('x', 255), attr19 = REPEAT('x', 255), attr20 = REPEAT('x', 255), attr21 = REPEAT('x', 255), attr22 = REPEAT('x', 255), attr23 = REPEAT('x', 255), attr24 = REPEAT('x', 255), attr25 = REPEAT('x', 255), attr26 = REPEAT('x', 255), attr27 = REPEAT('x', 255), attr28 = REPEAT('x', 255), attr29 = REPEAT('x', 255), attr30 = REPEAT('x', 255), attr31 = REPEAT('x', 255), attr32 = REPEAT('x', 255), attr33 = REPEAT('x', 255), attr34 = REPEAT('x', 255), attr35 = REPEAT('x', 255), attr36 = REPEAT('x', 255), attr37 = REPEAT('x', 255), attr38 = REPEAT('x', 255), attr39 = REPEAT('x', 255), attr40 = REPEAT('x', 255) WHERE id = 1;

-- [3] Check · run as lab_a
SELECT table_name, row_format FROM information_schema.tables WHERE table_schema = 'lab_a' AND table_name = 'item_attr';

-- [4] Fix · run as lab_a
ALTER TABLE item_attr
  MODIFY attr21 TEXT,
  MODIFY attr22 TEXT,
  MODIFY attr23 TEXT,
  MODIFY attr24 TEXT,
  MODIFY attr25 TEXT,
  MODIFY attr26 TEXT,
  MODIFY attr27 TEXT,
  MODIFY attr28 TEXT,
  MODIFY attr29 TEXT,
  MODIFY attr30 TEXT,
  MODIFY attr31 TEXT,
  MODIFY attr32 TEXT,
  MODIFY attr33 TEXT,
  MODIFY attr34 TEXT,
  MODIFY attr35 TEXT,
  MODIFY attr36 TEXT,
  MODIFY attr37 TEXT,
  MODIFY attr38 TEXT,
  MODIFY attr39 TEXT,
  MODIFY attr40 TEXT;

-- [5] After the fix · run as lab_a · expect no error
UPDATE item_attr SET attr01 = REPEAT('x', 255), attr02 = REPEAT('x', 255), attr03 = REPEAT('x', 255), attr04 = REPEAT('x', 255), attr05 = REPEAT('x', 255), attr06 = REPEAT('x', 255), attr07 = REPEAT('x', 255), attr08 = REPEAT('x', 255), attr09 = REPEAT('x', 255), attr10 = REPEAT('x', 255), attr11 = REPEAT('x', 255), attr12 = REPEAT('x', 255), attr13 = REPEAT('x', 255), attr14 = REPEAT('x', 255), attr15 = REPEAT('x', 255), attr16 = REPEAT('x', 255), attr17 = REPEAT('x', 255), attr18 = REPEAT('x', 255), attr19 = REPEAT('x', 255), attr20 = REPEAT('x', 255), attr21 = REPEAT('x', 255), attr22 = REPEAT('x', 255), attr23 = REPEAT('x', 255), attr24 = REPEAT('x', 255), attr25 = REPEAT('x', 255), attr26 = REPEAT('x', 255), attr27 = REPEAT('x', 255), attr28 = REPEAT('x', 255), attr29 = REPEAT('x', 255), attr30 = REPEAT('x', 255), attr31 = REPEAT('x', 255), attr32 = REPEAT('x', 255), attr33 = REPEAT('x', 255), attr34 = REPEAT('x', 255), attr35 = REPEAT('x', 255), attr36 = REPEAT('x', 255), attr37 = REPEAT('x', 255), attr38 = REPEAT('x', 255), attr39 = REPEAT('x', 255), attr40 = REPEAT('x', 255) WHERE id = 1;
SELECT id, LENGTH(attr01) AS len01, LENGTH(attr40) AS len40 FROM item_attr;
```

Actual error output:

```
ERROR 1118 (42000): Row size too large (> 8126). Changing some columns to TEXT or BLOB may help. In current row format, BLOB prefix of 0 bytes is stored inline.
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+-------+-------+
| id | len01 | len40 |
+----+-------+-------+
|  1 |   255 |   255 |
+----+-------+-------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1118](https://errorfixlab.96ssg.com/en/mysql-1118/). Outputs are copied from the verification run, not written by hand.
