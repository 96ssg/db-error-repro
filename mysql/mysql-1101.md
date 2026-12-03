# MySQL ERROR 1101 (42000): BLOB, TEXT, GEOMETRY or JSON column can't have a default value

A TEXT, BLOB or JSON column was given a plain literal as its DEFAULT.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1101/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1101/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1101/)

## Causes

1. [TEXT column with DEFAULT ''](#1-text-literal-default)
2. [JSON column with DEFAULT '{}'](#2-json-literal-default)
3. [ALTER TABLE ADD COLUMN TEXT with a default](#3-alter-add-blob-default)

## 1. TEXT column with DEFAULT ''
<a id="1-text-literal-default"></a>

body TEXT NOT NULL DEFAULT '' in CREATE TABLE failed with ERROR 1101 for column body.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1101 · TEXT column with DEFAULT ''
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1101
CREATE TABLE posts (
  id INT PRIMARY KEY,
  body TEXT NOT NULL DEFAULT ''
);

-- [2] Check · run as lab_a
SELECT VERSION();

-- [3] After the fix · run as lab_a · expect no error
CREATE TABLE posts (
  id INT PRIMARY KEY,
  body TEXT NOT NULL DEFAULT ('')
);
INSERT INTO posts (id) VALUES (1);
SELECT id, body = '' AS is_empty FROM posts;
```

Actual error output:

```
ERROR 1101 (42000): BLOB, TEXT, GEOMETRY or JSON column 'body' can't have a default value
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

Query OK, 1 row affected (0.00 sec)

+----+----------+
| id | is_empty |
+----+----------+
|  1 |        1 |
+----+----------+
1 row in set (0.00 sec)
```

## 2. JSON column with DEFAULT '{}'
<a id="2-json-literal-default"></a>

prefs JSON DEFAULT '{}' failed with the same ERROR 1101 for column prefs. The '{}' is valid JSON; the problem is that it is a literal default.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1101 · JSON column with DEFAULT '{}'
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1101
CREATE TABLE users (
  id INT PRIMARY KEY,
  prefs JSON DEFAULT '{}'
);

-- [2] Check · run as lab_a
SELECT JSON_OBJECT() AS empty_object;

-- [3] After the fix · run as lab_a · expect no error
CREATE TABLE users (
  id INT PRIMARY KEY,
  prefs JSON DEFAULT (JSON_OBJECT())
);
INSERT INTO users (id) VALUES (1);
SELECT id, prefs FROM users;
```

Actual error output:

```
ERROR 1101 (42000): BLOB, TEXT, GEOMETRY or JSON column 'prefs' can't have a default value
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

Query OK, 1 row affected (0.01 sec)

+----+-------+
| id | prefs |
+----+-------+
|  1 | {}    |
+----+-------+
1 row in set (0.00 sec)
```

## 3. ALTER TABLE ADD COLUMN TEXT with a default
<a id="3-alter-add-blob-default"></a>

Adding a column to an existing table hits the same check. ALTER TABLE products ADD COLUMN memo TEXT DEFAULT 'none'; failed, and information_schema.columns showed only id and name, so nothing was added.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1101 · ALTER TABLE ADD COLUMN TEXT with a default
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, name VARCHAR(20));
INSERT INTO products VALUES (1, 'Pen');

-- [2] Reproduce · run as lab_a · expect ERROR 1101
ALTER TABLE products ADD COLUMN memo TEXT DEFAULT 'none';

-- [3] Check · run as lab_a
SELECT column_name, column_type FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'products';

-- [4] After the fix · run as lab_a · expect no error
ALTER TABLE products ADD COLUMN memo TEXT DEFAULT ('none');
SELECT id, name, memo FROM products;
```

Actual error output:

```
ERROR 1101 (42000): BLOB, TEXT, GEOMETRY or JSON column 'memo' can't have a default value
```

After the fix:

```
Query OK, 1 row affected (0.04 sec)
Records: 1  Duplicates: 0  Warnings: 0

+----+------+------+
| id | name | memo |
+----+------+------+
|  1 | Pen  | none |
+----+------+------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1101](https://errorfixlab.96ssg.com/en/mysql-1101/). Outputs are copied from the verification run, not written by hand.
