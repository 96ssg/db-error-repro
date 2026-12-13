# MySQL ERROR 1253 (42000): COLLATION is not valid for CHARACTER SET

The collation belongs to a different character set than the one it is applied to (for example a utf8mb3 collation on utf8mb4).

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1253/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1253/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1253/)

## Causes

1. [utf8_general_ci on a utf8mb4 table](#1-utf8-collation-on-utf8mb4-table)
2. [SET NAMES utf8 COLLATE utf8mb4_unicode_ci](#2-set-names-utf8-with-utf8mb4-collation)
3. [COLLATE utf8mb4_bin on a latin1 column](#3-collate-on-latin1-column)

## 1. utf8_general_ci on a utf8mb4 table
<a id="1-utf8-collation-on-utf8mb4-table"></a>

The table says CHARACTER SET utf8mb4 COLLATE utf8_general_ci. MySQL reads utf8_general_ci as utf8mb3_general_ci, which does not belong to utf8mb4.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1253 · utf8_general_ci on a utf8mb4 table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SELECT @@character_set_server, @@collation_server;

-- [2] Reproduce · run as lab_a · expect ERROR 1253
CREATE TABLE members (
  id INT PRIMARY KEY,
  name VARCHAR(50)
) CHARACTER SET utf8mb4 COLLATE utf8_general_ci;

-- [3] Check the cause · run as lab_a
SELECT COLLATION_NAME, CHARACTER_SET_NAME
FROM information_schema.COLLATIONS
WHERE COLLATION_NAME IN ('utf8mb3_general_ci', 'utf8mb4_general_ci');

-- [4] Fix · run as lab_a
CREATE TABLE members (
  id INT PRIMARY KEY,
  name VARCHAR(50)
) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO members VALUES (1, '김민수');
SELECT TABLE_NAME, TABLE_COLLATION FROM information_schema.TABLES
WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'members';
```

Actual error output:

```
ERROR 1253 (42000): COLLATION 'utf8mb3_general_ci' is not valid for CHARACTER SET 'utf8mb4'
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+------------+--------------------+
| TABLE_NAME | TABLE_COLLATION    |
+------------+--------------------+
| members    | utf8mb4_general_ci |
+------------+--------------------+
1 row in set (0.00 sec)
```

## 2. SET NAMES utf8 COLLATE utf8mb4_unicode_ci
<a id="2-set-names-utf8-with-utf8mb4-collation"></a>

The character set is utf8 (utf8mb3) but the collation is a utf8mb4 one. This often comes from an app's connection init command.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1253 · SET NAMES utf8 COLLATE utf8mb4_unicode_ci
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SELECT @@character_set_server;

-- [2] Reproduce · run as lab_a · expect ERROR 1253
SET NAMES utf8 COLLATE utf8mb4_unicode_ci;

-- [3] Fix · run as lab_a
SET NAMES utf8mb4 COLLATE utf8mb4_unicode_ci;

-- [4] After the fix · run as lab_a · expect no error
SET NAMES utf8mb4 COLLATE utf8mb4_unicode_ci;
SELECT @@character_set_connection, @@collation_connection;
```

Actual error output:

```
ERROR 1253 (42000): COLLATION 'utf8mb4_unicode_ci' is not valid for CHARACTER SET 'utf8mb3'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+----------------------------+------------------------+
| @@character_set_connection | @@collation_connection |
+----------------------------+------------------------+
| utf8mb4                    | utf8mb4_unicode_ci     |
+----------------------------+------------------------+
1 row in set (0.00 sec)
```

## 3. COLLATE utf8mb4_bin on a latin1 column
<a id="3-collate-on-latin1-column"></a>

To make a case-sensitive search, code COLLATE utf8mb4_bin was added, but the code column is latin1.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1253 · COLLATE utf8mb4_bin on a latin1 column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE legacy_codes (
  id INT PRIMARY KEY,
  code VARCHAR(20) CHARACTER SET latin1
);
INSERT INTO legacy_codes VALUES (1, 'abc'), (2, 'ABC');

-- [2] Reproduce · run as lab_a · expect ERROR 1253
SELECT id, code FROM legacy_codes WHERE code COLLATE utf8mb4_bin = 'abc';

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, CHARACTER_SET_NAME, COLLATION_NAME
FROM information_schema.COLUMNS
WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'legacy_codes';

-- [4] Fix · run as lab_a
SELECT id, code FROM legacy_codes WHERE code COLLATE latin1_bin = 'abc';

-- [5] After the fix · run as lab_a · expect no error
SELECT id, code FROM legacy_codes WHERE code COLLATE latin1_bin = 'abc';
```

Actual error output:

```
ERROR 1253 (42000): COLLATION 'utf8mb4_bin' is not valid for CHARACTER SET 'latin1'
```

After the fix:

```
+----+------+
| id | code |
+----+------+
|  1 | abc  |
+----+------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1253](https://errorfixlab.96ssg.com/en/mysql-1253/). Outputs are copied from the verification run, not written by hand.
