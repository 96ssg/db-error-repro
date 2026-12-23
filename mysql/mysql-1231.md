# MySQL ERROR 1231 (42000): Variable 'sql_mode' can't be set to the value of 'NO_AUTO_CREATE_USER'

The value given to SET is not one of the values that variable accepts.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1231/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1231/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1231/)

## Causes

1. [sql_mode still contains NO_AUTO_CREATE_USER (removed in MySQL 8.0)](#1-removed-sql-mode)
2. [Typo in the isolation level name (READ-COMMIT)](#2-isolation-level-typo)
3. [Used 'yes' for an ON/OFF variable](#3-boolean-as-word)

## 1. sql_mode still contains NO_AUTO_CREATE_USER (removed in MySQL 8.0)
<a id="1-removed-sql-mode"></a>

This mode name often comes from old my.cnf files, frameworks or dumps written for MySQL 5.7. MySQL 8.4 does not know it, so the whole SET sql_mode fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1231 · sql_mode still contains NO_AUTO_CREATE_USER (removed in MySQL 8.0)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1231
SET SESSION sql_mode = 'STRICT_TRANS_TABLES,NO_ENGINE_SUBSTITUTION,NO_AUTO_CREATE_USER';

-- [2] Fix · run as lab_a
SET SESSION sql_mode = 'STRICT_TRANS_TABLES,NO_ENGINE_SUBSTITUTION';
SELECT @@SESSION.sql_mode;

-- [3] After the fix · run as lab_a · expect no error
SET SESSION sql_mode = 'STRICT_TRANS_TABLES,NO_ENGINE_SUBSTITUTION';
SELECT @@SESSION.sql_mode;
```

Actual error output:

```
ERROR 1231 (42000): Variable 'sql_mode' can't be set to the value of 'NO_AUTO_CREATE_USER'
```

After the fix:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

+--------------------------------------------+
| @@SESSION.sql_mode                         |
+--------------------------------------------+
| STRICT_TRANS_TABLES,NO_ENGINE_SUBSTITUTION |
+--------------------------------------------+
1 row in set (0.00 sec)
```

## 2. Typo in the isolation level name (READ-COMMIT)
<a id="2-isolation-level-typo"></a>

transaction_isolation accepts only READ-UNCOMMITTED, READ-COMMITTED, REPEATABLE-READ and SERIALIZABLE. READ-COMMIT is missing TED.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1231 · Typo in the isolation level name (READ-COMMIT)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1231
SET SESSION transaction_isolation = 'READ-COMMIT';

-- [2] Fix · run as lab_a
SET SESSION transaction_isolation = 'READ-COMMITTED';
SELECT @@SESSION.transaction_isolation;

-- [3] After the fix · run as lab_a · expect no error
SET SESSION transaction_isolation = 'READ-COMMITTED';
SELECT @@SESSION.transaction_isolation;
```

Actual error output:

```
ERROR 1231 (42000): Variable 'transaction_isolation' can't be set to the value of 'READ-COMMIT'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+---------------------------------+
| @@SESSION.transaction_isolation |
+---------------------------------+
| READ-COMMITTED                  |
+---------------------------------+
1 row in set (0.00 sec)
```

## 3. Used 'yes' for an ON/OFF variable
<a id="3-boolean-as-word"></a>

autocommit is a boolean variable. It does not take 'yes'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1231 · Used 'yes' for an ON/OFF variable
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1231
SET autocommit = 'yes';

-- [2] Fix · run as lab_a
SET autocommit = 'ON';
SELECT @@autocommit;

-- [3] After the fix · run as lab_a · expect no error
SET autocommit = 'ON';
SELECT @@autocommit;
```

Actual error output:

```
ERROR 1231 (42000): Variable 'autocommit' can't be set to the value of 'yes'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+--------------+
| @@autocommit |
+--------------+
|            1 |
+--------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1231](https://errorfixlab.96ssg.com/en/mysql-1231/). Outputs are copied from the verification run, not written by hand.
