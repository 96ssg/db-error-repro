# MySQL ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails

The child row points to a parent key value that does not exist in the referenced table.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1452/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1452/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1452/)

## Causes

1. [INSERT into the child table with a parent id that does not exist](#1-missing-parent-insert)
2. [Adding a foreign key to a table that already has orphan rows](#2-add-fk-orphan-rows)
3. [Loading child data before parent data (restore or migration order)](#3-load-child-before-parent)
4. [0 used to mean "no parent" (old data or app default)](#4-zero-instead-of-null)
5. [UPDATE of a child row to a parent that does not exist](#5-update-child-missing-parent)
6. [A code with a trailing space from imported data ('JP ')](#6-trailing-space-code)

## 1. INSERT into the child table with a parent id that does not exist
<a id="1-missing-parent-insert"></a>

orders.customer_id references customers.id. Only customer 1 exists, so inserting an order for customer 2 fails. Selecting customer 2 returns Empty set.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · INSERT into the child table with a parent id that does not exist
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id));
INSERT INTO customers VALUES (1, 'Kim');

-- [2] Reproduce · run as lab_a · expect ERROR 1452
INSERT INTO orders VALUES (100, 2);

-- [3] Check · run as lab_a
SELECT id, name FROM customers WHERE id = 2;

-- [4] Fix · run as lab_a
INSERT INTO customers VALUES (2, 'Lee');

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO orders VALUES (100, 2);
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`orders`, CONSTRAINT `fk_orders_customer` FOREIGN KEY (`customer_id`) REFERENCES `customers` (`id`))
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)
```

## 2. Adding a foreign key to a table that already has orphan rows
<a id="2-add-fk-orphan-rows"></a>

ALTER TABLE … ADD CONSTRAINT … FOREIGN KEY checks the existing rows. Employee 3 has dept_id 30, which is not in depts. The table name in the message is a temporary name like #sql-1_107 because MySQL builds a copy of the table during the ALTER — the real table is the one in your ALTER.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · Adding a foreign key to a table that already has orphan rows
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE depts (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE emps (id INT PRIMARY KEY, dept_id INT);
INSERT INTO depts VALUES (10, 'Sales'), (20, 'IT');
INSERT INTO emps VALUES (1, 10), (2, 20), (3, 30);

-- [2] Reproduce · run as lab_a · expect ERROR 1452
ALTER TABLE emps ADD CONSTRAINT fk_emps_dept FOREIGN KEY (dept_id) REFERENCES depts (id);

-- [3] Check · run as lab_a
SELECT e.id, e.dept_id FROM emps e LEFT JOIN depts d ON d.id = e.dept_id WHERE e.dept_id IS NOT NULL AND d.id IS NULL;

-- [4] Fix · run as lab_a
UPDATE emps SET dept_id = NULL WHERE id = 3;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE emps ADD CONSTRAINT fk_emps_dept FOREIGN KEY (dept_id) REFERENCES depts (id);
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`#sql-1_5b`, CONSTRAINT `fk_emps_dept` FOREIGN KEY (`dept_id`) REFERENCES `depts` (`id`))
```

After the fix:

```
Query OK, 3 rows affected (0.04 sec)
Records: 3  Duplicates: 0  Warnings: 0
```

## 3. Loading child data before parent data (restore or migration order)
<a id="3-load-child-before-parent"></a>

When you load data table by table, the products may arrive before the categories. categories is still empty (COUNT(*) is 0), so product 1 with category_id 5 is rejected.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · Loading child data before parent data (restore or migration order)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE categories (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE products (id INT PRIMARY KEY, category_id INT, FOREIGN KEY (category_id) REFERENCES categories (id));

-- [2] Reproduce · run as lab_a · expect ERROR 1452
INSERT INTO products VALUES (1, 5);

-- [3] Check the cause · run as lab_a
SELECT constraint_name, table_name, referenced_table_name FROM information_schema.referential_constraints WHERE constraint_schema = DATABASE();

-- [4] Check · run as lab_a
SELECT COUNT(*) FROM categories;

-- [5] After the fix · run as lab_a · expect no error
SET FOREIGN_KEY_CHECKS = 0;
INSERT INTO products VALUES (1, 5);
INSERT INTO categories VALUES (5, 'Stationery');
SET FOREIGN_KEY_CHECKS = 1;
SELECT p.id, c.name FROM products p JOIN categories c ON c.id = p.category_id;
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`products`, CONSTRAINT `products_ibfk_1` FOREIGN KEY (`category_id`) REFERENCES `categories` (`id`))
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 1 row affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+----+------------+
| id | name       |
+----+------------+
|  1 | Stationery |
+----+------------+
1 row in set (0.00 sec)
```

## 4. 0 used to mean "no parent" (old data or app default)
<a id="4-zero-instead-of-null"></a>

Old systems often store 0 instead of NULL when there is no referrer. Copying old_members into members fails, because there is no member with id 0.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · 0 used to mean "no parent" (old data or app default)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, name VARCHAR(50), referrer_id INT NULL, CONSTRAINT fk_referrer FOREIGN KEY (referrer_id) REFERENCES members (id));
CREATE TABLE old_members (id INT, name VARCHAR(50), referrer_id INT DEFAULT 0);
INSERT INTO old_members VALUES (1, 'Kim', 0), (2, 'Lee', 1), (3, 'Park', 0);

-- [2] Reproduce · run as lab_a · expect ERROR 1452
INSERT INTO members SELECT id, name, referrer_id FROM old_members ORDER BY id;

-- [3] Check the cause · run as lab_a
SELECT referrer_id, COUNT(*) AS cnt FROM old_members GROUP BY referrer_id ORDER BY referrer_id;
SELECT COLUMN_NAME, IS_NULLABLE FROM information_schema.COLUMNS WHERE TABLE_SCHEMA = 'lab_a' AND TABLE_NAME = 'members' AND COLUMN_NAME = 'referrer_id';

-- [4] Fix · run as lab_a
UPDATE old_members SET referrer_id = NULL WHERE referrer_id = 0;

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO members SELECT id, name, referrer_id FROM old_members ORDER BY id;
SELECT id, name, referrer_id FROM members ORDER BY id;
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`members`, CONSTRAINT `fk_referrer` FOREIGN KEY (`referrer_id`) REFERENCES `members` (`id`))
```

After the fix:

```
Query OK, 3 rows affected (0.00 sec)
Records: 3  Duplicates: 0  Warnings: 0

+----+------+-------------+
| id | name | referrer_id |
+----+------+-------------+
|  1 | Kim  |        NULL |
|  2 | Lee  |           1 |
|  3 | Park |        NULL |
+----+------+-------------+
3 rows in set (0.00 sec)
```

## 5. UPDATE of a child row to a parent that does not exist
<a id="5-update-child-missing-parent"></a>

1452 is not only for INSERT. Moving employee 2 to department 30 fails because depts has only 10 and 20. The message says Cannot add or update a child row either way.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · UPDATE of a child row to a parent that does not exist
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE depts (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE emps (id INT PRIMARY KEY, name VARCHAR(50), dept_id INT, CONSTRAINT fk_emps_dept FOREIGN KEY (dept_id) REFERENCES depts (id));
INSERT INTO depts VALUES (10, 'Sales'), (20, 'IT');
INSERT INTO emps VALUES (1, 'Kim', 10), (2, 'Lee', 10);

-- [2] Reproduce · run as lab_a · expect ERROR 1452
UPDATE emps SET dept_id = 30 WHERE id = 2;

-- [3] Check the cause · run as lab_a
SELECT id, name FROM depts ORDER BY id;

-- [4] Fix · run as lab_a
INSERT INTO depts VALUES (30, 'Marketing');

-- [5] After the fix · run as lab_a · expect no error
UPDATE emps SET dept_id = 30 WHERE id = 2;
SELECT e.id, e.name, d.name AS dept FROM emps e JOIN depts d ON d.id = e.dept_id ORDER BY e.id;
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`emps`, CONSTRAINT `fk_emps_dept` FOREIGN KEY (`dept_id`) REFERENCES `depts` (`id`))
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+------+-----------+
| id | name | dept      |
+----+------+-----------+
|  1 | Kim  | Sales     |
|  2 | Lee  | Marketing |
+----+------+-----------+
2 rows in set (0.00 sec)
```

## 6. A code with a trailing space from imported data ('JP ')
<a id="6-trailing-space-code"></a>

Copying from an import table fails, but the code looks like JP. The value actually has a trailing space, so 'JP ' does not match the parent key JP. Note that the whole INSERT ... SELECT is rolled back, so even the valid row (Kim) is not inserted.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1452 · A code with a trailing space from imported data ('JP ')
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE countries (code VARCHAR(5) PRIMARY KEY, name VARCHAR(50));
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50), country_code VARCHAR(5), CONSTRAINT fk_cust_country FOREIGN KEY (country_code) REFERENCES countries (code));
INSERT INTO countries VALUES ('KR', 'Korea'), ('JP', 'Japan');
CREATE TABLE import_customers (id INT, name VARCHAR(50), country_code VARCHAR(5));
INSERT INTO import_customers VALUES (1, 'Kim', 'KR'), (2, 'Sato', 'JP ');

-- [2] Reproduce · run as lab_a · expect ERROR 1452
INSERT INTO customers SELECT id, name, country_code FROM import_customers;

-- [3] Check the cause · run as lab_a
SELECT id, CONCAT('[', country_code, ']') AS code, LENGTH(country_code) AS len FROM import_customers ORDER BY id;

-- [4] Fix · run as lab_a
UPDATE import_customers SET country_code = TRIM(country_code);

-- [5] After the fix · run as lab_a · expect no error
INSERT INTO customers SELECT id, name, country_code FROM import_customers;
SELECT id, name, country_code FROM customers ORDER BY id;
```

Actual error output:

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`lab_a`.`customers`, CONSTRAINT `fk_cust_country` FOREIGN KEY (`country_code`) REFERENCES `countries` (`code`))
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+------+--------------+
| id | name | country_code |
+----+------+--------------+
|  1 | Kim  | KR           |
|  2 | Sato | JP           |
+----+------+--------------+
2 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1452](https://errorfixlab.96ssg.com/en/mysql-1452/). Outputs are copied from the verification run, not written by hand.
