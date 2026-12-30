# MySQL ERROR 1822 (HY000): Failed to add the foreign key constraint. Missing index

The parent table has no index that starts with exactly the referenced columns, in that order.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1822/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1822/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1822/)

## Causes

1. [The referenced parent column has no index](#1-parent-column-no-index)
2. [The parent was copied with CREATE TABLE … AS SELECT](#2-copied-table-lost-its-primary-key)
3. [The foreign key points at the second column of a composite key](#3-second-column-of-composite-key)
4. [All columns are there, but in a different order](#4-composite-key-columns-swapped)
5. [The foreign key lists one column more than the parent key](#5-extra-column-not-in-the-key)
6. [The foreign key was added to the parent instead of the child](#6-foreign-key-added-to-the-wrong-table)
7. [A tree table references its own code column](#7-tree-table-parent-code)
8. [The unique key covers only the first characters (prefix index)](#8-unique-key-on-a-prefix)
9. [The unique key is on LOWER(email), not on email](#9-unique-key-on-lower-email)
10. [The column has only a FULLTEXT index](#10-only-a-fulltext-index)
11. [CREATE TABLE of the parent fails because a child is waiting for it](#11-child-table-was-created-first)
12. [RENAME TABLE puts a rebuilt parent without a key in place](#12-rebuilt-parent-renamed-into-place)

## 1. The referenced parent column has no index
<a id="1-parent-column-no-index"></a>

dept has a primary key on dept_id only, but emp references dept_code. The server answered Missing index for constraint 'emp_ibfk_1' in the referenced table 'dept'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1822 · The referenced parent column has no index
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE dept (dept_id INT PRIMARY KEY, dept_code VARCHAR(10), name VARCHAR(50));
INSERT INTO dept VALUES (1, 'D10', 'Sales'), (2, 'D20', 'IT');

-- [2] Reproduce · run as lab_a · expect ERROR 1822
SET SESSION restrict_fk_on_non_standard_key = OFF;
CREATE TABLE emp (emp_id INT PRIMARY KEY, dept_code VARCHAR(10), FOREIGN KEY (dept_code) REFERENCES dept (dept_code));

-- [3] Check the cause · run as lab_a
SELECT index_name, seq_in_index, column_name, non_unique FROM information_schema.statistics
WHERE table_schema = 'lab_a' AND table_name = 'dept' ORDER BY index_name, seq_in_index;

-- [4] Fix · run as lab_a
ALTER TABLE dept ADD UNIQUE KEY uk_dept_code (dept_code);

-- [5] After the fix · run as lab_a · expect no error
CREATE TABLE emp (emp_id INT PRIMARY KEY, dept_code VARCHAR(10), FOREIGN KEY (dept_code) REFERENCES dept (dept_code));
INSERT INTO emp VALUES (100, 'D10');
SELECT e.emp_id, d.name FROM emp e JOIN dept d ON d.dept_code = e.dept_code;
```

Actual error output:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

ERROR 1822 (HY000): Failed to add the foreign key constraint. Missing index for constraint 'emp_ibfk_1' in the referenced table 'dept'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

Query OK, 1 row affected (0.01 sec)

+--------+-------+
| emp_id | name  |
+--------+-------+
|    100 | Sales |
+--------+-------+
1 row in set (0.00 sec)
```

## 2. The parent was copied with CREATE TABLE … AS SELECT
<a id="2-copied-table-lost-its-primary-key"></a>

products_copy was made with CREATE TABLE products_copy AS SELECT * FROM products. The rows and the id column are there, so it looks like the original, but the primary key and AUTO_INCREMENT were not copied. fk_stock_product then had nothing to point at.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1822 · The parent was copied with CREATE TABLE … AS SELECT
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(30));
INSERT INTO products (name) VALUES ('Desk'), ('Chair');
CREATE TABLE products_copy AS SELECT * FROM products;

-- [2] Reproduce · run as lab_a · expect ERROR 1822
SET SESSION restrict_fk_on_non_standard_key = OFF;
CREATE TABLE stock (stock_id INT PRIMARY KEY, product_id INT, qty INT,
  CONSTRAINT fk_stock_product FOREIGN KEY (product_id) REFERENCES products_copy (id));

-- [3] Check the cause · run as lab_a
SELECT table_name, index_name, column_name FROM information_schema.statistics
WHERE table_schema = 'lab_a' AND table_name IN ('products', 'products_copy');
SHOW CREATE TABLE products_copy\G

-- [4] Fix · run as lab_a
ALTER TABLE products_copy MODIFY id INT AUTO_INCREMENT PRIMARY KEY;

-- [5] After the fix · run as lab_a · expect no error
CREATE TABLE stock (stock_id INT PRIMARY KEY, product_id INT, qty INT,
  CONSTRAINT fk_stock_product FOREIGN KEY (product_id) REFERENCES products_copy (id));
INSERT INTO stock VALUES (1, 2, 40);
SELECT s.qty, p.name FROM stock s JOIN products_copy p ON p.id = s.product_id;
```

Actual error output:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

ERROR 1822 (HY000): Failed to add the foreign key constraint. Missing index for constraint 'fk_stock_product' in the referenced table 'products_copy'
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

Query OK, 1 row affected (0.01 sec)

+------+-------+
| qty  | name  |
+------+-------+
|   40 | Chair |
+------+-------+
1 row in set (0.00 sec)
```

## 3. The foreign key points at the second column of a composite key
<a id="3-second-column-of-composite-key"></a>

order_line has PRIMARY KEY (order_id, line_no) and shipment referenced only line_no. An index contains that column, but does not start with it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1822 · The foreign key points at the second column of a composite key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE order_line (order_id INT, line_no INT, item VARCHAR(20), PRIMARY KEY (order_id, line_no));
INSERT INTO order_line VALUES (1, 1, 'pen'), (1, 2, 'ink');

-- [2] Reproduce · run as lab_a · expect ERROR 1822
SET SESSION restrict_fk_on_non_standard_key = OFF;
CREATE TABLE shipment (ship_id INT PRIMARY KEY, order_id INT, line_no INT, FOREIGN KEY (line_no) REFERENCES order_line (line_no));

-- [3] Check the cause · run as lab_a
SELECT index_name, seq_in_index, column_name, non_unique FROM information_schema.statistics
WHERE table_schema = 'lab_a' AND table_name = 'order_line' ORDER BY index_name, seq_in_index;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE shipment (ship_id INT PRIMARY KEY, order_id INT, line_no INT, FOREIGN KEY (order_id, line_no) REFERENCES order_line (order_id, line_no));
INSERT INTO shipment VALUES (10, 1, 2);
SELECT s.ship_id, l.item FROM shipment s JOIN order_line l ON l.order_id = s.order_id AND l.line_no = s.line_no;
```

Actual error output:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

ERROR 1822 (HY000): Failed to add the foreign key constraint. Missing index for constraint 'shipment_ibfk_1' in the referenced table 'order_line'
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

Query OK, 1 row affected (0.00 sec)

+---------+------+
| ship_id | item |
+---------+------+
|      10 | ink  |
+---------+------+
1 row in set (0.00 sec)
```

## 4. All columns are there, but in a different order
<a id="4-composite-key-columns-swapped"></a>

branch has UNIQUE KEY uk_branch (company_id, branch_code). The foreign key on sales listed (branch_code, company_id), following the column order of the child table. The same two columns, swapped, gave ERROR 1822.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1822 · All columns are there, but in a different order
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE branch (company_id INT, branch_code VARCHAR(10), city VARCHAR(20), UNIQUE KEY uk_branch (company_id, branch_code));
INSERT INTO branch VALUES (1, 'B01', 'Seoul'), (2, 'B01', 'Osaka');
CREATE TABLE sales (sale_id INT PRIMARY KEY, branch_code VARCHAR(10), company_id INT);
INSERT INTO sales VALUES (900, 'B01', 2);

-- [2] Reproduce · run as lab_a · expect ERROR 1822
SET SESSION restrict_fk_on_non_standard_key = OFF;
ALTER TABLE sales ADD CONSTRAINT fk_sales_branch
  FOREIGN KEY (branch_code, company_id) REFERENCES branch (branch_code, company_id);

-- [3] Check the cause · run as lab_a
SELECT index_name, seq_in_index, column_name, non_unique FROM information_schema.statistics
WHERE table_schema = 'lab_a' AND table_name = 'branch' ORDER BY index_name, seq_in_index;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE sales ADD CONSTRAINT fk_sales_branch
  FOREIGN KEY (company_id, branch_code) REFERENCES branch (company_id, branch_code);
SELECT s.sale_id, b.city FROM sales s JOIN branch b ON b.company_id = s.company_id AND b.branch_code = s.branch_code;
```

Actual error output:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

ERROR 1822 (HY000): Failed to add the foreign key constraint. Missing index for constraint 'fk_sales_branch' in the referenced table 'branch'
```

After the fix:

```
Query OK, 1 row affected (0.04 sec)
Records: 1  Duplicates: 0  Warnings: 0

+---------+-------+
| sale_id | city  |
+---------+-------+
|     900 | Osaka |
+---------+-------+
1 row in set (0.00 sec)
```

## 5. The foreign key lists one column more than the parent key
<a id="5-extra-column-not-in-the-key"></a>

price_list is keyed by (item_id, valid_from). quote also put currency into the foreign key to keep the currency consistent, and no index covers all three columns.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1822 · The foreign key lists one column more than the parent key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE price_list (item_id INT, valid_from DATE, currency CHAR(3), price INT, PRIMARY KEY (item_id, valid_from));
INSERT INTO price_list VALUES (7, '2026-01-01', 'KRW', 12000);

-- [2] Reproduce · run as lab_a · expect ERROR 1822
SET SESSION restrict_fk_on_non_standard_key = OFF;
CREATE TABLE quote (quote_id INT PRIMARY KEY, item_id INT, valid_from DATE, currency CHAR(3),
  FOREIGN KEY (item_id, valid_from, currency) REFERENCES price_list (item_id, valid_from, currency));

-- [3] Check the cause · run as lab_a
SELECT index_name, seq_in_index, column_name, non_unique FROM information_schema.statistics
WHERE table_schema = 'lab_a' AND table_name = 'price_list' ORDER BY index_name, seq_in_index;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
CREATE TABLE quote (quote_id INT PRIMARY KEY, item_id INT, valid_from DATE,
  FOREIGN KEY (item_id, valid_from) REFERENCES price_list (item_id, valid_from));
INSERT INTO quote VALUES (1, 7, '2026-01-01');
SELECT q.quote_id, p.currency, p.price FROM quote q JOIN price_list p USING (item_id, valid_from);
```

Actual error output:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

ERROR 1822 (HY000): Failed to add the foreign key constraint. Missing index for constraint 'quote_ibfk_1' in the referenced table 'price_list'
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

Query OK, 1 row affected (0.00 sec)

+----------+----------+-------+
| quote_id | currency | price |
+----------+----------+-------+
|        1 | KRW      | 12000 |
+----------+----------+-------+
1 row in set (0.00 sec)
```

## 6. The foreign key was added to the parent instead of the child
<a id="6-foreign-key-added-to-the-wrong-table"></a>

The intent was "each member belongs to a team", but the statement was ALTER TABLE team … REFERENCES member (team_id). That makes member the parent, and member.team_id has no index.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1822 · The foreign key was added to the parent instead of the child
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE team (team_id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE member (member_id INT PRIMARY KEY, team_id INT);
INSERT INTO team VALUES (1, 'Backend');
INSERT INTO member VALUES (11, 1), (12, 1);

-- [2] Reproduce · run as lab_a · expect ERROR 1822
SET SESSION restrict_fk_on_non_standard_key = OFF;
ALTER TABLE team ADD CONSTRAINT fk_member_team FOREIGN KEY (team_id) REFERENCES member (team_id);

-- [3] Check the cause · run as lab_a
SELECT index_name, seq_in_index, column_name, non_unique FROM information_schema.statistics
WHERE table_schema = 'lab_a' AND table_name = 'member' ORDER BY index_name, seq_in_index;
SELECT team_id, COUNT(*) FROM member GROUP BY team_id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
ALTER TABLE member ADD CONSTRAINT fk_member_team FOREIGN KEY (team_id) REFERENCES team (team_id);
SELECT table_name, column_name, referenced_table_name, referenced_column_name
FROM information_schema.key_column_usage
WHERE table_schema = 'lab_a' AND constraint_name = 'fk_member_team';
```

Actual error output:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

ERROR 1822 (HY000): Failed to add the foreign key constraint. Missing index for constraint 'fk_member_team' in the referenced table 'member'
```

After the fix:

```
Query OK, 2 rows affected (0.04 sec)
Records: 2  Duplicates: 0  Warnings: 0

+------------+-------------+-----------------------+------------------------+
| TABLE_NAME | COLUMN_NAME | REFERENCED_TABLE_NAME | REFERENCED_COLUMN_NAME |
+------------+-------------+-----------------------+------------------------+
| member     | team_id     | team                  | team_id                |
+------------+-------------+-----------------------+------------------------+
1 row in set (0.00 sec)
```

## 7. A tree table references its own code column
<a id="7-tree-table-parent-code"></a>

category.parent_code should point to category.code in the same table. The message names category as the referenced table, which looks odd until you notice the table is its own parent. Its only index is on id.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1822 · A tree table references its own code column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE category (id INT PRIMARY KEY, code VARCHAR(10) NOT NULL, parent_code VARCHAR(10), name VARCHAR(20));
INSERT INTO category VALUES (1, 'FURN', NULL, 'Furniture'), (2, 'DESK', 'FURN', 'Desks');

-- [2] Reproduce · run as lab_a · expect ERROR 1822
SET SESSION restrict_fk_on_non_standard_key = OFF;
ALTER TABLE category ADD CONSTRAINT fk_category_parent FOREIGN KEY (parent_code) REFERENCES category (code);

-- [3] Check the cause · run as lab_a
SELECT index_name, seq_in_index, column_name, non_unique FROM information_schema.statistics
WHERE table_schema = 'lab_a' AND table_name = 'category' ORDER BY index_name, seq_in_index;

-- [4] Fix · run as lab_a
ALTER TABLE category ADD UNIQUE KEY uk_category_code (code);

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE category ADD CONSTRAINT fk_category_parent FOREIGN KEY (parent_code) REFERENCES category (code);
SELECT c.name, p.name AS parent FROM category c LEFT JOIN category p ON p.code = c.parent_code ORDER BY c.id;
```

Actual error output:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

ERROR 1822 (HY000): Failed to add the foreign key constraint. Missing index for constraint 'fk_category_parent' in the referenced table 'category'
```

After the fix:

```
Query OK, 2 rows affected (0.04 sec)
Records: 2  Duplicates: 0  Warnings: 0

+-----------+-----------+
| name      | parent    |
+-----------+-----------+
| Furniture | NULL      |
| Desks     | Furniture |
+-----------+-----------+
2 rows in set (0.00 sec)
```

## 8. The unique key covers only the first characters (prefix index)
<a id="8-unique-key-on-a-prefix"></a>

member does have UNIQUE KEY uk_email (email(20)), so the message seems wrong. The key stores only the first 20 characters of email, and a foreign key cannot use it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1822 · The unique key covers only the first characters (prefix index)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE member (id INT PRIMARY KEY, email VARCHAR(100), UNIQUE KEY uk_email (email(20)));
INSERT INTO member VALUES (1, 'kim@example.com');

-- [2] Reproduce · run as lab_a · expect ERROR 1822
SET SESSION restrict_fk_on_non_standard_key = OFF;
CREATE TABLE login_log (log_id INT PRIMARY KEY, email VARCHAR(100),
  CONSTRAINT fk_log_member FOREIGN KEY (email) REFERENCES member (email));

-- [3] Check the cause · run as lab_a
SELECT index_name, seq_in_index, column_name, non_unique, sub_part FROM information_schema.statistics
WHERE table_schema = 'lab_a' AND table_name = 'member' ORDER BY index_name, seq_in_index;

-- [4] Fix · run as lab_a
ALTER TABLE member DROP INDEX uk_email, ADD UNIQUE KEY uk_email (email);

-- [5] After the fix · run as lab_a · expect no error
CREATE TABLE login_log (log_id INT PRIMARY KEY, email VARCHAR(100),
  CONSTRAINT fk_log_member FOREIGN KEY (email) REFERENCES member (email));
INSERT INTO login_log VALUES (1, 'kim@example.com');
SELECT l.log_id, m.id AS member_id FROM login_log l JOIN member m ON m.email = l.email;
```

Actual error output:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

ERROR 1822 (HY000): Failed to add the foreign key constraint. Missing index for constraint 'fk_log_member' in the referenced table 'member'
```

After the fix:

```
Query OK, 0 rows affected (0.03 sec)

Query OK, 1 row affected (0.00 sec)

+--------+-----------+
| log_id | member_id |
+--------+-----------+
|      1 |         1 |
+--------+-----------+
1 row in set (0.00 sec)
```

## 9. The unique key is on LOWER(email), not on email
<a id="9-unique-key-on-lower-email"></a>

uk_lower_email ((LOWER(email))) is a functional index. It keeps addresses unique regardless of case, but it indexes the expression, so email itself has no index.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1822 · The unique key is on LOWER(email), not on email
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE member (id INT PRIMARY KEY, email VARCHAR(100), UNIQUE KEY uk_lower_email ((LOWER(email))));
INSERT INTO member VALUES (1, 'kim@example.com');

-- [2] Reproduce · run as lab_a · expect ERROR 1822
SET SESSION restrict_fk_on_non_standard_key = OFF;
CREATE TABLE login_log (log_id INT PRIMARY KEY, email VARCHAR(100),
  CONSTRAINT fk_log_member FOREIGN KEY (email) REFERENCES member (email));

-- [3] Check the cause · run as lab_a
SELECT index_name, column_name, expression FROM information_schema.statistics
WHERE table_schema = 'lab_a' AND table_name = 'member' ORDER BY index_name;
SELECT column_name, collation_name FROM information_schema.columns
WHERE table_schema = 'lab_a' AND table_name = 'member' AND column_name = 'email';

-- [4] Fix · run as lab_a
ALTER TABLE member DROP INDEX uk_lower_email, ADD UNIQUE KEY uk_email (email);

-- [5] After the fix · run as lab_a · expect no error
CREATE TABLE login_log (log_id INT PRIMARY KEY, email VARCHAR(100),
  CONSTRAINT fk_log_member FOREIGN KEY (email) REFERENCES member (email));
INSERT INTO login_log VALUES (1, 'KIM@example.com');
SELECT l.email AS log_email, m.email AS member_email FROM login_log l JOIN member m ON m.email = l.email;
```

Actual error output:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

ERROR 1822 (HY000): Failed to add the foreign key constraint. Missing index for constraint 'fk_log_member' in the referenced table 'member'
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

Query OK, 1 row affected (0.00 sec)

+-----------------+-----------------+
| log_email       | member_email    |
+-----------------+-----------------+
| KIM@example.com | kim@example.com |
+-----------------+-----------------+
1 row in set (0.00 sec)
```

## 10. The column has only a FULLTEXT index
<a id="10-only-a-fulltext-index"></a>

tags.tag is indexed by ft_tag, but that is a FULLTEXT index for word search. It cannot be used to look up one exact parent row, so the foreign key from post_tag failed.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1822 · The column has only a FULLTEXT index
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE tags (id INT PRIMARY KEY, tag VARCHAR(30), FULLTEXT KEY ft_tag (tag));
INSERT INTO tags VALUES (1, 'mysql'), (2, 'index');

-- [2] Reproduce · run as lab_a · expect ERROR 1822
SET SESSION restrict_fk_on_non_standard_key = OFF;
CREATE TABLE post_tag (post_id INT, tag VARCHAR(30), PRIMARY KEY (post_id, tag),
  CONSTRAINT fk_post_tag FOREIGN KEY (tag) REFERENCES tags (tag));

-- [3] Check the cause · run as lab_a
SELECT index_name, seq_in_index, column_name, non_unique, index_type FROM information_schema.statistics
WHERE table_schema = 'lab_a' AND table_name = 'tags' ORDER BY index_name, seq_in_index;

-- [4] Fix · run as lab_a
ALTER TABLE tags ADD UNIQUE KEY uk_tag (tag);

-- [5] After the fix · run as lab_a · expect no error
CREATE TABLE post_tag (post_id INT, tag VARCHAR(30), PRIMARY KEY (post_id, tag),
  CONSTRAINT fk_post_tag FOREIGN KEY (tag) REFERENCES tags (tag));
INSERT INTO post_tag VALUES (500, 'mysql');
SELECT * FROM post_tag;
```

Actual error output:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

ERROR 1822 (HY000): Failed to add the foreign key constraint. Missing index for constraint 'fk_post_tag' in the referenced table 'tags'
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

Query OK, 1 row affected (0.00 sec)

+---------+-------+
| post_id | tag   |
+---------+-------+
|     500 | mysql |
+---------+-------+
1 row in set (0.00 sec)
```

## 11. CREATE TABLE of the parent fails because a child is waiting for it
<a id="11-child-table-was-created-first"></a>

This CREATE TABLE has no foreign key in it, yet it failed with ERROR 1822. invoice had been created earlier with FOREIGN_KEY_CHECKS = 0, before customer existed. When customer finally arrives, MySQL connects the waiting constraint fk_invoice_customer and finds no key on customer_no. FOREIGN_KEY_CHECKS = 0 did not suppress it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1822 · CREATE TABLE of the parent fails because a child is waiting for it
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
SET FOREIGN_KEY_CHECKS = 0;
CREATE TABLE invoice (invoice_id INT PRIMARY KEY, customer_no INT,
  CONSTRAINT fk_invoice_customer FOREIGN KEY (customer_no) REFERENCES customer (customer_no));
SET FOREIGN_KEY_CHECKS = 1;

-- [2] Reproduce · run as lab_a · expect ERROR 1822
SET SESSION restrict_fk_on_non_standard_key = OFF;
SET FOREIGN_KEY_CHECKS = 0;
CREATE TABLE customer (customer_no INT NOT NULL, name VARCHAR(30));

-- [3] Check the cause · run as lab_a
SELECT table_name, constraint_name, column_name, referenced_table_name, referenced_column_name
FROM information_schema.key_column_usage
WHERE table_schema = 'lab_a' AND referenced_table_name = 'customer';
SHOW TABLES;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SET FOREIGN_KEY_CHECKS = 0;
CREATE TABLE customer (customer_no INT NOT NULL PRIMARY KEY, name VARCHAR(30));
SET FOREIGN_KEY_CHECKS = 1;
INSERT INTO customer VALUES (1, 'Lee');
INSERT INTO invoice VALUES (70, 1);
SELECT i.invoice_id, c.name FROM invoice i JOIN customer c USING (customer_no);
```

Actual error output:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

ERROR 1822 (HY000): Failed to add the foreign key constraint. Missing index for constraint 'fk_invoice_customer' in the referenced table 'customer'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.01 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 1 row affected (0.01 sec)

Query OK, 1 row affected (0.00 sec)

+------------+------+
| invoice_id | name |
+------------+------+
|         70 | Lee  |
+------------+------+
1 row in set (0.00 sec)
```

## 12. RENAME TABLE puts a rebuilt parent without a key in place
<a id="12-rebuilt-parent-renamed-into-place"></a>

warehouse was rebuilt: copy with CREATE TABLE … AS SELECT, drop the original with checks off, rename the copy. The RENAME failed, because fk_bin_wh still expects a key on warehouse.wh_id and the copy has none. At that moment there is no warehouse table at all.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1822 · RENAME TABLE puts a rebuilt parent without a key in place
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE warehouse (wh_id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE bin (bin_id INT PRIMARY KEY, wh_id INT, CONSTRAINT fk_bin_wh FOREIGN KEY (wh_id) REFERENCES warehouse (wh_id));
INSERT INTO warehouse VALUES (1, 'Busan');
INSERT INTO bin VALUES (31, 1);
CREATE TABLE warehouse_new AS SELECT * FROM warehouse;
SET FOREIGN_KEY_CHECKS = 0;
DROP TABLE warehouse;

-- [2] Reproduce · run as lab_a · expect ERROR 1822
SET SESSION restrict_fk_on_non_standard_key = OFF;
SET FOREIGN_KEY_CHECKS = 0;
RENAME TABLE warehouse_new TO warehouse;

-- [3] Check the cause · run as lab_a
SHOW TABLES;
SELECT table_name, constraint_name, referenced_table_name, referenced_column_name FROM information_schema.key_column_usage
WHERE table_schema = 'lab_a' AND referenced_table_name = 'warehouse';
SELECT COUNT(*) AS indexes_on_new_table FROM information_schema.statistics
WHERE table_schema = 'lab_a' AND table_name = 'warehouse_new';

-- [4] Fix · run as lab_a
ALTER TABLE warehouse_new ADD PRIMARY KEY (wh_id);

-- [5] After the fix · run as lab_a · expect no error
SET FOREIGN_KEY_CHECKS = 0;
RENAME TABLE warehouse_new TO warehouse;
SET FOREIGN_KEY_CHECKS = 1;
SELECT b.bin_id, w.name FROM bin b JOIN warehouse w USING (wh_id);
```

Actual error output:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

ERROR 1822 (HY000): Failed to add the foreign key constraint. Missing index for constraint 'fk_bin_wh' in the referenced table 'warehouse'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.01 sec)

Query OK, 0 rows affected (0.00 sec)

+--------+-------+
| bin_id | name  |
+--------+-------+
|     31 | Busan |
+--------+-------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1822](https://errorfixlab.96ssg.com/en/mysql-1822/). Outputs are copied from the verification run, not written by hand.
