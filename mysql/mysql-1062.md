# MySQL ERROR 1062 (23000): Duplicate entry for key

The value shown already exists in the PRIMARY KEY or UNIQUE index named in the message.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1062/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1062/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1062/)

## Causes

1. [Inserting a value that already exists in a UNIQUE column](#1-duplicate-unique-value)
2. [Copying rows with their old ids into an AUTO_INCREMENT table](#2-explicit-id-copy)
3. [Adding a UNIQUE index to a column that already has duplicates](#3-add-unique-index)
4. [AUTO_INCREMENT reached the maximum value of the column type](#4-auto-increment-max)

## 1. Inserting a value that already exists in a UNIQUE column
<a id="1-duplicate-unique-value"></a>

email is UNIQUE and kim@example.com is already there, so a second INSERT with the same email fails. The SELECT shows the existing row (id 1).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1062 · Inserting a value that already exists in a UNIQUE column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT AUTO_INCREMENT PRIMARY KEY, email VARCHAR(100) NOT NULL UNIQUE, name VARCHAR(50));
INSERT INTO users (email, name) VALUES ('kim@example.com', 'Kim');

-- [2] Reproduce · run as lab_a · expect ERROR 1062
INSERT INTO users (email, name) VALUES ('kim@example.com', 'Kim Minsu');

-- [3] Check the cause · run as lab_a
SELECT index_name, column_name, non_unique FROM information_schema.statistics WHERE table_schema = DATABASE() AND table_name = 'users' ORDER BY index_name;

-- [4] Check · run as lab_a
SELECT id, email, name FROM users WHERE email = 'kim@example.com';

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO users (email, name) VALUES ('kim@example.com', 'Kim Minsu') AS new
  ON DUPLICATE KEY UPDATE name = new.name;
SELECT id, email, name FROM users;
```

Actual error output:

```
ERROR 1062 (23000): Duplicate entry 'kim@example.com' for key 'users.email'
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)

+----+-----------------+-----------+
| id | email           | name      |
+----+-----------------+-----------+
|  1 | kim@example.com | Kim Minsu |
+----+-----------------+-----------+
1 row in set (0.00 sec)
```

## 2. Copying rows with their old ids into an AUTO_INCREMENT table
<a id="2-explicit-id-copy"></a>

Data from another table or system is inserted together with its id. Ids 1 and 2 are already used in orders, so the first copied row fails on orders.PRIMARY. Joining on id shows which ids collide.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1062 · Copying rows with their old ids into an AUTO_INCREMENT table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT AUTO_INCREMENT PRIMARY KEY, item VARCHAR(50));
INSERT INTO orders (item) VALUES ('pen'), ('book');
CREATE TABLE orders_import (id INT, item VARCHAR(50));
INSERT INTO orders_import VALUES (1, 'cup'), (2, 'bag');

-- [2] Reproduce · run as lab_a · expect ERROR 1062
INSERT INTO orders (id, item) SELECT id, item FROM orders_import;

-- [3] Check · run as lab_a
SELECT o.id, o.item, i.item AS import_item FROM orders o JOIN orders_import i ON i.id = o.id;

-- [4] After the fix · run as lab_a · expect no error
INSERT INTO orders (item) SELECT item FROM orders_import;
SELECT id, item FROM orders;
```

Actual error output:

```
ERROR 1062 (23000): Duplicate entry '1' for key 'orders.PRIMARY'
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+------+
| id | item |
+----+------+
|  1 | pen  |
|  2 | book |
|  3 | cup  |
|  4 | bag  |
+----+------+
4 rows in set (0.00 sec)
```

## 3. Adding a UNIQUE index to a column that already has duplicates
<a id="3-add-unique-index"></a>

ALTER TABLE … ADD UNIQUE INDEX checks the existing rows. Phone 010-1111-2222 is stored twice (ids 1 and 3), so the index cannot be created. The message shows the first duplicate value and the new index name.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1062 · Adding a UNIQUE index to a column that already has duplicates
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, phone VARCHAR(20));
INSERT INTO members VALUES (1, '010-1111-2222'), (2, '010-3333-4444'), (3, '010-1111-2222');

-- [2] Reproduce · run as lab_a · expect ERROR 1062
ALTER TABLE members ADD UNIQUE INDEX uk_members_phone (phone);

-- [3] Check · run as lab_a
SELECT phone, COUNT(*), MIN(id), MAX(id) FROM members GROUP BY phone HAVING COUNT(*) > 1;

-- [4] Fix · run as lab_a
DELETE FROM members WHERE id = 3;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE members ADD UNIQUE INDEX uk_members_phone (phone);
```

Actual error output:

```
ERROR 1062 (23000): Duplicate entry '010-1111-2222' for key 'members.uk_members_phone'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
Records: 0  Duplicates: 0  Warnings: 0
```

## 4. AUTO_INCREMENT reached the maximum value of the column type
<a id="4-auto-increment-max"></a>

The id column is TINYINT (max 127). After 127 is used, the next AUTO_INCREMENT value cannot grow, so MySQL tries 127 again and reports Duplicate entry '127' for key 'codes.PRIMARY'. A duplicate on exactly 127, 32767, 8388607 or 2147483647 is the sign of this case.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1062 · AUTO_INCREMENT reached the maximum value of the column type
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE codes (id TINYINT AUTO_INCREMENT PRIMARY KEY, label VARCHAR(20));
INSERT INTO codes (id, label) VALUES (126, 'a');
INSERT INTO codes (label) VALUES ('b');

-- [2] Reproduce · run as lab_a · expect ERROR 1062
INSERT INTO codes (label) VALUES ('c');

-- [3] Check · run as lab_a
SELECT MAX(id) FROM codes;
SELECT column_type FROM information_schema.columns WHERE table_schema = 'lab_a' AND table_name = 'codes' AND column_name = 'id';

-- [4] Fix · run as lab_a
ALTER TABLE codes MODIFY id INT NOT NULL AUTO_INCREMENT;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO codes (label) VALUES ('c');
SELECT id, label FROM codes;
```

Actual error output:

```
ERROR 1062 (23000): Duplicate entry '127' for key 'codes.PRIMARY'
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+-----+-------+
| id  | label |
+-----+-------+
| 126 | a     |
| 127 | b     |
| 128 | c     |
+-----+-------+
3 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1062](https://errorfixlab.96ssg.com/en/mysql-1062/). Outputs are copied from the verification run, not written by hand.
