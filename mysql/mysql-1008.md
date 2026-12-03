# MySQL ERROR 1008 (HY000): Can't drop database; database doesn't exist

There is no database with exactly that name on the server.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-02

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1008/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1008/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1008/)

## Causes

1. [The database was already dropped (or never created)](#1-already-dropped)
2. [The name's case differs (Linux, lower_case_table_names = 0)](#2-name-case-differs)

## 1. The database was already dropped (or never created)
<a id="1-already-dropped"></a>

shop_test was dropped earlier, so the second DROP DATABASE shop_test fails. SHOW DATABASES LIKE 'shop%' returns Empty set. Typical in cleanup scripts that run more than once.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1008 · The database was already dropped (or never created)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop_test;
DROP DATABASE shop_test;

-- [2] Reproduce · run as root · expect ERROR 1008
DROP DATABASE shop_test;

-- [3] Check the cause · run as root
SHOW DATABASES LIKE 'shop%';

-- [4] Fix: run the corrected statement · run as root · expect no error
DROP DATABASE IF EXISTS shop_test;
SHOW DATABASES LIKE 'shop%';
```

Actual error output:

```
ERROR 1008 (HY000): Can't drop database 'shop_test'; database doesn't exist
```

After the fix:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

Empty set (0.00 sec)
```

## 2. The name's case differs (Linux, lower_case_table_names = 0)
<a id="2-name-case-differs"></a>

The database was created as ShopTest, but DROP DATABASE shoptest was run. @@lower_case_table_names is 0, so names are compared exactly. Searching information_schema.schemata with LOWER(schema_name) finds the real name ShopTest.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1008 · The name's case differs (Linux, lower_case_table_names = 0)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE ShopTest;

-- [2] Reproduce · run as root · expect ERROR 1008
DROP DATABASE shoptest;

-- [3] Check the cause · run as root
SELECT @@lower_case_table_names;
SELECT schema_name FROM information_schema.schemata WHERE LOWER(schema_name) = 'shoptest';

-- [4] Fix: run the corrected statement · run as root · expect no error
DROP DATABASE ShopTest;
SHOW DATABASES LIKE 'Shop%';
```

Actual error output:

```
ERROR 1008 (HY000): Can't drop database 'shoptest'; database doesn't exist
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

Empty set (0.00 sec)
```

---
Source: [ErrorFixLab — 1008](https://errorfixlab.96ssg.com/en/mysql-1008/). Outputs are copied from the verification run, not written by hand.
