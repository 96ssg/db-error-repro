# MySQL ERROR 1060 (42S21): Duplicate column name 'phone'

A table, view, subquery or CTE would get two columns with the same name.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-31

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1060/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1060/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1060/)

## Causes

1. [ALTER TABLE ... ADD COLUMN run a second time](#1-add-column-twice)
2. [SELECT COUNT(*) FROM (SELECT o.*, c.* ...) t](#2-count-over-a-joined-subquery)
3. [A migration was rolled back, but its ALTER stayed](#3-migration-stopped-halfway)
4. [CREATE TABLE ... AS SELECT o.*, c.* from a join](#4-create-table-as-join)
5. [CREATE VIEW with e.name and d.name](#5-view-select-star-join)
6. [INSERT ... SELECT * FROM (SELECT 'theme', 'theme', 1) — a value shows up as the column name](#6-insert-where-not-exists-with-same-values)
7. [WITH clause that selects o.id and c.id](#7-cte-with-two-id-columns)
8. [SELECT i.*, ... AS price — the alias repeats a real column](#8-recalculated-column-keeps-its-name)
9. [RENAME COLUMN mobile TO phone when phone exists](#9-rename-to-a-name-in-use)
10. [userName exists and you add username](#10-column-differs-only-in-case)
11. [The same column written twice in CREATE TABLE](#11-same-column-listed-twice-in-create-table)
12. [One ALTER adds the same column twice](#12-same-column-twice-in-one-alter)
13. [A history table made with CREATE TABLE ... LIKE already has created_at](#13-history-table-made-with-like)
14. [SELECT * does not show the column, but it exists (INVISIBLE)](#14-invisible-column)
15. [SELECT * from a join where both tables have customer_id](#15-join-on-the-same-key-name)
16. [A table joined to itself: e.*, m.*](#16-employee-and-manager-self-join)
17. [A copied line kept its alias: AS m02 twice](#17-monthly-alias-copied-and-not-changed)
18. [CREATE VIEW emp_view (id, name, name)](#18-view-column-list-repeats-a-name)
19. [JSON_TABLE with two columns called name](#19-json-table-column-twice)

## 1. ALTER TABLE ... ADD COLUMN run a second time
<a id="1-add-column-twice"></a>

phone was added earlier and the same script ran again. MySQL 8.4 does not accept ADD COLUMN IF NOT EXISTS, so the ALTER simply fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1060 · ALTER TABLE ... ADD COLUMN run a second time
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, name VARCHAR(50));
ALTER TABLE users ADD COLUMN phone VARCHAR(20);

-- [2] Reproduce · run as lab_a · expect ERROR 1060
ALTER TABLE users ADD COLUMN phone VARCHAR(20);

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'users' ORDER BY ORDINAL_POSITION;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET @ddl = IF((SELECT COUNT(*) FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'users' AND COLUMN_NAME = 'phone') = 0,
  'ALTER TABLE users ADD COLUMN phone VARCHAR(20)',
  'SELECT ''phone already exists'' AS msg');
PREPARE stmt FROM @ddl;
EXECUTE stmt;
DEALLOCATE PREPARE stmt;
```

Actual error output:

```
ERROR 1060 (42S21): Duplicate column name 'phone'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
Statement prepared

+----------------------+
| msg                  |
+----------------------+
| phone already exists |
+----------------------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 2. SELECT COUNT(*) FROM (SELECT o.*, c.* ...) t
<a id="2-count-over-a-joined-subquery"></a>

The join runs fine on its own. Wrap it in SELECT COUNT(*) FROM ( ... ) t, as paging code often does, and it fails. A subquery in FROM is treated as a table, and a table cannot have two id columns.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1060 · SELECT COUNT(*) FROM (SELECT o.*, c.* ...) t
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount INT);
INSERT INTO customers VALUES (1, 'kim'), (2, 'lee');
INSERT INTO orders VALUES (10, 1, 5000), (11, 2, 7000), (12, 1, 3000);

-- [2] Reproduce · run as lab_a · expect ERROR 1060
SELECT COUNT(*) FROM (
  SELECT o.*, c.* FROM orders o JOIN customers c ON c.id = o.customer_id
) t;

-- [3] Check the cause · run as lab_a
SELECT o.*, c.* FROM orders o JOIN customers c ON c.id = o.customer_id LIMIT 1;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT COUNT(*) FROM (
  SELECT o.*, c.name AS customer_name FROM orders o JOIN customers c ON c.id = o.customer_id
) t;
```

Actual error output:

```
ERROR 1060 (42S21): Duplicate column name 'id'
```

After the fix:

```
+----------+
| COUNT(*) |
+----------+
|        3 |
+----------+
1 row in set (0.00 sec)
```

## 3. A migration was rolled back, but its ALTER stayed
<a id="3-migration-stopped-halfway"></a>

The migration ran inside a transaction and ended with ROLLBACK. In MySQL, ALTER TABLE commits by itself, so users.email was kept. Running the migration from the top hits that column first.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1060 · A migration was rolled back, but its ALTER stayed
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE user_logs (id INT PRIMARY KEY, memo VARCHAR(50));
START TRANSACTION;
ALTER TABLE users ADD COLUMN email VARCHAR(100);
ROLLBACK;

-- [2] Reproduce · run as lab_a · expect ERROR 1060
START TRANSACTION;
ALTER TABLE users ADD COLUMN email VARCHAR(100);

-- [3] Check the cause · run as lab_a
SELECT TABLE_NAME, COLUMN_NAME FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = DATABASE() AND COLUMN_NAME IN ('email', 'ip');

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE user_logs ADD COLUMN ip VARCHAR(45);
SELECT TABLE_NAME, COLUMN_NAME FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = DATABASE() AND COLUMN_NAME IN ('email', 'ip');
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1060 (42S21): Duplicate column name 'email'
```

After the fix:

```
Query OK, 0 rows affected (0.04 sec)
Records: 0  Duplicates: 0  Warnings: 0

+------------+-------------+
| TABLE_NAME | COLUMN_NAME |
+------------+-------------+
| user_logs  | ip          |
| users      | email       |
+------------+-------------+
2 rows in set (0.00 sec)
```

## 4. CREATE TABLE ... AS SELECT o.*, c.* from a join
<a id="4-create-table-as-join"></a>

orders and customers both have id, so o.*, c.* asks for a backup table with two id columns.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1060 · CREATE TABLE ... AS SELECT o.*, c.* from a join
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount INT);
INSERT INTO customers VALUES (1, 'kim');
INSERT INTO orders VALUES (10, 1, 5000);

-- [2] Reproduce · run as lab_a · expect ERROR 1060
CREATE TABLE order_backup AS
SELECT o.*, c.* FROM orders o JOIN customers c ON c.id = o.customer_id;

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, GROUP_CONCAT(TABLE_NAME ORDER BY TABLE_NAME) AS tables FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME IN ('orders', 'customers') GROUP BY COLUMN_NAME HAVING COUNT(*) > 1;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE order_backup AS
SELECT o.*, c.id AS cust_id, c.name AS customer_name FROM orders o JOIN customers c ON c.id = o.customer_id;
SELECT * FROM order_backup;
```

Actual error output:

```
ERROR 1060 (42S21): Duplicate column name 'id'
```

After the fix:

```
Query OK, 1 row affected (0.02 sec)
Records: 1  Duplicates: 0  Warnings: 0

+----+-------------+--------+---------+---------------+
| id | customer_id | amount | cust_id | customer_name |
+----+-------------+--------+---------+---------------+
| 10 |           1 |   5000 |       1 | kim           |
+----+-------------+--------+---------+---------------+
1 row in set (0.00 sec)
```

## 5. CREATE VIEW with e.name and d.name
<a id="5-view-select-star-join"></a>

The table prefix is not part of the column name. e.name and d.name both become name in the view.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1060 · CREATE VIEW with e.name and d.name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE depts (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE emps (id INT PRIMARY KEY, dept_id INT, name VARCHAR(50));
INSERT INTO depts VALUES (1, 'sales');
INSERT INTO emps VALUES (100, 1, 'lee');

-- [2] Reproduce · run as lab_a · expect ERROR 1060
CREATE VIEW emp_dept AS
SELECT e.id, e.name, d.name FROM emps e JOIN depts d ON d.id = e.dept_id;

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, GROUP_CONCAT(TABLE_NAME ORDER BY TABLE_NAME) AS tables FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME IN ('emps', 'depts') GROUP BY COLUMN_NAME HAVING COUNT(*) > 1;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE VIEW emp_dept AS
SELECT e.id, e.name AS emp_name, d.name AS dept_name FROM emps e JOIN depts d ON d.id = e.dept_id;
SELECT * FROM emp_dept;
```

Actual error output:

```
ERROR 1060 (42S21): Duplicate column name 'name'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+-----+----------+-----------+
| id  | emp_name | dept_name |
+-----+----------+-----------+
| 100 | lee      | sales     |
+-----+----------+-----------+
1 row in set (0.00 sec)
```

## 6. INSERT ... SELECT * FROM (SELECT 'theme', 'theme', 1) — a value shows up as the column name
<a id="6-insert-where-not-exists-with-same-values"></a>

The message says 'theme', but no table has such a column. This is the insert-if-missing pattern. A constant without an alias uses its own text as the column name, and here name and label get the same text. It works for rows whose values all differ, so the bug shows up only for some data.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1060 · INSERT ... SELECT * FROM (SELECT 'theme', 'theme', 1) — a value shows up as the column name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE settings (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(20), label VARCHAR(20), sort_no INT);

-- [2] Reproduce · run as lab_a · expect ERROR 1060
INSERT INTO settings (name, label, sort_no)
SELECT * FROM (SELECT 'theme', 'theme', 1) AS tmp
WHERE NOT EXISTS (SELECT 1 FROM settings WHERE name = 'theme');

-- [3] Check the cause · run as lab_a
SELECT 'theme', 'theme', 1;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO settings (name, label, sort_no)
SELECT * FROM (SELECT 'theme' AS name, 'theme' AS label, 1 AS sort_no) AS tmp
WHERE NOT EXISTS (SELECT 1 FROM settings WHERE name = 'theme');
SELECT * FROM settings;
```

Actual error output:

```
ERROR 1060 (42S21): Duplicate column name 'theme'
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)
Records: 1  Duplicates: 0  Warnings: 0

+----+-------+-------+---------+
| id | name  | label | sort_no |
+----+-------+-------+---------+
|  1 | theme | theme |       1 |
+----+-------+-------+---------+
1 row in set (0.00 sec)
```

## 7. WITH clause that selects o.id and c.id
<a id="7-cte-with-two-id-columns"></a>

The CTE big contains o.id and c.id. The outer query never uses the customer id, but the CTE needs unique column names anyway.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1060 · WITH clause that selects o.id and c.id
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount INT);
INSERT INTO customers VALUES (1, 'kim'), (2, 'lee');
INSERT INTO orders VALUES (10, 1, 5000), (11, 2, 7000), (12, 1, 3000);

-- [2] Reproduce · run as lab_a · expect ERROR 1060
WITH big AS (
  SELECT o.id, c.id, o.amount FROM orders o JOIN customers c ON c.id = o.customer_id
)
SELECT * FROM big WHERE amount >= 5000;

-- [3] Check the cause · run as lab_a
SELECT o.id, c.id, o.amount FROM orders o JOIN customers c ON c.id = o.customer_id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
WITH big (order_id, customer_id, amount) AS (
  SELECT o.id, c.id, o.amount FROM orders o JOIN customers c ON c.id = o.customer_id
)
SELECT * FROM big WHERE amount >= 5000;
```

Actual error output:

```
ERROR 1060 (42S21): Duplicate column name 'id'
```

After the fix:

```
+----------+-------------+--------+
| order_id | customer_id | amount |
+----------+-------------+--------+
|       10 |           1 |   5000 |
|       11 |           2 |   7000 |
+----------+-------------+--------+
2 rows in set (0.00 sec)
```

## 8. SELECT i.*, ... AS price — the alias repeats a real column
<a id="8-recalculated-column-keeps-its-name"></a>

i.* already includes price, and the tax-included amount is also called price. The alias does not replace the original column; it adds another one.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1060 · SELECT i.*, ... AS price — the alias repeats a real column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE items (id INT PRIMARY KEY, name VARCHAR(20), price INT);
INSERT INTO items VALUES (1, 'pen', 1000), (2, 'bag', 30000);

-- [2] Reproduce · run as lab_a · expect ERROR 1060
SELECT * FROM (
  SELECT i.*, ROUND(i.price * 1.1) AS price FROM items i
) t WHERE price > 5000;

-- [3] Check the cause · run as lab_a
SELECT i.*, ROUND(i.price * 1.1) AS price FROM items i;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT * FROM (
  SELECT i.*, ROUND(i.price * 1.1) AS price_with_tax FROM items i
) t WHERE price_with_tax > 5000;
```

Actual error output:

```
ERROR 1060 (42S21): Duplicate column name 'price'
```

After the fix:

```
+----+------+-------+----------------+
| id | name | price | price_with_tax |
+----+------+-------+----------------+
|  2 | bag  | 30000 |          33000 |
+----+------+-------+----------------+
1 row in set (0.00 sec)
```

## 9. RENAME COLUMN mobile TO phone when phone exists
<a id="9-rename-to-a-name-in-use"></a>

The table has both mobile and phone, and someone wants to end up with just phone. A rename cannot merge two columns.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1060 · RENAME COLUMN mobile TO phone when phone exists
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, mobile VARCHAR(20), phone VARCHAR(20));
INSERT INTO members VALUES (1, '010-1111-2222', NULL), (2, NULL, '02-333-4444');

-- [2] Reproduce · run as lab_a · expect ERROR 1060
ALTER TABLE members RENAME COLUMN mobile TO phone;

-- [3] Check the cause · run as lab_a
SELECT COUNT(*) AS total, COUNT(mobile) AS has_mobile, COUNT(phone) AS has_phone, SUM(mobile IS NOT NULL AND phone IS NOT NULL) AS has_both FROM members;

-- [4] Fix · run as lab_a
UPDATE members SET phone = mobile WHERE phone IS NULL;
ALTER TABLE members DROP COLUMN mobile;

-- [5] After the fix · run as lab_a · expect no error
SELECT * FROM members;
```

Actual error output:

```
ERROR 1060 (42S21): Duplicate column name 'phone'
```

After the fix:

```
+----+---------------+
| id | phone         |
+----+---------------+
|  1 | 010-1111-2222 |
|  2 | 02-333-4444   |
+----+---------------+
2 rows in set (0.00 sec)
```

## 10. userName exists and you add username
<a id="10-column-differs-only-in-case"></a>

Searching the schema for username with a case-sensitive tool finds nothing, yet the ALTER fails. MySQL ignores upper and lower case in column names.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1060 · userName exists and you add username
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, userName VARCHAR(50));
INSERT INTO users VALUES (1, 'kim');

-- [2] Reproduce · run as lab_a · expect ERROR 1060
ALTER TABLE users ADD COLUMN username VARCHAR(50);

-- [3] Check the cause · run as lab_a
SELECT ORDINAL_POSITION AS pos, COLUMN_NAME, COLUMN_TYPE FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'users' ORDER BY ORDINAL_POSITION;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE users RENAME COLUMN userName TO username;
SELECT * FROM users;
```

Actual error output:

```
ERROR 1060 (42S21): Duplicate column name 'username'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0

+----+----------+
| id | username |
+----+----------+
|  1 | kim      |
+----+----------+
1 row in set (0.00 sec)
```

## 11. The same column written twice in CREATE TABLE
<a id="11-same-column-listed-twice-in-create-table"></a>

created_at is near the end of the list and again on the last line. The two definitions even differ: only one has a default.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1060 · The same column written twice in CREATE TABLE
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1060
CREATE TABLE products (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  price INT NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME,
  created_at DATETIME
);

-- [2] Check the cause · run as lab_a
SHOW TABLES LIKE 'products';

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE products (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  price INT NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME
);
```

Actual error output:

```
ERROR 1060 (42S21): Duplicate column name 'created_at'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
```

## 12. One ALTER adds the same column twice
<a id="12-same-column-twice-in-one-alter"></a>

color is not in the table, so checking the table first does not explain the error. The duplicate is inside the ALTER itself, for example after merging two branches.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1060 · One ALTER adds the same column twice
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, name VARCHAR(100));

-- [2] Reproduce · run as lab_a · expect ERROR 1060
ALTER TABLE products
  ADD COLUMN color VARCHAR(20),
  ADD COLUMN size VARCHAR(10),
  ADD COLUMN color VARCHAR(20);

-- [3] Check the cause · run as lab_a
SELECT ORDINAL_POSITION AS pos, COLUMN_NAME, COLUMN_TYPE FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'products' ORDER BY ORDINAL_POSITION;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE products
  ADD COLUMN color VARCHAR(20),
  ADD COLUMN size VARCHAR(10);
SELECT ORDINAL_POSITION AS pos, COLUMN_NAME, COLUMN_TYPE FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'products' ORDER BY ORDINAL_POSITION;
```

Actual error output:

```
ERROR 1060 (42S21): Duplicate column name 'color'
```

After the fix:

```
Query OK, 0 rows affected (0.03 sec)
Records: 0  Duplicates: 0  Warnings: 0

+-----+-------------+--------------+
| pos | COLUMN_NAME | COLUMN_TYPE  |
+-----+-------------+--------------+
|   1 | id          | int          |
|   2 | name        | varchar(100) |
|   3 | color       | varchar(20)  |
|   4 | size        | varchar(10)  |
+-----+-------------+--------------+
4 rows in set (0.00 sec)
```

## 13. A history table made with CREATE TABLE ... LIKE already has created_at
<a id="13-history-table-made-with-like"></a>

prices_history was copied from prices with LIKE, and then an ALTER added the history columns. created_at had come along with the copy.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1060 · A history table made with CREATE TABLE ... LIKE already has created_at
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE prices (id INT PRIMARY KEY, price INT, created_at DATETIME);
INSERT INTO prices VALUES (1, 1000, '2026-12-01 09:00:00');
CREATE TABLE prices_history LIKE prices;

-- [2] Reproduce · run as lab_a · expect ERROR 1060
ALTER TABLE prices_history
  ADD COLUMN history_id INT,
  ADD COLUMN created_at DATETIME DEFAULT CURRENT_TIMESTAMP;

-- [3] Check the cause · run as lab_a
SELECT ORDINAL_POSITION AS pos, COLUMN_NAME, COLUMN_TYPE FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'prices_history' ORDER BY ORDINAL_POSITION;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE prices_history
  ADD COLUMN history_id INT,
  ADD COLUMN archived_at DATETIME DEFAULT CURRENT_TIMESTAMP;
SELECT ORDINAL_POSITION AS pos, COLUMN_NAME, COLUMN_TYPE FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'prices_history' ORDER BY ORDINAL_POSITION;
```

Actual error output:

```
ERROR 1060 (42S21): Duplicate column name 'created_at'
```

After the fix:

```
Query OK, 0 rows affected (0.03 sec)
Records: 0  Duplicates: 0  Warnings: 0

+-----+-------------+-------------+
| pos | COLUMN_NAME | COLUMN_TYPE |
+-----+-------------+-------------+
|   1 | id          | int         |
|   2 | price       | int         |
|   3 | created_at  | datetime    |
|   4 | history_id  | int         |
|   5 | archived_at | datetime    |
+-----+-------------+-------------+
5 rows in set (0.00 sec)
```

## 14. SELECT * does not show the column, but it exists (INVISIBLE)
<a id="14-invisible-column"></a>

SELECT * FROM users returns only id and name, so adding grade looks safe. The column exists but is marked INVISIBLE.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1060 · SELECT * does not show the column, but it exists (INVISIBLE)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, name VARCHAR(50), grade VARCHAR(10) INVISIBLE);
INSERT INTO users (id, name, grade) VALUES (1, 'kim', 'gold');

-- [2] Reproduce · run as lab_a · expect ERROR 1060
ALTER TABLE users ADD COLUMN grade VARCHAR(10);

-- [3] Check the cause · run as lab_a
SELECT * FROM users;
SELECT ORDINAL_POSITION AS pos, COLUMN_NAME, COLUMN_TYPE, EXTRA FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'users' ORDER BY ORDINAL_POSITION;

-- [4] Fix · run as lab_a
ALTER TABLE users ALTER COLUMN grade SET VISIBLE;

-- [5] After the fix · run as lab_a · expect no error
SELECT * FROM users;
```

Actual error output:

```
ERROR 1060 (42S21): Duplicate column name 'grade'
```

After the fix:

```
+----+------+-------+
| id | name | grade |
+----+------+-------+
|  1 | kim  | gold  |
+----+------+-------+
1 row in set (0.00 sec)
```

## 15. SELECT * from a join where both tables have customer_id
<a id="15-join-on-the-same-key-name"></a>

The key has the same name in both tables, and SELECT * with ON returns it from each side.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1060 · SELECT * from a join where both tables have customer_id
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (customer_id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE orders (order_id INT PRIMARY KEY, customer_id INT, amount INT);
INSERT INTO customers VALUES (1, 'kim');
INSERT INTO orders VALUES (10, 1, 5000);

-- [2] Reproduce · run as lab_a · expect ERROR 1060
CREATE VIEW order_list AS
SELECT * FROM orders o JOIN customers c ON c.customer_id = o.customer_id;

-- [3] Check the cause · run as lab_a
SELECT * FROM orders o JOIN customers c ON c.customer_id = o.customer_id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE VIEW order_list AS
SELECT * FROM orders o JOIN customers c USING (customer_id);
SELECT * FROM order_list;
```

Actual error output:

```
ERROR 1060 (42S21): Duplicate column name 'customer_id'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+-------------+----------+--------+------+
| customer_id | order_id | amount | name |
+-------------+----------+--------+------+
|           1 |       10 |   5000 | kim  |
+-------------+----------+--------+------+
1 row in set (0.00 sec)
```

## 16. A table joined to itself: e.*, m.*
<a id="16-employee-and-manager-self-join"></a>

Employees and managers come from the same table, so every column of e.* appears again in m.*. The message mentions only id; an alias for id alone would move the error on to name.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1060 · A table joined to itself: e.*, m.*
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE emps (id INT PRIMARY KEY, name VARCHAR(50), manager_id INT);
INSERT INTO emps VALUES (1, 'park', NULL), (2, 'kim', 1), (3, 'lee', 1);

-- [2] Reproduce · run as lab_a · expect ERROR 1060
SELECT * FROM (
  SELECT e.*, m.* FROM emps e LEFT JOIN emps m ON m.id = e.manager_id
) t ORDER BY 1;

-- [3] Check the cause · run as lab_a
SELECT e.*, m.* FROM emps e LEFT JOIN emps m ON m.id = e.manager_id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT * FROM (
  SELECT e.*, m.name AS manager_name FROM emps e LEFT JOIN emps m ON m.id = e.manager_id
) t ORDER BY 1;
```

Actual error output:

```
ERROR 1060 (42S21): Duplicate column name 'id'
```

After the fix:

```
+----+------+------------+--------------+
| id | name | manager_id | manager_name |
+----+------+------------+--------------+
|  1 | park |       NULL | NULL         |
|  2 | kim  |          1 | park         |
|  3 | lee  |          1 | park         |
+----+------+------------+--------------+
3 rows in set (0.00 sec)
```

## 17. A copied line kept its alias: AS m02 twice
<a id="17-monthly-alias-copied-and-not-changed"></a>

The March line was copied from February. The month was changed to 3, but the alias stayed m02.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1060 · A copied line kept its alias: AS m02 twice
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE sales (sale_date DATE, amount INT);
INSERT INTO sales VALUES ('2026-01-10', 100), ('2026-02-10', 200), ('2026-03-10', 300);

-- [2] Reproduce · run as lab_a · expect ERROR 1060
CREATE VIEW monthly_sales AS
SELECT
  SUM(IF(MONTH(sale_date) = 1, amount, 0)) AS m01,
  SUM(IF(MONTH(sale_date) = 2, amount, 0)) AS m02,
  SUM(IF(MONTH(sale_date) = 3, amount, 0)) AS m02
FROM sales;

-- [3] Check the cause · run as lab_a
SELECT
  SUM(IF(MONTH(sale_date) = 1, amount, 0)) AS m01,
  SUM(IF(MONTH(sale_date) = 2, amount, 0)) AS m02,
  SUM(IF(MONTH(sale_date) = 3, amount, 0)) AS m02
FROM sales;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE VIEW monthly_sales AS
SELECT
  SUM(IF(MONTH(sale_date) = 1, amount, 0)) AS m01,
  SUM(IF(MONTH(sale_date) = 2, amount, 0)) AS m02,
  SUM(IF(MONTH(sale_date) = 3, amount, 0)) AS m03
FROM sales;
SELECT * FROM monthly_sales;
```

Actual error output:

```
ERROR 1060 (42S21): Duplicate column name 'm02'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+------+------+------+
| m01  | m02  | m03  |
+------+------+------+
|  100 |  200 |  300 |
+------+------+------+
1 row in set (0.00 sec)
```

## 18. CREATE VIEW emp_view (id, name, name)
<a id="18-view-column-list-repeats-a-name"></a>

The SELECT is fine: id, name and dept_name all differ. The duplicate is in the column list after the view name, and that list decides the names.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1060 · CREATE VIEW emp_view (id, name, name)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE emps (id INT PRIMARY KEY, name VARCHAR(50), dept_name VARCHAR(50));
INSERT INTO emps VALUES (1, 'kim', 'sales');

-- [2] Reproduce · run as lab_a · expect ERROR 1060
CREATE VIEW emp_view (id, name, name) AS
SELECT id, name, dept_name FROM emps;

-- [3] Check the cause · run as lab_a
SELECT ORDINAL_POSITION AS pos, COLUMN_NAME, COLUMN_TYPE FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'emps' ORDER BY ORDINAL_POSITION;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE VIEW emp_view (id, name, dept_name) AS
SELECT id, name, dept_name FROM emps;
SELECT * FROM emp_view;
```

Actual error output:

```
ERROR 1060 (42S21): Duplicate column name 'name'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+----+------+-----------+
| id | name | dept_name |
+----+------+-----------+
|  1 | kim  | sales     |
+----+------+-----------+
1 row in set (0.00 sec)
```

## 19. JSON_TABLE with two columns called name
<a id="19-json-table-column-twice"></a>

The JSON has name at two levels, for the product and for its maker. Both were given the same column name in COLUMNS.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1060 · JSON_TABLE with two columns called name
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE api_log (id INT PRIMARY KEY, body JSON);
INSERT INTO api_log VALUES (1, '[{"name": "pen", "maker": {"name": "acme"}}]');

-- [2] Reproduce · run as lab_a · expect ERROR 1060
SELECT j.* FROM api_log a, JSON_TABLE(a.body, '$[*]' COLUMNS (
  name VARCHAR(20) PATH '$.name',
  name VARCHAR(20) PATH '$.maker.name'
)) j;

-- [3] Check the cause · run as lab_a
SELECT JSON_PRETTY(body) AS body FROM api_log;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT j.* FROM api_log a, JSON_TABLE(a.body, '$[*]' COLUMNS (
  name VARCHAR(20) PATH '$.name',
  maker_name VARCHAR(20) PATH '$.maker.name'
)) j;
```

Actual error output:

```
ERROR 1060 (42S21): Duplicate column name 'name'
```

After the fix:

```
+------+------------+
| name | maker_name |
+------+------------+
| pen  | acme       |
+------+------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1060](https://errorfixlab.96ssg.com/en/mysql-1060/). Outputs are copied from the verification run, not written by hand.
