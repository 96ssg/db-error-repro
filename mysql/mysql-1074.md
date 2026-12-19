# MySQL ERROR 1074 (42000): Column length too big for column 'body' (max = 16383); use BLOB or TEXT instead

A VARCHAR or CHAR column was declared longer than MySQL allows for that type and character set.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1074/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1074/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1074/)

## Causes

1. [VARCHAR(20000) in a utf8mb4 table](#1-varchar-over-limit-utf8mb4)
2. [CHAR longer than 255](#2-char-over-255)
3. [ALTER TABLE MODIFY to enlarge an existing column](#3-alter-modify-enlarge)

## 1. VARCHAR(20000) in a utf8mb4 table
<a id="1-varchar-over-limit-utf8mb4"></a>

The message says max = 16383, the utf8mb4 limit for VARCHAR.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1074 · VARCHAR(20000) in a utf8mb4 table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1074
CREATE TABLE posts (id INT PRIMARY KEY, body VARCHAR(20000)) CHARACTER SET utf8mb4;

-- [2] Fix · run as lab_a
CREATE TABLE posts (id INT PRIMARY KEY, body TEXT) CHARACTER SET utf8mb4;

-- [3] After the fix · run as lab_a · expect no error
SELECT column_name, data_type, character_maximum_length
FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'posts' ORDER BY ordinal_position;
```

Actual error output:

```
ERROR 1074 (42000): Column length too big for column 'body' (max = 16383); use BLOB or TEXT instead
```

After the fix:

```
+-------------+-----------+--------------------------+
| COLUMN_NAME | DATA_TYPE | CHARACTER_MAXIMUM_LENGTH |
+-------------+-----------+--------------------------+
| id          | int       |                     NULL |
| body        | text      |                    65535 |
+-------------+-----------+--------------------------+
2 rows in set (0.00 sec)
```

## 2. CHAR longer than 255
<a id="2-char-over-255"></a>

Here the message says max = 255: the limit for CHAR, whatever the character set.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1074 · CHAR longer than 255
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1074
CREATE TABLE customers (id INT PRIMARY KEY, address CHAR(300));

-- [2] Fix · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, address VARCHAR(300));

-- [3] After the fix · run as lab_a · expect no error
SELECT column_name, data_type, character_maximum_length
FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'customers' ORDER BY ordinal_position;
```

Actual error output:

```
ERROR 1074 (42000): Column length too big for column 'address' (max = 255); use BLOB or TEXT instead
```

After the fix:

```
+-------------+-----------+--------------------------+
| COLUMN_NAME | DATA_TYPE | CHARACTER_MAXIMUM_LENGTH |
+-------------+-----------+--------------------------+
| id          | int       |                     NULL |
| address     | varchar   |                      300 |
+-------------+-----------+--------------------------+
2 rows in set (0.00 sec)
```

## 3. ALTER TABLE MODIFY to enlarge an existing column
<a id="3-alter-modify-enlarge"></a>

Enlarging content from VARCHAR(4000) to VARCHAR(30000) hits the same 16383 limit.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1074 · ALTER TABLE MODIFY to enlarge an existing column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE notices (id INT PRIMARY KEY, content VARCHAR(4000)) CHARACTER SET utf8mb4;
INSERT INTO notices VALUES (1, 'hello');

-- [2] Reproduce · run as lab_a · expect ERROR 1074
ALTER TABLE notices MODIFY content VARCHAR(30000);

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, character_set_name, character_maximum_length
FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'notices' AND column_name = 'content';

-- [4] Fix · run as lab_a
ALTER TABLE notices MODIFY content MEDIUMTEXT;

-- [5] After the fix · run as lab_a · expect no error
SELECT id, content FROM notices;
```

Actual error output:

```
ERROR 1074 (42000): Column length too big for column 'content' (max = 16383); use BLOB or TEXT instead
```

After the fix:

```
+----+---------+
| id | content |
+----+---------+
|  1 | hello   |
+----+---------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1074](https://errorfixlab.96ssg.com/en/mysql-1074/). Outputs are copied from the verification run, not written by hand.
