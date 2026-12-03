# MySQL ERROR 1235 (42000): This version of MySQL doesn't yet support 'LIMIT & IN/ALL/ANY/SOME subquery'

The query used a feature MySQL does not support, most often LIMIT inside an IN subquery.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1235/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1235/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1235/)

## Causes

1. [SELECT … WHERE col IN (SELECT … ORDER BY … LIMIT n)](#1-in-subquery-with-limit)
2. [DELETE … WHERE id IN (SELECT … LIMIT n) to delete the oldest rows](#2-delete-in-subquery-limit)
3. [COLLATE without CHARACTER SET on a stored procedure parameter](#3-collate-in-procedure-parameter)

## 1. SELECT … WHERE col IN (SELECT … ORDER BY … LIMIT n)
<a id="1-in-subquery-with-limit"></a>

Getting reviews of the two best-selling products with WHERE product_id IN (SELECT id FROM products ORDER BY sold DESC LIMIT 2) fails with ERROR 1235. The subquery alone runs fine and returned ids 3 and 1.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1235 · SELECT … WHERE col IN (SELECT … ORDER BY … LIMIT n)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, name VARCHAR(20), sold INT);
INSERT INTO products VALUES (1, 'Pen', 120), (2, 'Note', 80), (3, 'Bag', 300), (4, 'Cup', 50);
CREATE TABLE reviews (id INT PRIMARY KEY, product_id INT, score INT);
INSERT INTO reviews VALUES (1, 1, 5), (2, 3, 4), (3, 4, 3), (4, 3, 5);

-- [2] Reproduce · run as lab_a · expect ERROR 1235
SELECT * FROM reviews WHERE product_id IN (SELECT id FROM products ORDER BY sold DESC LIMIT 2);

-- [3] Check · run as lab_a
SELECT id FROM products ORDER BY sold DESC LIMIT 2;

-- [4] After the fix · run as lab_a · expect no error
SELECT r.* FROM reviews r JOIN (SELECT id FROM products ORDER BY sold DESC LIMIT 2) top2 ON top2.id = r.product_id ORDER BY r.id;
```

Actual error output:

```
ERROR 1235 (42000): This version of MySQL doesn't yet support 'LIMIT & IN/ALL/ANY/SOME subquery'
```

After the fix:

```
+----+------------+-------+
| id | product_id | score |
+----+------------+-------+
|  1 |          1 |     5 |
|  2 |          3 |     4 |
|  4 |          3 |     5 |
+----+------------+-------+
3 rows in set (0.00 sec)
```

## 2. DELETE … WHERE id IN (SELECT … LIMIT n) to delete the oldest rows
<a id="2-delete-in-subquery-limit"></a>

Deleting the two oldest log rows with DELETE FROM logs WHERE id IN (SELECT id FROM logs ORDER BY created LIMIT 2) fails with the same ERROR 1235.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1235 · DELETE … WHERE id IN (SELECT … LIMIT n) to delete the oldest rows
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE logs (id INT PRIMARY KEY, created DATE);
INSERT INTO logs VALUES (1, '2026-01-01'), (2, '2026-02-01'), (3, '2026-03-01'), (4, '2026-04-01');

-- [2] Reproduce · run as lab_a · expect ERROR 1235
DELETE FROM logs WHERE id IN (SELECT id FROM logs ORDER BY created LIMIT 2);

-- [3] Check · run as lab_a
SELECT id, created FROM logs ORDER BY created LIMIT 2;

-- [4] After the fix · run as lab_a · expect no error
DELETE FROM logs ORDER BY created LIMIT 2;
SELECT * FROM logs ORDER BY id;
```

Actual error output:

```
ERROR 1235 (42000): This version of MySQL doesn't yet support 'LIMIT & IN/ALL/ANY/SOME subquery'
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)

+----+------------+
| id | created    |
+----+------------+
|  3 | 2026-03-01 |
|  4 | 2026-04-01 |
+----+------------+
2 rows in set (0.00 sec)
```

## 3. COLLATE without CHARACTER SET on a stored procedure parameter
<a id="3-collate-in-procedure-parameter"></a>

CREATE PROCEDURE find_member(IN p_id VARCHAR(20) COLLATE utf8mb4_unicode_ci) fails with ERROR 1235, but the quoted text is different: 'COLLATE with no CHARACTER SET in SP parameters, RETURNS, DECLARE'. In procedure parameters, function RETURNS and DECLARE, COLLATE needs a CHARACTER SET next to it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1235 · COLLATE without CHARACTER SET on a stored procedure parameter
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (login_id VARCHAR(20) COLLATE utf8mb4_unicode_ci PRIMARY KEY, name VARCHAR(20));
INSERT INTO members VALUES ('kim01', 'Kim');

-- [2] Reproduce · run as lab_a · expect ERROR 1235
CREATE PROCEDURE find_member(IN p_id VARCHAR(20) COLLATE utf8mb4_unicode_ci)
SELECT name FROM members WHERE login_id = p_id;

-- [3] Fix · run as lab_a
CREATE PROCEDURE find_member(IN p_id VARCHAR(20) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci)
SELECT name FROM members WHERE login_id = p_id;

-- [4] After the fix · run as lab_a · expect no error
CALL find_member('kim01');
```

Actual error output:

```
ERROR 1235 (42000): This version of MySQL doesn't yet support 'COLLATE with no CHARACTER SET in SP parameters, RETURNS, DECLARE'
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
Source: [ErrorFixLab — 1235](https://errorfixlab.96ssg.com/en/mysql-1235/). Outputs are copied from the verification run, not written by hand.
