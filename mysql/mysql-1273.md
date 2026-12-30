# MySQL ERROR 1273 (HY000): Unknown collation: 'utf8mb4_uca1400_ai_ci'

The SQL names a collation that this MySQL server does not have, such as utf8mb4_uca1400_ai_ci.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1273/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1273/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1273/)

## Causes

1. [CREATE TABLE from a MariaDB dump with COLLATE=utf8mb4_uca1400_ai_ci](#1-mariadb-uca1400-collation)
2. [SET NAMES with a collation the server does not have](#2-set-names-collation)
3. [Table option was fixed, but one column still has its own COLLATE](#3-column-still-has-the-old-collation)
4. [MariaDB _nopad_ collation](#4-mariadb-nopad-collation)
5. [CREATE DATABASE at the top of the dump](#5-create-database-collate)
6. [utf8mb4_general_cs: _ci changed to _cs by hand](#6-case-sensitive-name-that-does-not-exist)
7. [A Korean utf8mb4 collation that was never there](#7-korean-collation-name)
8. [COLLATE=utf8mb4: a character set name instead of a collation](#8-character-set-name-in-collate)
9. [Script from SQL Server with Korean_Wansung_CI_AS](#9-sql-server-collation)
10. [ORDER BY ... COLLATE "C" from PostgreSQL](#10-postgresql-collate-c)
11. [Hyphens in the name: 'utf8mb4-unicode-ci'](#11-hyphens-instead-of-underscores)
12. [A space at the end of the collation name](#12-trailing-space-in-the-name)
13. [Tables are converted, but a view still names the old collation](#13-view-definition-from-mariadb)
14. [collation_server copied from a MariaDB configuration](#14-server-default-collation-setting)

## 1. CREATE TABLE from a MariaDB dump with COLLATE=utf8mb4_uca1400_ai_ci
<a id="1-mariadb-uca1400-collation"></a>

The table options say COLLATE=utf8mb4_uca1400_ai_ci. MySQL 8.4 has no collation by that name, so the table is not created.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1273 · CREATE TABLE from a MariaDB dump with COLLATE=utf8mb4_uca1400_ai_ci
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1273
CREATE TABLE members (
  id INT PRIMARY KEY,
  name VARCHAR(50)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_uca1400_ai_ci;

-- [2] Check the cause · run as lab_a
SELECT collation_name, is_default FROM information_schema.collations
WHERE collation_name IN ('utf8mb4_uca1400_ai_ci', 'utf8mb4_0900_ai_ci', 'utf8mb4_unicode_ci', 'utf8mb4_general_ci');

-- [3] Fix · run as lab_a
CREATE TABLE members (
  id INT PRIMARY KEY,
  name VARCHAR(50)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

-- [4] After the fix · run as lab_a · expect no error
SELECT table_name, table_collation FROM information_schema.tables
WHERE table_schema = DATABASE() AND table_name = 'members';
```

Actual error output:

```
ERROR 1273 (HY000): Unknown collation: 'utf8mb4_uca1400_ai_ci'
```

After the fix:

```
+------------+--------------------+
| TABLE_NAME | TABLE_COLLATION    |
+------------+--------------------+
| members    | utf8mb4_0900_ai_ci |
+------------+--------------------+
1 row in set (0.00 sec)
```

## 2. SET NAMES with a collation the server does not have
<a id="2-set-names-collation"></a>

The connection setting SET NAMES utf8mb4 COLLATE utf8mb4_uca1400_ai_ci fails the same way.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1273 · SET NAMES with a collation the server does not have
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1273
SET NAMES utf8mb4 COLLATE utf8mb4_uca1400_ai_ci;

-- [2] Fix · run as lab_a
SET NAMES utf8mb4 COLLATE utf8mb4_0900_ai_ci;
SELECT @@collation_connection;

-- [3] After the fix · run as lab_a · expect no error
SET NAMES utf8mb4 COLLATE utf8mb4_0900_ai_ci;
SELECT @@character_set_connection, @@collation_connection;
```

Actual error output:

```
ERROR 1273 (HY000): Unknown collation: 'utf8mb4_uca1400_ai_ci'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+----------------------------+------------------------+
| @@character_set_connection | @@collation_connection |
+----------------------------+------------------------+
| utf8mb4                    | utf8mb4_0900_ai_ci     |
+----------------------------+------------------------+
1 row in set (0.00 sec)
```

## 3. Table option was fixed, but one column still has its own COLLATE
<a id="3-column-still-has-the-old-collation"></a>

The last line of this CREATE TABLE already says utf8mb4_0900_ai_ci, yet it still fails. A column can carry its own collation: sku is declared with utf8mb4_uca1400_as_cs, a different name from the ai_ci one that was replaced. The message quotes the exact name, so search the file for that.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1273 · Table option was fixed, but one column still has its own COLLATE
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1273
CREATE TABLE products (
  id INT PRIMARY KEY,
  sku VARCHAR(20) CHARACTER SET utf8mb4 COLLATE utf8mb4_uca1400_as_cs NOT NULL,
  name VARCHAR(50)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

-- [2] Check the cause · run as lab_a
SELECT collation_name, is_default FROM information_schema.collations
WHERE collation_name LIKE '%uca1400%' OR collation_name = 'utf8mb4_0900_as_cs';

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE products (
  id INT PRIMARY KEY,
  sku VARCHAR(20) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_as_cs NOT NULL,
  name VARCHAR(50)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
SELECT column_name, collation_name FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'products' AND collation_name IS NOT NULL;
```

Actual error output:

```
ERROR 1273 (HY000): Unknown collation: 'utf8mb4_uca1400_as_cs'
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

+-------------+--------------------+
| COLUMN_NAME | COLLATION_NAME     |
+-------------+--------------------+
| sku         | utf8mb4_0900_as_cs |
| name        | utf8mb4_0900_ai_ci |
+-------------+--------------------+
2 rows in set (0.00 sec)
```

## 4. MariaDB _nopad_ collation
<a id="4-mariadb-nopad-collation"></a>

utf8mb4_unicode_nopad_ci is a MariaDB name for a collation that does not ignore trailing spaces. MySQL has no nopad names, so the table is not created.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1273 · MariaDB _nopad_ collation
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1273
CREATE TABLE codes (
  code VARCHAR(10) PRIMARY KEY
) DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_nopad_ci;

-- [2] Check the cause · run as lab_a
SELECT collation_name, pad_attribute FROM information_schema.collations
WHERE collation_name LIKE '%nopad%'
   OR collation_name IN ('utf8mb4_unicode_ci', 'utf8mb4_0900_ai_ci');

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE codes (
  code VARCHAR(10) PRIMARY KEY
) DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
INSERT INTO codes VALUES ('A'), ('A ');
SELECT code, LENGTH(code) AS len FROM codes;
```

Actual error output:

```
ERROR 1273 (HY000): Unknown collation: 'utf8mb4_unicode_nopad_ci'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+------+-----+
| code | len |
+------+-----+
| A    |   1 |
| A    |   2 |
+------+-----+
2 rows in set (0.00 sec)
```

## 5. CREATE DATABASE at the top of the dump
<a id="5-create-database-collate"></a>

The error comes before any table: the script creates the shop database with the MariaDB collation. If the client carries on after errors, the database is missing and everything that follows fails too.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1273 · CREATE DATABASE at the top of the dump
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as root · expect ERROR 1273
CREATE DATABASE shop CHARACTER SET utf8mb4 COLLATE utf8mb4_uca1400_ai_ci;

-- [2] Check the cause · run as root
SELECT @@version, @@collation_server;

-- [3] Fix: run the corrected statement · run as root · expect no error
CREATE DATABASE shop CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
SELECT schema_name, default_collation_name FROM information_schema.schemata
WHERE schema_name = 'shop';
```

Actual error output:

```
ERROR 1273 (HY000): Unknown collation: 'utf8mb4_uca1400_ai_ci'
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+-------------+------------------------+
| SCHEMA_NAME | DEFAULT_COLLATION_NAME |
+-------------+------------------------+
| shop        | utf8mb4_0900_ai_ci     |
+-------------+------------------------+
1 row in set (0.00 sec)
```

## 6. utf8mb4_general_cs: _ci changed to _cs by hand
<a id="6-case-sensitive-name-that-does-not-exist"></a>

To compare coupon codes case-sensitively, someone changed the _ci in utf8mb4_general_ci to _cs. The name looks right, but not every collation has a _cs twin.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1273 · utf8mb4_general_cs: _ci changed to _cs by hand
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE coupons (code VARCHAR(10));
INSERT INTO coupons VALUES ('abc1'), ('ABC1');

-- [2] Reproduce · run as lab_a · expect ERROR 1273
SELECT code FROM coupons WHERE code = 'ABC1' COLLATE utf8mb4_general_cs;

-- [3] Check the cause · run as lab_a
SELECT collation_name, is_default FROM information_schema.collations
WHERE collation_name IN ('utf8mb4_general_cs', 'utf8mb4_unicode_cs', 'utf8mb4_0900_as_cs', 'utf8mb4_bin');

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT code FROM coupons WHERE code = 'ABC1' COLLATE utf8mb4_0900_as_cs;
```

Actual error output:

```
ERROR 1273 (HY000): Unknown collation: 'utf8mb4_general_cs'
```

After the fix:

```
+------+
| code |
+------+
| ABC1 |
+------+
1 row in set (0.01 sec)
```

## 7. A Korean utf8mb4 collation that was never there
<a id="7-korean-collation-name"></a>

MySQL has language-specific names such as utf8mb4_ja_0900_as_cs, so utf8mb4_ko_0900_ai_ci seems a safe guess for sorting Korean names. There is no such collation.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1273 · A Korean utf8mb4 collation that was never there
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE staff (name VARCHAR(20));
INSERT INTO staff VALUES ('하늘'), ('가람'), ('나래');

-- [2] Reproduce · run as lab_a · expect ERROR 1273
SELECT name FROM staff ORDER BY name COLLATE utf8mb4_ko_0900_ai_ci;

-- [3] Check the cause · run as lab_a
SELECT collation_name, is_default FROM information_schema.collations
WHERE collation_name LIKE 'utf8mb4\_ko%' OR collation_name LIKE 'utf8mb4\_ja%'
   OR collation_name LIKE '%korean%';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT name FROM staff ORDER BY name COLLATE utf8mb4_0900_ai_ci;
```

Actual error output:

```
ERROR 1273 (HY000): Unknown collation: 'utf8mb4_ko_0900_ai_ci'
```

After the fix:

```
+--------+
| name   |
+--------+
| 가람   |
| 나래   |
| 하늘   |
+--------+
3 rows in set (0.00 sec)
```

## 8. COLLATE=utf8mb4: a character set name instead of a collation
<a id="8-character-set-name-in-collate"></a>

utf8mb4 is a character set; a collation is one set of comparison rules for it. Writing the same word in both options gives Unknown collation: 'utf8mb4'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1273 · COLLATE=utf8mb4: a character set name instead of a collation
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1273
CREATE TABLE notes (
  id INT PRIMARY KEY,
  body TEXT
) DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4;

-- [2] Check the cause · run as lab_a
SELECT character_set_name, default_collate_name FROM information_schema.character_sets
WHERE character_set_name = 'utf8mb4';

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE notes (
  id INT PRIMARY KEY,
  body TEXT
) DEFAULT CHARSET=utf8mb4;
SELECT table_name, table_collation FROM information_schema.tables
WHERE table_schema = DATABASE() AND table_name = 'notes';
```

Actual error output:

```
ERROR 1273 (HY000): Unknown collation: 'utf8mb4'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+------------+--------------------+
| TABLE_NAME | TABLE_COLLATION    |
+------------+--------------------+
| notes      | utf8mb4_0900_ai_ci |
+------------+--------------------+
1 row in set (0.00 sec)
```

## 9. Script from SQL Server with Korean_Wansung_CI_AS
<a id="9-sql-server-collation"></a>

SQL Server scripts write a collation such as Korean_Wansung_CI_AS after each text column. The syntax is also valid in MySQL, so there is no syntax error, only an unknown name.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1273 · Script from SQL Server with Korean_Wansung_CI_AS
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1273
CREATE TABLE customers (
  id INT PRIMARY KEY,
  name VARCHAR(50) COLLATE Korean_Wansung_CI_AS NOT NULL
);

-- [2] Check the cause · run as lab_a
SELECT character_set_name, COUNT(*) AS collations FROM information_schema.collations
WHERE collation_name LIKE 'Korean%' OR character_set_name = 'utf8mb4'
GROUP BY character_set_name;

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE customers (
  id INT PRIMARY KEY,
  name VARCHAR(50) COLLATE utf8mb4_0900_as_ci NOT NULL
);
SELECT column_name, collation_name FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'customers' AND collation_name IS NOT NULL;
```

Actual error output:

```
ERROR 1273 (HY000): Unknown collation: 'Korean_Wansung_CI_AS'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+-------------+--------------------+
| COLUMN_NAME | COLLATION_NAME     |
+-------------+--------------------+
| name        | utf8mb4_0900_as_ci |
+-------------+--------------------+
1 row in set (0.00 sec)
```

## 10. ORDER BY ... COLLATE "C" from PostgreSQL
<a id="10-postgresql-collate-c"></a>

In PostgreSQL COLLATE "C" sorts by byte value. MySQL reads "C" as a collation name and does not know it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1273 · ORDER BY ... COLLATE "C" from PostgreSQL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE files (path VARCHAR(20));
INSERT INTO files VALUES ('b.txt'), ('A.txt'), ('a.txt'), ('B.txt');

-- [2] Reproduce · run as lab_a · expect ERROR 1273
SELECT path FROM files ORDER BY path COLLATE "C";

-- [3] Check the cause · run as lab_a
SELECT collation_name, is_default FROM information_schema.collations
WHERE collation_name IN ('C', 'utf8mb4_bin', 'utf8mb4_0900_bin');

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT path FROM files ORDER BY path COLLATE utf8mb4_bin;
```

Actual error output:

```
ERROR 1273 (HY000): Unknown collation: 'C'
```

After the fix:

```
+-------+
| path  |
+-------+
| A.txt |
| B.txt |
| a.txt |
| b.txt |
+-------+
4 rows in set (0.00 sec)
```

## 11. Hyphens in the name: 'utf8mb4-unicode-ci'
<a id="11-hyphens-instead-of-underscores"></a>

UTF-8 is written with a hyphen in many places, so 'utf8mb4-unicode-ci' slips into a config file or script easily. In quotes it is valid syntax, and MySQL looks for exactly that name.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1273 · Hyphens in the name: 'utf8mb4-unicode-ci'
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE posts (id INT PRIMARY KEY, title VARCHAR(50));

-- [2] Reproduce · run as lab_a · expect ERROR 1273
ALTER TABLE posts CONVERT TO CHARACTER SET utf8mb4 COLLATE 'utf8mb4-unicode-ci';

-- [3] Check the cause · run as lab_a
SELECT collation_name, is_default FROM information_schema.collations
WHERE collation_name = REPLACE('utf8mb4-unicode-ci', '-', '_');

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE posts CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
SELECT table_name, table_collation FROM information_schema.tables
WHERE table_schema = DATABASE() AND table_name = 'posts';
```

Actual error output:

```
ERROR 1273 (HY000): Unknown collation: 'utf8mb4-unicode-ci'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0

+------------+--------------------+
| TABLE_NAME | TABLE_COLLATION    |
+------------+--------------------+
| posts      | utf8mb4_unicode_ci |
+------------+--------------------+
1 row in set (0.00 sec)
```

## 12. A space at the end of the collation name
<a id="12-trailing-space-in-the-name"></a>

The name in the message looks correct: utf8mb4_unicode_ci. Look at the closing quote: 'utf8mb4_unicode_ci '. A value read from an environment variable or a config file brought a space with it, and MySQL does not trim it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1273 · A space at the end of the collation name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1273
SET @coll = 'utf8mb4_unicode_ci ';
SET SESSION collation_connection = @coll;

-- [2] Check the cause · run as lab_a
SET @coll = 'utf8mb4_unicode_ci ';
SELECT CONCAT('[', @coll, ']') AS value, CHAR_LENGTH(@coll) AS len,
  CHAR_LENGTH(TRIM(@coll)) AS trimmed_len;

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
SET @coll = 'utf8mb4_unicode_ci ';
SET SESSION collation_connection = TRIM(@coll);
SELECT @@collation_connection;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1273 (HY000): Unknown collation: 'utf8mb4_unicode_ci '
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+------------------------+
| @@collation_connection |
+------------------------+
| utf8mb4_unicode_ci     |
+------------------------+
1 row in set (0.00 sec)
```

## 13. Tables are converted, but a view still names the old collation
<a id="13-view-definition-from-mariadb"></a>

The tables came over cleanly, and then a view failed. View and routine bodies contain their own COLLATE clauses, and changing table options does not touch them.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1273 · Tables are converted, but a view still names the old collation
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, name VARCHAR(50));
INSERT INTO members VALUES (1, 'Kim'), (2, 'Lee');

-- [2] Reproduce · run as lab_a · expect ERROR 1273
CREATE VIEW v_kim AS
SELECT id, name FROM members
WHERE name = _utf8mb4'kim' COLLATE utf8mb4_uca1400_ai_ci;

-- [3] Check the cause · run as lab_a
SELECT table_name, table_collation FROM information_schema.tables
WHERE table_schema = DATABASE() AND table_name = 'members';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE VIEW v_kim AS
SELECT id, name FROM members
WHERE name = _utf8mb4'kim' COLLATE utf8mb4_0900_ai_ci;
SELECT * FROM v_kim;
```

Actual error output:

```
ERROR 1273 (HY000): Unknown collation: 'utf8mb4_uca1400_ai_ci'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+----+------+
| id | name |
+----+------+
|  1 | Kim  |
+----+------+
1 row in set (0.00 sec)
```

## 14. collation_server copied from a MariaDB configuration
<a id="14-server-default-collation-setting"></a>

Settings moved from a MariaDB server to MySQL can include collation_server. MySQL checks the name when you set it and refuses it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1273 · collation_server copied from a MariaDB configuration
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as root · expect ERROR 1273
SET GLOBAL collation_server = 'utf8mb4_uca1400_ai_ci';

-- [2] Check the cause · run as root
SELECT @@global.character_set_server, @@global.collation_server;

-- [3] Fix: run the corrected statement · run as root · expect no error
SET GLOBAL collation_server = 'utf8mb4_0900_ai_ci';
SELECT @@global.collation_server;
```

Actual error output:

```
ERROR 1273 (HY000): Unknown collation: 'utf8mb4_uca1400_ai_ci'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+---------------------------+
| @@global.collation_server |
+---------------------------+
| utf8mb4_0900_ai_ci        |
+---------------------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1273](https://errorfixlab.96ssg.com/en/mysql-1273/). Outputs are copied from the verification run, not written by hand.
