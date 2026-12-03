# MySQL ERROR 1093 (HY000): You can't specify target table for update in FROM clause

An UPDATE, DELETE or INSERT reads the same table it is changing inside a subquery, which MySQL does not allow.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1093/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1093/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1093/)

## Causes

1. [UPDATE ... WHERE id IN (SELECT id FROM the same table)](#1-update-where-in-same-table)
2. [Deleting duplicates with NOT IN (SELECT MIN(id) ... GROUP BY)](#2-delete-duplicates-keep-min)
3. [SET column = (SELECT AVG(...) FROM the same table)](#3-update-set-aggregate-same-table)
4. [INSERT ... VALUES ((SELECT MAX(no) + 1 FROM the same table), ...)](#4-insert-values-max-plus-one)

## 1. UPDATE ... WHERE id IN (SELECT id FROM the same table)
<a id="1-update-where-in-same-table"></a>

The goal is a 10% discount on products with stock over 100. The subquery reads products, the same table the UPDATE changes, so MySQL returns 1093.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1093 · UPDATE ... WHERE id IN (SELECT id FROM the same table)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, category VARCHAR(20), price INT, stock INT);
INSERT INTO products VALUES (1,'pen',1000,150),(2,'pen',1200,20),(3,'note',3000,300),(4,'note',2500,5);

-- [2] Reproduce · run as lab_a · expect ERROR 1093
UPDATE products SET price = price * 0.9
WHERE id IN (SELECT id FROM products WHERE stock > 100);

-- [3] Check · run as lab_a
SELECT id, stock FROM products WHERE stock > 100;

-- [4] After the fix · run as lab_a · expect no error
UPDATE products p
JOIN (SELECT id FROM products WHERE stock > 100) AS t ON t.id = p.id
SET p.price = p.price * 0.9;
SELECT id, price, stock FROM products ORDER BY id;
```

Actual error output:

```
ERROR 1093 (HY000): You can't specify target table 'products' for update in FROM clause
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Rows matched: 2  Changed: 2  Warnings: 0

+----+-------+-------+
| id | price | stock |
+----+-------+-------+
|  1 |   900 |   150 |
|  2 |  1200 |    20 |
|  3 |  2700 |   300 |
|  4 |  2500 |     5 |
+----+-------+-------+
4 rows in set (0.00 sec)
```

## 2. Deleting duplicates with NOT IN (SELECT MIN(id) ... GROUP BY)
<a id="2-delete-duplicates-keep-min"></a>

To keep one row per email, DELETE ... WHERE id NOT IN (SELECT MIN(id) FROM members GROUP BY email) is the usual first attempt. It reads members while deleting from it, so 1093.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1093 · Deleting duplicates with NOT IN (SELECT MIN(id) ... GROUP BY)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, email VARCHAR(50));
INSERT INTO members VALUES (1,'a@x.com'),(2,'b@x.com'),(3,'a@x.com'),(4,'a@x.com'),(5,'b@x.com');

-- [2] Reproduce · run as lab_a · expect ERROR 1093
DELETE FROM members
WHERE id NOT IN (SELECT MIN(id) FROM members GROUP BY email);

-- [3] Check · run as lab_a
SELECT email, COUNT(*) AS cnt, MIN(id) AS keep_id FROM members GROUP BY email;

-- [4] After the fix · run as lab_a · expect no error
DELETE m1 FROM members m1
JOIN members m2 ON m1.email = m2.email AND m1.id > m2.id;
SELECT id, email FROM members ORDER BY id;
```

Actual error output:

```
ERROR 1093 (HY000): You can't specify target table 'members' for update in FROM clause
```

After the fix:

```
Query OK, 3 rows affected (0.01 sec)

+----+---------+
| id | email   |
+----+---------+
|  1 | a@x.com |
|  2 | b@x.com |
+----+---------+
2 rows in set (0.00 sec)
```

## 3. SET column = (SELECT AVG(...) FROM the same table)
<a id="3-update-set-aggregate-same-table"></a>

Filling empty salaries with the department average uses a subquery on employees in SET. The error names the alias 'e' because the table was written as employees e.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1093 · SET column = (SELECT AVG(...) FROM the same table)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE employees (id INT PRIMARY KEY, dept VARCHAR(10), salary INT);
INSERT INTO employees VALUES (1,'IT',4000),(2,'IT',5000),(3,'IT',NULL),(4,'HR',3000),(5,'HR',NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1093
UPDATE employees e
SET salary = (SELECT AVG(salary) FROM employees WHERE dept = e.dept)
WHERE salary IS NULL;

-- [3] Check · run as lab_a
SELECT dept, AVG(salary) AS avg_sal FROM employees GROUP BY dept;

-- [4] After the fix · run as lab_a · expect no error
UPDATE employees e
JOIN (SELECT dept, AVG(salary) AS avg_sal FROM employees GROUP BY dept) AS a ON a.dept = e.dept
SET e.salary = a.avg_sal
WHERE e.salary IS NULL;
SELECT id, dept, salary FROM employees ORDER BY id;
```

Actual error output:

```
ERROR 1093 (HY000): You can't specify target table 'e' for update in FROM clause
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Rows matched: 2  Changed: 2  Warnings: 0

+----+------+--------+
| id | dept | salary |
+----+------+--------+
|  1 | IT   |   4000 |
|  2 | IT   |   5000 |
|  3 | IT   |   4500 |
|  4 | HR   |   3000 |
|  5 | HR   |   3000 |
+----+------+--------+
5 rows in set (0.00 sec)
```

## 4. INSERT ... VALUES ((SELECT MAX(no) + 1 FROM the same table), ...)
<a id="4-insert-values-max-plus-one"></a>

To number a new post, the next post_no is computed with a subquery inside VALUES. That subquery reads board, the table being inserted into, so MySQL returns 1093 even though this is an INSERT, not an UPDATE.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1093 · INSERT ... VALUES ((SELECT MAX(no) + 1 FROM the same table), ...)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE board (id INT AUTO_INCREMENT PRIMARY KEY, post_no INT NOT NULL, title VARCHAR(50));
INSERT INTO board (post_no, title) VALUES (1, 'hello'), (2, 'second');

-- [2] Reproduce · run as lab_a · expect ERROR 1093
INSERT INTO board (post_no, title)
VALUES ((SELECT MAX(post_no) + 1 FROM board), 'third');

-- [3] Check · run as lab_a
SELECT MAX(post_no) + 1 AS next_no FROM board;

-- [4] After the fix · run as lab_a · expect no error
INSERT INTO board (post_no, title)
SELECT COALESCE(MAX(post_no), 0) + 1, 'third' FROM board;
SELECT id, post_no, title FROM board ORDER BY id;
```

Actual error output:

```
ERROR 1093 (HY000): You can't specify target table 'board' for update in FROM clause
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
Records: 1  Duplicates: 0  Warnings: 0

+----+---------+--------+
| id | post_no | title  |
+----+---------+--------+
|  1 |       1 | hello  |
|  2 |       2 | second |
|  3 |       3 | third  |
+----+---------+--------+
3 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1093](https://errorfixlab.96ssg.com/en/mysql-1093/). Outputs are copied from the verification run, not written by hand.
