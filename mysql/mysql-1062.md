# MySQL ERROR 1062 (23000): Duplicate entry for key

The value in the message already exists in the PRIMARY KEY or UNIQUE index named after for key — sometimes only because the collation, column type or index prefix makes two different values look equal.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-31

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1062/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1062/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1062/)

## Causes

1. [Inserting a value that already exists in a UNIQUE column](#1-duplicate-unique-value)
2. [A UNIQUE key over several columns (one row per user per day)](#2-composite-unique-key)
3. [Copying rows with their old ids into an AUTO_INCREMENT table](#3-explicit-id-copy)
4. [Adding a UNIQUE index to a column that already has duplicates](#4-add-unique-index)
5. [The same value twice inside one multi-row INSERT](#5-duplicate-inside-one-insert)
6. [Case-insensitive collation: aB3x and AB3X are the same key](#6-case-insensitive-collation)
7. [Empty string '' instead of NULL in a UNIQUE column](#7-empty-string-instead-of-null)
8. [Two sessions take MAX(id) + 1 at the same time](#8-two-sessions-take-max-plus-one)
9. [UPDATE sort_no = sort_no + 1 on a UNIQUE column](#9-update-shifts-unique-numbers)
10. [ON DUPLICATE KEY UPDATE changes a value that another row already has](#10-upsert-update-hits-another-key)
11. [CHAR column: 'A100 ' with a trailing space equals 'A100'](#11-char-ignores-trailing-spaces)
12. [A trigger inserts into another table that has the key](#12-trigger-inserts-a-summary-row)
13. [AUTO_INCREMENT reached the maximum value of the column type](#13-auto-increment-max)
14. [ALTER to a case-insensitive collation when ab1 and AB1 both exist](#14-alter-to-case-insensitive-collation)
15. [Changing a VARCHAR key to INT: '7' and '007' become 7](#15-varchar-to-int-merges-values)
16. [UNIQUE index on a prefix (url(20)) of the column](#16-prefix-unique-index)
17. [DATETIME without fractions: two events in the same second](#17-datetime-drops-fractional-seconds)
18. [Accent-insensitive collation: cafe and café are equal](#18-accent-insensitive-collation)
19. [Default collation treats katakana カキ and hiragana かき as equal](#19-hiragana-and-katakana)

## 1. Inserting a value that already exists in a UNIQUE column
<a id="1-duplicate-unique-value"></a>

email is UNIQUE and kim@example.com is already there, so a second INSERT with the same email fails. The SELECT shows the existing row (id 1).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1062 · Inserting a value that already exists in a UNIQUE column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT AUTO_INCREMENT PRIMARY KEY, email VARCHAR(100) NOT NULL UNIQUE, name VARCHAR(50));
INSERT INTO users (email, name) VALUES ('kim@example.com', 'Kim');

-- [2] Reproduce · run as lab_a · expect ERROR 1062
INSERT INTO users (email, name) VALUES ('kim@example.com', 'Kim Minsu');

-- [3] Check the cause · run as lab_a
SELECT index_name, column_name, non_unique FROM information_schema.statistics WHERE table_schema = DATABASE() AND table_name = 'users' ORDER BY index_name;
SELECT id, email, name FROM users WHERE email = 'kim@example.com';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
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
Query OK, 2 rows affected (0.01 sec)

+----+-----------------+-----------+
| id | email           | name      |
+----+-----------------+-----------+
|  1 | kim@example.com | Kim Minsu |
+----+-----------------+-----------+
1 row in set (0.00 sec)
```

## 2. A UNIQUE key over several columns (one row per user per day)
<a id="2-composite-unique-key"></a>

uk_user_day covers user_id and work_day, so user 7 can have only one row for 2026-12-31. The message joins the key parts with a hyphen: '7-2026-12-31'. A second check-in on the same day hits it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1062 · A UNIQUE key over several columns (one row per user per day)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE attendance (id INT AUTO_INCREMENT PRIMARY KEY, user_id INT NOT NULL, work_day DATE NOT NULL, check_in TIME,
  UNIQUE KEY uk_user_day (user_id, work_day));
INSERT INTO attendance (user_id, work_day, check_in) VALUES (7, '2026-12-31', '09:02:00');

-- [2] Reproduce · run as lab_a · expect ERROR 1062
INSERT INTO attendance (user_id, work_day, check_in) VALUES (7, '2026-12-31', '13:10:00');

-- [3] Check the cause · run as lab_a
SELECT INDEX_NAME, SEQ_IN_INDEX, COLUMN_NAME, SUB_PART, NON_UNIQUE FROM information_schema.STATISTICS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'attendance' ORDER BY INDEX_NAME, SEQ_IN_INDEX;
SELECT * FROM attendance WHERE user_id = 7 AND work_day = '2026-12-31';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO attendance (user_id, work_day, check_in) VALUES (7, '2026-12-31', '13:10:00') AS new
  ON DUPLICATE KEY UPDATE check_in = LEAST(attendance.check_in, new.check_in);
SELECT * FROM attendance;
```

Actual error output:

```
ERROR 1062 (23000): Duplicate entry '7-2026-12-31' for key 'attendance.uk_user_day'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+----+---------+------------+----------+
| id | user_id | work_day   | check_in |
+----+---------+------------+----------+
|  1 |       7 | 2026-12-31 | 09:02:00 |
+----+---------+------------+----------+
1 row in set (0.00 sec)
```

## 3. Copying rows with their old ids into an AUTO_INCREMENT table
<a id="3-explicit-id-copy"></a>

Data from another table or system is inserted together with its id. Ids 1 and 2 are already used in orders, so the first copied row fails on orders.PRIMARY. Joining on id shows which ids collide.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1062 · Copying rows with their old ids into an AUTO_INCREMENT table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT AUTO_INCREMENT PRIMARY KEY, item VARCHAR(50));
INSERT INTO orders (item) VALUES ('pen'), ('book');
CREATE TABLE orders_import (id INT, item VARCHAR(50));
INSERT INTO orders_import VALUES (1, 'cup'), (2, 'bag');

-- [2] Reproduce · run as lab_a · expect ERROR 1062
INSERT INTO orders (id, item) SELECT id, item FROM orders_import;

-- [3] Check the cause · run as lab_a
SELECT o.id, o.item, i.item AS import_item FROM orders o JOIN orders_import i ON i.id = o.id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO orders (item) SELECT item FROM orders_import;
SELECT id, item FROM orders;
```

Actual error output:

```
ERROR 1062 (23000): Duplicate entry '1' for key 'orders.PRIMARY'
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)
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

## 4. Adding a UNIQUE index to a column that already has duplicates
<a id="4-add-unique-index"></a>

ALTER TABLE … ADD UNIQUE INDEX checks the existing rows. Phone 010-1111-2222 is stored twice (ids 1 and 3), so the index cannot be created. The message shows the first duplicate value and the new index name.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1062 · Adding a UNIQUE index to a column that already has duplicates
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, phone VARCHAR(20));
INSERT INTO members VALUES (1, '010-1111-2222'), (2, '010-3333-4444'), (3, '010-1111-2222');

-- [2] Reproduce · run as lab_a · expect ERROR 1062
ALTER TABLE members ADD UNIQUE INDEX uk_members_phone (phone);

-- [3] Check the cause · run as lab_a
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

## 5. The same value twice inside one multi-row INSERT
<a id="5-duplicate-inside-one-insert"></a>

The table was empty, but the VALUES list itself contains P-01 twice. The third row fails on items.sku, and the whole statement is undone: COUNT(*) is 0, so P-02 was not kept either.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1062 · The same value twice inside one multi-row INSERT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE items (id INT AUTO_INCREMENT PRIMARY KEY, sku VARCHAR(10) NOT NULL UNIQUE);

-- [2] Reproduce · run as lab_a · expect ERROR 1062
INSERT INTO items (sku) VALUES ('P-01'), ('P-02'), ('P-01');

-- [3] Check the cause · run as lab_a
SELECT COUNT(*) FROM items;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT IGNORE INTO items (sku) VALUES ('P-01'), ('P-02'), ('P-01');
SHOW WARNINGS;
SELECT id, sku FROM items ORDER BY id;
```

Actual error output:

```
ERROR 1062 (23000): Duplicate entry 'P-01' for key 'items.sku'
```

After the fix:

```
Query OK, 2 rows affected, 1 warning (0.01 sec)
Records: 3  Duplicates: 1  Warnings: 1

+---------+------+--------------------------------------------+
| Level   | Code | Message                                    |
+---------+------+--------------------------------------------+
| Warning | 1062 | Duplicate entry 'P-01' for key 'items.sku' |
+---------+------+--------------------------------------------+
1 row in set (0.00 sec)

+----+------+
| id | sku  |
+----+------+
| 13 | P-01 |
| 14 | P-02 |
+----+------+
2 rows in set (0.00 sec)
```

## 6. Case-insensitive collation: aB3x and AB3X are the same key
<a id="6-case-insensitive-collation"></a>

Short link codes are meant to be case-sensitive, but the column uses the default utf8mb4_0900_ai_ci. AB3X equals the stored aB3x, so the primary key rejects it. The message shows the new value, not the stored one.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1062 · Case-insensitive collation: aB3x and AB3X are the same key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE short_links (code VARCHAR(10) PRIMARY KEY, url VARCHAR(200) NOT NULL);
INSERT INTO short_links VALUES ('aB3x', 'https://example.com/spring-sale');

-- [2] Reproduce · run as lab_a · expect ERROR 1062
INSERT INTO short_links VALUES ('AB3X', 'https://example.com/winter-sale');

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE, COLLATION_NAME FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'short_links' AND COLUMN_NAME = 'code';
SELECT code FROM short_links WHERE code = 'AB3X';

-- [4] Fix · run as lab_a
ALTER TABLE short_links MODIFY code VARCHAR(10) COLLATE utf8mb4_bin;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO short_links VALUES ('AB3X', 'https://example.com/winter-sale');
SELECT code, url FROM short_links ORDER BY url;
```

Actual error output:

```
ERROR 1062 (23000): Duplicate entry 'AB3X' for key 'short_links.PRIMARY'
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+------+---------------------------------+
| code | url                             |
+------+---------------------------------+
| aB3x | https://example.com/spring-sale |
| AB3X | https://example.com/winter-sale |
+------+---------------------------------+
2 rows in set (0.00 sec)
```

## 7. Empty string '' instead of NULL in a UNIQUE column
<a id="7-empty-string-instead-of-null"></a>

A UNIQUE column allows many NULLs, but '' is a real value. The form sends an empty phone as '', so the second contact without a phone fails with Duplicate entry '' for key 'contacts.phone'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1062 · Empty string '' instead of NULL in a UNIQUE column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE contacts (id INT PRIMARY KEY, name VARCHAR(20), phone VARCHAR(20) UNIQUE);
INSERT INTO contacts VALUES (1, 'Kim', '');

-- [2] Reproduce · run as lab_a · expect ERROR 1062
INSERT INTO contacts VALUES (2, 'Lee', '');

-- [3] Check the cause · run as lab_a
SELECT id, name, phone IS NULL AS is_null, LENGTH(phone) AS len FROM contacts;

-- [4] Fix · run as lab_a
UPDATE contacts SET phone = NULL WHERE phone = '';

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO contacts VALUES (2, 'Lee', NULLIF('', ''));
INSERT INTO contacts VALUES (3, 'Park', NULL);
SELECT * FROM contacts ORDER BY id;
```

Actual error output:

```
ERROR 1062 (23000): Duplicate entry '' for key 'contacts.phone'
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.01 sec)

+----+------+-------+
| id | name | phone |
+----+------+-------+
|  1 | Kim  | NULL  |
|  2 | Lee  | NULL  |
|  3 | Park | NULL  |
+----+------+-------+
3 rows in set (0.00 sec)
```

## 8. Two sessions take MAX(id) + 1 at the same time
<a id="8-two-sessions-take-max-plus-one"></a>

Both sessions read MAX(invoice_no) + 1 and get 1001. A inserts 1001 first. B's INSERT of 1001 waits for A, and when A commits, B gets 1062. Under load this happens only now and then, which makes it hard to trace.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1062 · Two sessions take MAX(id) + 1 at the same time
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE invoices (invoice_no INT PRIMARY KEY, customer VARCHAR(20));
INSERT INTO invoices VALUES (1000, 'Kim');

-- [2] Reproduce · expect ERROR 1062 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as lab_a
START TRANSACTION;
SELECT MAX(invoice_no) + 1 INTO @next_no FROM invoices;
SELECT @next_no;
-- Session B · run as lab_a
START TRANSACTION;
SELECT MAX(invoice_no) + 1 INTO @next_no FROM invoices;
SELECT @next_no;
-- Session A · run as lab_a
INSERT INTO invoices VALUES (@next_no, 'Lee');
-- Session B · run as lab_a · waits (lock / still running)
INSERT INTO invoices VALUES (@next_no, 'Park');
-- Session A · run as lab_a
COMMIT;

-- [3] Fix · run as lab_a
ALTER TABLE invoices MODIFY invoice_no INT NOT NULL AUTO_INCREMENT;

-- [4] After the fix · expect no error · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
START TRANSACTION;
INSERT INTO invoices (customer) VALUES ('Lee');
SELECT LAST_INSERT_ID();
-- Session B · run as lab_a
START TRANSACTION;
INSERT INTO invoices (customer) VALUES ('Park');
SELECT LAST_INSERT_ID();
-- Session A · run as lab_a
COMMIT;
-- Session B · run as lab_a
COMMIT;
-- Session C · Check · run as lab_a
SELECT invoice_no, customer FROM invoices WHERE customer = 'Park';
```

Actual error output:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

+----------+
| @next_no |
+----------+
|     1001 |
+----------+
1 row in set (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

+----------+
| @next_no |
+----------+
|     1001 |
+----------+
1 row in set (0.00 sec)
[A] Query OK, 1 row affected (0.00 sec)
[A] Query OK, 0 rows affected (0.01 sec)
[B] ERROR 1062 (23000): Duplicate entry '1001' for key 'invoices.PRIMARY'
```

After the fix:

```
[A] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

+------------------+
| LAST_INSERT_ID() |
+------------------+
|             1005 |
+------------------+
1 row in set (0.00 sec)
[B] Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

+------------------+
| LAST_INSERT_ID() |
+------------------+
|             1006 |
+------------------+
1 row in set (0.00 sec)
[A] Query OK, 0 rows affected (0.00 sec)
[B] Query OK, 0 rows affected (0.01 sec)
[C] +------------+----------+
| invoice_no | customer |
+------------+----------+
|       1006 | Park     |
+------------+----------+
1 row in set (0.00 sec)
```

## 9. UPDATE sort_no = sort_no + 1 on a UNIQUE column
<a id="9-update-shifts-unique-numbers"></a>

Shifting every number up by one is fine as a final result, but MySQL checks the unique index row by row. Row 1 becomes 2 while row 2 still has 2, so the UPDATE stops on Duplicate entry '2' for key 'menu.uk_sort_no'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1062 · UPDATE sort_no = sort_no + 1 on a UNIQUE column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE menu (id INT PRIMARY KEY, label VARCHAR(20), sort_no INT NOT NULL, UNIQUE KEY uk_sort_no (sort_no));
INSERT INTO menu VALUES (1, 'Home', 1), (2, 'Products', 2), (3, 'Contact', 3);

-- [2] Reproduce · run as lab_a · expect ERROR 1062
UPDATE menu SET sort_no = sort_no + 1;

-- [3] Check the cause · run as lab_a
SELECT * FROM menu ORDER BY sort_no;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
UPDATE menu SET sort_no = sort_no + 1 ORDER BY sort_no DESC;
INSERT INTO menu VALUES (4, 'News', 1);
SELECT * FROM menu ORDER BY sort_no;
```

Actual error output:

```
ERROR 1062 (23000): Duplicate entry '2' for key 'menu.uk_sort_no'
```

After the fix:

```
Query OK, 3 rows affected (0.01 sec)
Rows matched: 3  Changed: 3  Warnings: 0

Query OK, 1 row affected (0.00 sec)

+----+----------+---------+
| id | label    | sort_no |
+----+----------+---------+
|  4 | News     |       1 |
|  1 | Home     |       2 |
|  2 | Products |       3 |
|  3 | Contact  |       4 |
+----+----------+---------+
4 rows in set (0.00 sec)
```

## 10. ON DUPLICATE KEY UPDATE changes a value that another row already has
<a id="10-upsert-update-hits-another-key"></a>

The INSERT clashes on PRIMARY (id 1), so MySQL runs the UPDATE part. That UPDATE sets id 1's email to lee@example.com, which id 2 already has, so the UPDATE itself fails on accounts.email. Upsert does not protect the other UNIQUE indexes.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1062 · ON DUPLICATE KEY UPDATE changes a value that another row already has
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE accounts (id INT PRIMARY KEY, email VARCHAR(50) NOT NULL UNIQUE);
INSERT INTO accounts VALUES (1, 'kim@example.com'), (2, 'lee@example.com');

-- [2] Reproduce · run as lab_a · expect ERROR 1062
INSERT INTO accounts VALUES (1, 'lee@example.com') AS new
  ON DUPLICATE KEY UPDATE email = new.email;

-- [3] Check the cause · run as lab_a
SELECT * FROM accounts WHERE id = 1 OR email = 'lee@example.com';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO accounts VALUES (1, 'kim.new@example.com') AS new
  ON DUPLICATE KEY UPDATE email = new.email;
SELECT * FROM accounts ORDER BY id;
```

Actual error output:

```
ERROR 1062 (23000): Duplicate entry 'lee@example.com' for key 'accounts.email'
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)

+----+---------------------+
| id | email               |
+----+---------------------+
|  1 | kim.new@example.com |
|  2 | lee@example.com     |
+----+---------------------+
2 rows in set (0.00 sec)
```

## 11. CHAR column: 'A100 ' with a trailing space equals 'A100'
<a id="11-char-ignores-trailing-spaces"></a>

CHAR drops trailing spaces when storing and comparing, so 'A100 ' is the same key as 'A100'. The message shows 'A100' without the space, which is confusing if you are looking at the input.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1062 · CHAR column: 'A100 ' with a trailing space equals 'A100'
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE parts (part_no CHAR(10) PRIMARY KEY, name VARCHAR(30));
INSERT INTO parts VALUES ('A100', 'bolt');

-- [2] Reproduce · run as lab_a · expect ERROR 1062
INSERT INTO parts VALUES ('A100 ', 'bolt (new)');

-- [3] Check the cause · run as lab_a
SELECT CONCAT('[', part_no, ']') AS stored_value, LENGTH(part_no) AS len FROM parts;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO parts VALUES ('A100', 'bolt (new)') AS new
  ON DUPLICATE KEY UPDATE name = new.name;
SELECT part_no, name FROM parts;
```

Actual error output:

```
ERROR 1062 (23000): Duplicate entry 'A100' for key 'parts.PRIMARY'
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)

+---------+------------+
| part_no | name       |
+---------+------------+
| A100    | bolt (new) |
+---------+------------+
1 row in set (0.00 sec)
```

## 12. A trigger inserts into another table that has the key
<a id="12-trigger-inserts-a-summary-row"></a>

The INSERT goes into sales, but the error names daily_sales.PRIMARY. The AFTER INSERT trigger writes one summary row per day, and the second sale on 2026-12-31 cannot insert that day again. The sale is rolled back too: COUNT(*) on sales stays 1.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1062 · A trigger inserts into another table that has the key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SET GLOBAL log_bin_trust_function_creators = ON;

-- [2] Setup · run as lab_a
CREATE TABLE sales (id INT AUTO_INCREMENT PRIMARY KEY, sold_on DATE NOT NULL, amount INT NOT NULL);
CREATE TABLE daily_sales (sold_on DATE PRIMARY KEY, total INT NOT NULL);
CREATE TRIGGER sales_ai AFTER INSERT ON sales FOR EACH ROW
  INSERT INTO daily_sales VALUES (NEW.sold_on, NEW.amount);
INSERT INTO sales (sold_on, amount) VALUES ('2026-12-31', 1000);

-- [3] Reproduce · run as lab_a · expect ERROR 1062
INSERT INTO sales (sold_on, amount) VALUES ('2026-12-31', 2500);
SELECT COUNT(*) FROM sales;

-- [4] Check the cause · run as lab_a
SELECT TRIGGER_NAME, EVENT_OBJECT_TABLE, ACTION_STATEMENT FROM information_schema.TRIGGERS WHERE TRIGGER_SCHEMA = 'lab_a';
SELECT * FROM daily_sales;

-- [5] Fix · run as lab_a
DROP TRIGGER sales_ai;
CREATE TRIGGER sales_ai AFTER INSERT ON sales FOR EACH ROW
  INSERT INTO daily_sales VALUES (NEW.sold_on, NEW.amount)
  ON DUPLICATE KEY UPDATE total = total + NEW.amount;

-- [6] After the fix · run as lab_a · expect no error
INSERT INTO sales (sold_on, amount) VALUES ('2026-12-31', 2500);
SELECT COUNT(*) FROM sales;
SELECT * FROM daily_sales;
```

Actual error output:

```
ERROR 1062 (23000): Duplicate entry '2026-12-31' for key 'daily_sales.PRIMARY'
+----------+
| COUNT(*) |
+----------+
|        1 |
+----------+
1 row in set (0.00 sec)
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----------+
| COUNT(*) |
+----------+
|        2 |
+----------+
1 row in set (0.00 sec)

+------------+-------+
| sold_on    | total |
+------------+-------+
| 2026-12-31 |  3500 |
+------------+-------+
1 row in set (0.00 sec)
```

## 13. AUTO_INCREMENT reached the maximum value of the column type
<a id="13-auto-increment-max"></a>

The id column is TINYINT (max 127). After 127 is used, the next AUTO_INCREMENT value cannot grow, so MySQL tries 127 again and reports Duplicate entry '127' for key 'codes.PRIMARY'. A duplicate on exactly 127, 32767, 8388607 or 2147483647 is the sign of this case.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1062 · AUTO_INCREMENT reached the maximum value of the column type
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE codes (id TINYINT AUTO_INCREMENT PRIMARY KEY, label VARCHAR(20));
INSERT INTO codes (id, label) VALUES (126, 'a');
INSERT INTO codes (label) VALUES ('b');

-- [2] Reproduce · run as lab_a · expect ERROR 1062
INSERT INTO codes (label) VALUES ('c');

-- [3] Check the cause · run as lab_a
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

## 14. ALTER to a case-insensitive collation when ab1 and AB1 both exist
<a id="14-alter-to-case-insensitive-collation"></a>

Under utf8mb4_bin, ab1 and AB1 were two coupons. Changing the column to utf8mb4_0900_ai_ci rebuilds the primary key with the new comparison, and the two codes become one value. The same happens when converting a table from a _bin or _cs collation.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1062 · ALTER to a case-insensitive collation when ab1 and AB1 both exist
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE coupons (code VARCHAR(10) COLLATE utf8mb4_bin PRIMARY KEY, rate INT);
INSERT INTO coupons VALUES ('ab1', 10), ('AB1', 20), ('cd2', 5);

-- [2] Reproduce · run as lab_a · expect ERROR 1062
ALTER TABLE coupons MODIFY code VARCHAR(10) COLLATE utf8mb4_0900_ai_ci;

-- [3] Check the cause · run as lab_a
SELECT LOWER(code) AS code_ci, COUNT(*), GROUP_CONCAT(code) FROM coupons GROUP BY LOWER(code) HAVING COUNT(*) > 1;

-- [4] Fix · run as lab_a
UPDATE coupons SET code = 'AB1-B' WHERE code = 'AB1';

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE coupons MODIFY code VARCHAR(10) COLLATE utf8mb4_0900_ai_ci;
SELECT code, rate FROM coupons ORDER BY code;
```

Actual error output:

```
ERROR 1062 (23000): Duplicate entry 'ab1' for key 'coupons.PRIMARY'
```

After the fix:

```
Query OK, 3 rows affected (0.04 sec)
Records: 3  Duplicates: 0  Warnings: 0

+-------+------+
| code  | rate |
+-------+------+
| ab1   |   10 |
| AB1-B |   20 |
| cd2   |    5 |
+-------+------+
3 rows in set (0.00 sec)
```

## 15. Changing a VARCHAR key to INT: '7' and '007' become 7
<a id="15-varchar-to-int-merges-values"></a>

As text, '7' and '007' are different keys. ALTER TABLE … MODIFY code INT converts both to the number 7, and the primary key cannot hold it twice.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1062 · Changing a VARCHAR key to INT: '7' and '007' become 7
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE branches (code VARCHAR(10) PRIMARY KEY, name VARCHAR(30));
INSERT INTO branches VALUES ('7', 'Seoul'), ('007', 'Busan'), ('12', 'Daegu');

-- [2] Reproduce · run as lab_a · expect ERROR 1062
ALTER TABLE branches MODIFY code INT;

-- [3] Check the cause · run as lab_a
SELECT CAST(code AS UNSIGNED) AS as_number, COUNT(*), GROUP_CONCAT(code) FROM branches GROUP BY CAST(code AS UNSIGNED) HAVING COUNT(*) > 1;

-- [4] Fix · run as lab_a
UPDATE branches SET code = '8' WHERE code = '007';

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE branches MODIFY code INT;
SELECT code, name FROM branches ORDER BY code;
```

Actual error output:

```
ERROR 1062 (23000): Duplicate entry '7' for key 'branches.PRIMARY'
```

After the fix:

```
Query OK, 3 rows affected (0.04 sec)
Records: 3  Duplicates: 0  Warnings: 0

+------+-------+
| code | name  |
+------+-------+
|    7 | Seoul |
|    8 | Busan |
|   12 | Daegu |
+------+-------+
3 rows in set (0.00 sec)
```

## 16. UNIQUE index on a prefix (url(20)) of the column
<a id="16-prefix-unique-index"></a>

uk_url only indexes the first 20 characters, so https://shop.example.com/a and /b look the same. The message shows only the indexed part, 'https://shop.example'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1062 · UNIQUE index on a prefix (url(20)) of the column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE pages (id INT AUTO_INCREMENT PRIMARY KEY, url VARCHAR(200) NOT NULL, UNIQUE KEY uk_url (url(20)));
INSERT INTO pages (url) VALUES ('https://shop.example.com/a');

-- [2] Reproduce · run as lab_a · expect ERROR 1062
INSERT INTO pages (url) VALUES ('https://shop.example.com/b');

-- [3] Check the cause · run as lab_a
SELECT INDEX_NAME, SEQ_IN_INDEX, COLUMN_NAME, SUB_PART, NON_UNIQUE FROM information_schema.STATISTICS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'pages' ORDER BY INDEX_NAME, SEQ_IN_INDEX;
SELECT LEFT('https://shop.example.com/a', 20) AS first_20, LEFT('https://shop.example.com/b', 20) AS new_first_20;

-- [4] Fix · run as lab_a
ALTER TABLE pages DROP INDEX uk_url, ADD UNIQUE KEY uk_url (url);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO pages (url) VALUES ('https://shop.example.com/b');
SELECT id, url FROM pages ORDER BY id;
```

Actual error output:

```
ERROR 1062 (23000): Duplicate entry 'https://shop.example' for key 'pages.uk_url'
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+----+----------------------------+
| id | url                        |
+----+----------------------------+
|  1 | https://shop.example.com/a |
|  6 | https://shop.example.com/b |
+----+----------------------------+
2 rows in set (0.00 sec)
```

## 17. DATETIME without fractions: two events in the same second
<a id="17-datetime-drops-fractional-seconds"></a>

DATETIME has no fractional seconds, so 10:00:00.3 is stored as 10:00:00 and 10:00:00.4 rounds to the same value. The message shows the rounded '2026-12-31 10:00:00'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1062 · DATETIME without fractions: two events in the same second
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE sensor_log (logged_at DATETIME PRIMARY KEY, temp DECIMAL(4,1));
INSERT INTO sensor_log VALUES ('2026-12-31 10:00:00.3', 21.5);

-- [2] Reproduce · run as lab_a · expect ERROR 1062
INSERT INTO sensor_log VALUES ('2026-12-31 10:00:00.4', 21.6);

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE, COLLATION_NAME FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'sensor_log' AND COLUMN_NAME = 'logged_at';
SELECT logged_at, temp FROM sensor_log;

-- [4] Fix · run as lab_a
ALTER TABLE sensor_log MODIFY logged_at DATETIME(3);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO sensor_log VALUES ('2026-12-31 10:00:00.4', 21.6);
SELECT logged_at, temp FROM sensor_log ORDER BY logged_at;
```

Actual error output:

```
ERROR 1062 (23000): Duplicate entry '2026-12-31 10:00:00' for key 'sensor_log.PRIMARY'
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+-------------------------+------+
| logged_at               | temp |
+-------------------------+------+
| 2026-12-31 10:00:00.000 | 21.5 |
| 2026-12-31 10:00:00.400 | 21.6 |
+-------------------------+------+
2 rows in set (0.00 sec)
```

## 18. Accent-insensitive collation: cafe and café are equal
<a id="18-accent-insensitive-collation"></a>

ai in utf8mb4_0900_ai_ci means accent-insensitive, so café matches the existing cafe.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1062 · Accent-insensitive collation: cafe and café are equal
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE tags (name VARCHAR(30) PRIMARY KEY);
INSERT INTO tags VALUES ('cafe');

-- [2] Reproduce · run as lab_a · expect ERROR 1062
INSERT INTO tags VALUES ('café');

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE, COLLATION_NAME FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'tags' AND COLUMN_NAME = 'name';
SELECT 'cafe' = 'café' AS same_in_0900_ai_ci, 'cafe' = 'café' COLLATE utf8mb4_0900_as_ci AS same_in_0900_as_ci;

-- [4] Fix · run as lab_a
ALTER TABLE tags MODIFY name VARCHAR(30) COLLATE utf8mb4_0900_as_ci;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO tags VALUES ('café');
SELECT name FROM tags ORDER BY name;
```

Actual error output:

```
ERROR 1062 (23000): Duplicate entry 'café' for key 'tags.PRIMARY'
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+-------+
| name  |
+-------+
| cafe  |
| café  |
+-------+
2 rows in set (0.00 sec)
```

## 19. Default collation treats katakana カキ and hiragana かき as equal
<a id="19-hiragana-and-katakana"></a>

Under utf8mb4_0900_ai_ci, katakana カキ and hiragana かき compare as equal, so a Japanese product name written in the other script is a duplicate.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1062 · Default collation treats katakana カキ and hiragana かき as equal
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE product_names (name VARCHAR(30) PRIMARY KEY);
INSERT INTO product_names VALUES ('カキ');

-- [2] Reproduce · run as lab_a · expect ERROR 1062
INSERT INTO product_names VALUES ('かき');

-- [3] Check the cause · run as lab_a
SELECT COLUMN_NAME, COLUMN_TYPE, COLLATION_NAME FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'product_names' AND COLUMN_NAME = 'name';
SELECT 'カキ' = 'かき' AS same_in_0900_ai_ci, 'カキ' = 'かき' COLLATE utf8mb4_ja_0900_as_cs_ks AS same_in_ja_as_cs_ks;

-- [4] Fix · run as lab_a
ALTER TABLE product_names MODIFY name VARCHAR(30) COLLATE utf8mb4_ja_0900_as_cs_ks;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO product_names VALUES ('かき');
SELECT name FROM product_names ORDER BY name;
```

Actual error output:

```
ERROR 1062 (23000): Duplicate entry 'かき' for key 'product_names.PRIMARY'
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+--------+
| name   |
+--------+
| かき   |
| カキ   |
+--------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1062](https://errorfixlab.96ssg.com/en/mysql-1062/). Outputs are copied from the verification run, not written by hand.
