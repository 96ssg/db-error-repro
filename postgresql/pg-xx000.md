# PostgreSQL XX000: tuple concurrently updated

Two sessions changed the same catalog row, for example two GRANTs on one table, or a value was too large to turn into text.

Verified on **PostgreSQL 17.12** (`postgres:17`) · 2026-12-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/pg-xx000/) · [한국어](https://errorfixlab.96ssg.com/ko/pg-xx000/) · [日本語](https://errorfixlab.96ssg.com/ja/pg-xx000/)

## Causes

1. [Two deploys GRANT on the same table at the same time](#1-two-deploys-grant-on-one-table)
2. [CREATE OR REPLACE FUNCTION runs on two servers at startup](#2-create-or-replace-function-twice)
3. [GRANT runs while a migration alters the table](#3-grant-while-a-migration-alters-the-table)
4. [One conflict cancels GRANT ON ALL TABLES IN SCHEMA](#4-one-conflict-cancels-grant-on-all-tables)
5. [The failed GRANT rolls back the whole migration](#5-migration-rolls-back-because-of-the-grant)
6. [Every new tenant gets a GRANT on one shared schema](#6-every-new-tenant-gets-a-schema-grant)
7. [Two jobs ALTER the same role](#7-two-jobs-alter-the-same-role)
8. [ALTER ROLE ... SET from two scripts](#8-alter-role-set-from-two-scripts)
9. [ALTER DEFAULT PRIVILEGES from two scripts](#9-default-privileges-from-two-scripts)
10. [The table is dropped and rebuilt while a GRANT waits (concurrently deleted)](#10-table-is-dropped-and-rebuilt-every-night)
11. [Selecting a bytea value larger than about 512 MB (invalid memory alloc request size)](#11-bytea-over-half-a-gigabyte)
12. [COPY or a dump stops at one large bytea row](#12-copy-stops-at-a-large-bytea-row)

## 1. Two deploys GRANT on the same table at the same time
<a id="1-two-deploys-grant-on-one-table"></a>

A table's permissions are stored in one catalog row. A granted SELECT to report_user and had not committed. B granted to a different role, batch_user, waited, and failed when A committed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- XX000 · Two deploys GRANT on the same table at the same time
-- Reproduced and fixed on PostgreSQL 17.12 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as postgres
CREATE ROLE report_user;
CREATE ROLE batch_user;

-- [2] Setup · run as lab_a
CREATE TABLE orders (
  id     int PRIMARY KEY,
  amount int NOT NULL
);
INSERT INTO orders VALUES (1, 300), (2, 500);

-- [3] Reproduce · expect ERROR: XX000 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
BEGIN;
GRANT SELECT ON orders TO report_user;
-- Session B · run as lab_a · waits (lock / still running)
GRANT SELECT, INSERT ON orders TO batch_user;
-- Session A · run as lab_a
COMMIT;

-- [4] Check the cause · run as lab_a
SELECT grantee, privilege_type
FROM information_schema.role_table_grants
WHERE table_name = 'orders' AND grantee <> 'lab_a'
ORDER BY grantee, privilege_type;

-- [5] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
BEGIN;
SELECT pg_advisory_xact_lock(7001);
GRANT SELECT ON orders TO report_user;
-- Session B · Fix · run as lab_a · waits (lock / still running)
BEGIN;
SELECT pg_advisory_xact_lock(7001);
GRANT SELECT, INSERT ON orders TO batch_user;
COMMIT;
-- Session A · run as lab_a
COMMIT;
-- Session B · Check · run as lab_a
SELECT grantee, privilege_type
FROM information_schema.role_table_grants
WHERE table_name = 'orders' AND grantee <> 'lab_a'
ORDER BY grantee, privilege_type;
```

Actual error output:

```
[A] BEGIN
GRANT
[A] COMMIT
[B] ERROR:  XX000: tuple concurrently updated
```

After the fix:

```
[A] BEGIN
 pg_advisory_xact_lock
-----------------------

(1 row)

GRANT
[A] COMMIT
[B] BEGIN
 pg_advisory_xact_lock
-----------------------

(1 row)

GRANT
COMMIT
[B]    grantee   | privilege_type
-------------+----------------
 batch_user  | INSERT
 batch_user  | SELECT
 report_user | SELECT
(3 rows)
```

## 2. CREATE OR REPLACE FUNCTION runs on two servers at startup
<a id="2-create-or-replace-function-twice"></a>

Both servers run the same migration when they start. The function text is identical, and B still fails, because OR REPLACE rewrites the function's row in pg_proc either way.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- XX000 · CREATE OR REPLACE FUNCTION runs on two servers at startup
-- Reproduced and fixed on PostgreSQL 17.12 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE FUNCTION tax(amount numeric) RETURNS numeric
LANGUAGE sql AS 'SELECT amount * 0.08';

-- [2] Reproduce · expect ERROR: XX000 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
BEGIN;
CREATE OR REPLACE FUNCTION tax(amount numeric) RETURNS numeric
LANGUAGE sql AS 'SELECT amount * 0.10';
-- Session B · run as lab_a · waits (lock / still running)
CREATE OR REPLACE FUNCTION tax(amount numeric) RETURNS numeric
LANGUAGE sql AS 'SELECT amount * 0.10';
-- Session A · run as lab_a
COMMIT;

-- [3] Check the cause · run as lab_a
SELECT proname, prosrc
FROM pg_proc
WHERE proname = 'tax';

-- [4] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
BEGIN;
SELECT pg_try_advisory_xact_lock(7002) AS my_turn;
CREATE OR REPLACE FUNCTION tax(amount numeric) RETURNS numeric
LANGUAGE sql AS 'SELECT amount * 0.10';
-- Session B · Fix · run as lab_a
BEGIN;
SELECT pg_try_advisory_xact_lock(7002) AS my_turn \gset
\if :my_turn
  \echo run the migration
\else
  \echo another server is running it, skip
\endif
COMMIT;
-- Session A · run as lab_a
COMMIT;
-- Session B · Check · run as lab_a
SELECT tax(1000);
```

Actual error output:

```
[A] BEGIN
CREATE FUNCTION
[A] COMMIT
[B] ERROR:  XX000: tuple concurrently updated
```

After the fix:

```
[A] BEGIN
 my_turn
---------
 t
(1 row)

CREATE FUNCTION
[B] BEGIN
another server is running it, skip
COMMIT
[A] COMMIT
[B]   tax
--------
 100.00
(1 row)
```

## 3. GRANT runs while a migration alters the table
<a id="3-grant-while-a-migration-alters-the-table"></a>

A turned on row level security with ALTER TABLE. B's GRANT touched the same row of pg_class and failed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- XX000 · GRANT runs while a migration alters the table
-- Reproduced and fixed on PostgreSQL 17.12 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (
  id     int PRIMARY KEY,
  amount int NOT NULL
);
INSERT INTO orders VALUES (1, 300), (2, 500);

-- [2] Reproduce · expect ERROR: XX000 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
BEGIN;
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
-- Session B · run as lab_a · waits (lock / still running)
GRANT SELECT ON orders TO lab_b;
-- Session A · run as lab_a
COMMIT;

-- [3] Check the cause · run as lab_a
SELECT relname, relrowsecurity, relacl
FROM pg_class
WHERE relname = 'orders' AND relnamespace = 'lab_a'::regnamespace;

-- [4] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
BEGIN;
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
-- Session B · Fix · run as lab_a · waits (lock / still running)
BEGIN;
LOCK TABLE orders IN SHARE UPDATE EXCLUSIVE MODE;
GRANT SELECT ON orders TO lab_b;
COMMIT;
-- Session A · run as lab_a
COMMIT;
-- Session B · Check · run as lab_a
SELECT relname, relrowsecurity, relacl
FROM pg_class
WHERE relname = 'orders' AND relnamespace = 'lab_a'::regnamespace;
```

Actual error output:

```
[A] BEGIN
ALTER TABLE
[A] COMMIT
[B] ERROR:  XX000: tuple concurrently updated
```

After the fix:

```
[A] BEGIN
ALTER TABLE
[A] COMMIT
[B] BEGIN
LOCK TABLE
GRANT
COMMIT
[B]  relname | relrowsecurity |                relacl
---------+----------------+--------------------------------------
 orders  | t              | {lab_a=arwdDxtm/lab_a,lab_b=r/lab_a}
(1 row)
```

## 4. One conflict cancels GRANT ON ALL TABLES IN SCHEMA
<a id="4-one-conflict-cancels-grant-on-all-tables"></a>

A touched only orders. B granted SELECT on every table in the schema and hit the conflict on that one. The statement is all or nothing, so customers and payments were left without the grant as well.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- XX000 · One conflict cancels GRANT ON ALL TABLES IN SCHEMA
-- Reproduced and fixed on PostgreSQL 17.12 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as postgres
CREATE ROLE report_user;

-- [2] Setup · run as lab_a
CREATE TABLE customers (id int PRIMARY KEY);
CREATE TABLE orders    (id int PRIMARY KEY);
CREATE TABLE payments  (id int PRIMARY KEY);

-- [3] Reproduce · expect ERROR: XX000 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
BEGIN;
GRANT SELECT ON orders TO report_user;
-- Session B · run as lab_a · waits (lock / still running)
GRANT SELECT ON ALL TABLES IN SCHEMA lab_a TO lab_b;
-- Session A · run as lab_a
COMMIT;

-- [4] Check the cause · run as lab_a
SELECT tablename,
       has_table_privilege('lab_b', 'lab_a.' || tablename, 'SELECT') AS lab_b_can_read
FROM pg_tables
WHERE schemaname = 'lab_a'
ORDER BY tablename;

-- [5] Fix · run as lab_a
GRANT SELECT ON ALL TABLES IN SCHEMA lab_a TO lab_b;

-- [6] After the fix · run as lab_a · expect no error
SELECT tablename,
       has_table_privilege('lab_b', 'lab_a.' || tablename, 'SELECT') AS lab_b_can_read
FROM pg_tables
WHERE schemaname = 'lab_a'
ORDER BY tablename;
```

Actual error output:

```
[A] BEGIN
GRANT
[A] COMMIT
[B] ERROR:  XX000: tuple concurrently updated
```

After the fix:

```
 tablename | lab_b_can_read
-----------+----------------
 customers | t
 orders    | t
 payments  | t
(3 rows)
```

## 5. The failed GRANT rolls back the whole migration
<a id="5-migration-rolls-back-because-of-the-grant"></a>

B's transaction created refunds and then ran the GRANT that failed. Its COMMIT answered ROLLBACK, and the new table was gone too.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- XX000 · The failed GRANT rolls back the whole migration
-- Reproduced and fixed on PostgreSQL 17.12 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as postgres
CREATE ROLE report_user;

-- [2] Setup · run as lab_a
CREATE TABLE orders (
  id     int PRIMARY KEY,
  amount int NOT NULL
);
INSERT INTO orders VALUES (1, 300), (2, 500);

-- [3] Reproduce · expect ERROR: XX000 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
BEGIN;
GRANT SELECT ON orders TO report_user;
-- Session B · run as lab_a
BEGIN;
CREATE TABLE refunds (id int PRIMARY KEY);
-- Session B · run as lab_a · waits (lock / still running)
GRANT SELECT ON orders TO lab_b;
-- Session A · run as lab_a
COMMIT;
-- Session B · run as lab_a
COMMIT;

-- [4] Check the cause · run as lab_a
SELECT to_regclass('refunds') AS refunds_table,
       has_table_privilege('lab_b', 'orders', 'SELECT') AS lab_b_can_read;

-- [5] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
BEGIN;
GRANT SELECT ON orders TO report_user;
-- Session B · run as lab_a
BEGIN;
CREATE TABLE refunds (id int PRIMARY KEY);
-- Session B · Fix · run as lab_a · waits (lock / still running)
DO $$
BEGIN
  FOR i IN 1..5 LOOP
    BEGIN
      GRANT SELECT ON orders TO lab_b;
      RAISE NOTICE 'granted on try %', i;
      RETURN;
    EXCEPTION WHEN internal_error THEN
      IF SQLERRM NOT LIKE 'tuple concurrently%' OR i = 5 THEN
        RAISE;
      END IF;
      PERFORM pg_sleep(0.2);
    END;
  END LOOP;
END $$;
-- Session A · run as lab_a
COMMIT;
-- Session B · run as lab_a
COMMIT;
-- Session B · Check · run as lab_a
SELECT to_regclass('refunds') AS refunds_table,
       has_table_privilege('lab_b', 'orders', 'SELECT') AS lab_b_can_read;
```

Actual error output:

```
[A] BEGIN
GRANT
[B] BEGIN
CREATE TABLE
[A] COMMIT
[B] ERROR:  XX000: tuple concurrently updated
[B] ROLLBACK
```

After the fix:

```
[A] BEGIN
GRANT
[B] BEGIN
CREATE TABLE
[A] COMMIT
[B] NOTICE:  00000: granted on try 2
DO
[B] COMMIT
[B]  refunds_table | lab_b_can_read
---------------+----------------
 refunds       | t
(1 row)
```

## 6. Every new tenant gets a GRANT on one shared schema
<a id="6-every-new-tenant-gets-a-schema-grant"></a>

Two sign-ups ran at the same moment. Each granted USAGE on schema shared to its own new role, and both wanted to rewrite the single row of that schema.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- XX000 · Every new tenant gets a GRANT on one shared schema
-- Reproduced and fixed on PostgreSQL 17.12 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as postgres
CREATE SCHEMA shared;
CREATE ROLE tenant_1;
CREATE ROLE tenant_2;

-- [2] Reproduce · expect ERROR: XX000 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as postgres
BEGIN;
GRANT USAGE ON SCHEMA shared TO tenant_1;
-- Session B · run as postgres · waits (lock / still running)
GRANT USAGE ON SCHEMA shared TO tenant_2;
-- Session A · run as postgres
COMMIT;

-- [3] Check the cause · run as postgres
SELECT nspname, nspacl
FROM pg_namespace
WHERE nspname = 'shared';

-- [4] Fix · run as postgres
CREATE ROLE tenants;
GRANT USAGE ON SCHEMA shared TO tenants;

-- [5] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as postgres
BEGIN;
GRANT tenants TO tenant_1;
-- Session B · run as postgres · waits (lock / still running)
GRANT tenants TO tenant_2;
-- Session A · run as postgres
COMMIT;
-- Session B · Check · run as postgres
SELECT has_schema_privilege('tenant_1', 'shared', 'USAGE') AS tenant_1,
       has_schema_privilege('tenant_2', 'shared', 'USAGE') AS tenant_2;
```

Actual error output:

```
[A] BEGIN
GRANT
[A] COMMIT
[B] ERROR:  XX000: tuple concurrently updated
```

After the fix:

```
[A] BEGIN
GRANT ROLE
[A] COMMIT
[B] GRANT ROLE
[B]  tenant_1 | tenant_2
----------+----------
 t        | t
(1 row)
```

## 7. Two jobs ALTER the same role
<a id="7-two-jobs-alter-the-same-role"></a>

A extended the expiry date of app_user. B set a connection limit on it. They are different attributes in the same pg_authid row, so B failed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- XX000 · Two jobs ALTER the same role
-- Reproduced and fixed on PostgreSQL 17.12 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as postgres
CREATE ROLE app_user LOGIN PASSWORD 'App#2026' VALID UNTIL '2026-12-31';

-- [2] Reproduce · expect ERROR: XX000 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as postgres
BEGIN;
ALTER ROLE app_user VALID UNTIL '2027-03-31';
-- Session B · run as postgres · waits (lock / still running)
ALTER ROLE app_user CONNECTION LIMIT 20;
-- Session A · run as postgres
COMMIT;

-- [3] Check the cause · run as postgres
SELECT rolname, rolvaliduntil, rolconnlimit
FROM pg_roles
WHERE rolname = 'app_user';

-- [4] Fix · run as postgres
ALTER ROLE app_user CONNECTION LIMIT 20;

-- [5] After the fix · run as postgres · expect no error
SELECT rolname, rolvaliduntil, rolconnlimit
FROM pg_roles
WHERE rolname = 'app_user';
```

Actual error output:

```
[A] BEGIN
ALTER ROLE
[A] COMMIT
[B] ERROR:  XX000: tuple concurrently updated
```

After the fix:

```
 rolname  |     rolvaliduntil      | rolconnlimit
----------+------------------------+--------------
 app_user | 2027-03-31 00:00:00+00 |           20
(1 row)
```

## 8. ALTER ROLE ... SET from two scripts
<a id="8-alter-role-set-from-two-scripts"></a>

A changed work_mem, B set statement_timeout. All settings of a role are kept together in one array, so two different parameters still collide.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- XX000 · ALTER ROLE ... SET from two scripts
-- Reproduced and fixed on PostgreSQL 17.12 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as postgres
CREATE ROLE app_user LOGIN;
ALTER ROLE app_user SET work_mem = '8MB';

-- [2] Reproduce · expect ERROR: XX000 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as postgres
BEGIN;
ALTER ROLE app_user SET work_mem = '16MB';
-- Session B · run as postgres · waits (lock / still running)
ALTER ROLE app_user SET statement_timeout = '30s';
-- Session A · run as postgres
COMMIT;

-- [3] Check the cause · run as postgres
SELECT setrole::regrole AS role, setconfig
FROM pg_db_role_setting
WHERE setrole = 'app_user'::regrole;

-- [4] Fix · run as postgres
ALTER ROLE app_user SET statement_timeout = '30s';

-- [5] After the fix · run as postgres · expect no error
SELECT setrole::regrole AS role, setconfig
FROM pg_db_role_setting
WHERE setrole = 'app_user'::regrole;
```

Actual error output:

```
[A] BEGIN
ALTER ROLE
[A] COMMIT
[B] ERROR:  XX000: tuple concurrently updated
```

After the fix:

```
   role   |               setconfig
----------+---------------------------------------
 app_user | {work_mem=16MB,statement_timeout=30s}
(1 row)
```

## 9. ALTER DEFAULT PRIVILEGES from two scripts
<a id="9-default-privileges-from-two-scripts"></a>

Default privileges for tables in one schema are also a single row. A added report_user; B wanted to add batch_user and failed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- XX000 · ALTER DEFAULT PRIVILEGES from two scripts
-- Reproduced and fixed on PostgreSQL 17.12 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as postgres
CREATE ROLE report_user;
CREATE ROLE batch_user;

-- [2] Setup · run as lab_a
ALTER DEFAULT PRIVILEGES IN SCHEMA lab_a GRANT SELECT ON TABLES TO lab_b;

-- [3] Reproduce · expect ERROR: XX000 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
BEGIN;
ALTER DEFAULT PRIVILEGES IN SCHEMA lab_a GRANT SELECT ON TABLES TO report_user;
-- Session B · run as lab_a · waits (lock / still running)
ALTER DEFAULT PRIVILEGES IN SCHEMA lab_a GRANT SELECT ON TABLES TO batch_user;
-- Session A · run as lab_a
COMMIT;

-- [4] Check the cause · run as lab_a
SELECT defaclnamespace::regnamespace AS schema, defaclobjtype, defaclacl
FROM pg_default_acl;

-- [5] Fix · run as lab_a
ALTER DEFAULT PRIVILEGES IN SCHEMA lab_a
  GRANT SELECT ON TABLES TO report_user, batch_user;

-- [6] After the fix · run as lab_a · expect no error
CREATE TABLE invoices (id int PRIMARY KEY);
SELECT grantee, privilege_type
FROM information_schema.role_table_grants
WHERE table_name = 'invoices' AND grantee <> 'lab_a'
ORDER BY grantee;
```

Actual error output:

```
[A] BEGIN
ALTER DEFAULT PRIVILEGES
[A] COMMIT
[B] ERROR:  XX000: tuple concurrently updated
```

After the fix:

```
CREATE TABLE
   grantee   | privilege_type
-------------+----------------
 batch_user  | SELECT
 lab_b       | SELECT
 report_user | SELECT
(3 rows)
```

## 10. The table is dropped and rebuilt while a GRANT waits (concurrently deleted)
<a id="10-table-is-dropped-and-rebuilt-every-night"></a>

The nightly job runs DROP TABLE and CREATE TABLE in one transaction. The GRANT had already found the old table and waited for it. After the commit that table no longer existed, so the message ends in deleted instead of updated.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- XX000 · The table is dropped and rebuilt while a GRANT waits (concurrently deleted)
-- Reproduced and fixed on PostgreSQL 17.12 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
GRANT USAGE ON SCHEMA lab_a TO lab_b;
CREATE TABLE daily_sales AS SELECT 1 AS shop_id, 700 AS total;

-- [2] Reproduce · expect ERROR: XX000 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
BEGIN;
DROP TABLE daily_sales;
CREATE TABLE daily_sales AS SELECT 1 AS shop_id, 800 AS total;
-- Session B · run as lab_a · waits (lock / still running)
GRANT SELECT ON daily_sales TO lab_b;
-- Session A · run as lab_a
COMMIT;

-- [3] Check the cause · run as lab_a
SELECT relname, relacl
FROM pg_class
WHERE oid = 'daily_sales'::regclass;

-- [4] Fix · run as lab_a
ALTER DEFAULT PRIVILEGES IN SCHEMA lab_a GRANT SELECT ON TABLES TO lab_b;

-- [5] After the fix · expect no error · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
BEGIN;
DROP TABLE daily_sales;
CREATE TABLE daily_sales AS SELECT 1 AS shop_id, 800 AS total;
-- Session B · run as lab_b · waits (lock / still running)
SELECT * FROM lab_a.daily_sales;
-- Session A · run as lab_a
COMMIT;
```

Actual error output:

```
[A] BEGIN
DROP TABLE
SELECT 1
[A] COMMIT
[B] ERROR:  XX000: tuple concurrently deleted
```

After the fix:

```
[A] BEGIN
DROP TABLE
SELECT 1
[A] COMMIT
[B]  shop_id | total
---------+-------
       1 |   800
(1 row)
```

## 11. Selecting a bytea value larger than about 512 MB (invalid memory alloc request size)
<a id="11-bytea-over-half-a-gigabyte"></a>

The file is 540,000,000 bytes. psql receives bytea as hex text, two characters per byte plus \x, and that text would need 1,080,000,003 bytes. PostgreSQL refuses a normal allocation of 1 GB or more.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- XX000 · Selecting a bytea value larger than about 512 MB (invalid memory alloc request size)
-- Reproduced and fixed on PostgreSQL 17.12 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE attachments (id int PRIMARY KEY, body bytea);
INSERT INTO attachments
VALUES (1, convert_to(repeat('x', 540000000), 'UTF8'));

-- [2] Reproduce · run as lab_a · expect ERROR: XX000
SELECT body FROM attachments WHERE id = 1;

-- [3] Check the cause · run as lab_a
SELECT id, octet_length(body) AS bytes,
       octet_length(body)::bigint * 2 + 3 AS hex_text_bytes
FROM attachments;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT part, octet_length(substring(body FROM part * 100000000 + 1 FOR 100000000)) AS bytes
FROM attachments, generate_series(0, 5) AS part
WHERE id = 1
ORDER BY part;
```

Actual error output:

```
ERROR:  XX000: invalid memory alloc request size 1080000003
```

After the fix:

```
 part |   bytes
------+-----------
    0 | 100000000
    1 | 100000000
    2 | 100000000
    3 | 100000000
    4 | 100000000
    5 |  40000000
(6 rows)
```

## 12. COPY or a dump stops at one large bytea row
<a id="12-copy-stops-at-a-large-bytea-row"></a>

COPY writes text by default and stopped with the same number, 1080000003. The server's error names neither the table nor the row. In a separate run, pg_dump stopped on this table with the same number; it did name the table, but not the row.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- XX000 · COPY or a dump stops at one large bytea row
-- Reproduced and fixed on PostgreSQL 17.12 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as postgres
CREATE SCHEMA files;
CREATE TABLE files.attachments (id int PRIMARY KEY, body bytea);
INSERT INTO files.attachments VALUES (1, 'small file');
INSERT INTO files.attachments
VALUES (2, convert_to(repeat('x', 540000000), 'UTF8'));

-- [2] Reproduce · run as postgres · expect ERROR: XX000
COPY files.attachments TO '/dev/null';

-- [3] Check the cause · run as postgres
SELECT id, octet_length(body) AS bytes
FROM files.attachments
WHERE octet_length(body) > 536870000;

-- [4] Fix: run the corrected statement · run as postgres · expect no error
COPY files.attachments TO '/dev/null' (FORMAT binary);
```

Actual error output:

```
ERROR:  XX000: invalid memory alloc request size 1080000003
```

After the fix:

```
COPY 2
```

---
Source: [ErrorFixLab — XX000](https://errorfixlab.96ssg.com/en/pg-xx000/). Outputs are copied from the verification run, not written by hand.
