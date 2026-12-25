# MySQL ERROR 1048 (23000): Column cannot be null

A NULL value is being written into a NOT NULL column.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-25

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1048/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1048/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1048/)

## Causes

1. [The INSERT passes NULL for a NOT NULL column](#1-insert-explicit-null)
2. [INSERT ... SELECT copies NULLs from the source](#2-insert-select-null-source)
3. [An explicit NULL for created_at, which has a DEFAULT](#3-null-for-default-timestamp)
4. [A subquery inside VALUES finds no row (id lookup by name)](#4-values-subquery-not-found)
5. [An UPDATE subquery finds no row and returns NULL](#5-update-subquery-no-match)
6. [UPDATE ... LEFT JOIN sets unmatched rows to NULL](#6-update-left-join-no-match)
7. [A bulk UPDATE with CASE WHEN has no ELSE](#7-case-without-else)
8. [UPDATE ... SET col = NULL to clear a value](#8-update-set-null)
9. [NULL for an id that is not AUTO_INCREMENT (Column 'id' cannot be null)](#9-primary-key-without-auto-increment)
10. [MAX(line_no) + 1 is NULL for the first row](#10-max-plus-one-empty-table)
11. [ON DUPLICATE KEY UPDATE: the NULL in VALUES fails before the update part](#11-upsert-null-checked-first)
12. [SUM() for a customer with no orders is NULL, not 0](#12-sum-empty-set-null)
13. [One NULL in a calculation (price * qty - discount)](#13-null-in-arithmetic)
14. [NULLIF(TRIM(col), '') turns a blank into NULL](#14-nullif-blank-to-null)
15. [One NULL argument makes CONCAT return NULL](#15-concat-null-part)
16. [A LEFT JOIN in INSERT ... SELECT finds no matching code](#16-insert-select-left-join-no-match)
17. [The JSON has no such key, so ->> returns NULL](#17-json-key-missing)
18. [SELECT ... INTO @var matched no row, so the variable is NULL](#18-variable-never-set)
19. [A DECLAREd variable without DEFAULT starts as NULL](#19-declare-without-default)
20. [The column is part of a composite primary key](#20-composite-primary-key-part)
21. [GREATEST() with one NULL argument](#21-greatest-with-null)
22. [A value is given, but a BEFORE INSERT trigger turns it into NULL](#22-trigger-sets-null)
23. [An audit trigger reads @app_user, which was never set](#23-audit-trigger-session-variable)
24. [A generated column evaluates to NULL](#24-generated-column-null)
25. [CONVERT_TZ() returns NULL for an unknown zone name ('KST')](#25-convert-tz-unknown-zone)
26. [LAG() has no previous value on the first row](#26-lag-first-row)
27. [The WITH ROLLUP total row has a NULL group column](#27-rollup-total-row)
28. [A multi-row INSERT that worked on an old server (strict mode off)](#28-multi-row-after-strict-mode)

## 1. The INSERT passes NULL for a NOT NULL column
<a id="1-insert-explicit-null"></a>

email is NOT NULL and the INSERT gives NULL for it. This often happens when the application sends an empty value as NULL.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · The INSERT passes NULL for a NOT NULL column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(50) NOT NULL, email VARCHAR(100) NOT NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1048
INSERT INTO customers (name, email) VALUES ('Kim', NULL);

-- [3] Check the cause · run as lab_a
SELECT column_name, is_nullable FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'customers' ORDER BY ordinal_position;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO customers (name, email) VALUES ('Kim', 'kim@example.com');
SELECT * FROM customers;
```

Actual error output:

```
ERROR 1048 (23000): Column 'email' cannot be null
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+------+-----------------+
| id | name | email           |
+----+------+-----------------+
|  1 | Kim  | kim@example.com |
+----+------+-----------------+
1 row in set (0.00 sec)
```

## 2. INSERT ... SELECT copies NULLs from the source
<a id="2-insert-select-null-source"></a>

The import table has dept = NULL for 'Lee'. Copying into employees, where dept is NOT NULL, fails for the whole statement.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · INSERT ... SELECT copies NULLs from the source
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE import_rows (id INT, name VARCHAR(50), dept VARCHAR(20));
INSERT INTO import_rows VALUES (1, 'Kim', 'Sales'), (2, 'Lee', NULL);
CREATE TABLE employees (id INT PRIMARY KEY, name VARCHAR(50) NOT NULL, dept VARCHAR(20) NOT NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1048
INSERT INTO employees (id, name, dept) SELECT id, name, dept FROM import_rows;

-- [3] Check the cause · run as lab_a
SELECT * FROM import_rows WHERE dept IS NULL;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO employees (id, name, dept) SELECT id, name, COALESCE(dept, 'UNASSIGNED') FROM import_rows;
SELECT * FROM employees ORDER BY id;
```

Actual error output:

```
ERROR 1048 (23000): Column 'dept' cannot be null
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+------+------------+
| id | name | dept       |
+----+------+------------+
|  1 | Kim  | Sales      |
|  2 | Lee  | UNASSIGNED |
+----+------+------------+
2 rows in set (0.00 sec)
```

## 3. An explicit NULL for created_at, which has a DEFAULT
<a id="3-null-for-default-timestamp"></a>

created_at has DEFAULT CURRENT_TIMESTAMP, yet inserting NULL raised 1048. The default is used only when the column is left out. An explicit NULL is not replaced by it. Code that lists every field in the INSERT, including empty ones, can run into this.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · An explicit NULL for created_at, which has a DEFAULT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE posts (id INT AUTO_INCREMENT PRIMARY KEY, title VARCHAR(50) NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP);

-- [2] Reproduce · run as lab_a · expect ERROR 1048
INSERT INTO posts (title, created_at) VALUES ('Hello', NULL);

-- [3] Check the cause · run as lab_a
SELECT column_name, is_nullable, column_default FROM information_schema.columns
WHERE table_schema = 'lab_a' AND table_name = 'posts' AND column_name = 'created_at';
SELECT @@explicit_defaults_for_timestamp;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO posts (title) VALUES ('Hello');
INSERT INTO posts (title, created_at) VALUES ('World', DEFAULT);
SELECT id, title, created_at IS NOT NULL AS has_created_at FROM posts ORDER BY id;
```

Actual error output:

```
ERROR 1048 (23000): Column 'created_at' cannot be null
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.01 sec)

+----+-------+----------------+
| id | title | has_created_at |
+----+-------+----------------+
|  1 | Hello |              1 |
|  2 | World |              1 |
+----+-------+----------------+
2 rows in set (0.00 sec)
```

## 4. A subquery inside VALUES finds no row (id lookup by name)
<a id="4-values-subquery-not-found"></a>

A seed script looks up a role id by name. The table has editors, the script asks for editor, so the subquery returns no row. Used as a value, that becomes NULL rather than an error, which is why the message complains about role_id and says nothing about the wrong name.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · A subquery inside VALUES finds no row (id lookup by name)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE roles (id INT PRIMARY KEY, name VARCHAR(20) UNIQUE);
INSERT INTO roles VALUES (1, 'admin'), (2, 'editors');
CREATE TABLE user_roles (user_id INT, role_id INT NOT NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1048
INSERT INTO user_roles (user_id, role_id)
VALUES (7, (SELECT id FROM roles WHERE name = 'editor'));

-- [3] Check the cause · run as lab_a
SELECT id FROM roles WHERE name = 'editor';
SELECT id, name FROM roles ORDER BY id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO user_roles (user_id, role_id)
VALUES (7, (SELECT id FROM roles WHERE name = 'editors'));
SELECT * FROM user_roles;
```

Actual error output:

```
ERROR 1048 (23000): Column 'role_id' cannot be null
```

After the fix:

```
Query OK, 1 row affected (0.10 sec)

+---------+---------+
| user_id | role_id |
+---------+---------+
|       7 |       2 |
+---------+---------+
1 row in set (0.00 sec)
```

## 5. An UPDATE subquery finds no row and returns NULL
<a id="5-update-subquery-no-match"></a>

SET price = (SELECT p.price FROM price_list p WHERE p.sku = oi.sku) returns NULL for sku B9, which is not in the price list. price is NOT NULL, so the UPDATE fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · An UPDATE subquery finds no row and returns NULL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE price_list (sku VARCHAR(10) PRIMARY KEY, price INT NOT NULL);
INSERT INTO price_list VALUES ('A1', 100);
CREATE TABLE order_items (id INT PRIMARY KEY, sku VARCHAR(10), price INT NOT NULL);
INSERT INTO order_items VALUES (1, 'A1', 0), (2, 'B9', 0);

-- [2] Reproduce · run as lab_a · expect ERROR 1048
UPDATE order_items oi SET price = (SELECT p.price FROM price_list p WHERE p.sku = oi.sku);

-- [3] Check the cause · run as lab_a
SELECT oi.id, oi.sku, p.price FROM order_items oi LEFT JOIN price_list p ON p.sku = oi.sku ORDER BY oi.id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
UPDATE order_items oi JOIN price_list p ON p.sku = oi.sku SET oi.price = p.price;
SELECT * FROM order_items ORDER BY id;
```

Actual error output:

```
ERROR 1048 (23000): Column 'price' cannot be null
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+------+-------+
| id | sku  | price |
+----+------+-------+
|  1 | A1   |   100 |
|  2 | B9   |     0 |
+----+------+-------+
2 rows in set (0.00 sec)
```

## 6. UPDATE ... LEFT JOIN sets unmatched rows to NULL
<a id="6-update-left-join-no-match"></a>

The statement copies new grades onto members through a LEFT JOIN. Member 3, Park, has no row in new_grades but is still updated, and g.grade is NULL for that row, which grade (NOT NULL) rejects.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · UPDATE ... LEFT JOIN sets unmatched rows to NULL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, name VARCHAR(20), grade VARCHAR(10) NOT NULL);
INSERT INTO members VALUES (1, 'Kim', 'BASIC'), (2, 'Lee', 'BASIC'), (3, 'Park', 'GOLD');
CREATE TABLE new_grades (member_id INT PRIMARY KEY, grade VARCHAR(10));
INSERT INTO new_grades VALUES (1, 'GOLD'), (2, 'SILVER');

-- [2] Reproduce · run as lab_a · expect ERROR 1048
UPDATE members m LEFT JOIN new_grades g ON g.member_id = m.id
SET m.grade = g.grade;

-- [3] Check the cause · run as lab_a
SELECT m.id, m.name, m.grade, g.grade AS new_grade
FROM members m LEFT JOIN new_grades g ON g.member_id = m.id ORDER BY m.id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
UPDATE members m JOIN new_grades g ON g.member_id = m.id
SET m.grade = g.grade;
SELECT * FROM members ORDER BY id;
```

Actual error output:

```
ERROR 1048 (23000): Column 'grade' cannot be null
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Rows matched: 2  Changed: 2  Warnings: 0

+----+------+--------+
| id | name | grade  |
+----+------+--------+
|  1 | Kim  | GOLD   |
|  2 | Lee  | SILVER |
|  3 | Park | GOLD   |
+----+------+--------+
3 rows in set (0.00 sec)
```

## 7. A bulk UPDATE with CASE WHEN has no ELSE
<a id="7-case-without-else"></a>

The statement was meant to change two prices with CASE id WHEN 1 … WHEN 2 … END, but without a WHERE clause it also touched row 3, Cup. A CASE with no matching WHEN and no ELSE is NULL, so a row nobody meant to change made the whole UPDATE fail.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · A bulk UPDATE with CASE WHEN has no ELSE
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, name VARCHAR(30), price INT NOT NULL);
INSERT INTO products VALUES (1, 'Pen', 100), (2, 'Bag', 5000), (3, 'Cup', 700);

-- [2] Reproduce · run as lab_a · expect ERROR 1048
UPDATE products
SET price = CASE id WHEN 1 THEN 120 WHEN 2 THEN 5500 END;

-- [3] Check the cause · run as lab_a
SELECT id, name, price, CASE id WHEN 1 THEN 120 WHEN 2 THEN 5500 END AS new_price
FROM products ORDER BY id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
UPDATE products
SET price = CASE id WHEN 1 THEN 120 WHEN 2 THEN 5500 ELSE price END
WHERE id IN (1, 2);
SELECT * FROM products ORDER BY id;
```

Actual error output:

```
ERROR 1048 (23000): Column 'price' cannot be null
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Rows matched: 2  Changed: 2  Warnings: 0

+----+------+-------+
| id | name | price |
+----+------+-------+
|  1 | Pen  |   120 |
|  2 | Bag  |  5500 |
|  3 | Cup  |   700 |
+----+------+-------+
3 rows in set (0.00 sec)
```

## 8. UPDATE ... SET col = NULL to clear a value
<a id="8-update-set-null"></a>

To unassign task 1, the UPDATE set assignee_id = NULL, but that column is NOT NULL. The table has no way to store "nobody assigned".

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · UPDATE ... SET col = NULL to clear a value
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE tasks (id INT PRIMARY KEY, title VARCHAR(30), assignee_id INT NOT NULL);
INSERT INTO tasks VALUES (1, 'Backup', 7), (2, 'Report', 8);

-- [2] Reproduce · run as lab_a · expect ERROR 1048
UPDATE tasks SET assignee_id = NULL WHERE id = 1;

-- [3] Check the cause · run as lab_a
SHOW COLUMNS FROM tasks;

-- [4] Fix · run as lab_a
ALTER TABLE tasks MODIFY assignee_id INT NULL;

-- [5] After the fix · run as lab_a · expect no error
UPDATE tasks SET assignee_id = NULL WHERE id = 1;
SELECT * FROM tasks ORDER BY id;
```

Actual error output:

```
ERROR 1048 (23000): Column 'assignee_id' cannot be null
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+--------+-------------+
| id | title  | assignee_id |
+----+--------+-------------+
|  1 | Backup |        NULL |
|  2 | Report |           8 |
+----+--------+-------------+
2 rows in set (0.00 sec)
```

## 9. NULL for an id that is not AUTO_INCREMENT (Column 'id' cannot be null)
<a id="9-primary-key-without-auto-increment"></a>

The INSERT passes NULL for id, expecting a generated number, but tags.id is a plain INT PRIMARY KEY without AUTO_INCREMENT. The result is Column 'id' cannot be null.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · NULL for an id that is not AUTO_INCREMENT (Column 'id' cannot be null)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE tags (id INT PRIMARY KEY, name VARCHAR(30));
INSERT INTO tags VALUES (1, 'mysql');

-- [2] Reproduce · run as lab_a · expect ERROR 1048
INSERT INTO tags (id, name) VALUES (NULL, 'postgres');

-- [3] Check the cause · run as lab_a
SHOW COLUMNS FROM tags;

-- [4] Fix · run as lab_a
ALTER TABLE tags MODIFY id INT NOT NULL AUTO_INCREMENT;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO tags (id, name) VALUES (NULL, 'postgres');
SELECT * FROM tags ORDER BY id;
```

Actual error output:

```
ERROR 1048 (23000): Column 'id' cannot be null
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+----------+
| id | name     |
+----+----------+
|  1 | mysql    |
|  2 | postgres |
+----+----------+
2 rows in set (0.00 sec)
```

## 10. MAX(line_no) + 1 is NULL for the first row
<a id="10-max-plus-one-empty-table"></a>

The next line number is computed as MAX(line_no) + 1. Invoice 101 has no lines yet, so MAX() is NULL, and NULL plus 1 is still NULL. The same expression works for invoice 100, so the failure only shows up on a new invoice.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · MAX(line_no) + 1 is NULL for the first row
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE invoice_lines (invoice_id INT, line_no INT NOT NULL, item VARCHAR(20), PRIMARY KEY (invoice_id, line_no));
INSERT INTO invoice_lines VALUES (100, 1, 'Pen'), (100, 2, 'Bag');

-- [2] Reproduce · run as lab_a · expect ERROR 1048
INSERT INTO invoice_lines (invoice_id, line_no, item)
SELECT 101, MAX(line_no) + 1, 'Cup' FROM invoice_lines WHERE invoice_id = 101;

-- [3] Check the cause · run as lab_a
SELECT COUNT(*) AS line_count, MAX(line_no) AS max_line, MAX(line_no) + 1 AS next_line
FROM invoice_lines WHERE invoice_id = 101;
SELECT MAX(line_no) + 1 AS next_line FROM invoice_lines WHERE invoice_id = 100;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO invoice_lines (invoice_id, line_no, item)
SELECT 101, COALESCE(MAX(line_no), 0) + 1, 'Cup' FROM invoice_lines WHERE invoice_id = 101;
SELECT * FROM invoice_lines ORDER BY invoice_id, line_no;
```

Actual error output:

```
ERROR 1048 (23000): Column 'line_no' cannot be null
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
Records: 1  Duplicates: 0  Warnings: 0

+------------+---------+------+
| invoice_id | line_no | item |
+------------+---------+------+
|        100 |       1 | Pen  |
|        100 |       2 | Bag  |
|        101 |       1 | Cup  |
+------------+---------+------+
3 rows in set (0.00 sec)
```

## 11. ON DUPLICATE KEY UPDATE: the NULL in VALUES fails before the update part
<a id="11-upsert-null-checked-first"></a>

The goal was to change only the city of user 7, sending NULL for nickname and keeping the old one with COALESCE(new.nickname, profiles.nickname). The NULL in VALUES raised 1048 anyway. Even though user 7 exists, the statement never got as far as the COALESCE.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · ON DUPLICATE KEY UPDATE: the NULL in VALUES fails before the update part
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE profiles (user_id INT PRIMARY KEY, nickname VARCHAR(20) NOT NULL, city VARCHAR(20));
INSERT INTO profiles VALUES (7, 'kim', 'Seoul');

-- [2] Reproduce · run as lab_a · expect ERROR 1048
INSERT INTO profiles (user_id, nickname, city) VALUES (7, NULL, 'Busan') AS new
ON DUPLICATE KEY UPDATE nickname = COALESCE(new.nickname, profiles.nickname), city = new.city;

-- [3] Check the cause · run as lab_a
SELECT * FROM profiles WHERE user_id = 7;
SHOW COLUMNS FROM profiles LIKE 'nickname';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
UPDATE profiles SET city = 'Busan' WHERE user_id = 7;
SELECT * FROM profiles;
```

Actual error output:

```
ERROR 1048 (23000): Column 'nickname' cannot be null
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+---------+----------+-------+
| user_id | nickname | city  |
+---------+----------+-------+
|       7 | kim      | Busan |
+---------+----------+-------+
1 row in set (0.00 sec)
```

## 12. SUM() for a customer with no orders is NULL, not 0
<a id="12-sum-empty-set-null"></a>

The UPDATE writes each customer's order total into total_amount (NOT NULL). Customer 1 has orders, customer 2 has none. Over zero rows SUM() returns NULL, not 0, so customer 2's row raised 1048 and the whole UPDATE failed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · SUM() for a customer with no orders is NULL, not 0
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, total_amount INT NOT NULL DEFAULT 0);
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount INT);
INSERT INTO customers VALUES (1, 0), (2, 0);
INSERT INTO orders VALUES (1, 1, 100), (2, 1, 250);

-- [2] Reproduce · run as lab_a · expect ERROR 1048
UPDATE customers c
SET total_amount = (SELECT SUM(o.amount) FROM orders o WHERE o.customer_id = c.id);

-- [3] Check the cause · run as lab_a
SELECT c.id, (SELECT SUM(o.amount) FROM orders o WHERE o.customer_id = c.id) AS sum_amount
FROM customers c ORDER BY c.id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
UPDATE customers c
SET total_amount = (SELECT COALESCE(SUM(o.amount), 0) FROM orders o WHERE o.customer_id = c.id);
SELECT * FROM customers ORDER BY id;
```

Actual error output:

```
ERROR 1048 (23000): Column 'total_amount' cannot be null
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)
Rows matched: 2  Changed: 1  Warnings: 0

+----+--------------+
| id | total_amount |
+----+--------------+
|  1 |          350 |
|  2 |            0 |
+----+--------------+
2 rows in set (0.00 sec)
```

## 13. One NULL in a calculation (price * qty - discount)
<a id="13-null-in-arithmetic"></a>

Row 2 has no discount, and it is stored as NULL rather than 0. Adding, subtracting or multiplying with a NULL gives NULL, which cannot go into amount (NOT NULL). The error names only amount, not discount, where the NULL came from.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · One NULL in a calculation (price * qty - discount)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE order_lines (id INT PRIMARY KEY, price INT NOT NULL, qty INT NOT NULL, discount INT, amount INT NOT NULL DEFAULT 0);
INSERT INTO order_lines (id, price, qty, discount) VALUES (1, 1000, 2, 300), (2, 500, 4, NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1048
UPDATE order_lines SET amount = price * qty - discount;

-- [3] Check the cause · run as lab_a
SELECT id, price * qty AS gross, discount, price * qty - discount AS amount
FROM order_lines ORDER BY id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
UPDATE order_lines SET amount = price * qty - COALESCE(discount, 0);
SELECT * FROM order_lines ORDER BY id;
```

Actual error output:

```
ERROR 1048 (23000): Column 'amount' cannot be null
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Rows matched: 2  Changed: 2  Warnings: 0

+----+-------+-----+----------+--------+
| id | price | qty | discount | amount |
+----+-------+-----+----------+--------+
|  1 |  1000 |   2 |      300 |   1700 |
|  2 |   500 |   4 |     NULL |   2000 |
+----+-------+-----+----------+--------+
2 rows in set (0.00 sec)
```

## 14. NULLIF(TRIM(col), '') turns a blank into NULL
<a id="14-nullif-blank-to-null"></a>

signup_form contains no NULL at all. The cleanup expression NULLIF(TRIM(phone), '') turned Lee's two spaces into NULL, and contacts.phone is NOT NULL. Searching the source with IS NULL finds nothing.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · NULLIF(TRIM(col), '') turns a blank into NULL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE signup_form (id INT PRIMARY KEY, name VARCHAR(20), phone VARCHAR(20));
INSERT INTO signup_form VALUES (1, 'Kim', '010-1111'), (2, 'Lee', '  ');
CREATE TABLE contacts (id INT PRIMARY KEY, name VARCHAR(20), phone VARCHAR(20) NOT NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1048
INSERT INTO contacts (id, name, phone)
SELECT id, name, NULLIF(TRIM(phone), '') FROM signup_form;

-- [3] Check the cause · run as lab_a
SELECT id, name, phone IS NULL AS source_is_null, LENGTH(phone) AS source_length,
       NULLIF(TRIM(phone), '') AS new_phone
FROM signup_form ORDER BY id;

-- [4] Fix · run as lab_a
ALTER TABLE contacts MODIFY phone VARCHAR(20) NULL;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO contacts (id, name, phone)
SELECT id, name, NULLIF(TRIM(phone), '') FROM signup_form;
SELECT * FROM contacts ORDER BY id;
```

Actual error output:

```
ERROR 1048 (23000): Column 'phone' cannot be null
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+------+----------+
| id | name | phone    |
+----+------+----------+
|  1 | Kim  | 010-1111 |
|  2 | Lee  | NULL     |
+----+------+----------+
2 rows in set (0.00 sec)
```

## 15. One NULL argument makes CONCAT return NULL
<a id="15-concat-null-part"></a>

In CONCAT(first_name, ' ', middle_name, ' ', last_name), Ada has a NULL middle_name. In MySQL, CONCAT returns NULL if any argument is NULL, so full_name raised 1048 even though her first and last names exist.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · One NULL argument makes CONCAT return NULL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE people (id INT PRIMARY KEY, first_name VARCHAR(20), middle_name VARCHAR(20), last_name VARCHAR(20));
INSERT INTO people VALUES (1, 'John', 'F', 'Kennedy'), (2, 'Ada', NULL, 'Lovelace');
CREATE TABLE mailing (person_id INT PRIMARY KEY, full_name VARCHAR(70) NOT NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1048
INSERT INTO mailing (person_id, full_name)
SELECT id, CONCAT(first_name, ' ', middle_name, ' ', last_name) FROM people;

-- [3] Check the cause · run as lab_a
SELECT id, middle_name, CONCAT(first_name, ' ', middle_name, ' ', last_name) AS full_name
FROM people ORDER BY id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO mailing (person_id, full_name)
SELECT id, CONCAT_WS(' ', first_name, middle_name, last_name) FROM people;
SELECT * FROM mailing ORDER BY person_id;
```

Actual error output:

```
ERROR 1048 (23000): Column 'full_name' cannot be null
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+-----------+----------------+
| person_id | full_name      |
+-----------+----------------+
|         1 | John F Kennedy |
|         2 | Ada Lovelace   |
+-----------+----------------+
2 rows in set (0.00 sec)
```

## 16. A LEFT JOIN in INSERT ... SELECT finds no matching code
<a id="16-insert-select-left-join-no-match"></a>

Staging rows were LEFT JOINed to the department code table to fill in the department name, but employee 2 had code D30, which is not in depts. A LEFT JOIN fills the right side with NULL when there is no match, so dept_name (NOT NULL) raised 1048, and employee 1 was not inserted either.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · A LEFT JOIN in INSERT ... SELECT finds no matching code
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE depts (code VARCHAR(10) PRIMARY KEY, name VARCHAR(30));
INSERT INTO depts VALUES ('D10', 'Sales'), ('D20', 'IT');
CREATE TABLE stg_emps (id INT, name VARCHAR(30), dept_code VARCHAR(10));
INSERT INTO stg_emps VALUES (1, 'Kim', 'D10'), (2, 'Lee', 'D30');
CREATE TABLE emps (id INT PRIMARY KEY, name VARCHAR(30), dept_name VARCHAR(30) NOT NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1048
INSERT INTO emps (id, name, dept_name)
SELECT s.id, s.name, d.name
FROM stg_emps s LEFT JOIN depts d ON d.code = s.dept_code;

-- [3] Check the cause · run as lab_a
SELECT s.id, s.dept_code, d.name AS dept_name
FROM stg_emps s LEFT JOIN depts d ON d.code = s.dept_code
WHERE d.code IS NULL;

-- [4] Fix · run as lab_a
INSERT INTO depts VALUES ('D30', 'Logistics');

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO emps (id, name, dept_name)
SELECT s.id, s.name, d.name
FROM stg_emps s LEFT JOIN depts d ON d.code = s.dept_code;
SELECT * FROM emps ORDER BY id;
```

Actual error output:

```
ERROR 1048 (23000): Column 'dept_name' cannot be null
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+------+-----------+
| id | name | dept_name |
+----+------+-----------+
|  1 | Kim  | Sales     |
|  2 | Lee  | Logistics |
+----+------+-----------+
2 rows in set (0.00 sec)
```

## 17. The JSON has no such key, so ->> returns NULL
<a id="17-json-key-missing"></a>

The INSERT reads body->>'$.user.email' from webhook JSON, but in row 2 the key is called mail. Reading a missing path is not an error, it returns NULL, so the problem only shows up as 1048 on email when the row is stored.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · The JSON has no such key, so ->> returns NULL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE webhooks (id INT PRIMARY KEY, body JSON);
INSERT INTO webhooks VALUES
  (1, '{"user": {"email": "kim@example.com"}}'),
  (2, '{"user": {"mail": "lee@example.com"}}');
CREATE TABLE contacts (id INT PRIMARY KEY, email VARCHAR(100) NOT NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1048
INSERT INTO contacts (id, email)
SELECT id, body->>'$.user.email' FROM webhooks;

-- [3] Check the cause · run as lab_a
SELECT id, JSON_KEYS(body, '$.user') AS user_keys, body->>'$.user.email' AS email
FROM webhooks ORDER BY id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO contacts (id, email)
SELECT id, COALESCE(body->>'$.user.email', body->>'$.user.mail') FROM webhooks;
SELECT * FROM contacts ORDER BY id;
```

Actual error output:

```
ERROR 1048 (23000): Column 'email' cannot be null
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+-----------------+
| id | email           |
+----+-----------------+
|  1 | kim@example.com |
|  2 | lee@example.com |
+----+-----------------+
2 rows in set (0.00 sec)
```

## 18. SELECT ... INTO @var matched no row, so the variable is NULL
<a id="18-variable-never-set"></a>

The script stores a customer id in @cust_id and uses it for an order. The e-mail was mistyped as kim@example.co, so the lookup matched nothing, but SELECT ... INTO did not fail: it only reported 0 rows affected, 1 warning. The INSERT right after it then complains that customer_id is NULL.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · SELECT ... INTO @var matched no row, so the variable is NULL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, email VARCHAR(50));
INSERT INTO customers VALUES (1, 'kim@example.com');
CREATE TABLE orders (id INT AUTO_INCREMENT PRIMARY KEY, customer_id INT NOT NULL, amount INT);

-- [2] Reproduce · run as lab_a · expect ERROR 1048
SELECT id INTO @cust_id FROM customers WHERE email = 'kim@example.co';
INSERT INTO orders (customer_id, amount) VALUES (@cust_id, 300);

-- [3] Check the cause · run as lab_a
SELECT COUNT(*) AS matching_customers FROM customers WHERE email = 'kim@example.co';
SELECT @cust_id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id INTO @cust_id FROM customers WHERE email = 'kim@example.com';
INSERT INTO orders (customer_id, amount) VALUES (@cust_id, 300);
SELECT customer_id, amount FROM orders;
```

Actual error output:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

ERROR 1048 (23000): Column 'customer_id' cannot be null
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.01 sec)

+-------------+--------+
| customer_id | amount |
+-------------+--------+
|           1 |    300 |
+-------------+--------+
1 row in set (0.00 sec)
```

## 19. A DECLAREd variable without DEFAULT starts as NULL
<a id="19-declare-without-default"></a>

The procedure has DECLARE v_total INT; and then adds with SET v_total = v_total + v_amount. The variable starts as NULL, not 0, so it stays NULL however many rows are added. The error only appears at the final INSERT, on total.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · A DECLAREd variable without DEFAULT starts as NULL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
DELIMITER //
CREATE PROCEDURE lab_a.close_day(IN p_day DATE)
BEGIN
  DECLARE v_total INT;
  DECLARE v_amount INT;
  DECLARE done INT DEFAULT 0;
  DECLARE c CURSOR FOR SELECT amount FROM lab_a.payments WHERE day = p_day;
  DECLARE CONTINUE HANDLER FOR NOT FOUND SET done = 1;
  OPEN c;
  add_loop: LOOP
    FETCH c INTO v_amount;
    IF done THEN LEAVE add_loop; END IF;
    SET v_total = v_total + v_amount;
  END LOOP;
  CLOSE c;
  INSERT INTO lab_a.daily_totals (day, total) VALUES (p_day, v_total);
END//
DELIMITER ;

-- [2] Setup · run as lab_a
CREATE TABLE payments (id INT PRIMARY KEY, day DATE, amount INT);
INSERT INTO payments VALUES (1, '2026-12-01', 100), (2, '2026-12-01', 250);
CREATE TABLE daily_totals (day DATE PRIMARY KEY, total INT NOT NULL);

-- [3] Reproduce · run as lab_a · expect ERROR 1048
CALL close_day('2026-12-01');

-- [4] Check the cause · run as root
SELECT SUM(amount) AS real_total FROM lab_a.payments WHERE day = '2026-12-01';
SELECT NULL + 100 AS first_step;
SELECT REGEXP_SUBSTR(routine_definition, 'DECLARE v_total[^;]*;') AS declaration
FROM information_schema.routines WHERE routine_schema = 'lab_a' AND routine_name = 'close_day';

-- [5] Fix · run as root
DROP PROCEDURE lab_a.close_day;
DELIMITER //
CREATE PROCEDURE lab_a.close_day(IN p_day DATE)
BEGIN
  DECLARE v_total INT DEFAULT 0;
  DECLARE v_amount INT;
  DECLARE done INT DEFAULT 0;
  DECLARE c CURSOR FOR SELECT amount FROM lab_a.payments WHERE day = p_day;
  DECLARE CONTINUE HANDLER FOR NOT FOUND SET done = 1;
  OPEN c;
  add_loop: LOOP
    FETCH c INTO v_amount;
    IF done THEN LEAVE add_loop; END IF;
    SET v_total = v_total + v_amount;
  END LOOP;
  CLOSE c;
  INSERT INTO lab_a.daily_totals (day, total) VALUES (p_day, v_total);
END//
DELIMITER ;

-- [6] After the fix · run as lab_a · expect no error
CALL close_day('2026-12-01');
SELECT * FROM daily_totals;
```

Actual error output:

```
ERROR 1048 (23000): Column 'total' cannot be null
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+------------+-------+
| day        | total |
+------------+-------+
| 2026-12-01 |   350 |
+------------+-------+
1 row in set (0.00 sec)
```

## 20. The column is part of a composite primary key
<a id="20-composite-primary-key-part"></a>

color was created without NOT NULL. Being in PRIMARY KEY (product_id, color) is enough for MySQL to make it NOT NULL, so product 2, which has no color, cannot be stored.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · The column is part of a composite primary key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock (product_id INT, color VARCHAR(10), qty INT, PRIMARY KEY (product_id, color));
INSERT INTO stock VALUES (1, 'red', 10);

-- [2] Reproduce · run as lab_a · expect ERROR 1048
INSERT INTO stock (product_id, color, qty) VALUES (2, NULL, 30);

-- [3] Check the cause · run as lab_a
SHOW CREATE TABLE stock\G

-- [4] Fix · run as lab_a
ALTER TABLE stock DROP PRIMARY KEY,
  ADD id INT AUTO_INCREMENT PRIMARY KEY FIRST,
  MODIFY color VARCHAR(10) NULL,
  ADD UNIQUE KEY uk_stock (product_id, color);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO stock (product_id, color, qty) VALUES (2, NULL, 30);
-- UNIQUE does not stop a second NULL
INSERT INTO stock (product_id, color, qty) VALUES (2, NULL, 5);
SELECT * FROM stock ORDER BY id;
```

Actual error output:

```
ERROR 1048 (23000): Column 'color' cannot be null
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

+----+------------+-------+------+
| id | product_id | color | qty  |
+----+------------+-------+------+
|  1 |          1 | red   |   10 |
|  2 |          2 | NULL  |   30 |
|  3 |          2 | NULL  |    5 |
+----+------------+-------+------+
3 rows in set (0.00 sec)
```

## 21. GREATEST() with one NULL argument
<a id="21-greatest-with-null"></a>

last_active should be the later of the last login and the last post. Account 2 never posted, so last_post is NULL, and GREATEST() returns NULL if any argument is NULL. It does not skip NULLs the way MAX() does.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · GREATEST() with one NULL argument
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE accounts (id INT PRIMARY KEY, last_login DATE, last_post DATE, last_active DATE NOT NULL DEFAULT '2000-01-01');
INSERT INTO accounts (id, last_login, last_post) VALUES (1, '2026-12-01', '2026-12-05'), (2, '2026-12-03', NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1048
UPDATE accounts SET last_active = GREATEST(last_login, last_post);

-- [3] Check the cause · run as lab_a
SELECT id, last_login, last_post, GREATEST(last_login, last_post) AS last_active
FROM accounts ORDER BY id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
UPDATE accounts SET last_active = GREATEST(last_login, COALESCE(last_post, last_login));
SELECT * FROM accounts ORDER BY id;
```

Actual error output:

```
ERROR 1048 (23000): Column 'last_active' cannot be null
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Rows matched: 2  Changed: 2  Warnings: 0

+----+------------+------------+-------------+
| id | last_login | last_post  | last_active |
+----+------------+------------+-------------+
|  1 | 2026-12-01 | 2026-12-05 | 2026-12-05  |
|  2 | 2026-12-03 | NULL       | 2026-12-03  |
+----+------------+------------+-------------+
2 rows in set (0.00 sec)
```

## 22. A value is given, but a BEFORE INSERT trigger turns it into NULL
<a id="22-trigger-sets-null"></a>

The INSERT clearly passes 900 for price, and still fails with Column 'price' cannot be null. The trigger sales_price overwrites NEW.price with a price list lookup, and C7 is not in the list, so the result is NULL. The error message says nothing about a trigger.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · A value is given, but a BEFORE INSERT trigger turns it into NULL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE prices (sku VARCHAR(10) PRIMARY KEY, price INT NOT NULL);
INSERT INTO prices VALUES ('A1', 100);
CREATE TABLE sales (id INT PRIMARY KEY, sku VARCHAR(10), price INT NOT NULL);

-- [2] Setup · run as root
CREATE TRIGGER lab_a.sales_price BEFORE INSERT ON lab_a.sales FOR EACH ROW
  SET NEW.price = (SELECT price FROM lab_a.prices WHERE sku = NEW.sku);

-- [3] Reproduce · run as lab_a · expect ERROR 1048
INSERT INTO sales (id, sku, price) VALUES (1, 'C7', 900);

-- [4] Check the cause · run as root
SELECT trigger_name, action_timing, event_manipulation, action_statement
FROM information_schema.triggers WHERE event_object_schema = 'lab_a' AND event_object_table = 'sales'\G
SELECT COUNT(*) AS price_rows FROM lab_a.prices WHERE sku = 'C7';

-- [5] Fix · run as root
DROP TRIGGER lab_a.sales_price;
CREATE TRIGGER lab_a.sales_price BEFORE INSERT ON lab_a.sales FOR EACH ROW
  SET NEW.price = COALESCE((SELECT price FROM lab_a.prices WHERE sku = NEW.sku), NEW.price);

-- [6] After the fix · run as lab_a · expect no error
INSERT INTO sales (id, sku, price) VALUES (1, 'C7', 900), (2, 'A1', 900);
SELECT * FROM sales ORDER BY id;
```

Actual error output:

```
ERROR 1048 (23000): Column 'price' cannot be null
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+------+-------+
| id | sku  | price |
+----+------+-------+
|  1 | C7   |   900 |
|  2 | A1   |   100 |
+----+------+-------+
2 rows in set (0.00 sec)
```

## 23. An audit trigger reads @app_user, which was never set
<a id="23-audit-trigger-session-variable"></a>

The UPDATE only touches salaries, yet the error is Column 'changed_by' cannot be null, a column that table does not have. An AFTER UPDATE trigger writes @app_user into salary_audit, and this connection never set that variable. User variables belong to one connection, so a batch job or a console session starts with it empty.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · An audit trigger reads @app_user, which was never set
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE salaries (emp_id INT PRIMARY KEY, amount INT NOT NULL);
INSERT INTO salaries VALUES (1, 3000);
CREATE TABLE salary_audit (id INT AUTO_INCREMENT PRIMARY KEY, emp_id INT, old_amount INT, new_amount INT, changed_by VARCHAR(30) NOT NULL);

-- [2] Setup · run as root
CREATE TRIGGER lab_a.salaries_audit AFTER UPDATE ON lab_a.salaries FOR EACH ROW
  INSERT INTO lab_a.salary_audit (emp_id, old_amount, new_amount, changed_by)
  VALUES (NEW.emp_id, OLD.amount, NEW.amount, @app_user);

-- [3] Reproduce · run as lab_a · expect ERROR 1048
UPDATE salaries SET amount = 3500 WHERE emp_id = 1;

-- [4] Check the cause · run as root
SELECT table_name, column_name, is_nullable FROM information_schema.columns
WHERE table_schema = 'lab_a' AND column_name = 'changed_by';
SELECT event_object_table, action_statement FROM information_schema.triggers
WHERE trigger_schema = 'lab_a'\G
SELECT @app_user;

-- [5] Fix · run as root
DROP TRIGGER lab_a.salaries_audit;
CREATE TRIGGER lab_a.salaries_audit AFTER UPDATE ON lab_a.salaries FOR EACH ROW
  INSERT INTO lab_a.salary_audit (emp_id, old_amount, new_amount, changed_by)
  VALUES (NEW.emp_id, OLD.amount, NEW.amount, COALESCE(@app_user, USER()));

-- [6] After the fix · run as lab_a · expect no error
UPDATE salaries SET amount = 3500 WHERE emp_id = 1;
SET @app_user = 'kim';
UPDATE salaries SET amount = 3600 WHERE emp_id = 1;
SELECT * FROM salary_audit ORDER BY id;
```

Actual error output:

```
ERROR 1048 (23000): Column 'changed_by' cannot be null
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+--------+------------+------------+-----------------+
| id | emp_id | old_amount | new_amount | changed_by      |
+----+--------+------------+------------+-----------------+
|  1 |      1 |       3000 |       3500 | lab_a@127.0.0.1 |
|  2 |      1 |       3500 |       3600 | kim             |
+----+--------+------------+------------+-----------------+
2 rows in set (0.00 sec)
```

## 24. A generated column evaluates to NULL
<a id="24-generated-column-null"></a>

The INSERT lists only id and width, but the error names area. That column is NOT NULL and computed as width * depth. depth was left out, so it is NULL and so is the product. depth itself allows NULL, which is why the message does not mention it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · A generated column evaluates to NULL
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE rooms (id INT PRIMARY KEY, width INT, depth INT,
  area INT GENERATED ALWAYS AS (width * depth) STORED NOT NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1048
INSERT INTO rooms (id, width) VALUES (1, 4);

-- [3] Check the cause · run as lab_a
SELECT column_name, is_nullable, extra, generation_expression
FROM information_schema.columns
WHERE table_schema = 'lab_a' AND table_name = 'rooms' ORDER BY ordinal_position;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO rooms (id, width, depth) VALUES (1, 4, 5);
SELECT * FROM rooms;
```

Actual error output:

```
ERROR 1048 (23000): Column 'area' cannot be null
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+-------+-------+------+
| id | width | depth | area |
+----+-------+-------+------+
|  1 |     4 |     5 |   20 |
+----+-------+-------+------+
1 row in set (0.00 sec)
```

## 25. CONVERT_TZ() returns NULL for an unknown zone name ('KST')
<a id="25-convert-tz-unknown-zone"></a>

The INSERT converts UTC to Korean time with CONVERT_TZ(…, 'UTC', 'KST'). MySQL did not know the name KST and returned NULL without an error, so the failure surfaces at local_time.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · CONVERT_TZ() returns NULL for an unknown zone name ('KST')
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE raw_events (id INT PRIMARY KEY, occurred_at DATETIME);
INSERT INTO raw_events VALUES (1, '2026-12-01 03:00:00');
CREATE TABLE local_events (id INT PRIMARY KEY, local_time DATETIME NOT NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1048
INSERT INTO local_events (id, local_time)
SELECT id, CONVERT_TZ(occurred_at, 'UTC', 'KST') FROM raw_events;

-- [3] Check the cause · run as lab_a
SELECT CONVERT_TZ('2026-12-01 03:00:00', 'UTC', 'KST') AS kst,
       CONVERT_TZ('2026-12-01 03:00:00', 'UTC', 'Asia/Seoul') AS asia_seoul,
       CONVERT_TZ('2026-12-01 03:00:00', '+00:00', '+09:00') AS offset_only;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO local_events (id, local_time)
SELECT id, CONVERT_TZ(occurred_at, '+00:00', '+09:00') FROM raw_events;
SELECT * FROM local_events;
```

Actual error output:

```
ERROR 1048 (23000): Column 'local_time' cannot be null
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
Records: 1  Duplicates: 0  Warnings: 0

+----+---------------------+
| id | local_time          |
+----+---------------------+
|  1 | 2026-12-01 12:00:00 |
+----+---------------------+
1 row in set (0.00 sec)
```

## 26. LAG() has no previous value on the first row
<a id="26-lag-first-row"></a>

Daily usage is the meter reading minus the previous reading, but December 1 is the first day and has no previous row. LAG(reading) is NULL there, so used is NULL, and the other two days were not inserted either.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · LAG() has no previous value on the first row
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE meter (day DATE PRIMARY KEY, reading INT NOT NULL);
INSERT INTO meter VALUES ('2026-12-01', 100), ('2026-12-02', 130), ('2026-12-03', 175);
CREATE TABLE daily_usage (day DATE PRIMARY KEY, used INT NOT NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1048
INSERT INTO daily_usage (day, used)
SELECT day, reading - LAG(reading) OVER (ORDER BY day) FROM meter;

-- [3] Check the cause · run as lab_a
SELECT day, reading, LAG(reading) OVER (ORDER BY day) AS prev_reading
FROM meter ORDER BY day;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO daily_usage (day, used)
SELECT day, reading - LAG(reading, 1, reading) OVER (ORDER BY day) FROM meter;
SELECT * FROM daily_usage ORDER BY day;
```

Actual error output:

```
ERROR 1048 (23000): Column 'used' cannot be null
```

After the fix:

```
Query OK, 3 rows affected (0.01 sec)
Records: 3  Duplicates: 0  Warnings: 0

+------------+------+
| day        | used |
+------------+------+
| 2026-12-01 |    0 |
| 2026-12-02 |   30 |
| 2026-12-03 |   45 |
+------------+------+
3 rows in set (0.00 sec)
```

## 27. The WITH ROLLUP total row has a NULL group column
<a id="27-rollup-total-row"></a>

The report table gets one row per region plus a grand total from WITH ROLLUP. In the total row that ROLLUP adds, region is NULL. sales.region is NOT NULL, so you will not find the NULL in the source data.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · The WITH ROLLUP total row has a NULL group column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE sales (id INT PRIMARY KEY, region VARCHAR(10) NOT NULL, amount INT NOT NULL);
INSERT INTO sales VALUES (1, 'East', 100), (2, 'East', 50), (3, 'West', 70);
CREATE TABLE region_report (region VARCHAR(10) NOT NULL, total INT NOT NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1048
INSERT INTO region_report (region, total)
SELECT region, SUM(amount) FROM sales GROUP BY region WITH ROLLUP;

-- [3] Check the cause · run as lab_a
SELECT region, GROUPING(region) AS is_total_row, SUM(amount) AS total
FROM sales GROUP BY region WITH ROLLUP;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO region_report (region, total)
SELECT IF(GROUPING(region), 'TOTAL', region), SUM(amount)
FROM sales GROUP BY region WITH ROLLUP;
SELECT * FROM region_report;
```

Actual error output:

```
ERROR 1048 (23000): Column 'region' cannot be null
```

After the fix:

```
Query OK, 3 rows affected (0.00 sec)
Records: 3  Duplicates: 0  Warnings: 0

+--------+-------+
| region | total |
+--------+-------+
| East   |   150 |
| West   |    70 |
| TOTAL  |   220 |
+--------+-------+
3 rows in set (0.00 sec)
```

## 28. A multi-row INSERT that worked on an old server (strict mode off)
<a id="28-multi-row-after-strict-mode"></a>

An INSERT of the same shape went through in a session with an empty sql_mode. In the setup output, 1048 appears only as a Warning. With strict mode, the default in MySQL 8.4, the same kind of statement is an error.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1048 · A multi-row INSERT that worked on an old server (strict mode off)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-25
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE guests (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(20), phone VARCHAR(20) NOT NULL);
-- old server: no strict mode
SET SESSION sql_mode = '';
INSERT INTO guests (name, phone) VALUES ('Kim', '010-1111'), ('Lee', NULL);
SHOW WARNINGS;

-- [2] Reproduce · run as lab_a · expect ERROR 1048
INSERT INTO guests (name, phone) VALUES ('Park', '010-3333'), ('Choi', NULL);

-- [3] Check the cause · run as lab_a
SELECT @@sql_mode LIKE '%STRICT_TRANS_TABLES%' AS strict_mode;
SELECT name, phone, phone = '' AS is_empty_string FROM guests ORDER BY id;

-- [4] Fix · run as lab_a
ALTER TABLE guests MODIFY phone VARCHAR(20) NULL;
UPDATE guests SET phone = NULL WHERE phone = '';

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO guests (name, phone) VALUES ('Park', '010-3333'), ('Choi', NULL);
SELECT name, phone FROM guests ORDER BY id;
```

Actual error output:

```
ERROR 1048 (23000): Column 'phone' cannot be null
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+------+----------+
| name | phone    |
+------+----------+
| Kim  | 010-1111 |
| Lee  | NULL     |
| Park | 010-3333 |
| Choi | NULL     |
+------+----------+
4 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1048](https://errorfixlab.96ssg.com/en/mysql-1048/). Outputs are copied from the verification run, not written by hand.
