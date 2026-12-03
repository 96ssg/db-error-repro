# MySQL ERROR 1701 (42000): Cannot truncate a table referenced in a foreign key constraint

TRUNCATE was run on a parent table that another table's foreign key points to.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1701/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1701/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1701/)

## Causes

1. [TRUNCATE on the parent while child rows exist](#1-truncate-parent-with-children)
2. [TRUNCATE on the parent even though the child is empty](#2-truncate-parent-child-empty)

## 1. TRUNCATE on the parent while child rows exist
<a id="1-truncate-parent-with-children"></a>

orders.customer_id references customers.id, and orders had 2 rows. TRUNCATE TABLE customers failed with ERROR 1701 naming orders_ibfk_1.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1701 · TRUNCATE on the parent while child rows exist
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(30));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, FOREIGN KEY (customer_id) REFERENCES customers (id));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');
INSERT INTO orders VALUES (10, 1), (11, 2);

-- [2] Reproduce · run as lab_a · expect ERROR 1701
TRUNCATE TABLE customers;

-- [3] Check · run as root
SELECT CONSTRAINT_NAME, TABLE_NAME, REFERENCED_TABLE_NAME FROM information_schema.REFERENTIAL_CONSTRAINTS WHERE CONSTRAINT_SCHEMA = 'lab_a';

-- [4] After the fix · run as lab_a · expect no error
SET FOREIGN_KEY_CHECKS = 0;
TRUNCATE TABLE orders;
TRUNCATE TABLE customers;
SET FOREIGN_KEY_CHECKS = 1;
SELECT (SELECT COUNT(*) FROM customers) AS customers, (SELECT COUNT(*) FROM orders) AS orders;
```

Actual error output:

```
ERROR 1701 (42000): Cannot truncate a table referenced in a foreign key constraint (`lab_a`.`orders`, CONSTRAINT `orders_ibfk_1`)
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.03 sec)

Query OK, 0 rows affected (0.02 sec)

Query OK, 0 rows affected (0.00 sec)

+-----------+--------+
| customers | orders |
+-----------+--------+
|         0 |      0 |
+-----------+--------+
1 row in set (0.00 sec)
```

## 2. TRUNCATE on the parent even though the child is empty
<a id="2-truncate-parent-child-empty"></a>

SELECT COUNT(*) FROM orders returned 0, but TRUNCATE TABLE customers still failed with ERROR 1701. The check is on the foreign key definition, not on data.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1701 · TRUNCATE on the parent even though the child is empty
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(30));
CREATE TABLE orders (id INT PRIMARY KEY, customer_id INT, FOREIGN KEY (customer_id) REFERENCES customers (id));
INSERT INTO customers VALUES (1, 'Kim'), (2, 'Lee');

-- [2] Reproduce · run as lab_a · expect ERROR 1701
SELECT COUNT(*) FROM orders;
TRUNCATE TABLE customers;

-- [3] Check · run as root
SELECT CONSTRAINT_NAME, TABLE_NAME, REFERENCED_TABLE_NAME FROM information_schema.REFERENTIAL_CONSTRAINTS WHERE CONSTRAINT_SCHEMA = 'lab_a';

-- [4] After the fix · run as lab_a · expect no error
DELETE FROM customers;
SELECT COUNT(*) FROM customers;
```

Actual error output:

```
+----------+
| COUNT(*) |
+----------+
|        0 |
+----------+
1 row in set (0.00 sec)

ERROR 1701 (42000): Cannot truncate a table referenced in a foreign key constraint (`lab_a`.`orders`, CONSTRAINT `orders_ibfk_1`)
```

After the fix:

```
Query OK, 2 rows affected (0.01 sec)

+----------+
| COUNT(*) |
+----------+
|        0 |
+----------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1701](https://errorfixlab.96ssg.com/en/mysql-1701/). Outputs are copied from the verification run, not written by hand.
