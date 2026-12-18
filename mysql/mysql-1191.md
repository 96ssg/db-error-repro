# MySQL ERROR 1191 (HY000): Can't find FULLTEXT index matching the column list

MATCH() needs a FULLTEXT index on exactly the same columns.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1191/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1191/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1191/)

## Causes

1. [No FULLTEXT index on the searched column](#1-match-without-fulltext-index)
2. [MATCH(title, body) but the index is only on title](#2-column-list-differs-from-index)

## 1. No FULLTEXT index on the searched column
<a id="1-match-without-fulltext-index"></a>

A search page used MATCH(title) AGAINST('database'), but the table only had a primary key. The query failed with ERROR 1191.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1191 · No FULLTEXT index on the searched column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE article (id INT PRIMARY KEY, title VARCHAR(100), body TEXT);
INSERT INTO article VALUES (1, 'MySQL database tuning', 'buffer pool and index'), (2, 'Network basics', 'routing and switching'), (3, 'Backup guide', 'restore the database from dump');

-- [2] Reproduce · run as lab_a · expect ERROR 1191
SELECT id, title FROM article WHERE MATCH(title) AGAINST('database');

-- [3] Check the cause · run as lab_a
SELECT INDEX_NAME, INDEX_TYPE, COLUMN_NAME FROM information_schema.statistics
WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'article' ORDER BY INDEX_NAME, SEQ_IN_INDEX;

-- [4] Fix · run as lab_a
ALTER TABLE article ADD FULLTEXT INDEX ft_title (title);

-- [5] After the fix · run as lab_a · expect no error
SELECT id, title FROM article WHERE MATCH(title) AGAINST('database');
```

Actual error output:

```
ERROR 1191 (HY000): Can't find FULLTEXT index matching the column list
```

After the fix:

```
+----+-----------------------+
| id | title                 |
+----+-----------------------+
|  1 | MySQL database tuning |
+----+-----------------------+
1 row in set (0.00 sec)
```

## 2. MATCH(title, body) but the index is only on title
<a id="2-column-list-differs-from-index"></a>

To search the body too, the query was changed to MATCH(title, body). The existing index ft_title covers only title, so the list didn't match and it failed with ERROR 1191.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1191 · MATCH(title, body) but the index is only on title
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE article (id INT PRIMARY KEY, title VARCHAR(100), body TEXT, FULLTEXT INDEX ft_title (title));
INSERT INTO article VALUES (1, 'MySQL database tuning', 'buffer pool and index'), (2, 'Network basics', 'routing and switching'), (3, 'Backup guide', 'restore the database from dump');

-- [2] Reproduce · run as lab_a · expect ERROR 1191
SELECT id, title FROM article WHERE MATCH(title, body) AGAINST('database');

-- [3] Check the cause · run as lab_a
SELECT INDEX_NAME, INDEX_TYPE, COLUMN_NAME FROM information_schema.statistics
WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'article' ORDER BY INDEX_NAME, SEQ_IN_INDEX;

-- [4] Fix · run as lab_a
ALTER TABLE article ADD FULLTEXT INDEX ft_title_body (title, body);

-- [5] After the fix · run as lab_a · expect no error
SELECT id, title FROM article WHERE MATCH(title, body) AGAINST('database') ORDER BY id;
```

Actual error output:

```
ERROR 1191 (HY000): Can't find FULLTEXT index matching the column list
```

After the fix:

```
+----+-----------------------+
| id | title                 |
+----+-----------------------+
|  1 | MySQL database tuning |
|  3 | Backup guide          |
+----+-----------------------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1191](https://errorfixlab.96ssg.com/en/mysql-1191/). Outputs are copied from the verification run, not written by hand.
