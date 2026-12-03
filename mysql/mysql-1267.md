# MySQL ERROR 1267 (HY000): Illegal mix of collations for operation '='

Two strings with different collations were compared with '=', and MySQL could not pick one.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1267/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1267/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1267/)

## Causes

1. [JOIN columns with different collations](#1-join-different-collation)
2. [Joining a table in another database with a different default collation](#2-collate-in-query)
3. [Procedure parameter declared with a different collation than the column](#3-procedure-parameter)

## 1. JOIN columns with different collations
<a id="1-join-different-collation"></a>

customers.code is utf8mb4_0900_ai_ci and legacy_orders.cust_code is utf8mb4_general_ci. JOIN … ON o.cust_code = c.code fails with Illegal mix of collations (utf8mb4_general_ci,IMPLICIT) and (utf8mb4_0900_ai_ci,IMPLICIT) for operation '='.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1267 · JOIN columns with different collations
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (code VARCHAR(10) COLLATE utf8mb4_0900_ai_ci PRIMARY KEY, name VARCHAR(20));
CREATE TABLE legacy_orders (id INT PRIMARY KEY, cust_code VARCHAR(10) COLLATE utf8mb4_general_ci);
INSERT INTO customers VALUES ('C01', 'Kim'), ('C02', 'Lee');
INSERT INTO legacy_orders VALUES (1, 'C01'), (2, 'C02');

-- [2] Reproduce · run as lab_a · expect ERROR 1267
SELECT o.id, c.name FROM legacy_orders o JOIN customers c ON o.cust_code = c.code;

-- [3] Check · run as lab_a
SELECT table_name, column_name, collation_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND column_name IN ('code', 'cust_code');

-- [4] Fix · run as lab_a
ALTER TABLE legacy_orders CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;

-- [5] After the fix · run as lab_a · expect no error
SELECT o.id, c.name FROM legacy_orders o JOIN customers c ON o.cust_code = c.code;
```

Actual error output:

```
ERROR 1267 (HY000): Illegal mix of collations (utf8mb4_general_ci,IMPLICIT) and (utf8mb4_0900_ai_ci,IMPLICIT) for operation '='
```

After the fix:

```
+----+------+
| id | name |
+----+------+
|  1 | Kim  |
|  2 | Lee  |
+----+------+
2 rows in set (0.00 sec)
```

## 2. Joining a table in another database with a different default collation
<a id="2-collate-in-query"></a>

The erp database was created with utf8mb4_unicode_ci, so erp.items uses it. lab_a.stock was created without a collation and got utf8mb4_0900_ai_ci. Joining them on item_code fails with ERROR 1267.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1267 · Joining a table in another database with a different default collation
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE erp CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE TABLE erp.items (item_code VARCHAR(10) PRIMARY KEY, item_name VARCHAR(20));
INSERT INTO erp.items VALUES ('I01', 'Bolt'), ('I02', 'Nut');
GRANT SELECT ON erp.* TO lab_a;

-- [2] Setup · run as lab_a
CREATE TABLE stock (item_code VARCHAR(10) PRIMARY KEY, qty INT);
INSERT INTO stock VALUES ('I01', 50), ('I02', 30);

-- [3] Reproduce · run as lab_a · expect ERROR 1267
SELECT s.item_code, i.item_name, s.qty FROM stock s JOIN erp.items i ON i.item_code = s.item_code;

-- [4] Check · run as lab_a
SELECT table_schema, table_name, table_collation FROM information_schema.tables WHERE table_name IN ('stock', 'items');

-- [5] After the fix · run as lab_a · expect no error
SELECT s.item_code, i.item_name, s.qty FROM stock s JOIN erp.items i ON i.item_code = s.item_code COLLATE utf8mb4_unicode_ci;
```

Actual error output:

```
ERROR 1267 (HY000): Illegal mix of collations (utf8mb4_unicode_ci,IMPLICIT) and (utf8mb4_0900_ai_ci,IMPLICIT) for operation '='
```

After the fix:

```
+-----------+-----------+------+
| item_code | item_name | qty  |
+-----------+-----------+------+
| I01       | Bolt      |   50 |
| I02       | Nut       |   30 |
+-----------+-----------+------+
2 rows in set (0.00 sec)
```

## 3. Procedure parameter declared with a different collation than the column
<a id="3-procedure-parameter"></a>

find_member(IN p_id VARCHAR(20) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci) compares p_id with members.login_id, which is utf8mb4_unicode_ci. CALL find_member('kim01') fails with ERROR 1267. The parameter also counts as IMPLICIT, just like a column.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1267 · Procedure parameter declared with a different collation than the column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (login_id VARCHAR(20) COLLATE utf8mb4_unicode_ci PRIMARY KEY, name VARCHAR(20));
INSERT INTO members VALUES ('kim01', 'Kim');
CREATE PROCEDURE find_member(IN p_id VARCHAR(20) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci)
SELECT name FROM members WHERE login_id = p_id;

-- [2] Reproduce · run as lab_a · expect ERROR 1267
CALL find_member('kim01');

-- [3] Check · run as lab_a
SELECT column_name, collation_name FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'members';

-- [4] Fix · run as lab_a
DROP PROCEDURE find_member;
CREATE PROCEDURE find_member(IN p_id VARCHAR(20) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci)
SELECT name FROM members WHERE login_id = p_id;

-- [5] After the fix · run as lab_a · expect no error
CALL find_member('kim01');
```

Actual error output:

```
ERROR 1267 (HY000): Illegal mix of collations (utf8mb4_unicode_ci,IMPLICIT) and (utf8mb4_0900_ai_ci,IMPLICIT) for operation '='
```

After the fix:

```
+------+
| name |
+------+
| Kim  |
+------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

---
Source: [ErrorFixLab — 1267](https://errorfixlab.96ssg.com/en/mysql-1267/). Outputs are copied from the verification run, not written by hand.
