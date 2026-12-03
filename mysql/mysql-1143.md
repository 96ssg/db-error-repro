# MySQL ERROR 1143 (42000): command denied to user for column

The user has privileges on only some columns, and the statement touches a column outside that list.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1143/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1143/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1143/)

## Causes

1. [Selecting a column that is not granted](#1-select-ungranted-column)
2. [Using an ungranted column in WHERE of an UPDATE](#2-where-uses-ungranted-column)
3. [Updating a column that has no UPDATE grant](#3-update-ungranted-column)

## 1. Selecting a column that is not granted
<a id="1-select-ungranted-column"></a>

SELECT id, name, salary FROM hr.emp failed on salary, even though id and name are granted. One ungranted column is enough.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1143 · Selecting a column that is not granted
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE hr;
CREATE TABLE hr.emp (id INT PRIMARY KEY, name VARCHAR(20), dept VARCHAR(10), salary INT);
INSERT INTO hr.emp VALUES (1, 'kim', 'sales', 4200), (2, 'lee', 'dev', 5100);
GRANT SELECT (id, name, dept), UPDATE (dept) ON hr.emp TO lab_a;

-- [2] Reproduce · run as lab_a · expect ERROR 1143
SELECT id, name, salary FROM hr.emp;

-- [3] Check the cause · run as lab_a
SELECT column_name, privilege_type FROM information_schema.column_privileges
WHERE table_schema = 'hr' AND table_name = 'emp' ORDER BY column_name, privilege_type;

-- [4] Fix · run as lab_a
SELECT id, name, dept FROM hr.emp;

-- [5] After the fix · run as lab_a · expect no error
SELECT id, name, dept FROM hr.emp;
```

Actual error output:

```
ERROR 1143 (42000): SELECT command denied to user 'lab_a'@'127.0.0.1' for column 'salary' in table 'emp'
```

After the fix:

```
+----+------+-------+
| id | name | dept  |
+----+------+-------+
|  1 | kim  | sales |
|  2 | lee  | dev   |
+----+------+-------+
2 rows in set (0.00 sec)
```

## 2. Using an ungranted column in WHERE of an UPDATE
<a id="2-where-uses-ungranted-column"></a>

lab_a may update dept, but UPDATE hr.emp SET dept = 'hq' WHERE salary > 5000 still failed. Reading salary in WHERE needs SELECT on it, so the message says SELECT command denied.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1143 · Using an ungranted column in WHERE of an UPDATE
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE hr;
CREATE TABLE hr.emp (id INT PRIMARY KEY, name VARCHAR(20), dept VARCHAR(10), salary INT);
INSERT INTO hr.emp VALUES (1, 'kim', 'sales', 4200), (2, 'lee', 'dev', 5100);
GRANT SELECT (id, name, dept), UPDATE (dept) ON hr.emp TO lab_a;

-- [2] Reproduce · run as lab_a · expect ERROR 1143
UPDATE hr.emp SET dept = 'hq' WHERE salary > 5000;

-- [3] Check the cause · run as lab_a
SELECT column_name, privilege_type FROM information_schema.column_privileges
WHERE table_schema = 'hr' AND table_name = 'emp' ORDER BY column_name, privilege_type;

-- [4] Fix · run as root
GRANT SELECT (salary) ON hr.emp TO lab_a;
SHOW GRANTS FOR lab_a;

-- [5] After the fix · run as lab_a · expect no error
UPDATE hr.emp SET dept = 'hq' WHERE salary > 5000;
SELECT id, name, dept FROM hr.emp;
```

Actual error output:

```
ERROR 1143 (42000): SELECT command denied to user 'lab_a'@'127.0.0.1' for column 'salary' in table 'emp'
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+------+-------+
| id | name | dept  |
+----+------+-------+
|  1 | kim  | sales |
|  2 | lee  | hq    |
+----+------+-------+
2 rows in set (0.00 sec)
```

## 3. Updating a column that has no UPDATE grant
<a id="3-update-ungranted-column"></a>

UPDATE hr.emp SET salary = 4500 WHERE id = 1 failed with UPDATE command denied ... for column 'salary'. Only dept was granted for UPDATE.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1143 · Updating a column that has no UPDATE grant
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE hr;
CREATE TABLE hr.emp (id INT PRIMARY KEY, name VARCHAR(20), dept VARCHAR(10), salary INT);
INSERT INTO hr.emp VALUES (1, 'kim', 'sales', 4200), (2, 'lee', 'dev', 5100);
GRANT SELECT (id, name, dept), UPDATE (dept) ON hr.emp TO lab_a;

-- [2] Reproduce · run as lab_a · expect ERROR 1143
UPDATE hr.emp SET salary = 4500 WHERE id = 1;

-- [3] Check the cause · run as lab_a
SELECT column_name, privilege_type FROM information_schema.column_privileges
WHERE table_schema = 'hr' AND table_name = 'emp' ORDER BY column_name, privilege_type;

-- [4] Fix · run as root
GRANT UPDATE (salary) ON hr.emp TO lab_a;

-- [5] After the fix · run as lab_a · expect no error
UPDATE hr.emp SET salary = 4500 WHERE id = 1;
SELECT id, name, dept FROM hr.emp WHERE id = 1;
```

Actual error output:

```
ERROR 1143 (42000): UPDATE command denied to user 'lab_a'@'127.0.0.1' for column 'salary' in table 'emp'
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+------+-------+
| id | name | dept  |
+----+------+-------+
|  1 | kim  | sales |
+----+------+-------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1143](https://errorfixlab.96ssg.com/en/mysql-1143/). Outputs are copied from the verification run, not written by hand.
