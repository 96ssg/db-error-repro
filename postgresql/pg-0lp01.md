# PostgreSQL 0LP01: role is a member of role

The GRANT would make a loop in role membership, because the target role is already a member of the granted role.

Verified on **PostgreSQL 17.12** (`postgres:17`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/pg-0lp01/) · [한국어](https://errorfixlab.96ssg.com/ko/pg-0lp01/) · [日本語](https://errorfixlab.96ssg.com/ja/pg-0lp01/)

## Causes

1. [Granting a role back in the reverse direction](#1-reverse-role-grant)
2. [An indirect cycle through several roles](#2-indirect-cycle)

## 1. Granting a role back in the reverse direction
<a id="1-reverse-role-grant"></a>

app_read was already granted to app_write (writers can read). GRANT app_write TO app_read would close the loop, so PostgreSQL refused it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 0LP01 · Granting a role back in the reverse direction
-- Reproduced and fixed on PostgreSQL 17.12 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as postgres
CREATE ROLE app_read;
CREATE ROLE app_write;
GRANT app_read TO app_write;

-- [2] Setup · run as lab_a
CREATE TABLE orders (id int PRIMARY KEY, amount int);
INSERT INTO orders VALUES (1, 12000);
GRANT USAGE ON SCHEMA lab_a TO app_read;
GRANT SELECT ON orders TO app_read;
GRANT INSERT ON orders TO app_write;

-- [3] Reproduce · run as postgres · expect ERROR: 0LP01
GRANT app_write TO app_read;

-- [4] Check the cause · run as postgres
SELECT r.rolname AS role, m.rolname AS member
FROM pg_auth_members a
JOIN pg_roles r ON r.oid = a.roleid
JOIN pg_roles m ON m.oid = a.member
WHERE r.rolname LIKE 'app\_%';

-- [5] Fix · run as postgres
GRANT app_write TO lab_b;

-- [6] After the fix · run as lab_b · expect no error
INSERT INTO lab_a.orders VALUES (2, 8000);
SELECT * FROM lab_a.orders ORDER BY id;
```

Actual error output:

```
ERROR:  0LP01: role "app_write" is a member of role "app_read"
```

After the fix:

```
INSERT 0 1
 id | amount
----+--------
  1 |  12000
  2 |   8000
(2 rows)
```

## 2. An indirect cycle through several roles
<a id="2-indirect-cycle"></a>

The chain was sales_read → sales_write → sales_admin. GRANT sales_admin TO sales_read failed with role "sales_admin" is a member of role "sales_read": sales_admin is already in sales_read through sales_write, even though no direct grant exists.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 0LP01 · An indirect cycle through several roles
-- Reproduced and fixed on PostgreSQL 17.12 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as postgres
CREATE ROLE sales_read;
CREATE ROLE sales_write;
CREATE ROLE sales_admin;
GRANT sales_read TO sales_write;
GRANT sales_write TO sales_admin;

-- [2] Setup · run as lab_a
CREATE TABLE sales (id int PRIMARY KEY, amount int);
INSERT INTO sales VALUES (1, 5000);
GRANT USAGE ON SCHEMA lab_a TO sales_read;
GRANT SELECT ON sales TO sales_read;

-- [3] Reproduce · run as postgres · expect ERROR: 0LP01
GRANT sales_admin TO sales_read;

-- [4] Check the cause · run as postgres
SELECT pg_has_role('sales_admin', 'sales_read', 'MEMBER') AS admin_has_read,
       pg_has_role('sales_read', 'sales_admin', 'MEMBER') AS read_has_admin;

-- [5] Fix · run as postgres
GRANT sales_admin TO lab_b;

-- [6] After the fix · run as lab_b · expect no error
SELECT * FROM lab_a.sales;
```

Actual error output:

```
ERROR:  0LP01: role "sales_admin" is a member of role "sales_read"
```

After the fix:

```
 id | amount
----+--------
  1 |   5000
(1 row)
```

---
Source: [ErrorFixLab — 0LP01](https://errorfixlab.96ssg.com/en/pg-0lp01/). Outputs are copied from the verification run, not written by hand.
