# MySQL ERROR 1048 (23000): Column cannot be null

A NULL value is being written into a NOT NULL column.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-25

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1048/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1048/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1048/)

## Causes

1. [The INSERT passes NULL for a NOT NULL column](#1-insert-explicit-null)
2. [INSERT ... SELECT copies NULLs from the source](#2-insert-select-null-source)
3. [An explicit NULL for created_at, which has a DEFAULT](#3-null-for-default-timestamp)
4. [An UPDATE subquery finds no row and returns NULL](#4-update-subquery-no-match)
5. [A bulk UPDATE with CASE WHEN has no ELSE](#5-case-without-else)
6. [UPDATE ... SET col = NULL to clear a value](#6-update-set-null)
7. [NULL for an id that is not AUTO_INCREMENT (Column 'id' cannot be null)](#7-primary-key-without-auto-increment)
8. [SUM() for a customer with no orders is NULL, not 0](#8-sum-empty-set-null)
9. [One NULL in a calculation (price * qty - discount)](#9-null-in-arithmetic)
10. [One NULL argument makes CONCAT return NULL](#10-concat-null-part)
11. [A LEFT JOIN in INSERT ... SELECT finds no matching code](#11-insert-select-left-join-no-match)
12. [The JSON has no such key, so ->> returns NULL](#12-json-key-missing)
13. [SELECT ... INTO @var matched no row, so the variable is NULL](#13-variable-never-set)
14. [LAG() has no previous value on the first row](#14-lag-first-row)
15. [A value is given, but a BEFORE INSERT trigger turns it into NULL](#15-trigger-sets-null)
16. [A multi-row INSERT that worked on an old server (strict mode off)](#16-multi-row-after-strict-mode)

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
Query OK, 1 row affected (0.00 sec)

+----+------+-----------------+
| id | name | email           |
+----+------+-----------------+
|  1 | Kim  | kim@example.com |
+----+------+-----------------+
1 row in set (0.01 sec)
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
Query OK, 2 rows affected (0.00 sec)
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
Query OK, 1 row affected (0.01 sec)

Query OK, 1 row affected (0.00 sec)

+----+-------+----------------+
| id | title | has_created_at |
+----+-------+----------------+
|  1 | Hello |              1 |
|  2 | World |              1 |
+----+-------+----------------+
2 rows in set (0.00 sec)
```

## 4. An UPDATE subquery finds no row and returns NULL
<a id="4-update-subquery-no-match"></a>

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
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+------+-------+
| id | sku  | price |
+----+------+-------+
|  1 | A1   |   100 |
|  2 | B9   |     0 |
+----+------+-------+
2 rows in set (0.00 sec)
```

## 5. A bulk UPDATE with CASE WHEN has no ELSE
<a id="5-case-without-else"></a>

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
Query OK, 2 rows affected (0.01 sec)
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

## 6. UPDATE ... SET col = NULL to clear a value
<a id="6-update-set-null"></a>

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

## 7. NULL for an id that is not AUTO_INCREMENT (Column 'id' cannot be null)
<a id="7-primary-key-without-auto-increment"></a>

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

## 8. SUM() for a customer with no orders is NULL, not 0
<a id="8-sum-empty-set-null"></a>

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

## 9. One NULL in a calculation (price * qty - discount)
<a id="9-null-in-arithmetic"></a>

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
Query OK, 2 rows affected (0.01 sec)
Rows matched: 2  Changed: 2  Warnings: 0

+----+-------+-----+----------+--------+
| id | price | qty | discount | amount |
+----+-------+-----+----------+--------+
|  1 |  1000 |   2 |      300 |   1700 |
|  2 |   500 |   4 |     NULL |   2000 |
+----+-------+-----+----------+--------+
2 rows in set (0.00 sec)
```

## 10. One NULL argument makes CONCAT return NULL
<a id="10-concat-null-part"></a>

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
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+-----------+----------------+
| person_id | full_name      |
+-----------+----------------+
|         1 | John F Kennedy |
|         2 | Ada Lovelace   |
+-----------+----------------+
2 rows in set (0.00 sec)
```

## 11. A LEFT JOIN in INSERT ... SELECT finds no matching code
<a id="11-insert-select-left-join-no-match"></a>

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
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+------+-----------+
| id | name | dept_name |
+----+------+-----------+
|  1 | Kim  | Sales     |
|  2 | Lee  | Logistics |
+----+------+-----------+
2 rows in set (0.00 sec)
```

## 12. The JSON has no such key, so ->> returns NULL
<a id="12-json-key-missing"></a>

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
Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+-----------------+
| id | email           |
+----+-----------------+
|  1 | kim@example.com |
|  2 | lee@example.com |
+----+-----------------+
2 rows in set (0.00 sec)
```

## 13. SELECT ... INTO @var matched no row, so the variable is NULL
<a id="13-variable-never-set"></a>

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

Query OK, 1 row affected (0.00 sec)

+-------------+--------+
| customer_id | amount |
+-------------+--------+
|           1 |    300 |
+-------------+--------+
1 row in set (0.00 sec)
```

## 14. LAG() has no previous value on the first row
<a id="14-lag-first-row"></a>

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

## 15. A value is given, but a BEFORE INSERT trigger turns it into NULL
<a id="15-trigger-sets-null"></a>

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
Query OK, 2 rows affected (0.01 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+------+-------+
| id | sku  | price |
+----+------+-------+
|  1 | C7   |   900 |
|  2 | A1   |   100 |
+----+------+-------+
2 rows in set (0.00 sec)
```

## 16. A multi-row INSERT that worked on an old server (strict mode off)
<a id="16-multi-row-after-strict-mode"></a>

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
Query OK, 2 rows affected (0.00 sec)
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
