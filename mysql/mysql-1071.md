# MySQL ERROR 1071 (42000): Specified key was too long; max key length is 3072 bytes

An index key needs more bytes than the table allows. In utf8mb4, each character counts as 4 bytes.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2027-01-02

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1071/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1071/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1071/)

## Causes

1. [Index on a long utf8mb4 VARCHAR column](#1-utf8mb4-varchar-too-long)
2. [UNIQUE key on a long URL](#2-unique-on-a-long-url)
3. [Widening a column that already has an index](#3-widen-an-indexed-column)
4. [Two columns add up past 3072 bytes](#4-composite-index-too-long)
5. [Four VARCHAR(255) columns in one index](#5-four-varchar-255-columns)
6. [Adding tenant_id to a key that was already full](#6-tenant-id-added-to-unique-key)
7. [Adding the partition column to the primary key](#7-partition-column-added-to-primary-key)
8. [Long text key as the PRIMARY KEY](#8-varchar-primary-key)
9. [TEXT prefix length is in characters, not bytes](#9-text-prefix-counted-in-characters)
10. [Generated column from JSON declared too long](#10-generated-column-from-json)
11. [The same script worked in a latin1 database](#11-script-from-a-latin1-database)
12. [CONVERT TO utf8mb4 makes the index longer](#12-convert-utf8mb3-to-utf8mb4)
13. [utf8mb4 conversion on a ROW_FORMAT=COMPACT table](#13-utf8mb4-convert-on-a-compact-table)
14. [CREATE TABLE says ROW_FORMAT=COMPACT](#14-row-format-compact-767)
15. [One old table is still COMPACT](#15-old-table-is-still-compact)
16. [The row format has to stay: use VARCHAR(191)](#16-varchar-191-when-the-row-format-must-stay)
17. [Importing an old dump after switching it to utf8mb4](#17-dump-import-stops-at-compact)
18. [ENGINE=MyISAM allows only 1000 bytes](#18-myisam-varchar-255)
19. [The server default engine is MyISAM](#19-default-storage-engine-is-myisam)
20. [It worked on staging, where strict mode is off](#20-worked-on-a-server-without-strict-mode)
21. [Turning strict mode off does not help a UNIQUE key](#21-strict-mode-off-does-not-help-unique)

## 1. Index on a long utf8mb4 VARCHAR column
<a id="1-utf8mb4-varchar-too-long"></a>

pages.url is VARCHAR(1000). In utf8mb4 MySQL reserves 4 bytes for every character, so the index key is 4000 bytes.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1071 · Index on a long utf8mb4 VARCHAR column
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE pages (id INT PRIMARY KEY, url VARCHAR(1000)) DEFAULT CHARSET=utf8mb4;

-- [2] Reproduce · run as lab_a · expect ERROR 1071
CREATE INDEX ix_pages_url ON pages (url);

-- [3] Check the cause · run as lab_a
SELECT column_name, character_maximum_length AS chars, character_octet_length AS bytes FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'pages' AND column_name IN ('url') ORDER BY ordinal_position;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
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
1 row in set (0.01 sec)
```

## 2. UNIQUE key on a long URL
<a id="2-unique-on-a-long-url"></a>

The URL must be unique, but VARCHAR(2000) is 8000 bytes. A prefix is the wrong fix here: two URLs that start the same would be rejected as duplicates.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1071 · UNIQUE key on a long URL
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE links (id INT AUTO_INCREMENT PRIMARY KEY, url VARCHAR(2000) NOT NULL);
INSERT INTO links (url) VALUES ('https://shop.example/item/1'), ('https://shop.example/item/2');

-- [2] Reproduce · run as lab_a · expect ERROR 1071
ALTER TABLE links ADD UNIQUE KEY uk_url (url);

-- [3] Check the cause · run as lab_a
SELECT column_name, character_maximum_length AS chars, character_octet_length AS bytes FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'links' AND column_name IN ('url') ORDER BY ordinal_position;
SELECT COUNT(*) AS total, COUNT(DISTINCT url) AS different_urls FROM links;

-- [4] Fix · run as lab_a
ALTER TABLE links
  ADD url_hash BINARY(32) AS (UNHEX(SHA2(url, 256))) STORED,
  ADD UNIQUE KEY uk_url_hash (url_hash);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO links (url) VALUES ('https://shop.example/item/3');
SELECT id, url, LEFT(HEX(url_hash), 12) AS hash_start FROM links WHERE url_hash = UNHEX(SHA2('https://shop.example/item/3', 256));
```

Actual error output:

```
ERROR 1071 (42000): Specified key was too long; max key length is 3072 bytes
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+-----------------------------+--------------+
| id | url                         | hash_start   |
+----+-----------------------------+--------------+
|  3 | https://shop.example/item/3 | 3D97DDBA3EDD |
+----+-----------------------------+--------------+
1 row in set (0.00 sec)
```

## 3. Widening a column that already has an index
<a id="3-widen-an-indexed-column"></a>

The ALTER only changes referer from VARCHAR(255) to VARCHAR(2000). The index on it grows with it, to 8000 bytes, so the whole ALTER is refused.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1071 · Widening a column that already has an index
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE visits (id INT PRIMARY KEY, referer VARCHAR(255), KEY ix_referer (referer));
INSERT INTO visits VALUES (1, 'https://search.example/?q=mysql');

-- [2] Reproduce · run as lab_a · expect ERROR 1071
ALTER TABLE visits MODIFY referer VARCHAR(2000);

-- [3] Check the cause · run as lab_a
SELECT index_name, seq_in_index, column_name, sub_part FROM information_schema.statistics WHERE table_schema = 'lab_a' AND table_name = 'visits';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE visits
  MODIFY referer VARCHAR(2000),
  DROP INDEX ix_referer,
  ADD INDEX ix_referer (referer(100));
SHOW CREATE TABLE visits\G
```

Actual error output:

```
ERROR 1071 (42000): Specified key was too long; max key length is 3072 bytes
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)
Records: 0  Duplicates: 0  Warnings: 0

*************************** 1. row ***************************
       Table: visits
Create Table: CREATE TABLE `visits` (
  `id` int NOT NULL,
  `referer` varchar(2000) DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `ix_referer` (`referer`(100))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci
1 row in set (0.00 sec)
```

## 4. Two columns add up past 3072 bytes
<a id="4-composite-index-too-long"></a>

city and street would each fit on their own. In one key their bytes are added together.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1071 · Two columns add up past 3072 bytes
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE addresses (id INT PRIMARY KEY, city VARCHAR(500), street VARCHAR(500)) DEFAULT CHARSET=utf8mb4;

-- [2] Reproduce · run as lab_a · expect ERROR 1071
ALTER TABLE addresses ADD UNIQUE KEY uk_city_street (city, street);

-- [3] Check the cause · run as lab_a
SELECT column_name, character_maximum_length AS chars, character_octet_length AS bytes FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'addresses' AND column_name IN ('city', 'street') ORDER BY ordinal_position;

-- [4] Fix · run as lab_a
ALTER TABLE addresses MODIFY city VARCHAR(100), MODIFY street VARCHAR(300);

-- [5] After the fix · run as lab_a · expect no error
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

## 5. Four VARCHAR(255) columns in one index
<a id="5-four-varchar-255-columns"></a>

Each column has the usual VARCHAR(255). Three of them fit in a key, the fourth does not.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1071 · Four VARCHAR(255) columns in one index
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE access_log (id INT PRIMARY KEY, host VARCHAR(255), app VARCHAR(255), path VARCHAR(255), agent VARCHAR(255));

-- [2] Reproduce · run as lab_a · expect ERROR 1071
CREATE INDEX ix_search ON access_log (host, app, path, agent);

-- [3] Check the cause · run as lab_a
SELECT COUNT(*) AS columns_in_key, SUM(character_octet_length) AS key_bytes FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'access_log' AND column_name IN ('host', 'app', 'path', 'agent');

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE INDEX ix_search ON access_log (host, app, path);
EXPLAIN SELECT * FROM access_log WHERE host = 'web1' AND app = 'shop' AND path = '/cart' AND agent = 'curl';
```

Actual error output:

```
ERROR 1071 (42000): Specified key was too long; max key length is 3072 bytes
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0

+----+-------------+------------+------------+------+---------------+-----------+---------+-------------------+------+----------+-------------+
| id | select_type | table      | partitions | type | possible_keys | key       | key_len | ref               | rows | filtered | Extra       |
+----+-------------+------------+------------+------+---------------+-----------+---------+-------------------+------+----------+-------------+
|  1 | SIMPLE      | access_log | NULL       | ref  | ix_search     | ix_search | 3069    | const,const,const |    1 |   100.00 | Using where |
+----+-------------+------------+------------+------+---------------+-----------+---------+-------------------+------+----------+-------------+
1 row in set, 1 warning (0.00 sec)
```

## 6. Adding tenant_id to a key that was already full
<a id="6-tenant-id-added-to-unique-key"></a>

code is VARCHAR(768), which is exactly 3072 bytes, so its own unique key worked. Adding an 8-byte BIGINT in front pushes it over.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1071 · Adding tenant_id to a key that was already full
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE coupons (id INT PRIMARY KEY, tenant_id BIGINT NOT NULL, code VARCHAR(768) NOT NULL, UNIQUE KEY uk_code (code));
INSERT INTO coupons VALUES (1, 10, 'NEWYEAR-2027'), (2, 10, 'SPRING-SALE');

-- [2] Reproduce · run as lab_a · expect ERROR 1071
ALTER TABLE coupons DROP INDEX uk_code, ADD UNIQUE KEY uk_tenant_code (tenant_id, code);

-- [3] Check the cause · run as lab_a
SELECT column_name, character_maximum_length AS chars, character_octet_length AS bytes FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'coupons' ORDER BY ordinal_position;
SELECT MAX(CHAR_LENGTH(code)) AS longest_code FROM coupons;

-- [4] Fix · run as lab_a
ALTER TABLE coupons MODIFY code VARCHAR(100) NOT NULL;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE coupons DROP INDEX uk_code, ADD UNIQUE KEY uk_tenant_code (tenant_id, code);
```

Actual error output:

```
ERROR 1071 (42000): Specified key was too long; max key length is 3072 bytes
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)
Records: 0  Duplicates: 0  Warnings: 0
```

## 7. Adding the partition column to the primary key
<a id="7-partition-column-added-to-primary-key"></a>

To partition by ship_date, the date has to be part of the primary key. doc_no is VARCHAR(768) and already fills the key, so there is no room for a DATE.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1071 · Adding the partition column to the primary key
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE shipments (doc_no VARCHAR(768) NOT NULL PRIMARY KEY, ship_date DATE NOT NULL);
INSERT INTO shipments VALUES ('SH-2026-0001', '2026-12-30'), ('SH-2027-0001', '2027-01-02');

-- [2] Reproduce · run as lab_a · expect ERROR 1071
ALTER TABLE shipments DROP PRIMARY KEY, ADD PRIMARY KEY (doc_no, ship_date);

-- [3] Check the cause · run as lab_a
SELECT column_name, character_maximum_length AS chars, character_octet_length AS bytes FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'shipments' ORDER BY ordinal_position;
SELECT MAX(CHAR_LENGTH(doc_no)) AS longest_doc_no FROM shipments;

-- [4] Fix · run as lab_a
ALTER TABLE shipments MODIFY doc_no VARCHAR(30) NOT NULL;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE shipments DROP PRIMARY KEY, ADD PRIMARY KEY (doc_no, ship_date);
ALTER TABLE shipments PARTITION BY RANGE COLUMNS (ship_date) (
  PARTITION p2026 VALUES LESS THAN ('2027-01-01'),
  PARTITION pmax VALUES LESS THAN (MAXVALUE)
);
SELECT doc_no, ship_date FROM shipments PARTITION (pmax);
```

Actual error output:

```
ERROR 1071 (42000): Specified key was too long; max key length is 3072 bytes
```

After the fix:

```
Query OK, 0 rows affected (0.03 sec)
Records: 0  Duplicates: 0  Warnings: 0

Query OK, 2 rows affected (0.05 sec)
Records: 2  Duplicates: 0  Warnings: 0

+--------------+------------+
| doc_no       | ship_date  |
+--------------+------------+
| SH-2027-0001 | 2027-01-02 |
+--------------+------------+
1 row in set (0.00 sec)
```

## 8. Long text key as the PRIMARY KEY
<a id="8-varchar-primary-key"></a>

A cache or session table uses its text key as the primary key. A primary key is an index, so the same 3072-byte limit applies.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1071 · Long text key as the PRIMARY KEY
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1071
CREATE TABLE cache (cache_key VARCHAR(1000) PRIMARY KEY, expires_at DATETIME);

-- [2] Check the cause · run as lab_a
SELECT character_set_name, maxlen AS bytes_per_char, 1000 * maxlen AS key_bytes FROM information_schema.character_sets WHERE character_set_name IN ('ascii', 'latin1', 'utf8mb3', 'utf8mb4') ORDER BY maxlen, character_set_name;

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE cache (cache_key VARCHAR(1000) CHARACTER SET ascii COLLATE ascii_bin PRIMARY KEY, expires_at DATETIME);
SELECT column_name, character_maximum_length AS chars, character_octet_length AS bytes FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'cache' AND column_name IN ('cache_key') ORDER BY ordinal_position;
```

Actual error output:

```
ERROR 1071 (42000): Specified key was too long; max key length is 3072 bytes
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

+-------------+-------+-------+
| COLUMN_NAME | chars | bytes |
+-------------+-------+-------+
| cache_key   |  1000 |  1000 |
+-------------+-------+-------+
1 row in set (0.00 sec)
```

## 9. TEXT prefix length is in characters, not bytes
<a id="9-text-prefix-counted-in-characters"></a>

A TEXT column needs a prefix length, and 1000 looks well under 3072. But the number in body(1000) counts characters, so it asks for 4000 bytes.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1071 · TEXT prefix length is in characters, not bytes
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE notices (id INT PRIMARY KEY, body TEXT);

-- [2] Reproduce · run as lab_a · expect ERROR 1071
CREATE INDEX ix_body ON notices (body(1000));

-- [3] Check the cause · run as lab_a
SELECT column_name, data_type, character_set_name, 1000 * 4 AS asked_bytes, 3072 DIV 4 AS max_prefix_chars FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'notices' AND column_name = 'body';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE INDEX ix_body ON notices (body(100));
SHOW CREATE TABLE notices\G
```

Actual error output:

```
ERROR 1071 (42000): Specified key was too long; max key length is 3072 bytes
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0

*************************** 1. row ***************************
       Table: notices
Create Table: CREATE TABLE `notices` (
  `id` int NOT NULL,
  `body` text,
  PRIMARY KEY (`id`),
  KEY `ix_body` (`body`(100))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci
1 row in set (0.00 sec)
```

## 10. Generated column from JSON declared too long
<a id="10-generated-column-from-json"></a>

To index a JSON value, you put it in a generated column. VARCHAR(1000) was a guess at the length, and the index on it needs 4000 bytes.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1071 · Generated column from JSON declared too long
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE events (id INT PRIMARY KEY, doc JSON);
INSERT INTO events VALUES (1, '{"name": "login"}'), (2, '{"name": "password-reset"}');

-- [2] Reproduce · run as lab_a · expect ERROR 1071
ALTER TABLE events ADD event_name VARCHAR(1000) AS (doc->>'$.name'), ADD INDEX ix_event_name (event_name);

-- [3] Check the cause · run as lab_a
SELECT MAX(CHAR_LENGTH(doc->>'$.name')) AS longest_name, 1000 * 4 AS asked_bytes FROM events;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE events ADD event_name VARCHAR(100) AS (doc->>'$.name'), ADD INDEX ix_event_name (event_name);
SELECT id, event_name FROM events WHERE event_name = 'login';
```

Actual error output:

```
ERROR 1071 (42000): Specified key was too long; max key length is 3072 bytes
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)
Records: 0  Duplicates: 0  Warnings: 0

+----+------------+
| id | event_name |
+----+------------+
|  1 | login      |
+----+------------+
1 row in set (0.00 sec)
```

## 11. The same script worked in a latin1 database
<a id="11-script-from-a-latin1-database"></a>

The CREATE TABLE has no character set, so it takes the default of the database. In old_shop that is latin1, and the script worked there.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1071 · The same script worked in a latin1 database
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE old_shop DEFAULT CHARACTER SET latin1;
USE old_shop;
CREATE TABLE files (id INT PRIMARY KEY, path VARCHAR(1000), KEY ix_path (path));
GRANT SELECT ON old_shop.* TO lab_a;

-- [2] Reproduce · run as lab_a · expect ERROR 1071
CREATE TABLE files (id INT PRIMARY KEY, path VARCHAR(1000), KEY ix_path (path));

-- [3] Check the cause · run as lab_a
SELECT schema_name, default_character_set_name FROM information_schema.schemata WHERE schema_name IN ('old_shop', 'lab_a');
SELECT table_schema, character_set_name, character_octet_length AS bytes FROM information_schema.columns WHERE table_schema = 'old_shop' AND table_name = 'files' AND column_name = 'path';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE files (id INT PRIMARY KEY, path VARCHAR(1000), KEY ix_path (path(255)));
SELECT column_name, character_maximum_length AS chars, character_octet_length AS bytes FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'files' AND column_name IN ('path') ORDER BY ordinal_position;
```

Actual error output:

```
ERROR 1071 (42000): Specified key was too long; max key length is 3072 bytes
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

+-------------+-------+-------+
| COLUMN_NAME | chars | bytes |
+-------------+-------+-------+
| path        |  1000 |  4000 |
+-------------+-------+-------+
1 row in set (0.00 sec)
```

## 12. CONVERT TO utf8mb4 makes the index longer
<a id="12-convert-utf8mb3-to-utf8mb4"></a>

In utf8mb3 the indexed VARCHAR(1024) is exactly 3072 bytes. The conversion counts 4 bytes per character instead of 3.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1071 · CONVERT TO utf8mb4 makes the index longer
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE tags (id INT PRIMARY KEY, name VARCHAR(1024), KEY ix_name (name)) DEFAULT CHARSET=utf8mb3;

-- [2] Reproduce · run as lab_a · expect ERROR 1071
ALTER TABLE tags CONVERT TO CHARACTER SET utf8mb4;

-- [3] Check the cause · run as lab_a
SELECT s.index_name, s.column_name, s.sub_part, c.character_maximum_length AS chars, c.character_maximum_length * 4 AS utf8mb4_bytes
FROM information_schema.statistics s JOIN information_schema.columns c USING (table_schema, table_name, column_name)
WHERE s.table_schema = 'lab_a' AND s.table_name = 'tags' AND c.character_maximum_length IS NOT NULL;

-- [4] Fix · run as lab_a
ALTER TABLE tags DROP INDEX ix_name, ADD INDEX ix_name (name(768));

-- [5] After the fix · run as lab_a · expect no error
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

## 13. utf8mb4 conversion on a ROW_FORMAT=COMPACT table
<a id="13-utf8mb4-convert-on-a-compact-table"></a>

An indexed VARCHAR(255) in utf8mb3 is 765 bytes, just under the 767 that COMPACT allows. In utf8mb4 it is 1020.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1071 · utf8mb4 conversion on a ROW_FORMAT=COMPACT table
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, email VARCHAR(255) NOT NULL, KEY ix_email (email)) DEFAULT CHARSET=utf8mb3 ROW_FORMAT=COMPACT;
INSERT INTO members VALUES (1, 'kim@shop.example');

-- [2] Reproduce · run as lab_a · expect ERROR 1071
ALTER TABLE members CONVERT TO CHARACTER SET utf8mb4;

-- [3] Check the cause · run as lab_a
SELECT row_format, table_collation FROM information_schema.tables WHERE table_schema = 'lab_a' AND table_name = 'members';
SELECT column_name, character_maximum_length AS chars, character_octet_length AS bytes FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'members' AND column_name IN ('email') ORDER BY ordinal_position;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE members ROW_FORMAT=DYNAMIC, CONVERT TO CHARACTER SET utf8mb4;
SELECT row_format, table_collation FROM information_schema.tables WHERE table_schema = 'lab_a' AND table_name = 'members';
SELECT column_name, character_maximum_length AS chars, character_octet_length AS bytes FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'members' AND column_name IN ('email') ORDER BY ordinal_position;
```

Actual error output:

```
ERROR 1071 (42000): Specified key was too long; max key length is 767 bytes
```

After the fix:

```
Query OK, 1 row affected (0.04 sec)
Records: 1  Duplicates: 0  Warnings: 0

+------------+--------------------+
| ROW_FORMAT | TABLE_COLLATION    |
+------------+--------------------+
| Dynamic    | utf8mb4_0900_ai_ci |
+------------+--------------------+
1 row in set (0.00 sec)

+-------------+-------+-------+
| COLUMN_NAME | chars | bytes |
+-------------+-------+-------+
| email       |   255 |  1020 |
+-------------+-------+-------+
1 row in set (0.00 sec)
```

## 14. CREATE TABLE says ROW_FORMAT=COMPACT
<a id="14-row-format-compact-767"></a>

A VARCHAR(255) UNIQUE column normally works. Here the CREATE TABLE names COMPACT, which allows only 767 bytes per column in an index.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1071 · CREATE TABLE says ROW_FORMAT=COMPACT
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1071
CREATE TABLE users (id INT PRIMARY KEY, email VARCHAR(255) NOT NULL UNIQUE) DEFAULT CHARSET=utf8mb4 ROW_FORMAT=COMPACT;

-- [2] Check the cause · run as lab_a
SELECT @@innodb_default_row_format, 255 * 4 AS email_bytes;

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE users (id INT PRIMARY KEY, email VARCHAR(255) NOT NULL UNIQUE) DEFAULT CHARSET=utf8mb4 ROW_FORMAT=DYNAMIC;
SELECT row_format FROM information_schema.tables WHERE table_schema = 'lab_a' AND table_name = 'users';
```

Actual error output:

```
ERROR 1071 (42000): Specified key was too long; max key length is 767 bytes
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

+------------+
| ROW_FORMAT |
+------------+
| Dynamic    |
+------------+
1 row in set (0.00 sec)
```

## 15. One old table is still COMPACT
<a id="15-old-table-is-still-compact"></a>

The same unique key works on suppliers but not on customers. The columns are identical. The row format is not.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1071 · One old table is still COMPACT
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, email VARCHAR(255) NOT NULL) ROW_FORMAT=COMPACT;
CREATE TABLE suppliers (id INT PRIMARY KEY, email VARCHAR(255) NOT NULL, UNIQUE KEY uk_email (email));

-- [2] Reproduce · run as lab_a · expect ERROR 1071
ALTER TABLE customers ADD UNIQUE KEY uk_email (email);

-- [3] Check the cause · run as lab_a
SELECT table_name, row_format, create_options FROM information_schema.tables WHERE table_schema = 'lab_a' ORDER BY table_name;

-- [4] Fix · run as lab_a
ALTER TABLE customers ROW_FORMAT=DYNAMIC;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE customers ADD UNIQUE KEY uk_email (email);
```

Actual error output:

```
ERROR 1071 (42000): Specified key was too long; max key length is 767 bytes
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0
```

## 16. The row format has to stay: use VARCHAR(191)
<a id="16-varchar-191-when-the-row-format-must-stay"></a>

REDUNDANT has the same 767-byte limit as COMPACT. If you cannot change the row format, the column has to fit instead.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1071 · The row format has to stay: use VARCHAR(191)
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE subscribers (id INT PRIMARY KEY, email VARCHAR(255) NOT NULL) ROW_FORMAT=REDUNDANT;
INSERT INTO subscribers VALUES (1, 'kim@shop.example'), (2, 'very.long.address@branch.shop.example');

-- [2] Reproduce · run as lab_a · expect ERROR 1071
ALTER TABLE subscribers ADD UNIQUE KEY uk_email (email);

-- [3] Check the cause · run as lab_a
SELECT row_format FROM information_schema.tables WHERE table_schema = 'lab_a' AND table_name = 'subscribers';
SELECT MAX(CHAR_LENGTH(email)) AS longest_email, 767 DIV 4 AS max_chars FROM subscribers;

-- [4] Fix · run as lab_a
ALTER TABLE subscribers MODIFY email VARCHAR(191) NOT NULL;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE subscribers ADD UNIQUE KEY uk_email (email);
```

Actual error output:

```
ERROR 1071 (42000): Specified key was too long; max key length is 767 bytes
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)
Records: 0  Duplicates: 0  Warnings: 0
```

## 17. Importing an old dump after switching it to utf8mb4
<a id="17-dump-import-stops-at-compact"></a>

We replaced utf8mb3 with utf8mb4 in the dump file. Its CREATE TABLE still says ROW_FORMAT=COMPACT, and the import stops at the first such table.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1071 · Importing an old dump after switching it to utf8mb4
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
USE shop;
CREATE TABLE brands (id INT PRIMARY KEY, name VARCHAR(255), UNIQUE KEY uk_name (name)) DEFAULT CHARSET=utf8mb3 ROW_FORMAT=COMPACT;
CREATE TABLE products (id INT PRIMARY KEY, name VARCHAR(50));
INSERT INTO brands VALUES (1, 'Hanbit');
INSERT INTO products VALUES (1, 'Keyboard');
\! mysqldump -u root shop > /tmp/shop_old.sql 2> /dev/null
\! sed 's/utf8mb3/utf8mb4/g' /tmp/shop_old.sql > /tmp/shop_utf8mb4.sql

-- [2] Reproduce · run as lab_a · expect ERROR 1071
\! mysql -h 127.0.0.1 -u lab_a lab_a < /tmp/shop_utf8mb4.sql

-- [3] Check the cause · run as lab_a
\! grep -n 'ROW_FORMAT' /tmp/shop_utf8mb4.sql
SHOW TABLES;

-- [4] Fix · run as lab_a
\! sed 's/ ROW_FORMAT=COMPACT//' /tmp/shop_utf8mb4.sql > /tmp/shop_fixed.sql
\! grep -c 'ROW_FORMAT' /tmp/shop_fixed.sql

-- [5] After the fix · run as lab_a · expect no error
\! mysql -h 127.0.0.1 -u lab_a lab_a < /tmp/shop_fixed.sql
SELECT b.name AS brand, p.name AS product FROM brands b CROSS JOIN products p;
```

Actual error output:

```
ERROR 1071 (42000): Specified key was too long; max key length is 767 bytes
```

After the fix:

```
+--------+----------+
| brand  | product  |
+--------+----------+
| Hanbit | Keyboard |
+--------+----------+
1 row in set (0.00 sec)
```

## 18. ENGINE=MyISAM allows only 1000 bytes
<a id="18-myisam-varchar-255"></a>

If the message says 1000 bytes, the table is MyISAM. A utf8mb4 VARCHAR(255) is 1020 bytes, so it misses by 20.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1071 · ENGINE=MyISAM allows only 1000 bytes
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1071
CREATE TABLE users (id INT PRIMARY KEY, email VARCHAR(255) NOT NULL UNIQUE) ENGINE=MyISAM DEFAULT CHARSET=utf8mb4;

-- [2] Check the cause · run as lab_a
SELECT 255 * 4 AS email_bytes, 1000 DIV 4 AS max_chars_in_myisam;

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE users (id INT PRIMARY KEY, email VARCHAR(255) NOT NULL UNIQUE) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
SELECT engine, row_format FROM information_schema.tables WHERE table_schema = 'lab_a' AND table_name = 'users';
```

Actual error output:

```
ERROR 1071 (42000): Specified key was too long; max key length is 1000 bytes
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

+--------+------------+
| ENGINE | ROW_FORMAT |
+--------+------------+
| InnoDB | Dynamic    |
+--------+------------+
1 row in set (0.00 sec)
```

## 19. The server default engine is MyISAM
<a id="19-default-storage-engine-is-myisam"></a>

The script never mentions an engine. This is a typical permissions table from a framework migration, with a unique key on two VARCHAR(255) columns.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1071 · The server default engine is MyISAM
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SET GLOBAL default_storage_engine = MyISAM;

-- [2] Reproduce · run as lab_a · expect ERROR 1071
CREATE TABLE permissions (id BIGINT PRIMARY KEY, name VARCHAR(255) NOT NULL, guard_name VARCHAR(255) NOT NULL, UNIQUE KEY uk_name_guard (name, guard_name));

-- [3] Check the cause · run as lab_a
SELECT @@default_storage_engine, 2 * 255 * 4 AS key_bytes;

-- [4] Fix · run as root
SET GLOBAL default_storage_engine = InnoDB;

-- [5] After the fix · run as lab_a · expect no error
CREATE TABLE permissions (id BIGINT PRIMARY KEY, name VARCHAR(255) NOT NULL, guard_name VARCHAR(255) NOT NULL, UNIQUE KEY uk_name_guard (name, guard_name));
SELECT engine FROM information_schema.tables WHERE table_schema = 'lab_a' AND table_name = 'permissions';
```

Actual error output:

```
ERROR 1071 (42000): Specified key was too long; max key length is 1000 bytes
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

+--------+
| ENGINE |
+--------+
| InnoDB |
+--------+
1 row in set (0.00 sec)
```

## 20. It worked on staging, where strict mode is off
<a id="20-worked-on-a-server-without-strict-mode"></a>

The same CREATE TABLE succeeded on staging. Without strict mode, MySQL shortens a normal index to fit and gives only a warning.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1071 · It worked on staging, where strict mode is off
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE staging;
USE staging;
SET sql_mode = '';
CREATE TABLE articles (id INT PRIMARY KEY, slug VARCHAR(1000), KEY ix_slug (slug));
SHOW WARNINGS;
GRANT SELECT ON staging.* TO lab_a;

-- [2] Reproduce · run as lab_a · expect ERROR 1071
CREATE TABLE articles (id INT PRIMARY KEY, slug VARCHAR(1000), KEY ix_slug (slug));

-- [3] Check the cause · run as lab_a
SELECT table_schema, index_name, column_name, sub_part FROM information_schema.statistics WHERE table_schema = 'staging' AND index_name = 'ix_slug';
SELECT @@sql_mode LIKE '%STRICT_TRANS_TABLES%' AS strict_here;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE articles (id INT PRIMARY KEY, slug VARCHAR(1000), KEY ix_slug (slug(100)));
SELECT index_name, column_name, sub_part FROM information_schema.statistics WHERE table_schema = 'lab_a' AND index_name = 'ix_slug';
```

Actual error output:

```
ERROR 1071 (42000): Specified key was too long; max key length is 3072 bytes
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

+------------+-------------+----------+
| INDEX_NAME | COLUMN_NAME | SUB_PART |
+------------+-------------+----------+
| ix_slug    | slug        |      100 |
+------------+-------------+----------+
1 row in set (0.00 sec)
```

## 21. Turning strict mode off does not help a UNIQUE key
<a id="21-strict-mode-off-does-not-help-unique"></a>

Some answers suggest clearing sql_mode. That works for a normal index (cause 20). MySQL will not shorten a unique key, so the error stays.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1071 · Turning strict mode off does not help a UNIQUE key
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE devices (id INT PRIMARY KEY, token VARCHAR(1000) NOT NULL);
INSERT INTO devices VALUES (1, 'a81f-4c20'), (2, 'b7d3-99e1');

-- [2] Reproduce · run as lab_a · expect ERROR 1071
SET sql_mode = '';
CREATE UNIQUE INDEX uk_token ON devices (token);

-- [3] Check the cause · run as lab_a
SELECT column_name, character_maximum_length AS chars, character_octet_length AS bytes FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'devices' AND column_name IN ('token') ORDER BY ordinal_position;
SELECT MAX(CHAR_LENGTH(token)) AS longest_token FROM devices;

-- [4] Fix · run as lab_a
ALTER TABLE devices MODIFY token VARCHAR(255) NOT NULL;

-- [5] After the fix · run as lab_a · expect no error
CREATE UNIQUE INDEX uk_token ON devices (token);
SHOW CREATE TABLE devices\G
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1071 (42000): Specified key was too long; max key length is 3072 bytes
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)
Records: 0  Duplicates: 0  Warnings: 0

*************************** 1. row ***************************
       Table: devices
Create Table: CREATE TABLE `devices` (
  `id` int NOT NULL,
  `token` varchar(255) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_token` (`token`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1071](https://errorfixlab.96ssg.com/en/mysql-1071/). Outputs are copied from the verification run, not written by hand.
