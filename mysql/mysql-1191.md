# MySQL ERROR 1191 (HY000): Can't find FULLTEXT index matching the column list

MATCH() found no usable FULLTEXT index on exactly the columns you listed.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1191/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1191/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1191/)

## Causes

1. [No FULLTEXT index on the searched column](#1-match-without-fulltext-index)
2. [MATCH(title, body) but the index is only on title](#2-column-list-differs-from-index)
3. [MATCH(title) but the index is on (title, body)](#3-index-covers-more-columns)
4. [Two FULLTEXT indexes, one per column](#4-two-single-column-indexes)
5. [WHERE is fine, but the score in SELECT uses other columns](#5-score-uses-another-column-list)
6. [The column has an index, but an ordinary one](#6-plain-index-is-not-fulltext)
7. [Boolean search worked on MyISAM and broke after moving to InnoDB](#7-boolean-search-worked-on-myisam)
8. [The table was copied with CREATE TABLE ... AS SELECT](#8-table-copied-with-create-table-as-select)
9. [The FULLTEXT index is INVISIBLE](#9-fulltext-index-is-invisible)
10. [An index hint shuts out the FULLTEXT index in BOOLEAN MODE](#10-index-hint-in-boolean-mode)
11. [One of the joined tables has no FULLTEXT index](#11-joined-table-has-no-fulltext-index)
12. [A stored procedure still searches a column whose index was dropped](#12-procedure-fails-after-the-index-was-dropped)
13. [Searching a temporary table made from the real one](#13-searching-a-temporary-table)
14. [JSON text pulled into a generated column, without an index](#14-json-text-in-a-generated-column)

## 1. No FULLTEXT index on the searched column
<a id="1-match-without-fulltext-index"></a>

A search page used MATCH(title) AGAINST('database'), but the table only had a primary key. The query failed with ERROR 1191.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1191 · No FULLTEXT index on the searched column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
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
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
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

## 3. MATCH(title) but the index is on (title, body)
<a id="3-index-covers-more-columns"></a>

ft_all covers title and body together. It can't serve a search on title alone, even though title is its first column. The leftmost-prefix rule you know from normal indexes doesn't apply here.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1191 · MATCH(title) but the index is on (title, body)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE posts (id INT PRIMARY KEY, title VARCHAR(100), body TEXT, FULLTEXT INDEX ft_all (title, body));
INSERT INTO posts VALUES (1, 'Database backup', 'nightly job'), (2, 'Office move', 'the database server moves too');

-- [2] Reproduce · run as lab_a · expect ERROR 1191
SELECT id, title FROM posts WHERE MATCH(title) AGAINST('database');

-- [3] Check the cause · run as lab_a
SELECT index_name, index_type, is_visible, GROUP_CONCAT(column_name ORDER BY seq_in_index) AS columns
FROM information_schema.statistics
WHERE table_schema = DATABASE() AND table_name = 'posts'
GROUP BY index_name, index_type, is_visible;

-- [4] Fix · run as lab_a
ALTER TABLE posts ADD FULLTEXT INDEX ft_title (title);

-- [5] After the fix · run as lab_a · expect no error
SELECT id, title FROM posts WHERE MATCH(title) AGAINST('database');
SELECT id, title FROM posts WHERE MATCH(body, title) AGAINST('database') ORDER BY id;
```

Actual error output:

```
ERROR 1191 (HY000): Can't find FULLTEXT index matching the column list
```

After the fix:

```
+----+-----------------+
| id | title           |
+----+-----------------+
|  1 | Database backup |
+----+-----------------+
1 row in set (0.00 sec)

+----+-----------------+
| id | title           |
+----+-----------------+
|  1 | Database backup |
|  2 | Office move     |
+----+-----------------+
2 rows in set (0.00 sec)
```

## 4. Two FULLTEXT indexes, one per column
<a id="4-two-single-column-indexes"></a>

question and answer each have their own FULLTEXT index, but MATCH(question, answer) needs one index holding both. MySQL doesn't combine the two for you.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1191 · Two FULLTEXT indexes, one per column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE faq (id INT PRIMARY KEY, question VARCHAR(200), answer TEXT, FULLTEXT INDEX ft_q (question), FULLTEXT INDEX ft_a (answer));
INSERT INTO faq VALUES (1, 'How do I reset my password', 'Use the login page'), (2, 'Cannot sign in', 'Ask support to reset the password'), (3, 'Where is my invoice', 'See the billing menu');

-- [2] Reproduce · run as lab_a · expect ERROR 1191
SELECT id, question FROM faq WHERE MATCH(question, answer) AGAINST('password');

-- [3] Check the cause · run as lab_a
SELECT index_name, index_type, is_visible, GROUP_CONCAT(column_name ORDER BY seq_in_index) AS columns
FROM information_schema.statistics
WHERE table_schema = DATABASE() AND table_name = 'faq'
GROUP BY index_name, index_type, is_visible;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, question FROM faq
WHERE MATCH(question) AGAINST('password') OR MATCH(answer) AGAINST('password')
ORDER BY id;
```

Actual error output:

```
ERROR 1191 (HY000): Can't find FULLTEXT index matching the column list
```

After the fix:

```
+----+----------------------------+
| id | question                   |
+----+----------------------------+
|  1 | How do I reset my password |
|  2 | Cannot sign in             |
+----+----------------------------+
2 rows in set (0.00 sec)
```

## 5. WHERE is fine, but the score in SELECT uses other columns
<a id="5-score-uses-another-column-list"></a>

The WHERE clause matches ft_name_detail exactly. The error comes from MATCH(name) in the SELECT list, which was meant to rank by name only. Every MATCH() in the statement needs its own matching index.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1191 · WHERE is fine, but the score in SELECT uses other columns
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, name VARCHAR(100), detail TEXT, FULLTEXT INDEX ft_name_detail (name, detail));
INSERT INTO products VALUES (1, 'Steel bolt', 'zinc coated'), (2, 'Tool box', 'holds one bolt and one bolt cutter'), (3, 'Paint', 'white');

-- [2] Reproduce · run as lab_a · expect ERROR 1191
SELECT id, name, MATCH(name) AGAINST('bolt') AS score
FROM products
WHERE MATCH(name, detail) AGAINST('bolt')
ORDER BY score DESC;

-- [3] Check the cause · run as lab_a
SELECT index_name, index_type, is_visible, GROUP_CONCAT(column_name ORDER BY seq_in_index) AS columns
FROM information_schema.statistics
WHERE table_schema = DATABASE() AND table_name = 'products'
GROUP BY index_name, index_type, is_visible;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, name, MATCH(name, detail) AGAINST('bolt') > 0 AS has_score
FROM products
WHERE MATCH(name, detail) AGAINST('bolt')
ORDER BY MATCH(name, detail) AGAINST('bolt') DESC, id;
```

Actual error output:

```
ERROR 1191 (HY000): Can't find FULLTEXT index matching the column list
```

After the fix:

```
+----+------------+-----------+
| id | name       | has_score |
+----+------------+-----------+
|  2 | Tool box   |         1 |
|  1 | Steel bolt |         1 |
+----+------------+-----------+
2 rows in set (0.00 sec)
```

## 6. The column has an index, but an ordinary one
<a id="6-plain-index-is-not-fulltext"></a>

vendors.name is indexed by ix_name, so it looks ready for searching. That index is a BTREE, and MATCH() only accepts FULLTEXT.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1191 · The column has an index, but an ordinary one
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE vendors (id INT PRIMARY KEY, name VARCHAR(100), INDEX ix_name (name));
INSERT INTO vendors VALUES (1, 'Hanbit Steel Works'), (2, 'Blue Steel Trading'), (3, 'Seoul Paper');

-- [2] Reproduce · run as lab_a · expect ERROR 1191
SELECT id, name FROM vendors WHERE MATCH(name) AGAINST('steel');

-- [3] Check the cause · run as lab_a
SELECT index_name, index_type, is_visible, GROUP_CONCAT(column_name ORDER BY seq_in_index) AS columns
FROM information_schema.statistics
WHERE table_schema = DATABASE() AND table_name = 'vendors'
GROUP BY index_name, index_type, is_visible;

-- [4] Fix · run as lab_a
ALTER TABLE vendors ADD FULLTEXT INDEX ft_name (name);

-- [5] After the fix · run as lab_a · expect no error
SELECT id, name FROM vendors WHERE MATCH(name) AGAINST('steel') ORDER BY id;
```

Actual error output:

```
ERROR 1191 (HY000): Can't find FULLTEXT index matching the column list
```

After the fix:

```
+----+--------------------+
| id | name               |
+----+--------------------+
|  1 | Hanbit Steel Works |
|  2 | Blue Steel Trading |
+----+--------------------+
2 rows in set (0.00 sec)
```

## 7. Boolean search worked on MyISAM and broke after moving to InnoDB
<a id="7-boolean-search-worked-on-myisam"></a>

old_board never had a FULLTEXT index. On MyISAM, IN BOOLEAN MODE ran anyway; the setup output shows the row it found. After ALTER TABLE ... ENGINE=InnoDB the same query fails, so the engine change looks like the culprit. What's really missing is an index that InnoDB insists on.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1191 · Boolean search worked on MyISAM and broke after moving to InnoDB
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE old_board (id INT PRIMARY KEY, subject VARCHAR(100)) ENGINE=MyISAM;
INSERT INTO old_board VALUES (1, 'printer error'), (2, 'holiday notice');
SELECT id, subject FROM old_board WHERE MATCH(subject) AGAINST('+printer' IN BOOLEAN MODE);
ALTER TABLE old_board ENGINE=InnoDB;

-- [2] Reproduce · run as lab_a · expect ERROR 1191
SELECT id, subject FROM old_board WHERE MATCH(subject) AGAINST('+printer' IN BOOLEAN MODE);

-- [3] Check the cause · run as lab_a
SELECT t.table_name, t.engine, COUNT(s.index_name) AS fulltext_indexes
FROM information_schema.tables t
LEFT JOIN information_schema.statistics s
  ON s.table_schema = t.table_schema AND s.table_name = t.table_name AND s.index_type = 'FULLTEXT'
WHERE t.table_schema = DATABASE() AND t.table_name = 'old_board'
GROUP BY t.table_name, t.engine;

-- [4] Fix · run as lab_a
ALTER TABLE old_board ADD FULLTEXT INDEX ft_subject (subject);

-- [5] After the fix · run as lab_a · expect no error
SELECT id, subject FROM old_board WHERE MATCH(subject) AGAINST('+printer' IN BOOLEAN MODE);
```

Actual error output:

```
ERROR 1191 (HY000): Can't find FULLTEXT index matching the column list
```

After the fix:

```
+----+---------------+
| id | subject       |
+----+---------------+
|  1 | printer error |
+----+---------------+
1 row in set (0.00 sec)
```

## 8. The table was copied with CREATE TABLE ... AS SELECT
<a id="8-table-copied-with-create-table-as-select"></a>

notices_2026 has the same rows and columns as notices, but CREATE TABLE ... AS SELECT copies no indexes. The search works on the original and fails on the copy.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1191 · The table was copied with CREATE TABLE ... AS SELECT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE notices (id INT PRIMARY KEY, title VARCHAR(100), FULLTEXT INDEX ft_title (title));
INSERT INTO notices VALUES (1, 'Server maintenance'), (2, 'New cafeteria menu');
CREATE TABLE notices_2026 AS SELECT * FROM notices;

-- [2] Reproduce · run as lab_a · expect ERROR 1191
SELECT id, title FROM notices_2026 WHERE MATCH(title) AGAINST('maintenance');

-- [3] Check the cause · run as lab_a
SELECT table_name, index_name, index_type, column_name FROM information_schema.statistics
WHERE table_schema = DATABASE() AND table_name IN ('notices', 'notices_2026')
ORDER BY table_name, index_name;

-- [4] Fix · run as lab_a
DROP TABLE notices_2026;
CREATE TABLE notices_2026 LIKE notices;
INSERT INTO notices_2026 SELECT * FROM notices;

-- [5] After the fix · run as lab_a · expect no error
SELECT id, title FROM notices_2026 WHERE MATCH(title) AGAINST('maintenance');
```

Actual error output:

```
ERROR 1191 (HY000): Can't find FULLTEXT index matching the column list
```

After the fix:

```
+----+--------------------+
| id | title              |
+----+--------------------+
|  1 | Server maintenance |
+----+--------------------+
1 row in set (0.00 sec)
```

## 9. The FULLTEXT index is INVISIBLE
<a id="9-fulltext-index-is-invisible"></a>

ft_title exists on exactly the right column, but someone set it to INVISIBLE. For a normal index that only affects the query plan. For MATCH() it means the query stops working.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1191 · The FULLTEXT index is INVISIBLE
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE manuals (id INT PRIMARY KEY, title VARCHAR(100), FULLTEXT INDEX ft_title (title));
INSERT INTO manuals VALUES (1, 'Pump installation'), (2, 'Valve inspection');
ALTER TABLE manuals ALTER INDEX ft_title INVISIBLE;

-- [2] Reproduce · run as lab_a · expect ERROR 1191
SELECT id, title FROM manuals WHERE MATCH(title) AGAINST('pump');

-- [3] Check the cause · run as lab_a
SELECT index_name, index_type, is_visible, GROUP_CONCAT(column_name ORDER BY seq_in_index) AS columns
FROM information_schema.statistics
WHERE table_schema = DATABASE() AND table_name = 'manuals'
GROUP BY index_name, index_type, is_visible;

-- [4] Fix · run as lab_a
ALTER TABLE manuals ALTER INDEX ft_title VISIBLE;

-- [5] After the fix · run as lab_a · expect no error
SELECT id, title FROM manuals WHERE MATCH(title) AGAINST('pump');
```

Actual error output:

```
ERROR 1191 (HY000): Can't find FULLTEXT index matching the column list
```

After the fix:

```
+----+-------------------+
| id | title             |
+----+-------------------+
|  1 | Pump installation |
+----+-------------------+
1 row in set (0.00 sec)
```

## 10. An index hint shuts out the FULLTEXT index in BOOLEAN MODE
<a id="10-index-hint-in-boolean-mode"></a>

ft_memo is there and visible. The query says USE INDEX (PRIMARY), though, and IN BOOLEAN MODE obeys that hint, so MySQL acts as if ft_memo didn't exist.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1191 · An index hint shuts out the FULLTEXT index in BOOLEAN MODE
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE tickets (id INT PRIMARY KEY, memo VARCHAR(200), FULLTEXT INDEX ft_memo (memo));
INSERT INTO tickets VALUES (1, 'network cable replaced'), (2, 'monitor broken');

-- [2] Reproduce · run as lab_a · expect ERROR 1191
SELECT id, memo FROM tickets USE INDEX (PRIMARY)
WHERE MATCH(memo) AGAINST('+network' IN BOOLEAN MODE);

-- [3] Check the cause · run as lab_a
SELECT index_name, index_type, column_name FROM information_schema.statistics
WHERE table_schema = DATABASE() AND table_name = 'tickets';
SELECT id, memo FROM tickets USE INDEX (PRIMARY) WHERE MATCH(memo) AGAINST('network');

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, memo FROM tickets
WHERE MATCH(memo) AGAINST('+network' IN BOOLEAN MODE);
```

Actual error output:

```
ERROR 1191 (HY000): Can't find FULLTEXT index matching the column list
```

After the fix:

```
+----+------------------------+
| id | memo                   |
+----+------------------------+
|  1 | network cable replaced |
+----+------------------------+
1 row in set (0.00 sec)
```

## 11. One of the joined tables has no FULLTEXT index
<a id="11-joined-table-has-no-fulltext-index"></a>

The query searches the order memo and the customer name. orders.memo has an index, customers.name doesn't, and the message doesn't say which MATCH() failed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1191 · One of the joined tables has no FULLTEXT index
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(100));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, memo TEXT, FULLTEXT INDEX ft_memo (memo));
INSERT INTO customers VALUES (1, 'Green Farm'), (2, 'City Hotel');
INSERT INTO orders VALUES (10, 1, 'deliver before noon'), (11, 2, 'green label boxes'), (12, 2, 'call first');

-- [2] Reproduce · run as lab_a · expect ERROR 1191
SELECT o.id, c.name, o.memo FROM orders o JOIN customers c ON c.id = o.customer_id
WHERE MATCH(o.memo) AGAINST('green') OR MATCH(c.name) AGAINST('green');

-- [3] Check the cause · run as lab_a
SELECT table_name, index_name, index_type, column_name FROM information_schema.statistics
WHERE table_schema = DATABASE() AND table_name IN ('orders', 'customers')
ORDER BY table_name, index_name;

-- [4] Fix · run as lab_a
ALTER TABLE customers ADD FULLTEXT INDEX ft_name (name);

-- [5] After the fix · run as lab_a · expect no error
SELECT o.id, c.name, o.memo FROM orders o JOIN customers c ON c.id = o.customer_id
WHERE MATCH(o.memo) AGAINST('green') OR MATCH(c.name) AGAINST('green')
ORDER BY o.id;
```

Actual error output:

```
ERROR 1191 (HY000): Can't find FULLTEXT index matching the column list
```

After the fix:

```
+----+------------+---------------------+
| id | name       | memo                |
+----+------------+---------------------+
| 10 | Green Farm | deliver before noon |
| 11 | City Hotel | green label boxes   |
+----+------------+---------------------+
2 rows in set (0.00 sec)
```

## 12. A stored procedure still searches a column whose index was dropped
<a id="12-procedure-fails-after-the-index-was-dropped"></a>

find_docs worked until ft_title was dropped. Dropping the index raised no warning about the procedure; the error appears only at the next CALL.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1191 · A stored procedure still searches a column whose index was dropped
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE docs (id INT PRIMARY KEY, title VARCHAR(100), FULLTEXT INDEX ft_title (title));
INSERT INTO docs VALUES (1, 'Travel expense form'), (2, 'Vacation request');
CREATE PROCEDURE find_docs(IN word VARCHAR(50))
  SELECT id, title FROM docs WHERE MATCH(title) AGAINST(word);
CALL find_docs('expense');
ALTER TABLE docs DROP INDEX ft_title;

-- [2] Reproduce · run as lab_a · expect ERROR 1191
CALL find_docs('expense');

-- [3] Check the cause · run as lab_a
SELECT routine_name, routine_definition FROM information_schema.routines
WHERE routine_schema = DATABASE() AND routine_definition LIKE '%MATCH%';
SELECT index_name, index_type, column_name FROM information_schema.statistics
WHERE table_schema = DATABASE() AND table_name = 'docs';

-- [4] Fix · run as lab_a
ALTER TABLE docs ADD FULLTEXT INDEX ft_title (title);

-- [5] After the fix · run as lab_a · expect no error
CALL find_docs('expense');
```

Actual error output:

```
ERROR 1191 (HY000): Can't find FULLTEXT index matching the column list
```

After the fix:

```
+----+---------------------+
| id | title               |
+----+---------------------+
|  1 | Travel expense form |
+----+---------------------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 13. Searching a temporary table made from the real one
<a id="13-searching-a-temporary-table"></a>

Narrowing the rows into recent first and searching them afterwards seems efficient, but the temporary table has no FULLTEXT index. Adding one isn't an option either: in a separate run, InnoDB refused it with ERROR 1796, Cannot create FULLTEXT index on temporary InnoDB table.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1191 · Searching a temporary table made from the real one
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE mails (id INT PRIMARY KEY, sent_on DATE, subject VARCHAR(100), FULLTEXT INDEX ft_subject (subject));
INSERT INTO mails VALUES (1, '2026-11-20', 'Contract draft'), (2, '2026-12-10', 'Contract signed'), (3, '2026-12-12', 'Year end party');

-- [2] Reproduce · run as lab_a · expect ERROR 1191
CREATE TEMPORARY TABLE recent AS SELECT * FROM mails WHERE sent_on >= '2026-12-01';
SELECT id, subject FROM recent WHERE MATCH(subject) AGAINST('contract');

-- [3] Check the cause · run as lab_a
SELECT index_name, index_type, column_name FROM information_schema.statistics
WHERE table_schema = DATABASE() AND table_name = 'mails';
CREATE TEMPORARY TABLE recent AS SELECT * FROM mails WHERE sent_on >= '2026-12-01';
SHOW INDEX FROM recent;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TEMPORARY TABLE recent AS
  SELECT * FROM mails
  WHERE sent_on >= '2026-12-01' AND MATCH(subject) AGAINST('contract');
SELECT id, subject FROM recent;
```

Actual error output:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

ERROR 1191 (HY000): Can't find FULLTEXT index matching the column list
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
Records: 1  Duplicates: 0  Warnings: 0

+----+-----------------+
| id | subject         |
+----+-----------------+
|  2 | Contract signed |
+----+-----------------+
1 row in set (0.00 sec)
```

## 14. JSON text pulled into a generated column, without an index
<a id="14-json-text-in-a-generated-column"></a>

To search inside payload, the table exposes $.message as the generated column message. That gives MATCH() a text column, but it still needs a FULLTEXT index.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1191 · JSON text pulled into a generated column, without an index
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE events (id INT PRIMARY KEY, payload JSON,
  message VARCHAR(200) AS (payload->>'$.message') STORED);
INSERT INTO events (id, payload) VALUES (1, '{"message": "disk almost full"}'), (2, '{"message": "login ok"}');

-- [2] Reproduce · run as lab_a · expect ERROR 1191
SELECT id, message FROM events WHERE MATCH(message) AGAINST('disk');

-- [3] Check the cause · run as lab_a
SELECT column_name, data_type, extra, column_key FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'events' ORDER BY ordinal_position;

-- [4] Fix · run as lab_a
ALTER TABLE events ADD FULLTEXT INDEX ft_message (message);

-- [5] After the fix · run as lab_a · expect no error
SELECT id, message FROM events WHERE MATCH(message) AGAINST('disk');
```

Actual error output:

```
ERROR 1191 (HY000): Can't find FULLTEXT index matching the column list
```

After the fix:

```
+----+------------------+
| id | message          |
+----+------------------+
|  1 | disk almost full |
+----+------------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1191](https://errorfixlab.96ssg.com/en/mysql-1191/). Outputs are copied from the verification run, not written by hand.
