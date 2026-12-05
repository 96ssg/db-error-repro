# MySQL ERROR 1273 (HY000): Unknown collation: 'utf8mb4_uca1400_ai_ci'

The SQL names a collation that this MySQL server does not have, such as utf8mb4_uca1400_ai_ci.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1273/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1273/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1273/)

## Causes

1. [CREATE TABLE from a MariaDB dump with COLLATE=utf8mb4_uca1400_ai_ci](#1-mariadb-uca1400-collation)
2. [SET NAMES with a collation the server does not have](#2-set-names-collation)

## 1. CREATE TABLE from a MariaDB dump with COLLATE=utf8mb4_uca1400_ai_ci
<a id="1-mariadb-uca1400-collation"></a>

The table options say COLLATE=utf8mb4_uca1400_ai_ci. MySQL 8.4 has no collation by that name, so the table is not created.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1273 · CREATE TABLE from a MariaDB dump with COLLATE=utf8mb4_uca1400_ai_ci
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1273
CREATE TABLE members (
  id INT PRIMARY KEY,
  name VARCHAR(50)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_uca1400_ai_ci;

-- [2] Check the cause · run as lab_a
SELECT collation_name, is_default FROM information_schema.collations
WHERE collation_name IN ('utf8mb4_uca1400_ai_ci', 'utf8mb4_0900_ai_ci', 'utf8mb4_unicode_ci', 'utf8mb4_general_ci');

-- [3] Fix · run as lab_a
CREATE TABLE members (
  id INT PRIMARY KEY,
  name VARCHAR(50)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

-- [4] After the fix · run as lab_a · expect no error
SELECT table_name, table_collation FROM information_schema.tables
WHERE table_schema = DATABASE() AND table_name = 'members';
```

Actual error output:

```
ERROR 1273 (HY000): Unknown collation: 'utf8mb4_uca1400_ai_ci'
```

After the fix:

```
+------------+--------------------+
| TABLE_NAME | TABLE_COLLATION    |
+------------+--------------------+
| members    | utf8mb4_0900_ai_ci |
+------------+--------------------+
1 row in set (0.00 sec)
```

## 2. SET NAMES with a collation the server does not have
<a id="2-set-names-collation"></a>

The connection setting SET NAMES utf8mb4 COLLATE utf8mb4_uca1400_ai_ci fails the same way.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1273 · SET NAMES with a collation the server does not have
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1273
SET NAMES utf8mb4 COLLATE utf8mb4_uca1400_ai_ci;

-- [2] Fix · run as lab_a
SET NAMES utf8mb4 COLLATE utf8mb4_0900_ai_ci;
SELECT @@collation_connection;

-- [3] After the fix · run as lab_a · expect no error
SET NAMES utf8mb4 COLLATE utf8mb4_0900_ai_ci;
SELECT @@character_set_connection, @@collation_connection;
```

Actual error output:

```
ERROR 1273 (HY000): Unknown collation: 'utf8mb4_uca1400_ai_ci'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+----------------------------+------------------------+
| @@character_set_connection | @@collation_connection |
+----------------------------+------------------------+
| utf8mb4                    | utf8mb4_0900_ai_ci     |
+----------------------------+------------------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1273](https://errorfixlab.96ssg.com/en/mysql-1273/). Outputs are copied from the verification run, not written by hand.
