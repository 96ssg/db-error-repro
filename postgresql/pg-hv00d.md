# PostgreSQL HV00D: invalid option "database"

The option name is misspelled, or it is a real option written in the wrong statement.

Verified on **PostgreSQL 17.12** (`postgres:17`) · 2027-01-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/pg-hv00d/) · [한국어](https://errorfixlab.96ssg.com/ko/pg-hv00d/) · [日本語](https://errorfixlab.96ssg.com/ja/pg-hv00d/)

## Causes

1. [The server says database instead of dbname](#1-database-instead-of-dbname)
2. [user and password are on the server](#2-user-and-password-on-the-server)
3. [The user mapping says username](#3-username-in-the-user-mapping)
4. [The foreign table uses schema and table](#4-schema-and-table-short-names)
5. [dbname is on the foreign table](#5-dbname-on-the-foreign-table)
6. [A query was given instead of a table name](#6-query-instead-of-a-table)
7. [A column mapping written as name](#7-column-option-called-name)
8. [column_name was added to the table, not to the column](#8-column-name-in-the-table-options)
9. [host is in the user mapping](#9-host-in-the-user-mapping)
10. [sslmode is in the user mapping](#10-sslmode-in-the-user-mapping)
11. [search_path is set on the server to pick a schema](#11-search-path-as-a-server-option)
12. [statement_timeout is set on the server](#12-statement-timeout-as-a-server-option)
13. [read_only was used to block writes](#13-read-only-instead-of-updatable)
14. [password_required is on the server](#14-password-required-on-the-server)
15. [The option name is quoted and has a capital letter](#15-quoted-option-with-a-capital)
16. [IMPORT FOREIGN SCHEMA with import_defaults](#16-import-defaults-with-an-s)
17. [file_fdw: filename is on the server](#17-file-fdw-filename-on-the-server)
18. [file_fdw: separator and skip from another CSV tool](#18-file-fdw-separator-and-skip)
19. [file_fdw: force_not_null is on the table](#19-file-fdw-force-not-null-on-the-table)
20. [file_fdw: on_error is not available on this version](#20-file-fdw-on-error-on-version-17)

## 1. The server says database instead of dbname
<a id="1-database-instead-of-dbname"></a>

postgres_fdw uses libpq names, and there the database is dbname. The hint is no help here: it suggests updatable, only because the spelling is close.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- HV00D · The server says database instead of dbname
-- Reproduced and fixed on PostgreSQL 17.12 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as postgres
CREATE DATABASE erpdb;
CREATE ROLE erp_reader LOGIN PASSWORD 'Erp#2026';
\c erpdb
CREATE TABLE items (item_id int PRIMARY KEY, item_name text);
INSERT INTO items VALUES (1, 'bolt'), (2, 'nut');
GRANT SELECT ON items TO erp_reader;
\c lab
CREATE EXTENSION postgres_fdw;

-- [2] Reproduce · run as postgres · expect ERROR: HV00D
CREATE SERVER erp FOREIGN DATA WRAPPER postgres_fdw
  OPTIONS (host '127.0.0.1', port '5432', database 'erpdb');

-- [3] Check the cause · run as postgres
SELECT count(*) AS servers_created FROM pg_foreign_server;

-- [4] Fix · run as postgres
CREATE SERVER erp FOREIGN DATA WRAPPER postgres_fdw
  OPTIONS (host '127.0.0.1', port '5432', dbname 'erpdb');
CREATE USER MAPPING FOR postgres SERVER erp
  OPTIONS (user 'erp_reader', password 'Erp#2026');
CREATE FOREIGN TABLE erp_items (item_id int, item_name text)
  SERVER erp OPTIONS (schema_name 'public', table_name 'items');

-- [5] After the fix · run as postgres · expect no error
SELECT * FROM erp_items;
```

Actual error output:

```
ERROR:  HV00D: invalid option "database"
HINT:  Perhaps you meant the option "updatable".
```

After the fix:

```
 item_id | item_name
---------+-----------
       1 | bolt
       2 | nut
(2 rows)
```

## 2. user and password are on the server
<a id="2-user-and-password-on-the-server"></a>

A connection string holds everything in one place, so it is natural to put the login here too. In postgres_fdw the server says where to connect, and the user mapping says who connects.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- HV00D · user and password are on the server
-- Reproduced and fixed on PostgreSQL 17.12 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as postgres
CREATE DATABASE erpdb;
CREATE ROLE erp_reader LOGIN PASSWORD 'Erp#2026';
\c erpdb
CREATE TABLE items (item_id int PRIMARY KEY, item_name text);
INSERT INTO items VALUES (1, 'bolt'), (2, 'nut');
GRANT SELECT ON items TO erp_reader;
\c lab
CREATE EXTENSION postgres_fdw;

-- [2] Reproduce · run as postgres · expect ERROR: HV00D
CREATE SERVER erp FOREIGN DATA WRAPPER postgres_fdw
  OPTIONS (host '127.0.0.1', dbname 'erpdb', user 'erp_reader', password 'Erp#2026');

-- [3] Check the cause · run as postgres
SELECT has_table_privilege('lab_a', 'pg_foreign_server', 'SELECT') AS anyone_reads_servers,
       has_table_privilege('lab_a', 'pg_user_mapping', 'SELECT')   AS anyone_reads_mappings;

-- [4] Fix · run as postgres
CREATE SERVER erp FOREIGN DATA WRAPPER postgres_fdw
  OPTIONS (host '127.0.0.1', dbname 'erpdb');
CREATE USER MAPPING FOR postgres SERVER erp
  OPTIONS (user 'erp_reader', password 'Erp#2026');
CREATE FOREIGN TABLE erp_items (item_id int, item_name text)
  SERVER erp OPTIONS (schema_name 'public', table_name 'items');

-- [5] After the fix · run as postgres · expect no error
SELECT * FROM erp_items;
```

Actual error output:

```
ERROR:  HV00D: invalid option "user"
```

After the fix:

```
 item_id | item_name
---------+-----------
       1 | bolt
       2 | nut
(2 rows)
```

## 3. The user mapping says username
<a id="3-username-in-the-user-mapping"></a>

Many drivers and config files call it username. Here it is user, and this time the hint is right.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- HV00D · The user mapping says username
-- Reproduced and fixed on PostgreSQL 17.12 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as postgres
CREATE DATABASE erpdb;
CREATE ROLE erp_reader LOGIN PASSWORD 'Erp#2026';
\c erpdb
CREATE TABLE items (item_id int PRIMARY KEY, item_name text);
INSERT INTO items VALUES (1, 'bolt'), (2, 'nut');
GRANT SELECT ON items TO erp_reader;
\c lab
CREATE EXTENSION postgres_fdw;
CREATE SERVER erp FOREIGN DATA WRAPPER postgres_fdw
  OPTIONS (host '127.0.0.1', port '5432', dbname 'erpdb');

-- [2] Reproduce · run as postgres · expect ERROR: HV00D
CREATE USER MAPPING FOR postgres SERVER erp
  OPTIONS (username 'erp_reader', password 'Erp#2026');

-- [3] Check the cause · run as postgres
SELECT srvname, usename, umoptions FROM pg_user_mappings;

-- [4] Fix: run the corrected statement · run as postgres · expect no error
CREATE USER MAPPING FOR postgres SERVER erp
  OPTIONS (user 'erp_reader', password 'Erp#2026');
CREATE FOREIGN TABLE erp_items (item_id int, item_name text)
  SERVER erp OPTIONS (schema_name 'public', table_name 'items');
SELECT * FROM erp_items;
```

Actual error output:

```
ERROR:  HV00D: invalid option "username"
HINT:  Perhaps you meant the option "user".
```

After the fix:

```
CREATE USER MAPPING
CREATE FOREIGN TABLE
 item_id | item_name
---------+-----------
       1 | bolt
       2 | nut
(2 rows)
```

## 4. The foreign table uses schema and table
<a id="4-schema-and-table-short-names"></a>

The full names are schema_name and table_name. PostgreSQL stops at the first bad option, so you see only schema. Fix that alone and table fails next.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- HV00D · The foreign table uses schema and table
-- Reproduced and fixed on PostgreSQL 17.12 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as postgres
CREATE DATABASE erpdb;
CREATE ROLE erp_reader LOGIN PASSWORD 'Erp#2026';
\c erpdb
CREATE TABLE items (item_id int PRIMARY KEY, item_name text);
INSERT INTO items VALUES (1, 'bolt'), (2, 'nut');
GRANT SELECT ON items TO erp_reader;
\c lab
CREATE EXTENSION postgres_fdw;
CREATE SERVER erp FOREIGN DATA WRAPPER postgres_fdw
  OPTIONS (host '127.0.0.1', port '5432', dbname 'erpdb');
CREATE USER MAPPING FOR postgres SERVER erp
  OPTIONS (user 'erp_reader', password 'Erp#2026');

-- [2] Reproduce · run as postgres · expect ERROR: HV00D
CREATE FOREIGN TABLE erp_items (item_id int, item_name text)
  SERVER erp OPTIONS (schema 'public', table 'items');

-- [3] Check the cause · run as postgres
SELECT count(*) AS foreign_tables FROM pg_foreign_table;

-- [4] Fix: run the corrected statement · run as postgres · expect no error
CREATE FOREIGN TABLE erp_items (item_id int, item_name text)
  SERVER erp OPTIONS (schema_name 'public', table_name 'items');
SELECT * FROM erp_items;
```

Actual error output:

```
ERROR:  HV00D: invalid option "schema"
```

After the fix:

```
CREATE FOREIGN TABLE
 item_id | item_name
---------+-----------
       1 | bolt
       2 | nut
(2 rows)
```

## 5. dbname is on the foreign table
<a id="5-dbname-on-the-foreign-table"></a>

One server points at one database, so a table cannot choose another. dbname is a real option, but only on the server.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- HV00D · dbname is on the foreign table
-- Reproduced and fixed on PostgreSQL 17.12 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as postgres
CREATE DATABASE erpdb;
CREATE ROLE erp_reader LOGIN PASSWORD 'Erp#2026';
\c erpdb
CREATE TABLE items (item_id int PRIMARY KEY, item_name text);
INSERT INTO items VALUES (1, 'bolt'), (2, 'nut');
GRANT SELECT ON items TO erp_reader;
\c lab
CREATE EXTENSION postgres_fdw;
CREATE SERVER erp FOREIGN DATA WRAPPER postgres_fdw
  OPTIONS (host '127.0.0.1', port '5432', dbname 'erpdb');
CREATE USER MAPPING FOR postgres SERVER erp
  OPTIONS (user 'erp_reader', password 'Erp#2026');

-- [2] Reproduce · run as postgres · expect ERROR: HV00D
CREATE FOREIGN TABLE erp_items (item_id int, item_name text)
  SERVER erp OPTIONS (dbname 'erpdb', schema_name 'public', table_name 'items');

-- [3] Check the cause · run as postgres
SELECT srvname, srvoptions FROM pg_foreign_server;

-- [4] Fix: run the corrected statement · run as postgres · expect no error
CREATE FOREIGN TABLE erp_items (item_id int, item_name text)
  SERVER erp OPTIONS (schema_name 'public', table_name 'items');
SELECT * FROM erp_items;
```

Actual error output:

```
ERROR:  HV00D: invalid option "dbname"
```

After the fix:

```
CREATE FOREIGN TABLE
 item_id | item_name
---------+-----------
       1 | bolt
       2 | nut
(2 rows)
```

## 6. A query was given instead of a table name
<a id="6-query-instead-of-a-table"></a>

postgres_fdw has no query option. A foreign table stands for a table or view on the other side.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- HV00D · A query was given instead of a table name
-- Reproduced and fixed on PostgreSQL 17.12 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as postgres
CREATE DATABASE erpdb;
CREATE ROLE erp_reader LOGIN PASSWORD 'Erp#2026';
\c erpdb
CREATE TABLE items (item_id int PRIMARY KEY, item_name text);
INSERT INTO items VALUES (1, 'bolt'), (2, 'nut');
GRANT SELECT ON items TO erp_reader;
\c lab
CREATE EXTENSION postgres_fdw;
\c erpdb
CREATE TABLE stock (item_id int, qty int);
INSERT INTO stock VALUES (1, 40), (1, 5), (2, 7);
\c lab
CREATE SERVER erp FOREIGN DATA WRAPPER postgres_fdw
  OPTIONS (host '127.0.0.1', port '5432', dbname 'erpdb');
CREATE USER MAPPING FOR postgres SERVER erp
  OPTIONS (user 'erp_reader', password 'Erp#2026');

-- [2] Reproduce · run as postgres · expect ERROR: HV00D
CREATE FOREIGN TABLE erp_stock (item_id int, total bigint)
  SERVER erp OPTIONS (query 'SELECT item_id, sum(qty) FROM stock GROUP BY item_id');

-- [3] Check the cause · run as postgres
\c erpdb
SELECT table_name, table_type FROM information_schema.tables
WHERE table_schema = 'public' ORDER BY table_name;

-- [4] Fix · run as postgres
\c erpdb
CREATE VIEW stock_total AS
  SELECT item_id, sum(qty) AS total FROM stock GROUP BY item_id;
GRANT SELECT ON stock_total TO erp_reader;

-- [5] After the fix · run as postgres · expect no error
CREATE FOREIGN TABLE erp_stock (item_id int, total bigint)
  SERVER erp OPTIONS (schema_name 'public', table_name 'stock_total');
SELECT * FROM erp_stock ORDER BY item_id;
```

Actual error output:

```
ERROR:  HV00D: invalid option "query"
```

After the fix:

```
CREATE FOREIGN TABLE
 item_id | total
---------+-------
       1 |    45
       2 |     7
(2 rows)
```

## 7. A column mapping written as name
<a id="7-column-option-called-name"></a>

To give a local column another name, the option on the column is column_name. Plain name is rejected without a hint.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- HV00D · A column mapping written as name
-- Reproduced and fixed on PostgreSQL 17.12 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as postgres
CREATE DATABASE erpdb;
CREATE ROLE erp_reader LOGIN PASSWORD 'Erp#2026';
\c erpdb
CREATE TABLE items (item_id int PRIMARY KEY, item_name text);
INSERT INTO items VALUES (1, 'bolt'), (2, 'nut');
GRANT SELECT ON items TO erp_reader;
\c lab
CREATE EXTENSION postgres_fdw;
CREATE SERVER erp FOREIGN DATA WRAPPER postgres_fdw
  OPTIONS (host '127.0.0.1', port '5432', dbname 'erpdb');
CREATE USER MAPPING FOR postgres SERVER erp
  OPTIONS (user 'erp_reader', password 'Erp#2026');

-- [2] Reproduce · run as postgres · expect ERROR: HV00D
CREATE FOREIGN TABLE erp_items (
  id   int  OPTIONS (name 'item_id'),
  name text OPTIONS (name 'item_name')
) SERVER erp OPTIONS (table_name 'items');

-- [3] Check the cause · run as postgres
\c erpdb
SELECT column_name, data_type FROM information_schema.columns
WHERE table_name = 'items' ORDER BY ordinal_position;

-- [4] Fix: run the corrected statement · run as postgres · expect no error
CREATE FOREIGN TABLE erp_items (
  id   int  OPTIONS (column_name 'item_id'),
  name text OPTIONS (column_name 'item_name')
) SERVER erp OPTIONS (table_name 'items');
SELECT * FROM erp_items;
```

Actual error output:

```
ERROR:  HV00D: invalid option "name"
```

After the fix:

```
CREATE FOREIGN TABLE
 id | name
----+------
  1 | bolt
  2 | nut
(2 rows)
```

## 8. column_name was added to the table, not to the column
<a id="8-column-name-in-the-table-options"></a>

The spelling is right and the place is wrong. ALTER FOREIGN TABLE … OPTIONS changes the table, which has no single column to rename.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- HV00D · column_name was added to the table, not to the column
-- Reproduced and fixed on PostgreSQL 17.12 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as postgres
CREATE DATABASE erpdb;
CREATE ROLE erp_reader LOGIN PASSWORD 'Erp#2026';
\c erpdb
CREATE TABLE items (item_id int PRIMARY KEY, item_name text);
INSERT INTO items VALUES (1, 'bolt'), (2, 'nut');
GRANT SELECT ON items TO erp_reader;
\c lab
CREATE EXTENSION postgres_fdw;
CREATE SERVER erp FOREIGN DATA WRAPPER postgres_fdw
  OPTIONS (host '127.0.0.1', port '5432', dbname 'erpdb');
CREATE USER MAPPING FOR postgres SERVER erp
  OPTIONS (user 'erp_reader', password 'Erp#2026');
CREATE FOREIGN TABLE erp_items (item_id int, title text)
  SERVER erp OPTIONS (table_name 'items');

-- [2] Reproduce · run as postgres · expect ERROR: HV00D
ALTER FOREIGN TABLE erp_items OPTIONS (ADD column_name 'item_name');

-- [3] Check the cause · run as postgres
SELECT attname, attfdwoptions FROM pg_attribute
WHERE attrelid = 'erp_items'::regclass AND attnum > 0 ORDER BY attnum;

-- [4] Fix · run as postgres
ALTER FOREIGN TABLE erp_items
  ALTER COLUMN title OPTIONS (ADD column_name 'item_name');

-- [5] After the fix · run as postgres · expect no error
SELECT * FROM erp_items;
SELECT attname, attfdwoptions FROM pg_attribute
WHERE attrelid = 'erp_items'::regclass AND attnum > 0 ORDER BY attnum;
```

Actual error output:

```
ERROR:  HV00D: invalid option "column_name"
```

After the fix:

```
 item_id | title
---------+-------
       1 | bolt
       2 | nut
(2 rows)

 attname |      attfdwoptions
---------+-------------------------
 item_id |
 title   | {column_name=item_name}
(2 rows)
```

## 9. host is in the user mapping
<a id="9-host-in-the-user-mapping"></a>

The server had no host, and it was added to the login by mistake. The address belongs to the server and is shared by everyone who uses it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- HV00D · host is in the user mapping
-- Reproduced and fixed on PostgreSQL 17.12 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as postgres
CREATE DATABASE erpdb;
CREATE ROLE erp_reader LOGIN PASSWORD 'Erp#2026';
\c erpdb
CREATE TABLE items (item_id int PRIMARY KEY, item_name text);
INSERT INTO items VALUES (1, 'bolt'), (2, 'nut');
GRANT SELECT ON items TO erp_reader;
\c lab
CREATE EXTENSION postgres_fdw;
CREATE SERVER erp FOREIGN DATA WRAPPER postgres_fdw OPTIONS (dbname 'erpdb');

-- [2] Reproduce · run as postgres · expect ERROR: HV00D
CREATE USER MAPPING FOR postgres SERVER erp
  OPTIONS (host '127.0.0.1', user 'erp_reader', password 'Erp#2026');

-- [3] Check the cause · run as postgres
SELECT srvname, srvoptions FROM pg_foreign_server;

-- [4] Fix · run as postgres
ALTER SERVER erp OPTIONS (ADD host '127.0.0.1');
CREATE USER MAPPING FOR postgres SERVER erp
  OPTIONS (user 'erp_reader', password 'Erp#2026');
CREATE FOREIGN TABLE erp_items (item_id int, item_name text)
  SERVER erp OPTIONS (schema_name 'public', table_name 'items');

-- [5] After the fix · run as postgres · expect no error
SELECT srvname, srvoptions FROM pg_foreign_server;
SELECT * FROM erp_items;
```

Actual error output:

```
ERROR:  HV00D: invalid option "host"
```

After the fix:

```
 srvname |          srvoptions
---------+-------------------------------
 erp     | {dbname=erpdb,host=127.0.0.1}
(1 row)

 item_id | item_name
---------+-----------
       1 | bolt
       2 | nut
(2 rows)
```

## 10. sslmode is in the user mapping
<a id="10-sslmode-in-the-user-mapping"></a>

sslmode describes the connection, so it goes on the server. In a separate run sslcert was accepted in a user mapping, which makes the two easy to mix up.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- HV00D · sslmode is in the user mapping
-- Reproduced and fixed on PostgreSQL 17.12 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as postgres
CREATE DATABASE erpdb;
CREATE ROLE erp_reader LOGIN PASSWORD 'Erp#2026';
\c erpdb
CREATE TABLE items (item_id int PRIMARY KEY, item_name text);
INSERT INTO items VALUES (1, 'bolt'), (2, 'nut');
GRANT SELECT ON items TO erp_reader;
\c lab
CREATE EXTENSION postgres_fdw;
CREATE SERVER erp FOREIGN DATA WRAPPER postgres_fdw
  OPTIONS (host '127.0.0.1', port '5432', dbname 'erpdb');
CREATE USER MAPPING FOR postgres SERVER erp
  OPTIONS (user 'erp_reader', password 'Erp#2026');
CREATE FOREIGN TABLE erp_items (item_id int, item_name text)
  SERVER erp OPTIONS (schema_name 'public', table_name 'items');

-- [2] Reproduce · run as postgres · expect ERROR: HV00D
ALTER USER MAPPING FOR postgres SERVER erp
  OPTIONS (ADD sslmode 'prefer');

-- [3] Check the cause · run as postgres
SELECT srvname, srvoptions FROM pg_foreign_server;

-- [4] Fix · run as postgres
ALTER SERVER erp OPTIONS (ADD sslmode 'prefer');

-- [5] After the fix · run as postgres · expect no error
SELECT srvname, srvoptions FROM pg_foreign_server;
SELECT * FROM erp_items;
```

Actual error output:

```
ERROR:  HV00D: invalid option "sslmode"
```

After the fix:

```
 srvname |                       srvoptions
---------+--------------------------------------------------------
 erp     | {host=127.0.0.1,port=5432,dbname=erpdb,sslmode=prefer}
(1 row)

 item_id | item_name
---------+-----------
       1 | bolt
       2 | nut
(2 rows)
```

## 11. search_path is set on the server to pick a schema
<a id="11-search-path-as-a-server-option"></a>

The remote table is in sales, so search_path looks like the answer. It is a PostgreSQL setting, not an option here.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- HV00D · search_path is set on the server to pick a schema
-- Reproduced and fixed on PostgreSQL 17.12 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as postgres
CREATE DATABASE erpdb;
CREATE ROLE erp_reader LOGIN PASSWORD 'Erp#2026';
\c erpdb
CREATE TABLE items (item_id int PRIMARY KEY, item_name text);
INSERT INTO items VALUES (1, 'bolt'), (2, 'nut');
GRANT SELECT ON items TO erp_reader;
\c lab
CREATE EXTENSION postgres_fdw;
\c erpdb
CREATE SCHEMA sales;
CREATE TABLE sales.orders (order_id int, qty int);
INSERT INTO sales.orders VALUES (10, 3);
GRANT USAGE ON SCHEMA sales TO erp_reader;
GRANT SELECT ON sales.orders TO erp_reader;
\c lab
CREATE SERVER erp FOREIGN DATA WRAPPER postgres_fdw
  OPTIONS (host '127.0.0.1', port '5432', dbname 'erpdb');
CREATE USER MAPPING FOR postgres SERVER erp
  OPTIONS (user 'erp_reader', password 'Erp#2026');

-- [2] Reproduce · run as postgres · expect ERROR: HV00D
ALTER SERVER erp OPTIONS (ADD search_path 'sales');

-- [3] Check the cause · run as postgres
CREATE FOREIGN TABLE remote_settings (name text, setting text)
  SERVER erp OPTIONS (schema_name 'pg_catalog', table_name 'pg_settings');
SELECT name, setting FROM remote_settings WHERE name = 'search_path';

-- [4] Fix: run the corrected statement · run as postgres · expect no error
CREATE FOREIGN TABLE orders (order_id int, qty int)
  SERVER erp OPTIONS (schema_name 'sales', table_name 'orders');
SELECT * FROM orders;
```

Actual error output:

```
ERROR:  HV00D: invalid option "search_path"
```

After the fix:

```
CREATE FOREIGN TABLE
 order_id | qty
----------+-----
       10 |   3
(1 row)
```

## 12. statement_timeout is set on the server
<a id="12-statement-timeout-as-a-server-option"></a>

A limit for slow remote queries cannot be written as its own option. Server settings travel inside the libpq option called options, as -c name=value.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- HV00D · statement_timeout is set on the server
-- Reproduced and fixed on PostgreSQL 17.12 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as postgres
CREATE DATABASE erpdb;
CREATE ROLE erp_reader LOGIN PASSWORD 'Erp#2026';
\c erpdb
CREATE TABLE items (item_id int PRIMARY KEY, item_name text);
INSERT INTO items VALUES (1, 'bolt'), (2, 'nut');
GRANT SELECT ON items TO erp_reader;
\c lab
CREATE EXTENSION postgres_fdw;
CREATE SERVER erp FOREIGN DATA WRAPPER postgres_fdw
  OPTIONS (host '127.0.0.1', port '5432', dbname 'erpdb');
CREATE USER MAPPING FOR postgres SERVER erp
  OPTIONS (user 'erp_reader', password 'Erp#2026');
CREATE FOREIGN TABLE remote_settings (name text, setting text, unit text)
  SERVER erp OPTIONS (schema_name 'pg_catalog', table_name 'pg_settings');

-- [2] Reproduce · run as postgres · expect ERROR: HV00D
ALTER SERVER erp OPTIONS (ADD statement_timeout '5000');

-- [3] Check the cause · run as postgres
SELECT * FROM remote_settings WHERE name = 'statement_timeout';

-- [4] Fix · run as postgres
ALTER SERVER erp OPTIONS (ADD options '-c statement_timeout=5000');

-- [5] After the fix · run as postgres · expect no error
SELECT * FROM remote_settings WHERE name = 'statement_timeout';
```

Actual error output:

```
ERROR:  HV00D: invalid option "statement_timeout"
```

After the fix:

```
       name        | setting | unit
-------------------+---------+------
 statement_timeout | 5000    | ms
(1 row)
```

## 13. read_only was used to block writes
<a id="13-read-only-instead-of-updatable"></a>

There is no read_only. The option is updatable, with the opposite meaning, so a read-only table needs updatable 'false'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- HV00D · read_only was used to block writes
-- Reproduced and fixed on PostgreSQL 17.12 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as postgres
CREATE DATABASE erpdb;
CREATE ROLE erp_reader LOGIN PASSWORD 'Erp#2026';
\c erpdb
CREATE TABLE items (item_id int PRIMARY KEY, item_name text);
INSERT INTO items VALUES (1, 'bolt'), (2, 'nut');
GRANT SELECT ON items TO erp_reader;
\c lab
CREATE EXTENSION postgres_fdw;
CREATE SERVER erp FOREIGN DATA WRAPPER postgres_fdw
  OPTIONS (host '127.0.0.1', port '5432', dbname 'erpdb');
CREATE USER MAPPING FOR postgres SERVER erp
  OPTIONS (user 'erp_reader', password 'Erp#2026');
CREATE FOREIGN TABLE erp_items (item_id int, item_name text)
  SERVER erp OPTIONS (schema_name 'public', table_name 'items');

-- [2] Reproduce · run as postgres · expect ERROR: HV00D
ALTER FOREIGN TABLE erp_items OPTIONS (ADD read_only 'true');

-- [3] Check the cause · run as postgres
SELECT table_name, is_insertable_into FROM information_schema.tables
WHERE table_name = 'erp_items';

-- [4] Fix · run as postgres
ALTER FOREIGN TABLE erp_items OPTIONS (ADD updatable 'false');

-- [5] After the fix · run as postgres · expect no error
SELECT table_name, is_insertable_into FROM information_schema.tables
WHERE table_name = 'erp_items';
SELECT * FROM erp_items;
```

Actual error output:

```
ERROR:  HV00D: invalid option "read_only"
```

After the fix:

```
 table_name | is_insertable_into
------------+--------------------
 erp_items  | NO
(1 row)

 item_id | item_name
---------+-----------
       1 | bolt
       2 | nut
(2 rows)
```

## 14. password_required is on the server
<a id="14-password-required-on-the-server"></a>

This option often comes up when a non-superuser gets 2F003 password is required. It is set per user, in the mapping, not for everybody on the server.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- HV00D · password_required is on the server
-- Reproduced and fixed on PostgreSQL 17.12 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as postgres
CREATE DATABASE erpdb;
CREATE ROLE erp_reader LOGIN PASSWORD 'Erp#2026';
\c erpdb
CREATE TABLE items (item_id int PRIMARY KEY, item_name text);
INSERT INTO items VALUES (1, 'bolt'), (2, 'nut');
GRANT SELECT ON items TO erp_reader;
\c lab
CREATE EXTENSION postgres_fdw;
CREATE SERVER erp FOREIGN DATA WRAPPER postgres_fdw
  OPTIONS (host '127.0.0.1', port '5432', dbname 'erpdb');

-- [2] Reproduce · run as postgres · expect ERROR: HV00D
ALTER SERVER erp OPTIONS (ADD password_required 'false');

-- [3] Check the cause · run as postgres
SELECT srvname, usename, umoptions FROM pg_user_mappings;

-- [4] Fix · run as postgres
GRANT USAGE ON FOREIGN SERVER erp TO lab_a;
CREATE USER MAPPING FOR lab_a SERVER erp
  OPTIONS (user 'erp_reader', password 'Erp#2026', password_required 'false');

-- [5] After the fix · run as postgres · expect no error
SELECT srvname, usename, umoptions FROM pg_user_mappings;
```

Actual error output:

```
ERROR:  HV00D: invalid option "password_required"
```

After the fix:

```
 srvname | usename |                          umoptions
---------+---------+-------------------------------------------------------------
 erp     | lab_a   | {user=erp_reader,password=Erp#2026,password_required=false}
(1 row)
```

## 15. The option name is quoted and has a capital letter
<a id="15-quoted-option-with-a-capital"></a>

"Host" in double quotes keeps its capital, and the option is host. Tools that quote every name produce this.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- HV00D · The option name is quoted and has a capital letter
-- Reproduced and fixed on PostgreSQL 17.12 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as postgres
CREATE DATABASE erpdb;
CREATE ROLE erp_reader LOGIN PASSWORD 'Erp#2026';
\c erpdb
CREATE TABLE items (item_id int PRIMARY KEY, item_name text);
INSERT INTO items VALUES (1, 'bolt'), (2, 'nut');
GRANT SELECT ON items TO erp_reader;
\c lab
CREATE EXTENSION postgres_fdw;

-- [2] Reproduce · run as postgres · expect ERROR: HV00D
CREATE SERVER erp FOREIGN DATA WRAPPER postgres_fdw
  OPTIONS ("Host" '127.0.0.1', "Dbname" 'erpdb');

-- [3] Check the cause · run as postgres
SELECT count(*) AS servers_created FROM pg_foreign_server;

-- [4] Fix: run the corrected statement · run as postgres · expect no error
CREATE SERVER erp FOREIGN DATA WRAPPER postgres_fdw
  OPTIONS (HOST '127.0.0.1', Dbname 'erpdb');
SELECT srvname, srvoptions FROM pg_foreign_server;
```

Actual error output:

```
ERROR:  HV00D: invalid option "Host"
HINT:  Perhaps you meant the option "host".
```

After the fix:

```
CREATE SERVER
 srvname |          srvoptions
---------+-------------------------------
 erp     | {host=127.0.0.1,dbname=erpdb}
(1 row)
```

## 16. IMPORT FOREIGN SCHEMA with import_defaults
<a id="16-import-defaults-with-an-s"></a>

The option is singular: import_default. No hint is shown, although only one letter differs.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- HV00D · IMPORT FOREIGN SCHEMA with import_defaults
-- Reproduced and fixed on PostgreSQL 17.12 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as postgres
CREATE DATABASE erpdb;
\c erpdb
CREATE TABLE items (item_id int PRIMARY KEY, qty int DEFAULT 0);
\c lab
CREATE EXTENSION postgres_fdw;
CREATE SERVER erp FOREIGN DATA WRAPPER postgres_fdw
  OPTIONS (host '127.0.0.1', port '5432', dbname 'erpdb');
CREATE USER MAPPING FOR postgres SERVER erp OPTIONS (user 'postgres', password_required 'false');
ALTER SERVER erp OPTIONS (SET host '/var/run/postgresql');
CREATE SCHEMA erp;

-- [2] Reproduce · run as postgres · expect ERROR: HV00D
IMPORT FOREIGN SCHEMA public FROM SERVER erp INTO erp
  OPTIONS (import_defaults 'true');

-- [3] Check the cause · run as postgres
SELECT count(*) AS tables_imported FROM pg_foreign_table;

-- [4] Fix: run the corrected statement · run as postgres · expect no error
IMPORT FOREIGN SCHEMA public FROM SERVER erp INTO erp
  OPTIONS (import_default 'true');
\d erp.items
```

Actual error output:

```
ERROR:  HV00D: invalid option "import_defaults"
```

After the fix:

```
IMPORT FOREIGN SCHEMA
                          Foreign table "erp.items"
 Column  |  Type   | Collation | Nullable | Default |       FDW options
---------+---------+-----------+----------+---------+-------------------------
 item_id | integer |           | not null |         | (column_name 'item_id')
 qty     | integer |           |          | 0       | (column_name 'qty')
Server: erp
FDW options: (schema_name 'public', table_name 'items')
```

## 17. file_fdw: filename is on the server
<a id="17-file-fdw-filename-on-the-server"></a>

For file_fdw the server is only a name. The hint says so: there are no valid options in this context.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- HV00D · file_fdw: filename is on the server
-- Reproduced and fixed on PostgreSQL 17.12 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as postgres
COPY (VALUES ('item_id;item_name'), ('1;bolt'), ('2;nut')) TO '/tmp/items.csv';
CREATE EXTENSION file_fdw;

-- [2] Reproduce · run as postgres · expect ERROR: HV00D
CREATE SERVER csv_files FOREIGN DATA WRAPPER file_fdw
  OPTIONS (filename '/tmp/items.csv');

-- [3] Check the cause · run as postgres
SELECT fdwname, fdwvalidator::regproc FROM pg_foreign_data_wrapper;

-- [4] Fix · run as postgres
CREATE SERVER csv_files FOREIGN DATA WRAPPER file_fdw;

-- [5] After the fix · run as postgres · expect no error
CREATE FOREIGN TABLE items_csv (item_id int, item_name text) SERVER csv_files
  OPTIONS (filename '/tmp/items.csv', format 'csv', delimiter ';', header 'true');
SELECT * FROM items_csv;
```

Actual error output:

```
ERROR:  HV00D: invalid option "filename"
HINT:  There are no valid options in this context.
```

After the fix:

```
CREATE FOREIGN TABLE
 item_id | item_name
---------+-----------
       1 | bolt
       2 | nut
(2 rows)
```

## 18. file_fdw: separator and skip from another CSV tool
<a id="18-file-fdw-separator-and-skip"></a>

file_fdw uses the option names of COPY: delimiter for the separator and header for the title line. There is no skip.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- HV00D · file_fdw: separator and skip from another CSV tool
-- Reproduced and fixed on PostgreSQL 17.12 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as postgres
COPY (VALUES ('item_id;item_name'), ('1;bolt'), ('2;nut')) TO '/tmp/items.csv';
CREATE EXTENSION file_fdw;
CREATE SERVER csv_files FOREIGN DATA WRAPPER file_fdw;

-- [2] Reproduce · run as postgres · expect ERROR: HV00D
CREATE FOREIGN TABLE items_csv (item_id int, item_name text) SERVER csv_files
  OPTIONS (filename '/tmp/items.csv', format 'csv', separator ';', skip '1');

-- [3] Check the cause · run as postgres
SELECT pg_read_file('/tmp/items.csv') AS file_content;

-- [4] Fix: run the corrected statement · run as postgres · expect no error
CREATE FOREIGN TABLE items_csv (item_id int, item_name text) SERVER csv_files
  OPTIONS (filename '/tmp/items.csv', format 'csv', delimiter ';', header 'true');
SELECT * FROM items_csv;
```

Actual error output:

```
ERROR:  HV00D: invalid option "separator"
```

After the fix:

```
CREATE FOREIGN TABLE
 item_id | item_name
---------+-----------
       1 | bolt
       2 | nut
(2 rows)
```

## 19. file_fdw: force_not_null is on the table
<a id="19-file-fdw-force-not-null-on-the-table"></a>

In COPY this option takes a list of columns. In file_fdw it is a yes/no option on each column.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- HV00D · file_fdw: force_not_null is on the table
-- Reproduced and fixed on PostgreSQL 17.12 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as postgres
COPY (VALUES ('1,bolt'), ('2,')) TO '/tmp/notes.csv';
CREATE EXTENSION file_fdw;
CREATE SERVER csv_files FOREIGN DATA WRAPPER file_fdw;

-- [2] Reproduce · run as postgres · expect ERROR: HV00D
CREATE FOREIGN TABLE notes_csv (item_id int, note text) SERVER csv_files
  OPTIONS (filename '/tmp/notes.csv', format 'csv', force_not_null 'note');

-- [3] Check the cause · run as postgres
SELECT pg_read_file('/tmp/notes.csv') AS file_content;

-- [4] Fix: run the corrected statement · run as postgres · expect no error
CREATE FOREIGN TABLE notes_csv (item_id int, note text OPTIONS (force_not_null 'true'))
  SERVER csv_files OPTIONS (filename '/tmp/notes.csv', format 'csv');
SELECT item_id, note, note IS NULL AS is_null FROM notes_csv;
```

Actual error output:

```
ERROR:  HV00D: invalid option "force_not_null"
```

After the fix:

```
CREATE FOREIGN TABLE
 item_id | note | is_null
---------+------+---------
       1 | bolt | f
       2 |      | f
(2 rows)
```

## 20. file_fdw: on_error is not available on this version
<a id="20-file-fdw-on-error-on-version-17"></a>

COPY in PostgreSQL 17 can skip bad rows with ON_ERROR ignore, but file_fdw on the same 17.12 server does not know the option.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- HV00D · file_fdw: on_error is not available on this version
-- Reproduced and fixed on PostgreSQL 17.12 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as postgres
COPY (VALUES ('1,40'), ('2,n/a'), ('3,7')) TO '/tmp/stock.csv';
CREATE EXTENSION file_fdw;
CREATE SERVER csv_files FOREIGN DATA WRAPPER file_fdw;

-- [2] Reproduce · run as postgres · expect ERROR: HV00D
CREATE FOREIGN TABLE stock_csv (item_id int, qty int) SERVER csv_files
  OPTIONS (filename '/tmp/stock.csv', format 'csv', on_error 'ignore');

-- [3] Check the cause · run as postgres
SHOW server_version;

-- [4] Fix: run the corrected statement · run as postgres · expect no error
CREATE TEMP TABLE stock_load (item_id int, qty int);
COPY stock_load FROM '/tmp/stock.csv' WITH (FORMAT csv, ON_ERROR ignore);
SELECT * FROM stock_load;
```

Actual error output:

```
ERROR:  HV00D: invalid option "on_error"
```

After the fix:

```
CREATE TABLE
NOTICE:  00000: 1 row was skipped due to data type incompatibility
COPY 2
 item_id | qty
---------+-----
       1 |  40
       3 |   7
(2 rows)
```

---
Source: [ErrorFixLab — HV00D](https://errorfixlab.96ssg.com/en/pg-hv00d/). Outputs are copied from the verification run, not written by hand.
