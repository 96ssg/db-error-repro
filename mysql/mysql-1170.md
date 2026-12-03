# MySQL ERROR 1170 (42000): BLOB/TEXT column used in key specification without a key length

An index, primary key or unique key was put on a TEXT or BLOB column without a prefix length.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1170/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1170/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1170/)

## Causes

1. [Normal index on a TEXT column](#1-index-on-text)
2. [TEXT column as PRIMARY KEY](#2-primary-key-on-text)
3. [UNIQUE key on a BLOB column (hash)](#3-unique-on-blob)

## 1. Normal index on a TEXT column
<a id="1-index-on-text"></a>

posts.title is TEXT. CREATE INDEX idx_posts_title ON posts (title) failed with ERROR 1170 for 'title'. information_schema.columns showed data_type text.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1170 · Normal index on a TEXT column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE posts (id INT PRIMARY KEY, title TEXT, body TEXT);

-- [2] Reproduce · run as lab_a · expect ERROR 1170
CREATE INDEX idx_posts_title ON posts (title);

-- [3] Check · run as lab_a
SELECT column_name, data_type FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'posts' ORDER BY ordinal_position;

-- [4] After the fix · run as lab_a · expect no error
CREATE INDEX idx_posts_title ON posts (title(100));
SHOW INDEX FROM posts WHERE Key_name = 'idx_posts_title';
```

Actual error output:

```
ERROR 1170 (42000): BLOB/TEXT column 'title' used in key specification without a key length
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0

+-------+------------+-----------------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
| Table | Non_unique | Key_name        | Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
+-------+------------+-----------------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
| posts |          1 | idx_posts_title |            1 | title       | A         |           0 |      100 |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
+-------+------------+-----------------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
1 row in set (0.01 sec)
```

## 2. TEXT column as PRIMARY KEY
<a id="2-primary-key-on-text"></a>

CREATE TABLE api_tokens (token TEXT PRIMARY KEY, ...) failed with ERROR 1170 for 'token'. A prefix would make the key unique only on the first N characters, so a fixed-size type fits better.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1170 · TEXT column as PRIMARY KEY
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1170
CREATE TABLE api_tokens (token TEXT PRIMARY KEY, user_id INT);

-- [2] Check · run as lab_a
SELECT CHAR_LENGTH(SHA2('token-1', 256)) AS sha256_hex_len;

-- [3] After the fix · run as lab_a · expect no error
CREATE TABLE api_tokens (token VARCHAR(255) PRIMARY KEY, user_id INT);
```

Actual error output:

```
ERROR 1170 (42000): BLOB/TEXT column 'token' used in key specification without a key length
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)
```

## 3. UNIQUE key on a BLOB column (hash)
<a id="3-unique-on-blob"></a>

content_hash is BLOB. ALTER TABLE files ADD UNIQUE KEY uk_files_hash (content_hash) failed with ERROR 1170.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1170 · UNIQUE key on a BLOB column (hash)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE files (id INT PRIMARY KEY, content_hash BLOB);

-- [2] Reproduce · run as lab_a · expect ERROR 1170
ALTER TABLE files ADD UNIQUE KEY uk_files_hash (content_hash);

-- [3] Check · run as lab_a
SELECT LENGTH(UNHEX(SHA2('hello', 256))) AS sha256_bytes;

-- [4] After the fix · run as lab_a · expect no error
ALTER TABLE files MODIFY content_hash VARBINARY(32);
ALTER TABLE files ADD UNIQUE KEY uk_files_hash (content_hash);
```

Actual error output:

```
ERROR 1170 (42000): BLOB/TEXT column 'content_hash' used in key specification without a key length
```

After the fix:

```
Query OK, 0 rows affected (0.04 sec)
Records: 0  Duplicates: 0  Warnings: 0

Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0
```

---
Source: [ErrorFixLab — 1170](https://errorfixlab.96ssg.com/en/mysql-1170/). Outputs are copied from the verification run, not written by hand.
