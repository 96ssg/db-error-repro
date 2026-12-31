# MySQL ERROR 1052 (23000): Column 'id' in field list is ambiguous

A column name without a table prefix matches more than one table in the query.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-12-31

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1052/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1052/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1052/)

## Causes

1. [SELECT id in a JOIN where both tables have an id](#1-ambiguous-in-field-list)
2. [WHERE status = 'paid' when customers has a status too](#2-ambiguous-in-where)
3. [ORDER BY created_at when the column is not in the SELECT list](#3-ambiguous-in-order-by)
4. [ON DUPLICATE KEY UPDATE qty = qty + new.qty with a row alias](#4-upsert-with-a-row-alias)
5. [INSERT ... SELECT with ON DUPLICATE KEY UPDATE qty = qty + VALUES(qty)](#5-upsert-from-a-select)
6. [ON customer_id = customer_id](#6-join-condition-without-prefixes)
7. [UPDATE ... JOIN ... SET status = 'done'](#7-update-join-set)
8. [A stored procedure fails after ADD COLUMN on another table](#8-procedure-breaks-after-add-column)
9. [SUM(amount) when orders and payments both have amount](#9-sum-of-a-column-in-both-tables)
10. [GROUP BY region when stores and sales both have region](#10-group-by-a-shared-column)
11. [SELECT o.id, c.id ... ORDER BY id](#11-two-selected-columns-named-id)
12. [HAVING balance > 150 with a.balance and l.balance selected](#12-having-picks-between-two-totals)
13. [A self join: name of the employee or of the manager?](#13-self-join-employee-and-manager)
14. [USING (customer_id) after joining two tables that both have it](#14-using-after-a-third-table)
15. [DELETE s FROM sessions s JOIN users u ... WHERE created_at < ...](#15-delete-join-by-date)
16. [A JOIN inside an EXISTS subquery](#16-join-inside-an-exists-subquery)
17. [A CTE or derived table that returns the join key](#17-cte-keeps-the-column-name)
18. [PARTITION BY category inside OVER ()](#18-window-partition-by)
19. [orders.id is ambiguous even with the table name in front](#19-same-table-name-in-two-databases)
20. [Joining two information_schema views](#20-information-schema-join)

## 1. SELECT id in a JOIN where both tables have an id
<a id="1-ambiguous-in-field-list"></a>

SELECT id, name, amount FROM orders JOIN customers ON ... names three columns, but only id is in both tables. MySQL has no complaint about name and amount.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1052 · SELECT id in a JOIN where both tables have an id
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO orders VALUES (10, 1, 100.00), (11, 2, 70.00);

-- [2] Reproduce · run as lab_a · expect ERROR 1052
SELECT id, name, amount FROM orders JOIN customers ON orders.customer_id = customers.id;

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, column_type FROM information_schema.columns
WHERE table_schema = DATABASE() AND column_name = 'id' ORDER BY table_name;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT o.id AS order_id, c.name, o.amount FROM orders o JOIN customers c ON o.customer_id = c.id ORDER BY o.id;
```

Actual error output:

```
ERROR 1052 (23000): Column 'id' in field list is ambiguous
```

After the fix:

```
+----------+------+--------+
| order_id | name | amount |
+----------+------+--------+
|       10 | Kim  | 100.00 |
|       11 | Lee  |  70.00 |
+----------+------+--------+
2 rows in set (0.00 sec)
```

## 2. WHERE status = 'paid' when customers has a status too
<a id="2-ambiguous-in-where"></a>

The SELECT list is fine here: o.id and c.name both have an alias. The filter does not, and customers has its own status (active, closed).

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1052 · WHERE status = 'paid' when customers has a status too
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50), status VARCHAR(10));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, status VARCHAR(10));
INSERT INTO customers VALUES (1, 'Kim', 'active'), (2, 'Lee', 'closed');
INSERT INTO orders VALUES (10, 1, 'paid'), (11, 2, 'paid'), (12, 1, 'canceled');

-- [2] Reproduce · run as lab_a · expect ERROR 1052
SELECT o.id, c.name FROM orders o JOIN customers c ON o.customer_id = c.id WHERE status = 'paid';

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, column_type FROM information_schema.columns
WHERE table_schema = DATABASE() AND column_name = 'status' ORDER BY table_name;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT o.id, c.name FROM orders o JOIN customers c ON o.customer_id = c.id WHERE o.status = 'paid' ORDER BY o.id;
```

Actual error output:

```
ERROR 1052 (23000): Column 'status' in where clause is ambiguous
```

After the fix:

```
+----+------+
| id | name |
+----+------+
| 10 | Kim  |
| 11 | Lee  |
+----+------+
2 rows in set (0.01 sec)
```

## 3. ORDER BY created_at when the column is not in the SELECT list
<a id="3-ambiguous-in-order-by"></a>

The query selects only the two names and sorts by created_at, which employees and departments both have. In a separate run, ORDER BY status worked when exactly one of the two status columns was in the SELECT list, because MySQL took the selected one. Removing a column from the SELECT list can therefore bring this error out.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1052 · ORDER BY created_at when the column is not in the SELECT list
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE departments (id INT PRIMARY KEY, name VARCHAR(50), created_at DATE);
CREATE TABLE employees (id INT PRIMARY KEY, dept_id INT, name VARCHAR(50), created_at DATE);
INSERT INTO departments VALUES (1, 'Sales', '2020-01-01'), (2, 'IT', '2021-01-01');
INSERT INTO employees VALUES (100, 1, 'Park', '2024-03-01'), (101, 2, 'Choi', '2023-05-01');

-- [2] Reproduce · run as lab_a · expect ERROR 1052
SELECT e.name AS employee, d.name AS department FROM employees e JOIN departments d ON e.dept_id = d.id ORDER BY created_at;

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, column_type FROM information_schema.columns
WHERE table_schema = DATABASE() AND column_name = 'created_at' ORDER BY table_name;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT e.name AS employee, d.name AS department, e.created_at FROM employees e JOIN departments d ON e.dept_id = d.id ORDER BY e.created_at;
```

Actual error output:

```
ERROR 1052 (23000): Column 'created_at' in order clause is ambiguous
```

After the fix:

```
+----------+------------+------------+
| employee | department | created_at |
+----------+------------+------------+
| Choi     | IT         | 2023-05-01 |
| Park     | Sales      | 2024-03-01 |
+----------+------------+------------+
2 rows in set (0.00 sec)
```

## 4. ON DUPLICATE KEY UPDATE qty = qty + new.qty with a row alias
<a id="4-upsert-with-a-row-alias"></a>

There is one table and no JOIN, yet the error appears. VALUES (...) AS new makes the new row readable like a second table, with the same column names as stock. The bare qty after the equals sign could be either one.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1052 · ON DUPLICATE KEY UPDATE qty = qty + new.qty with a row alias
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock (sku VARCHAR(10) PRIMARY KEY, qty INT NOT NULL);
INSERT INTO stock VALUES ('A-1', 10);

-- [2] Reproduce · run as lab_a · expect ERROR 1052
INSERT INTO stock (sku, qty) VALUES ('A-1', 3) AS new
ON DUPLICATE KEY UPDATE qty = qty + new.qty;

-- [3] Check the cause · run as lab_a
SELECT * FROM stock JOIN (SELECT 'A-1' AS sku, 3 AS qty) AS new ON new.sku = stock.sku;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO stock (sku, qty) VALUES ('A-1', 3) AS new
ON DUPLICATE KEY UPDATE qty = stock.qty + new.qty;
SELECT * FROM stock;
```

Actual error output:

```
ERROR 1052 (23000): Column 'qty' in field list is ambiguous
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)

+-----+-----+
| sku | qty |
+-----+-----+
| A-1 |  13 |
+-----+-----+
1 row in set (0.00 sec)
```

## 5. INSERT ... SELECT with ON DUPLICATE KEY UPDATE qty = qty + VALUES(qty)
<a id="5-upsert-from-a-select"></a>

qty = qty + VALUES(qty) is a familiar pattern for a plain INSERT. When the rows come from SELECT ... FROM incoming, the UPDATE part can also see the columns of incoming, and that table has a qty too.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1052 · INSERT ... SELECT with ON DUPLICATE KEY UPDATE qty = qty + VALUES(qty)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stock (sku VARCHAR(10) PRIMARY KEY, qty INT NOT NULL);
CREATE TABLE incoming (sku VARCHAR(10), qty INT NOT NULL);
INSERT INTO stock VALUES ('A-1', 10);
INSERT INTO incoming VALUES ('A-1', 5), ('B-2', 7);

-- [2] Reproduce · run as lab_a · expect ERROR 1052
INSERT INTO stock (sku, qty)
SELECT sku, qty FROM incoming
ON DUPLICATE KEY UPDATE qty = qty + VALUES(qty);

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, column_type FROM information_schema.columns
WHERE table_schema = DATABASE() AND column_name = 'qty' ORDER BY table_name;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
INSERT INTO stock (sku, qty)
SELECT i.sku, i.qty FROM incoming i
ON DUPLICATE KEY UPDATE qty = stock.qty + i.qty;
SELECT * FROM stock ORDER BY sku;
```

Actual error output:

```
ERROR 1052 (23000): Column 'qty' in field list is ambiguous
```

After the fix:

```
Query OK, 3 rows affected (0.01 sec)
Records: 2  Duplicates: 1  Warnings: 0

+-----+-----+
| sku | qty |
+-----+-----+
| A-1 |  15 |
| B-2 |   7 |
+-----+-----+
2 rows in set (0.00 sec)
```

## 6. ON customer_id = customer_id
<a id="6-join-condition-without-prefixes"></a>

Both sides of the join condition use the same bare name, so the message says on clause. This happens when the key has the same name in both tables, as customer_id does here.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1052 · ON customer_id = customer_id
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (customer_id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE orders (order_id INT PRIMARY KEY, customer_id INT);
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO orders VALUES (10, 1), (11, 2);

-- [2] Reproduce · run as lab_a · expect ERROR 1052
SELECT order_id, name FROM orders JOIN customers ON customer_id = customer_id;

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, column_type FROM information_schema.columns
WHERE table_schema = DATABASE() AND column_name = 'customer_id' ORDER BY table_name;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT customer_id, order_id, name FROM orders JOIN customers USING (customer_id) ORDER BY order_id;
```

Actual error output:

```
ERROR 1052 (23000): Column 'customer_id' in on clause is ambiguous
```

After the fix:

```
+-------------+----------+------+
| customer_id | order_id | name |
+-------------+----------+------+
|           1 |       10 | Kim  |
|           2 |       11 | Lee  |
+-------------+----------+------+
2 rows in set (0.00 sec)
```

## 7. UPDATE ... JOIN ... SET status = 'done'
<a id="7-update-join-set"></a>

The WHERE clause says s.status, but SET does not say which status to change. MySQL does not assume the first table after UPDATE. For SET, too, the message says field list, so do not look only at a SELECT.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1052 · UPDATE ... JOIN ... SET status = 'done'
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, status VARCHAR(10));
CREATE TABLE shipments (id INT PRIMARY KEY, order_id INT, status VARCHAR(10));
INSERT INTO orders VALUES (10, 'paid'), (11, 'paid');
INSERT INTO shipments VALUES (1, 10, 'delivered'), (2, 11, 'ready');

-- [2] Reproduce · run as lab_a · expect ERROR 1052
UPDATE orders o JOIN shipments s ON s.order_id = o.id
SET status = 'done' WHERE s.status = 'delivered';

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, column_type FROM information_schema.columns
WHERE table_schema = DATABASE() AND column_name = 'status' ORDER BY table_name;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
UPDATE orders o JOIN shipments s ON s.order_id = o.id
SET o.status = 'done' WHERE s.status = 'delivered';
SELECT * FROM orders ORDER BY id;
SELECT * FROM shipments ORDER BY id;
```

Actual error output:

```
ERROR 1052 (23000): Column 'status' in field list is ambiguous
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0

+----+--------+
| id | status |
+----+--------+
| 10 | done   |
| 11 | paid   |
+----+--------+
2 rows in set (0.00 sec)

+----+----------+-----------+
| id | order_id | status    |
+----+----------+-----------+
|  1 |       10 | delivered |
|  2 |       11 | ready     |
+----+----------+-----------+
2 rows in set (0.00 sec)
```

## 8. A stored procedure fails after ADD COLUMN on another table
<a id="8-procedure-breaks-after-add-column"></a>

order_list ran without trouble while only orders had memo. Then memo was added to customers, and the unchanged procedure began to fail. Queries in application code break the same way after a migration.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1052 · A stored procedure fails after ADD COLUMN on another table
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, memo VARCHAR(50));
INSERT INTO customers VALUES (1, 'Kim');
INSERT INTO orders VALUES (10, 1, 'leave at door');
CREATE PROCEDURE order_list()
  SELECT o.id, name, memo FROM orders o JOIN customers c ON c.id = o.customer_id;
CALL order_list();
ALTER TABLE customers ADD COLUMN memo VARCHAR(50);

-- [2] Reproduce · run as lab_a · expect ERROR 1052
CALL order_list();

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, ordinal_position FROM information_schema.columns
WHERE table_schema = DATABASE() AND column_name = 'memo' ORDER BY table_name;
SELECT routine_definition FROM information_schema.routines
WHERE routine_schema = DATABASE() AND routine_name = 'order_list';

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
DROP PROCEDURE order_list;
CREATE PROCEDURE order_list()
  SELECT o.id, c.name, o.memo FROM orders o JOIN customers c ON c.id = o.customer_id;
CALL order_list();
```

Actual error output:

```
ERROR 1052 (23000): Column 'memo' in field list is ambiguous
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

Query OK, 0 rows affected (0.00 sec)

+----+------+---------------+
| id | name | memo          |
+----+------+---------------+
| 10 | Kim  | leave at door |
+----+------+---------------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

## 9. SUM(amount) when orders and payments both have amount
<a id="9-sum-of-a-column-in-both-tables"></a>

Adding any prefix removes the error, but the two choices give different totals. Order 10 was paid in two parts, so the JOIN lists it twice.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1052 · SUM(amount) when orders and payments both have amount
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, amount INT);
CREATE TABLE payments (id INT PRIMARY KEY, order_id INT, amount INT);
INSERT INTO orders VALUES (10, 300), (11, 50);
INSERT INTO payments VALUES (1, 10, 100), (2, 10, 200), (3, 11, 50);

-- [2] Reproduce · run as lab_a · expect ERROR 1052
SELECT SUM(amount) FROM orders o JOIN payments p ON p.order_id = o.id;

-- [3] Check the cause · run as lab_a
SELECT o.id, o.amount AS order_amount, p.amount AS paid_amount
FROM orders o JOIN payments p ON p.order_id = o.id ORDER BY p.id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT SUM(p.amount) AS paid, SUM(o.amount) AS order_total_after_join
FROM orders o JOIN payments p ON p.order_id = o.id;
SELECT SUM(amount) AS order_total FROM orders;
```

Actual error output:

```
ERROR 1052 (23000): Column 'amount' in field list is ambiguous
```

After the fix:

```
+------+------------------------+
| paid | order_total_after_join |
+------+------------------------+
|  350 |                    650 |
+------+------------------------+
1 row in set (0.00 sec)

+-------------+
| order_total |
+-------------+
|         350 |
+-------------+
1 row in set (0.00 sec)
```

## 10. GROUP BY region when stores and sales both have region
<a id="10-group-by-a-shared-column"></a>

The SELECT list shows s.region under the alias store_region, and GROUP BY uses the bare region. The message calls this place the group statement.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1052 · GROUP BY region when stores and sales both have region
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE stores (id INT PRIMARY KEY, region VARCHAR(10));
CREATE TABLE sales (id INT PRIMARY KEY, store_id INT, region VARCHAR(10), amount INT);
INSERT INTO stores VALUES (1, 'EAST'), (2, 'WEST');
INSERT INTO sales VALUES (1, 1, 'EAST', 100), (2, 1, 'WEST', 30), (3, 2, 'WEST', 50);

-- [2] Reproduce · run as lab_a · expect ERROR 1052
SELECT s.region AS store_region, SUM(x.amount) AS total
FROM sales x JOIN stores s ON s.id = x.store_id
GROUP BY region;

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, column_type FROM information_schema.columns
WHERE table_schema = DATABASE() AND column_name = 'region' ORDER BY table_name;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT s.region AS store_region, SUM(x.amount) AS total
FROM sales x JOIN stores s ON s.id = x.store_id
GROUP BY s.region ORDER BY s.region;
SELECT x.region AS sale_region, SUM(x.amount) AS total
FROM sales x JOIN stores s ON s.id = x.store_id
GROUP BY x.region ORDER BY x.region;
```

Actual error output:

```
ERROR 1052 (23000): Column 'region' in group statement is ambiguous
```

After the fix:

```
+--------------+-------+
| store_region | total |
+--------------+-------+
| EAST         |   130 |
| WEST         |    50 |
+--------------+-------+
2 rows in set (0.00 sec)

+-------------+-------+
| sale_region | total |
+-------------+-------+
| EAST        |   100 |
| WEST        |    80 |
+-------------+-------+
2 rows in set (0.00 sec)
```

## 11. SELECT o.id, c.id ... ORDER BY id
<a id="11-two-selected-columns-named-id"></a>

Every selected column has its alias, but the result now has two columns called id. ORDER BY looks at the result column names first and finds both.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1052 · SELECT o.id, c.id ... ORDER BY id
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT);
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO orders VALUES (11, 1), (10, 2);

-- [2] Reproduce · run as lab_a · expect ERROR 1052
SELECT o.id, c.id, c.name FROM orders o JOIN customers c ON c.id = o.customer_id ORDER BY id;

-- [3] Check the cause · run as lab_a
SELECT o.id, c.id, c.name FROM orders o JOIN customers c ON c.id = o.customer_id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT o.id AS order_id, c.id AS customer_id, c.name
FROM orders o JOIN customers c ON c.id = o.customer_id ORDER BY order_id;
```

Actual error output:

```
ERROR 1052 (23000): Column 'id' in order clause is ambiguous
```

After the fix:

```
+----------+-------------+------+
| order_id | customer_id | name |
+----------+-------------+------+
|       10 |           2 | Lee  |
|       11 |           1 | Kim  |
+----------+-------------+------+
2 rows in set (0.00 sec)
```

## 12. HAVING balance > 150 with a.balance and l.balance selected
<a id="12-having-picks-between-two-totals"></a>

HAVING filters on the selected columns, and two of them are called balance. The message says having clause.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1052 · HAVING balance > 150 with a.balance and l.balance selected
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE accounts (id INT PRIMARY KEY, balance INT);
CREATE TABLE ledger (account_id INT PRIMARY KEY, balance INT);
INSERT INTO accounts VALUES (1, 100), (2, 250);
INSERT INTO ledger VALUES (1, 100), (2, 200);

-- [2] Reproduce · run as lab_a · expect ERROR 1052
SELECT a.id, a.balance, l.balance FROM accounts a JOIN ledger l ON l.account_id = a.id
HAVING balance > 150;

-- [3] Check the cause · run as lab_a
SELECT a.id, a.balance, l.balance FROM accounts a JOIN ledger l ON l.account_id = a.id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT a.id, a.balance AS account_balance, l.balance AS ledger_balance
FROM accounts a JOIN ledger l ON l.account_id = a.id
HAVING account_balance <> ledger_balance;
```

Actual error output:

```
ERROR 1052 (23000): Column 'balance' in having clause is ambiguous
```

After the fix:

```
+----+-----------------+----------------+
| id | account_balance | ledger_balance |
+----+-----------------+----------------+
|  2 |             250 |            200 |
+----+-----------------+----------------+
1 row in set (0.00 sec)
```

## 13. A self join: name of the employee or of the manager?
<a id="13-self-join-employee-and-manager"></a>

employees is joined to itself, so every column exists twice. Here a prefix is needed on all of them, not just on the ones that happen to share a name.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1052 · A self join: name of the employee or of the manager?
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE employees (id INT PRIMARY KEY, name VARCHAR(20), manager_id INT);
INSERT INTO employees VALUES (1, 'Choi', NULL), (2, 'Park', 1), (3, 'Han', 1);

-- [2] Reproduce · run as lab_a · expect ERROR 1052
SELECT name, m.name AS manager FROM employees e LEFT JOIN employees m ON m.id = e.manager_id;

-- [3] Check the cause · run as lab_a
SELECT * FROM employees e LEFT JOIN employees m ON m.id = e.manager_id ORDER BY e.id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT e.name, m.name AS manager FROM employees e LEFT JOIN employees m ON m.id = e.manager_id ORDER BY e.id;
```

Actual error output:

```
ERROR 1052 (23000): Column 'name' in field list is ambiguous
```

After the fix:

```
+------+---------+
| name | manager |
+------+---------+
| Choi | NULL    |
| Park | Choi    |
| Han  | Choi    |
+------+---------+
3 rows in set (0.00 sec)
```

## 14. USING (customer_id) after joining two tables that both have it
<a id="14-using-after-a-third-table"></a>

USING needs exactly one customer_id on the left side. After orders JOIN payments there are two, so the third join fails. The message says from clause.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1052 · USING (customer_id) after joining two tables that both have it
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (customer_id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE orders (order_id INT PRIMARY KEY, customer_id INT);
CREATE TABLE payments (payment_id INT PRIMARY KEY, order_id INT, customer_id INT);
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO orders VALUES (10, 1), (11, 2);
INSERT INTO payments VALUES (501, 10, 1), (502, 11, 1);

-- [2] Reproduce · run as lab_a · expect ERROR 1052
SELECT order_id, payment_id, name
FROM orders JOIN payments USING (order_id) JOIN customers USING (customer_id);

-- [3] Check the cause · run as lab_a
SELECT o.order_id, o.customer_id AS ordered_by, p.customer_id AS paid_by
FROM orders o JOIN payments p ON p.order_id = o.order_id ORDER BY o.order_id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT o.order_id, p.payment_id, c.name AS ordered_by
FROM orders o JOIN payments p ON p.order_id = o.order_id
JOIN customers c ON c.customer_id = o.customer_id ORDER BY o.order_id;
```

Actual error output:

```
ERROR 1052 (23000): Column 'customer_id' in from clause is ambiguous
```

After the fix:

```
+----------+------------+------------+
| order_id | payment_id | ordered_by |
+----------+------------+------------+
|       10 |        501 | Kim        |
|       11 |        502 | Lee        |
+----------+------------+------------+
2 rows in set (0.00 sec)
```

## 15. DELETE s FROM sessions s JOIN users u ... WHERE created_at < ...
<a id="15-delete-join-by-date"></a>

DELETE s says which table loses rows, but it does not decide which table the WHERE clause reads. users has created_at too.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1052 · DELETE s FROM sessions s JOIN users u ... WHERE created_at < ...
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE users (id INT PRIMARY KEY, created_at DATE);
CREATE TABLE sessions (id INT PRIMARY KEY, user_id INT, created_at DATE);
INSERT INTO users VALUES (1, '2020-05-01'), (2, '2026-12-01');
INSERT INTO sessions VALUES (100, 1, '2026-12-30'), (101, 1, '2025-01-10'), (102, 2, '2026-12-31');

-- [2] Reproduce · run as lab_a · expect ERROR 1052
DELETE s FROM sessions s JOIN users u ON u.id = s.user_id
WHERE created_at < '2026-01-01';

-- [3] Check the cause · run as lab_a
SELECT s.id, s.created_at AS session_created, u.created_at AS user_created
FROM sessions s JOIN users u ON u.id = s.user_id ORDER BY s.id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
DELETE s FROM sessions s JOIN users u ON u.id = s.user_id
WHERE s.created_at < '2026-01-01';
SELECT * FROM sessions ORDER BY id;
```

Actual error output:

```
ERROR 1052 (23000): Column 'created_at' in where clause is ambiguous
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

+-----+---------+------------+
| id  | user_id | created_at |
+-----+---------+------------+
| 100 |       1 | 2026-12-30 |
| 102 |       2 | 2026-12-31 |
+-----+---------+------------+
2 rows in set (0.00 sec)
```

## 16. A JOIN inside an EXISTS subquery
<a id="16-join-inside-an-exists-subquery"></a>

The comparison with the outer query, c.customer_id, is written correctly. The bare customer_id beside it is searched for among the tables inside the subquery, and orders and refunds both have it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1052 · A JOIN inside an EXISTS subquery
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (customer_id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE orders (order_id INT PRIMARY KEY, customer_id INT);
CREATE TABLE refunds (refund_id INT PRIMARY KEY, order_id INT, customer_id INT);
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO orders VALUES (10, 1), (11, 2);
INSERT INTO refunds VALUES (900, 11, 2);

-- [2] Reproduce · run as lab_a · expect ERROR 1052
SELECT c.name FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o JOIN refunds r ON r.order_id = o.order_id
              WHERE customer_id = c.customer_id);

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, column_type FROM information_schema.columns
WHERE table_schema = DATABASE() AND column_name = 'customer_id' ORDER BY table_name;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT c.name FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o JOIN refunds r ON r.order_id = o.order_id
              WHERE o.customer_id = c.customer_id);
```

Actual error output:

```
ERROR 1052 (23000): Column 'customer_id' in where clause is ambiguous
```

After the fix:

```
+------+
| name |
+------+
| Lee  |
+------+
1 row in set (0.00 sec)
```

## 17. A CTE or derived table that returns the join key
<a id="17-cte-keeps-the-column-name"></a>

totals is not a real table, but its customer_id counts like any other column. Joined to customers, there are two. A search in information_schema would not list the CTE.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1052 · A CTE or derived table that returns the join key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (customer_id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE orders (order_id INT PRIMARY KEY, customer_id INT, amount INT);
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO orders VALUES (10, 1, 100), (11, 1, 40), (12, 2, 70);

-- [2] Reproduce · run as lab_a · expect ERROR 1052
WITH totals AS (
  SELECT customer_id, SUM(amount) AS total FROM orders GROUP BY customer_id
)
SELECT customer_id, name, total
FROM customers c JOIN totals t ON t.customer_id = c.customer_id;

-- [3] Check the cause · run as lab_a
WITH totals AS (
  SELECT customer_id, SUM(amount) AS total FROM orders GROUP BY customer_id
)
SELECT * FROM customers c JOIN totals t ON t.customer_id = c.customer_id;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
WITH totals AS (
  SELECT customer_id, SUM(amount) AS total FROM orders GROUP BY customer_id
)
SELECT c.customer_id, c.name, t.total
FROM customers c JOIN totals t ON t.customer_id = c.customer_id ORDER BY c.customer_id;
```

Actual error output:

```
ERROR 1052 (23000): Column 'customer_id' in field list is ambiguous
```

After the fix:

```
+-------------+------+-------+
| customer_id | name | total |
+-------------+------+-------+
|           1 | Kim  |   140 |
|           2 | Lee  |    70 |
+-------------+------+-------+
2 rows in set (0.00 sec)
```

## 18. PARTITION BY category inside OVER ()
<a id="18-window-partition-by"></a>

The window function already uses s.amount for the sort, but category has no alias. The message names the place as window partition by.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1052 · PARTITION BY category inside OVER ()
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE products (id INT PRIMARY KEY, category VARCHAR(10), name VARCHAR(20));
CREATE TABLE sales (id INT PRIMARY KEY, product_id INT, category VARCHAR(10), amount INT);
INSERT INTO products VALUES (1, 'food', 'rice'), (2, 'food', 'tea'), (3, 'toy', 'kite');
INSERT INTO sales VALUES (1, 1, 'food', 90), (2, 2, 'food', 120), (3, 3, 'toy', 60);

-- [2] Reproduce · run as lab_a · expect ERROR 1052
SELECT p.name, s.amount,
  RANK() OVER (PARTITION BY category ORDER BY s.amount DESC) AS rnk
FROM sales s JOIN products p ON p.id = s.product_id;

-- [3] Check the cause · run as lab_a
SELECT table_name, column_name, column_type FROM information_schema.columns
WHERE table_schema = DATABASE() AND column_name = 'category' ORDER BY table_name;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT p.name, s.amount,
  RANK() OVER (PARTITION BY p.category ORDER BY s.amount DESC) AS rnk
FROM sales s JOIN products p ON p.id = s.product_id ORDER BY p.category, rnk;
```

Actual error output:

```
ERROR 1052 (23000): Column 'category' in window partition by is ambiguous
```

After the fix:

```
+------+--------+-----+
| name | amount | rnk |
+------+--------+-----+
| tea  |    120 |   1 |
| rice |     90 |   2 |
| kite |     60 |   1 |
+------+--------+-----+
3 rows in set (0.00 sec)
```

## 19. orders.id is ambiguous even with the table name in front
<a id="19-same-table-name-in-two-databases"></a>

The query compares shop.orders with archive.orders. Both are called orders, so orders.id still fits two columns. The message shows it: Column 'orders.id', not just 'id'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1052 · orders.id is ambiguous even with the table name in front
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE DATABASE archive;
CREATE TABLE shop.orders (id INT PRIMARY KEY, amount INT);
CREATE TABLE archive.orders (id INT PRIMARY KEY, amount INT);
INSERT INTO shop.orders VALUES (10, 100), (11, 70);
INSERT INTO archive.orders VALUES (10, 100), (11, 65);

-- [2] Reproduce · run as root · expect ERROR 1052
SELECT orders.id, orders.amount
FROM shop.orders JOIN archive.orders ON shop.orders.id = archive.orders.id;

-- [3] Check the cause · run as root
SELECT table_schema, table_name FROM information_schema.tables
WHERE table_name = 'orders' ORDER BY table_schema;

-- [4] Fix: run the corrected statement · run as root · expect no error
SELECT cur.id, cur.amount AS shop_amount, old.amount AS archive_amount
FROM shop.orders cur JOIN archive.orders old ON old.id = cur.id
WHERE cur.amount <> old.amount;
```

Actual error output:

```
ERROR 1052 (23000): Column 'orders.id' in field list is ambiguous
```

After the fix:

```
+----+-------------+----------------+
| id | shop_amount | archive_amount |
+----+-------------+----------------+
| 11 |          70 |             65 |
+----+-------------+----------------+
1 row in set (0.00 sec)
```

## 20. Joining two information_schema views
<a id="20-information-schema-join"></a>

A query that lists foreign keys with their delete rule joins key_column_usage and referential_constraints. These views share several column names.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1052 · Joining two information_schema views
-- Reproduced and fixed on MySQL 8.4.13 · 2026-12-31
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY);
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT,
  CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id));

-- [2] Reproduce · run as lab_a · expect ERROR 1052
SELECT constraint_name, table_name, column_name, delete_rule
FROM information_schema.key_column_usage k
JOIN information_schema.referential_constraints r ON r.constraint_name = k.constraint_name;

-- [3] Check the cause · run as lab_a
SELECT column_name, GROUP_CONCAT(table_name ORDER BY table_name) AS found_in
FROM information_schema.columns
WHERE table_schema = 'information_schema'
  AND table_name IN ('KEY_COLUMN_USAGE', 'REFERENTIAL_CONSTRAINTS')
GROUP BY column_name HAVING COUNT(*) > 1 ORDER BY column_name;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT k.constraint_name, k.table_name, k.column_name, r.delete_rule
FROM information_schema.key_column_usage k
JOIN information_schema.referential_constraints r
  ON r.constraint_schema = k.constraint_schema AND r.constraint_name = k.constraint_name
WHERE k.table_schema = DATABASE();
```

Actual error output:

```
ERROR 1052 (23000): Column 'constraint_name' in field list is ambiguous
```

After the fix:

```
+--------------------+------------+-------------+-------------+
| CONSTRAINT_NAME    | TABLE_NAME | COLUMN_NAME | DELETE_RULE |
+--------------------+------------+-------------+-------------+
| fk_orders_customer | orders     | customer_id | NO ACTION   |
+--------------------+------------+-------------+-------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1052](https://errorfixlab.96ssg.com/en/mysql-1052/). Outputs are copied from the verification run, not written by hand.
