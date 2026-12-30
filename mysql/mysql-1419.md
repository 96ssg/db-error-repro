# MySQL ERROR 1419 (HY000): You do not have the SUPER privilege and binary logging is enabled

Binary logging is on, and an account without SUPER tried to create a stored function or trigger.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1419/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1419/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1419/)

## Causes

1. [A normal account creates a stored function](#1-function-without-super)
2. [A normal account creates a trigger](#2-trigger-without-super)
3. [DROP TRIGGER succeeded, then CREATE TRIGGER failed](#3-drop-worked-but-create-failed)
4. [Loading a dump that contains a trigger](#4-dump-with-a-trigger-loaded-by-an-app-account)
5. [An admin account that has many privileges, but not SUPER](#5-managed-server-admin-is-not-super)
6. [Binary logging was turned off only for the session](#6-binlog-turned-off-only-for-the-session)
7. [SUPER was granted through a role that is not active](#7-super-is-in-a-role-that-is-not-active)
8. [SUPER was granted while the session was already open](#8-super-granted-while-already-connected)
9. [CREATE TRIGGER IF NOT EXISTS, and the trigger is already there](#9-if-not-exists-does-not-skip-the-check)
10. [The trigger only keeps updated_at current](#10-trigger-only-keeps-updated-at)
11. [The function only computes a value from the same row](#11-function-only-computes-a-column)

## 1. A normal account creates a stored function
<a id="1-function-without-super"></a>

lab_a runs CREATE FUNCTION add_tax(p INT) RETURNS INT DETERMINISTIC RETURN ROUND(p * 1.1); and gets ERROR 1419. DETERMINISTIC is already there, so this is not ERROR 1418.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1419 · A normal account creates a stored function
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1419
CREATE FUNCTION add_tax(p INT) RETURNS INT DETERMINISTIC
RETURN ROUND(p * 1.1);

-- [2] Check the cause · run as lab_a
SHOW GRANTS;
SELECT @@log_bin, @@log_bin_trust_function_creators;

-- [3] Fix · run as root
CREATE FUNCTION lab_a.add_tax(p INT) RETURNS INT DETERMINISTIC
RETURN ROUND(p * 1.1);

-- [4] After the fix · run as lab_a · expect no error
SELECT add_tax(1000) AS price;
```

Actual error output:

```
ERROR 1419 (HY000): You do not have the SUPER privilege and binary logging is enabled (you *might* want to use the less safe log_bin_trust_function_creators variable)
```

After the fix:

```
+-------+
| price |
+-------+
|  1100 |
+-------+
1 row in set (0.01 sec)
```

## 2. A normal account creates a trigger
<a id="2-trigger-without-super"></a>

lab_a has ALL on its own database, including the orders table, but CREATE TRIGGER orders_bi BEFORE INSERT ON orders failed with the same ERROR 1419.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1419 · A normal account creates a trigger
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT, created_at DATETIME);

-- [2] Reproduce · run as lab_a · expect ERROR 1419
CREATE TRIGGER orders_bi BEFORE INSERT ON orders
FOR EACH ROW SET NEW.created_at = NOW();

-- [3] Check the cause · run as root
SELECT grantee, privilege_type FROM information_schema.user_privileges
WHERE privilege_type = 'SUPER' AND grantee LIKE '%lab_a%';

-- [4] Fix · run as root
CREATE TRIGGER lab_a.orders_bi BEFORE INSERT ON lab_a.orders
FOR EACH ROW SET NEW.created_at = NOW();

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO orders (id, amount) VALUES (1, 500);
SELECT id, amount, created_at IS NOT NULL AS has_time FROM orders;
```

Actual error output:

```
ERROR 1419 (HY000): You do not have the SUPER privilege and binary logging is enabled (you *might* want to use the less safe log_bin_trust_function_creators variable)
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+--------+----------+
| id | amount | has_time |
+----+--------+----------+
|  1 |    500 |        1 |
+----+--------+----------+
1 row in set (0.00 sec)
```

## 3. DROP TRIGGER succeeded, then CREATE TRIGGER failed
<a id="3-drop-worked-but-create-failed"></a>

lab_a wanted to raise the fee from 5% to 10%, so the script dropped orders_fee and created it again. The DROP went through. The CREATE got ERROR 1419. The next INSERT stored fee = NULL, with no error at all.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1419 · DROP TRIGGER succeeded, then CREATE TRIGGER failed
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
USE lab_a;
CREATE TABLE orders (id INT PRIMARY KEY, amount INT, fee INT);
CREATE TRIGGER orders_fee BEFORE INSERT ON orders
FOR EACH ROW SET NEW.fee = NEW.amount * 0.05;

-- [2] Reproduce · run as lab_a · expect ERROR 1419
DROP TRIGGER IF EXISTS orders_fee;
CREATE TRIGGER orders_fee BEFORE INSERT ON orders
FOR EACH ROW SET NEW.fee = NEW.amount * 0.10;
INSERT INTO orders (id, amount) VALUES (1, 1000)
ON DUPLICATE KEY UPDATE amount = 1000;
SELECT * FROM orders;

-- [3] Check the cause · run as lab_a
SELECT COUNT(*) AS triggers_left FROM information_schema.triggers
WHERE trigger_schema = 'lab_a';

-- [4] Fix · run as root
USE lab_a;
CREATE TRIGGER orders_fee BEFORE INSERT ON orders
FOR EACH ROW SET NEW.fee = NEW.amount * 0.10;
UPDATE orders SET fee = amount * 0.10 WHERE fee IS NULL;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO orders (id, amount) VALUES (2, 3000);
SELECT * FROM orders;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1419 (HY000): You do not have the SUPER privilege and binary logging is enabled (you *might* want to use the less safe log_bin_trust_function_creators variable)
Query OK, 1 row affected (0.01 sec)

+----+--------+------+
| id | amount | fee  |
+----+--------+------+
|  1 |   1000 | NULL |
+----+--------+------+
1 row in set (0.00 sec)
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+--------+------+
| id | amount | fee  |
+----+--------+------+
|  1 |   1000 |  100 |
|  2 |   3000 |  300 |
+----+--------+------+
2 rows in set (0.00 sec)
```

## 4. Loading a dump that contains a trigger
<a id="4-dump-with-a-trigger-loaded-by-an-app-account"></a>

app_user loaded a script with a table, its data and a trigger. The table and the row went in, and only the trigger line (CREATE DEFINER=... TRIGGER) failed with ERROR 1419.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1419 · Loading a dump that contains a trigger
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER app_user IDENTIFIED BY 'App#1234';
GRANT ALL ON shop.* TO app_user;

-- [2] Reproduce · run as app_user · expect ERROR 1419
-- $ mysql -h 127.0.0.1 -u app_user -p'App#1234' shop
DROP TABLE IF EXISTS members;
CREATE TABLE members (id INT PRIMARY KEY, email VARCHAR(50));
INSERT INTO members VALUES (1, 'kim@example.com');
CREATE DEFINER=`root`@`localhost` TRIGGER members_bi BEFORE INSERT ON members
FOR EACH ROW SET NEW.email = LOWER(NEW.email);

-- [3] Check the cause · run as root
SELECT (SELECT COUNT(*) FROM shop.members) AS rows_loaded,
  (SELECT COUNT(*) FROM information_schema.triggers WHERE trigger_schema = 'shop') AS triggers_loaded;

-- [4] Fix · run as root
SET GLOBAL log_bin_trust_function_creators = ON;

-- [5] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App#1234' shop
CREATE TRIGGER members_bi BEFORE INSERT ON members
FOR EACH ROW SET NEW.email = LOWER(NEW.email);
INSERT INTO members VALUES (2, 'LEE@Example.com');
SELECT * FROM members;
```

Actual error output:

```
Query OK, 0 rows affected, 1 warning (0.01 sec)

Query OK, 0 rows affected (0.01 sec)

Query OK, 1 row affected (0.00 sec)

ERROR 1419 (HY000): You do not have the SUPER privilege and binary logging is enabled (you *might* want to use the less safe log_bin_trust_function_creators variable)
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

Query OK, 1 row affected (0.00 sec)

+----+-----------------+
| id | email           |
+----+-----------------+
|  1 | kim@example.com |
|  2 | lee@example.com |
+----+-----------------+
2 rows in set (0.00 sec)
```

## 5. An admin account that has many privileges, but not SUPER
<a id="5-managed-server-admin-is-not-super"></a>

cloud_admin stands in for the admin user of a hosted MySQL: it has SYSTEM_VARIABLES_ADMIN, SET_ANY_DEFINER, BINLOG_ADMIN and CREATE USER. CREATE FUNCTION full_name still failed with ERROR 1419, because this check looks for SUPER itself.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1419 · An admin account that has many privileges, but not SUPER
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER cloud_admin IDENTIFIED BY 'App#1234';
GRANT ALL ON shop.* TO cloud_admin;
GRANT SYSTEM_VARIABLES_ADMIN, SET_ANY_DEFINER, BINLOG_ADMIN, CREATE USER ON *.* TO cloud_admin;

-- [2] Reproduce · run as cloud_admin · expect ERROR 1419
-- $ mysql -h 127.0.0.1 -u cloud_admin -p'App#1234' shop
CREATE FUNCTION full_name(a VARCHAR(20), b VARCHAR(20)) RETURNS VARCHAR(41) DETERMINISTIC
RETURN CONCAT(a, ' ', b);

-- [3] Check the cause · run as root
SHOW GRANTS FOR cloud_admin;

-- [4] Fix: run the corrected statement · run as cloud_admin · expect no error
-- $ mysql -h 127.0.0.1 -u cloud_admin -p'App#1234' shop
SET GLOBAL log_bin_trust_function_creators = ON;
CREATE FUNCTION full_name(a VARCHAR(20), b VARCHAR(20)) RETURNS VARCHAR(41) DETERMINISTIC
RETURN CONCAT(a, ' ', b);
SELECT full_name('Kim', 'Minsu') AS name;
```

Actual error output:

```
ERROR 1419 (HY000): You do not have the SUPER privilege and binary logging is enabled (you *might* want to use the less safe log_bin_trust_function_creators variable)
```

After the fix:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

Query OK, 0 rows affected (0.02 sec)

+-----------+
| name      |
+-----------+
| Kim Minsu |
+-----------+
1 row in set (0.00 sec)
```

## 6. Binary logging was turned off only for the session
<a id="6-binlog-turned-off-only-for-the-session"></a>

With SET SESSION sql_log_bin = 0 this session writes nothing to the binary log, so the error should not apply. CREATE FUNCTION to_won still failed with ERROR 1419.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1419 · Binary logging was turned off only for the session
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER app_user IDENTIFIED BY 'App#1234';
GRANT ALL ON shop.* TO app_user;
GRANT SESSION_VARIABLES_ADMIN ON *.* TO app_user;

-- [2] Reproduce · run as app_user · expect ERROR 1419
-- $ mysql -h 127.0.0.1 -u app_user -p'App#1234' shop
SET SESSION sql_log_bin = 0;
CREATE FUNCTION to_won(p INT) RETURNS INT DETERMINISTIC
RETURN p * 1300;

-- [3] Check the cause · run as root
SET SESSION sql_log_bin = 0;
SELECT @@sql_log_bin, @@log_bin;

-- [4] Fix · run as root
USE shop;
CREATE FUNCTION to_won(p INT) RETURNS INT DETERMINISTIC
RETURN p * 1300;

-- [5] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App#1234' shop
SELECT to_won(20) AS won;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1419 (HY000): You do not have the SUPER privilege and binary logging is enabled (you *might* want to use the less safe log_bin_trust_function_creators variable)
```

After the fix:

```
+-------+
| won   |
+-------+
| 26000 |
+-------+
1 row in set (0.00 sec)
```

## 7. SUPER was granted through a role that is not active
<a id="7-super-is-in-a-role-that-is-not-active"></a>

dba_role has SUPER and was granted to app_user. After login CURRENT_ROLE() was NONE, and CREATE FUNCTION half failed with ERROR 1419.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1419 · SUPER was granted through a role that is not active
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER app_user IDENTIFIED BY 'App#1234';
GRANT ALL ON shop.* TO app_user;
CREATE ROLE dba_role;
GRANT SUPER ON *.* TO dba_role;
GRANT dba_role TO app_user;

-- [2] Reproduce · run as app_user · expect ERROR 1419
-- $ mysql -h 127.0.0.1 -u app_user -p'App#1234' shop
SELECT CURRENT_ROLE();
CREATE FUNCTION half(p INT) RETURNS INT DETERMINISTIC
RETURN p DIV 2;

-- [3] Check the cause · run as root
SELECT r.to_user, r.from_user AS granted_role, d.default_role_user AS default_role
FROM mysql.role_edges r
LEFT JOIN mysql.default_roles d ON d.user = r.to_user AND d.default_role_user = r.from_user
WHERE r.to_user = 'app_user';

-- [4] Fix · run as root
SET DEFAULT ROLE dba_role TO app_user;

-- [5] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App#1234' shop
SELECT CURRENT_ROLE();
CREATE FUNCTION half(p INT) RETURNS INT DETERMINISTIC
RETURN p DIV 2;
SELECT half(9) AS result;
```

Actual error output:

```
+----------------+
| CURRENT_ROLE() |
+----------------+
| NONE           |
+----------------+
1 row in set (0.00 sec)

ERROR 1419 (HY000): You do not have the SUPER privilege and binary logging is enabled (you *might* want to use the less safe log_bin_trust_function_creators variable)
```

After the fix:

```
+----------------+
| CURRENT_ROLE() |
+----------------+
| `dba_role`@`%` |
+----------------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.01 sec)

+--------+
| result |
+--------+
|      4 |
+--------+
1 row in set (0.00 sec)
```

## 8. SUPER was granted while the session was already open
<a id="8-super-granted-while-already-connected"></a>

Session B connected as deploy. Session A then granted SUPER. In session B, SHOW GRANTS already listed SUPER, yet CREATE FUNCTION vat failed with ERROR 1419.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1419 · SUPER was granted while the session was already open
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;

-- [2] Reproduce · expect ERROR 1419 · 2 sessions open at the same time (A, B), run in this order
-- Session A · run as root
DROP USER IF EXISTS deploy;
CREATE USER deploy IDENTIFIED BY 'App#1234';
GRANT ALL ON shop.* TO deploy;
-- Session B · run as deploy
-- $ mysql -h 127.0.0.1 -u deploy -p'App#1234' shop
SELECT CURRENT_USER();
-- Session A · run as root
GRANT SUPER ON *.* TO deploy;
-- Session B · run as deploy
SHOW GRANTS;
-- Session B · run as deploy
CREATE FUNCTION vat(p INT) RETURNS INT DETERMINISTIC
RETURN p DIV 10;

-- [3] Check the cause · run as root
SELECT grantee, privilege_type FROM information_schema.user_privileges
WHERE grantee LIKE '%deploy%';

-- [4] Fix: run the corrected statement · run as deploy · expect no error
-- $ mysql -h 127.0.0.1 -u deploy -p'App#1234' shop
CREATE FUNCTION vat(p INT) RETURNS INT DETERMINISTIC
RETURN p DIV 10;
SELECT vat(5000) AS vat;
```

Actual error output:

```
[A] Query OK, 0 rows affected, 1 warning (0.00 sec)

Query OK, 0 rows affected (0.01 sec)

Query OK, 0 rows affected (0.00 sec)
[B] +----------------+
| CURRENT_USER() |
+----------------+
| deploy@%       |
+----------------+
1 row in set (0.00 sec)
[A] Query OK, 0 rows affected, 1 warning (0.01 sec)
[B] +--------------------------------------------------+
| Grants for deploy@%                              |
+--------------------------------------------------+
| GRANT SUPER ON *.* TO `deploy`@`%`               |
| GRANT ALL PRIVILEGES ON `shop`.* TO `deploy`@`%` |
+--------------------------------------------------+
2 rows in set (0.00 sec)
[B] ERROR 1419 (HY000): You do not have the SUPER privilege and binary logging is enabled (you *might* want to use the less safe log_bin_trust_function_creators variable)
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

+------+
| vat  |
+------+
|  500 |
+------+
1 row in set (0.00 sec)
```

## 9. CREATE TRIGGER IF NOT EXISTS, and the trigger is already there
<a id="9-if-not-exists-does-not-skip-the-check"></a>

An app runs its migration at every start. posts_slug already exists, so CREATE TRIGGER IF NOT EXISTS should do nothing, but it failed with ERROR 1419. The privilege is checked before the name.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1419 · CREATE TRIGGER IF NOT EXISTS, and the trigger is already there
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER app_user IDENTIFIED BY 'App#1234';
GRANT ALL ON shop.* TO app_user;
USE shop;
CREATE TABLE posts (id INT PRIMARY KEY, title VARCHAR(50), slug VARCHAR(50));
CREATE TRIGGER posts_slug BEFORE INSERT ON posts
FOR EACH ROW SET NEW.slug = REPLACE(LOWER(NEW.title), ' ', '-');

-- [2] Reproduce · run as app_user · expect ERROR 1419
-- $ mysql -h 127.0.0.1 -u app_user -p'App#1234' shop
CREATE TRIGGER IF NOT EXISTS posts_slug BEFORE INSERT ON posts
FOR EACH ROW SET NEW.slug = REPLACE(LOWER(NEW.title), ' ', '-');

-- [3] Check the cause · run as root
SELECT trigger_name, event_object_table, created IS NOT NULL AS already_there
FROM information_schema.triggers WHERE trigger_schema = 'shop';

-- [4] Fix: run the corrected statement · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App#1234' shop
SELECT COUNT(*) AS trigger_found FROM information_schema.triggers
WHERE trigger_schema = DATABASE() AND trigger_name = 'posts_slug';
INSERT INTO posts (id, title) VALUES (1, 'Hello MySQL World');
SELECT * FROM posts;
```

Actual error output:

```
ERROR 1419 (HY000): You do not have the SUPER privilege and binary logging is enabled (you *might* want to use the less safe log_bin_trust_function_creators variable)
```

After the fix:

```
+---------------+
| trigger_found |
+---------------+
|             1 |
+---------------+
1 row in set (0.00 sec)

Query OK, 1 row affected (0.00 sec)

+----+-------------------+-------------------+
| id | title             | slug              |
+----+-------------------+-------------------+
|  1 | Hello MySQL World | hello-mysql-world |
+----+-------------------+-------------------+
1 row in set (0.00 sec)
```

## 10. The trigger only keeps updated_at current
<a id="10-trigger-only-keeps-updated-at"></a>

items_bu would set updated_at to NOW() on every UPDATE. lab_a could not create it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1419 · The trigger only keeps updated_at current
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE items (id INT PRIMARY KEY, price INT, updated_at DATETIME);
INSERT INTO items VALUES (1, 500, NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1419
CREATE TRIGGER items_bu BEFORE UPDATE ON items
FOR EACH ROW SET NEW.updated_at = NOW();

-- [3] Check the cause · run as lab_a
SELECT column_name, column_default, extra FROM information_schema.columns
WHERE table_schema = 'lab_a' AND table_name = 'items' AND column_name = 'updated_at';

-- [4] Fix · run as lab_a
ALTER TABLE items MODIFY updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP;

-- [5] After the fix · run as lab_a · expect no error
UPDATE items SET price = 600 WHERE id = 1;
SELECT id, price, updated_at IS NOT NULL AS has_time FROM items;
```

Actual error output:

```
ERROR 1419 (HY000): You do not have the SUPER privilege and binary logging is enabled (you *might* want to use the less safe log_bin_trust_function_creators variable)
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+-------+----------+
| id | price | has_time |
+----+-------+----------+
|  1 |   600 |        1 |
+----+-------+----------+
1 row in set (0.00 sec)
```

## 11. The function only computes a value from the same row
<a id="11-function-only-computes-a-column"></a>

line_total(q, p) just multiplies two columns, and lab_a was not allowed to create it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1419 · The function only computes a value from the same row
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE order_lines (id INT PRIMARY KEY, qty INT, price INT);
INSERT INTO order_lines VALUES (1, 3, 1200), (2, 1, 5000);

-- [2] Reproduce · run as lab_a · expect ERROR 1419
CREATE FUNCTION line_total(q INT, p INT) RETURNS INT DETERMINISTIC
RETURN q * p;

-- [3] Fix · run as lab_a
ALTER TABLE order_lines ADD line_total INT AS (qty * price);

-- [4] After the fix · run as lab_a · expect no error
SELECT * FROM order_lines WHERE line_total > 4000;
```

Actual error output:

```
ERROR 1419 (HY000): You do not have the SUPER privilege and binary logging is enabled (you *might* want to use the less safe log_bin_trust_function_creators variable)
```

After the fix:

```
+----+------+-------+------------+
| id | qty  | price | line_total |
+----+------+-------+------------+
|  2 |    1 |  5000 |       5000 |
+----+------+-------+------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1419](https://errorfixlab.96ssg.com/en/mysql-1419/). Outputs are copied from the verification run, not written by hand.
