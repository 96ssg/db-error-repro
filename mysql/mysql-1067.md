# MySQL ERROR 1067 (42000): Invalid default value

The DEFAULT in CREATE TABLE is not a value the column can hold under the current sql_mode.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-29

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1067/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1067/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1067/)

## Causes

1. [DATETIME DEFAULT '0000-00-00 00:00:00' (NO_ZERO_DATE)](#1-zero-date-default)
2. [TIMESTAMP default before 1970](#2-timestamp-out-of-range)
3. [Default value does not fit the column (VARCHAR too short)](#3-default-too-long-or-wrong-type)

## 1. DATETIME DEFAULT '0000-00-00 00:00:00' (NO_ZERO_DATE)
<a id="1-zero-date-default"></a>

created_at DATETIME NOT NULL DEFAULT '0000-00-00 00:00:00' failed with ERROR 1067 for 'created_at'. SELECT @@sql_mode showed NO_ZERO_IN_DATE,NO_ZERO_DATE and STRICT_TRANS_TABLES, so a zero date is not accepted.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1067 · DATETIME DEFAULT '0000-00-00 00:00:00' (NO_ZERO_DATE)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1067
CREATE TABLE orders (id INT PRIMARY KEY, created_at DATETIME NOT NULL DEFAULT '0000-00-00 00:00:00');

-- [2] Check · run as lab_a
SELECT @@sql_mode;

-- [3] After the fix · run as lab_a · expect no error
CREATE TABLE orders (id INT PRIMARY KEY, created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP);
INSERT INTO orders (id) VALUES (1);
SELECT id, created_at IS NOT NULL AS has_created_at FROM orders;
```

Actual error output:

```
ERROR 1067 (42000): Invalid default value for 'created_at'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

Query OK, 1 row affected (0.01 sec)

+----+----------------+
| id | has_created_at |
+----+----------------+
|  1 |              1 |
+----+----------------+
1 row in set (0.00 sec)
```

## 2. TIMESTAMP default before 1970
<a id="2-timestamp-out-of-range"></a>

birth_at TIMESTAMP DEFAULT '1960-01-01 00:00:00' failed with ERROR 1067 for 'birth_at'. TIMESTAMP stores Unix time, and UNIX_TIMESTAMP('1960-01-01 00:00:00') returned 0, while 1970-01-02 was a positive value.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1067 · TIMESTAMP default before 1970
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1067
CREATE TABLE members (id INT PRIMARY KEY, birth_at TIMESTAMP DEFAULT '1960-01-01 00:00:00');

-- [2] Check · run as lab_a
SELECT UNIX_TIMESTAMP('1960-01-01 00:00:00') AS ts_1960, UNIX_TIMESTAMP('1970-01-02 00:00:00') > 0 AS ts_1970_ok;

-- [3] After the fix · run as lab_a · expect no error
CREATE TABLE members (id INT PRIMARY KEY, birth_at DATETIME DEFAULT '1960-01-01 00:00:00');
INSERT INTO members (id) VALUES (1);
SELECT * FROM members;
```

Actual error output:

```
ERROR 1067 (42000): Invalid default value for 'birth_at'
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

Query OK, 1 row affected (0.00 sec)

+----+---------------------+
| id | birth_at            |
+----+---------------------+
|  1 | 1960-01-01 00:00:00 |
+----+---------------------+
1 row in set (0.00 sec)
```

## 3. Default value does not fit the column (VARCHAR too short)
<a id="3-default-too-long-or-wrong-type"></a>

status VARCHAR(5) DEFAULT 'active' failed with ERROR 1067 for 'status'. CHAR_LENGTH('active') is 6, one more than the column allows.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1067 · Default value does not fit the column (VARCHAR too short)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-29
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1067
CREATE TABLE products (id INT PRIMARY KEY, status VARCHAR(5) DEFAULT 'active', stock INT DEFAULT 'none');

-- [2] Check · run as lab_a
SELECT CHAR_LENGTH('active') AS status_len;

-- [3] After the fix · run as lab_a · expect no error
CREATE TABLE products (id INT PRIMARY KEY, status VARCHAR(10) DEFAULT 'active', stock INT DEFAULT 0);
INSERT INTO products (id) VALUES (1);
SELECT * FROM products;
```

Actual error output:

```
ERROR 1067 (42000): Invalid default value for 'status'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

Query OK, 1 row affected (0.01 sec)

+----+--------+-------+
| id | status | stock |
+----+--------+-------+
|  1 | active |     0 |
+----+--------+-------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1067](https://errorfixlab.96ssg.com/en/mysql-1067/). Outputs are copied from the verification run, not written by hand.
