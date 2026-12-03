# MySQL ERROR 1364 (HY000): Field doesn't have a default value

An INSERT left out a NOT NULL column that has no default value.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1364/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1364/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1364/)

## Causes

1. [The INSERT leaves out a NOT NULL column](#1-insert-omits-not-null)
2. [A NOT NULL column was added later without a default](#2-new-not-null-column)
3. [A TEXT column is NOT NULL with no default](#3-text-column-no-default)
4. [The primary key id column has no AUTO_INCREMENT](#4-id-without-auto-increment)
5. [created_at is NOT NULL without DEFAULT CURRENT_TIMESTAMP](#5-created-at-without-default)
6. [An UPDATE fires a trigger whose log-table INSERT misses a column](#6-trigger-insert-audit-table)

## 1. The INSERT leaves out a NOT NULL column
<a id="1-insert-omits-not-null"></a>

users.name is NOT NULL, but INSERT INTO users (email) VALUES ('a@x.com') gives only email. The error names the missing column: 'name'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · The INSERT leaves out a NOT NULL column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT AUTO_INCREMENT PRIMARY KEY, email VARCHAR(100) NOT NULL, name VARCHAR(50) NOT NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1364
INSERT INTO users (email) VALUES ('a@x.com');

-- [3] Check · run as lab_a
SELECT column_name, is_nullable, column_default FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'users' ORDER BY ordinal_position;

-- [4] After the fix · run as lab_a · expect no error
INSERT INTO users (email, name) VALUES ('a@x.com', 'Kim');
SELECT id, email, name FROM users;
```

Actual error output:

```
ERROR 1364 (HY000): Field 'name' doesn't have a default value
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+---------+------+
| id | email   | name |
+----+---------+------+
|  1 | a@x.com | Kim  |
+----+---------+------+
1 row in set (0.00 sec)
```

## 2. A NOT NULL column was added later without a default
<a id="2-new-not-null-column"></a>

ALTER TABLE orders ADD COLUMN status VARCHAR(10) NOT NULL succeeded on a table with data, but the old INSERT INSERT INTO orders (amount) VALUES (200) does not know about status and now fails.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · A NOT NULL column was added later without a default
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT AUTO_INCREMENT PRIMARY KEY, amount INT NOT NULL);
INSERT INTO orders (amount) VALUES (100);
ALTER TABLE orders ADD COLUMN status VARCHAR(10) NOT NULL;

-- [2] Reproduce · run as lab_a · expect ERROR 1364
INSERT INTO orders (amount) VALUES (200);

-- [3] Check · run as lab_a
SELECT id, amount, status FROM orders;

-- [4] Fix · run as lab_a
ALTER TABLE orders ALTER COLUMN status SET DEFAULT 'NEW';

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO orders (amount) VALUES (200);
SELECT id, amount, status FROM orders ORDER BY id;
```

Actual error output:

```
ERROR 1364 (HY000): Field 'status' doesn't have a default value
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+--------+--------+
| id | amount | status |
+----+--------+--------+
|  1 |    100 |        |
|  2 |    200 | NEW    |
+----+--------+--------+
2 rows in set (0.00 sec)
```

## 3. A TEXT column is NOT NULL with no default
<a id="3-text-column-no-default"></a>

posts.body is TEXT NOT NULL. The INSERT gives only title, so body has no value and the error names 'body'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · A TEXT column is NOT NULL with no default
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE posts (id INT AUTO_INCREMENT PRIMARY KEY, title VARCHAR(100) NOT NULL, body TEXT NOT NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1364
INSERT INTO posts (title) VALUES ('hello');

-- [3] Fix · run as lab_a
ALTER TABLE posts MODIFY body TEXT NOT NULL DEFAULT ('');

-- [4] After the fix · run as lab_a · expect no error
INSERT INTO posts (title) VALUES ('hello');
SELECT id, title, body = '' AS body_empty FROM posts;
```

Actual error output:

```
ERROR 1364 (HY000): Field 'body' doesn't have a default value
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+-------+------------+
| id | title | body_empty |
+----+-------+------------+
|  1 | hello |          1 |
+----+-------+------------+
1 row in set (0.00 sec)
```

## 4. The primary key id column has no AUTO_INCREMENT
<a id="4-id-without-auto-increment"></a>

The INSERT left out id and only gave name, and MySQL said Field 'id' doesn't have a default value. The table was created with just id INT NOT NULL PRIMARY KEY, so there was no automatic numbering. This is common for tables migrated from another database or created from a dump.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · The primary key id column has no AUTO_INCREMENT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT NOT NULL PRIMARY KEY, name VARCHAR(30));
INSERT INTO members VALUES (1, 'Kim');

-- [2] Reproduce · run as lab_a · expect ERROR 1364
INSERT INTO members (name) VALUES ('Lee');

-- [3] Check the cause · run as lab_a
SELECT column_name, column_default, is_nullable, extra
FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'members' AND column_name = 'id';

-- [4] Fix · run as lab_a
ALTER TABLE members MODIFY id INT NOT NULL AUTO_INCREMENT;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO members (name) VALUES ('Lee');
SELECT * FROM members ORDER BY id;
```

Actual error output:

```
ERROR 1364 (HY000): Field 'id' doesn't have a default value
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+------+
| id | name |
+----+------+
|  1 | Kim  |
|  2 | Lee  |
+----+------+
2 rows in set (0.00 sec)
```

## 5. created_at is NOT NULL without DEFAULT CURRENT_TIMESTAMP
<a id="5-created-at-without-default"></a>

The timestamp column created_at DATETIME NOT NULL had no default. An INSERT that only passed amount, with no time from the application, failed with 1364.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · created_at is NOT NULL without DEFAULT CURRENT_TIMESTAMP
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT AUTO_INCREMENT PRIMARY KEY, amount INT, created_at DATETIME NOT NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1364
INSERT INTO orders (amount) VALUES (100);

-- [3] Fix · run as lab_a
ALTER TABLE orders MODIFY created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP;

-- [4] After the fix · run as lab_a · expect no error
INSERT INTO orders (amount) VALUES (100);
SELECT id, amount, created_at IS NOT NULL AS has_time FROM orders;
```

Actual error output:

```
ERROR 1364 (HY000): Field 'created_at' doesn't have a default value
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+--------+----------+
| id | amount | has_time |
+----+--------+----------+
|  1 |    100 |        1 |
+----+--------+----------+
1 row in set (0.00 sec)
```

## 6. An UPDATE fires a trigger whose log-table INSERT misses a column
<a id="6-trigger-insert-audit-table"></a>

Only the price in products was updated, yet MySQL said Field 'changed_by' doesn't have a default value, and products has no changed_by column. The trigger that logs price changes inserted into price_log without the NOT NULL changed_by column.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1364 · An UPDATE fires a trigger whose log-table INSERT misses a column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE TABLE lab_a.products (id INT PRIMARY KEY, price INT);
CREATE TABLE lab_a.price_log (id INT AUTO_INCREMENT PRIMARY KEY, product_id INT NOT NULL, old_price INT, new_price INT, changed_by VARCHAR(50) NOT NULL);
INSERT INTO lab_a.products VALUES (1, 1000);
CREATE TRIGGER lab_a.trg_price_log AFTER UPDATE ON lab_a.products FOR EACH ROW
  INSERT INTO lab_a.price_log (product_id, old_price, new_price) VALUES (OLD.id, OLD.price, NEW.price);

-- [2] Reproduce · run as lab_a · expect ERROR 1364
UPDATE products SET price = 1200 WHERE id = 1;

-- [3] Check the cause · run as lab_a
SELECT trigger_name, event_object_table, action_statement
FROM information_schema.triggers WHERE trigger_schema = DATABASE();

-- [4] Fix · run as root
DROP TRIGGER lab_a.trg_price_log;
CREATE TRIGGER lab_a.trg_price_log AFTER UPDATE ON lab_a.products FOR EACH ROW
  INSERT INTO lab_a.price_log (product_id, old_price, new_price, changed_by)
  VALUES (OLD.id, OLD.price, NEW.price, USER());

-- [5] After the fix · run as lab_a · expect no error
UPDATE products SET price = 1200 WHERE id = 1;
SELECT product_id, old_price, new_price, changed_by FROM price_log;
```

Actual error output:

```
ERROR 1364 (HY000): Field 'changed_by' doesn't have a default value
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+------------+-----------+-----------+-----------------+
| product_id | old_price | new_price | changed_by      |
+------------+-----------+-----------+-----------------+
|          1 |      1000 |      1200 | lab_a@127.0.0.1 |
+------------+-----------+-----------+-----------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1364](https://errorfixlab.96ssg.com/en/mysql-1364/). Outputs are copied from the verification run, not written by hand.
