# MySQL ERROR 1270 (HY000): Illegal mix of collations for operation ' IN '

One IN or BETWEEN comparison uses columns with three different collations.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1270/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1270/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1270/)

## Causes

1. [IN (col1, col2) where all three columns have different collations](#1-in-three-collations)
2. [BETWEEN with a range table that has its own collations](#2-between-three-collations)

## 1. IN (col1, col2) where all three columns have different collations
<a id="1-in-three-collations"></a>

o.cust_code IN (v.cust_code, p.cust_code) compares orders (utf8mb4_0900_ai_ci), vip (utf8mb4_general_ci) and partner (utf8mb4_unicode_ci). The message shows all three.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1270 · IN (col1, col2) where all three columns have different collations
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, cust_code VARCHAR(10)) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
CREATE TABLE vip (cust_code VARCHAR(10)) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
CREATE TABLE partner (cust_code VARCHAR(10)) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
INSERT INTO orders VALUES (1, 'C01'), (2, 'C02'), (3, 'C03');
INSERT INTO vip VALUES ('C01');
INSERT INTO partner VALUES ('C03');

-- [2] Reproduce · run as lab_a · expect ERROR 1270
SELECT o.id, o.cust_code FROM orders o, vip v, partner p
 WHERE o.cust_code IN (v.cust_code, p.cust_code);

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, collation_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND column_name = 'cust_code' ORDER BY table_name;

-- [4] Fix · run as lab_a
ALTER TABLE vip CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
ALTER TABLE partner CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;

-- [5] After the fix · run as lab_a · expect no error
SELECT o.id, o.cust_code FROM orders o, vip v, partner p
 WHERE o.cust_code IN (v.cust_code, p.cust_code);
```

Actual error output:

```
ERROR 1270 (HY000): Illegal mix of collations (utf8mb4_0900_ai_ci,IMPLICIT), (utf8mb4_general_ci,IMPLICIT), (utf8mb4_unicode_ci,IMPLICIT) for operation ' IN '
```

After the fix:

```
+----+-----------+
| id | cust_code |
+----+-----------+
|  1 | C01       |
|  3 | C03       |
+----+-----------+
2 rows in set (0.00 sec)
```

## 2. BETWEEN with a range table that has its own collations
<a id="2-between-three-collations"></a>

items.item_code is utf8mb4_0900_ai_ci, while erp.code_range has from_code in the database default utf8mb4_unicode_ci and to_code declared as utf8mb4_general_ci. BETWEEN r.from_code AND r.to_code fails for operation 'between'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1270 · BETWEEN with a range table that has its own collations
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE erp CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE TABLE erp.code_range (from_code VARCHAR(10), to_code VARCHAR(10) COLLATE utf8mb4_general_ci);
INSERT INTO erp.code_range VALUES ('A100', 'A199');
GRANT SELECT ON erp.* TO lab_a;

-- [2] Setup · run as lab_a
CREATE TABLE items (item_code VARCHAR(10) PRIMARY KEY) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
INSERT INTO items VALUES ('A100'), ('A150'), ('B200');

-- [3] Reproduce · run as lab_a · expect ERROR 1270
SELECT i.item_code FROM items i, erp.code_range r
 WHERE i.item_code BETWEEN r.from_code AND r.to_code;

-- [4] Check the cause · run as lab_a
SELECT table_schema, table_name, column_name, collation_name FROM information_schema.columns WHERE column_name IN ('item_code', 'from_code', 'to_code') ORDER BY table_schema, column_name;

-- [5] Check · run as lab_a
SELECT from_code, to_code FROM erp.code_range;

-- [6] After the fix · run as lab_a · expect no error
SELECT i.item_code FROM items i, erp.code_range r
 WHERE i.item_code BETWEEN r.from_code COLLATE utf8mb4_0900_ai_ci
                       AND r.to_code COLLATE utf8mb4_0900_ai_ci;
```

Actual error output:

```
ERROR 1270 (HY000): Illegal mix of collations (utf8mb4_0900_ai_ci,IMPLICIT), (utf8mb4_unicode_ci,IMPLICIT), (utf8mb4_general_ci,IMPLICIT) for operation 'between'
```

After the fix:

```
+-----------+
| item_code |
+-----------+
| A100      |
| A150      |
+-----------+
2 rows in set (0.01 sec)
```

---
Source: [ErrorFixLab — 1270](https://errorfixlab.96ssg.com/en/mysql-1270/). Outputs are copied from the verification run, not written by hand.
