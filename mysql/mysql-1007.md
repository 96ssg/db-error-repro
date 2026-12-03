# MySQL ERROR 1007 (HY000): Can't create database 'shop'; database exists

A database with that name already exists on the server.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-02

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1007/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1007/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1007/)

## Causes

1. [The database already exists (the script ran before)](#1-script-run-twice)

## 1. The database already exists (the script ran before)
<a id="1-script-run-twice"></a>

shop was created earlier and already has a products table with 1 row. Running CREATE DATABASE shop again fails. information_schema.schemata shows shop with character set utf8mb4.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1007 · The database already exists (the script ran before)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-02
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE TABLE shop.products (id INT PRIMARY KEY, name VARCHAR(50));
INSERT INTO shop.products VALUES (1, 'Pen');

-- [2] Reproduce · run as root · expect ERROR 1007
CREATE DATABASE shop;

-- [3] Check the cause · run as root
SELECT schema_name, default_character_set_name AS charset FROM information_schema.schemata WHERE schema_name = 'shop';
SELECT COUNT(*) FROM shop.products;

-- [4] Fix: run the corrected statement · run as root · expect no error
CREATE DATABASE IF NOT EXISTS shop;
SHOW WARNINGS;
SELECT COUNT(*) FROM shop.products;
```

Actual error output:

```
ERROR 1007 (HY000): Can't create database 'shop'; database exists
```

After the fix:

```
Query OK, 1 row affected, 1 warning (0.01 sec)

+-------+------+-----------------------------------------------+
| Level | Code | Message                                       |
+-------+------+-----------------------------------------------+
| Note  | 1007 | Can't create database 'shop'; database exists |
+-------+------+-----------------------------------------------+
1 row in set (0.00 sec)

+----------+
| COUNT(*) |
+----------+
|        1 |
+----------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1007](https://errorfixlab.96ssg.com/en/mysql-1007/). Outputs are copied from the verification run, not written by hand.
