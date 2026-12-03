# MySQL ERROR 1822 (HY000): Failed to add the foreign key constraint. Missing index

The column the foreign key points to has no index in the parent table that starts with that column.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1822/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1822/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1822/)

## Causes

1. [The referenced parent column has no index](#1-parent-column-no-index)
2. [The FK points at the second column of a composite primary key](#2-second-column-of-composite-key)

## 1. The referenced parent column has no index
<a id="1-parent-column-no-index"></a>

dept had a primary key on dept_id only. Creating emp with FOREIGN KEY (dept_code) REFERENCES dept (dept_code) failed with Missing index for constraint 'emp_ibfk_1' in the referenced table 'dept'. information_schema.statistics showed only PRIMARY on dept_id.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1822 · The referenced parent column has no index
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE dept (dept_id INT PRIMARY KEY, dept_code VARCHAR(10), name VARCHAR(50));
INSERT INTO dept VALUES (1, 'D10', 'Sales'), (2, 'D20', 'IT');

-- [2] Reproduce · run as lab_a · expect ERROR 1822
SET SESSION restrict_fk_on_non_standard_key = OFF;
CREATE TABLE emp (emp_id INT PRIMARY KEY, dept_code VARCHAR(10), FOREIGN KEY (dept_code) REFERENCES dept (dept_code));

-- [3] Check · run as lab_a
SELECT index_name, column_name, non_unique FROM information_schema.statistics WHERE table_schema = 'lab_a' AND table_name = 'dept';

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

Query OK, 1 row affected (0.00 sec)

+--------+-------+
| emp_id | name  |
+--------+-------+
|    100 | Sales |
+--------+-------+
1 row in set (0.00 sec)
```

## 2. The FK points at the second column of a composite primary key
<a id="2-second-column-of-composite-key"></a>

order_line has PRIMARY KEY (order_id, line_no). shipment referenced only line_no and failed with Missing index for constraint 'shipment_ibfk_1'. The index exists, but line_no is its second column (SEQ_IN_INDEX 2), and a single line_no is not unique anyway: order 1 has lines 1 and 2.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1822 · The FK points at the second column of a composite primary key
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE order_line (order_id INT, line_no INT, item VARCHAR(20), PRIMARY KEY (order_id, line_no));
INSERT INTO order_line VALUES (1, 1, 'pen'), (1, 2, 'ink');

-- [2] Reproduce · run as lab_a · expect ERROR 1822
SET SESSION restrict_fk_on_non_standard_key = OFF;
CREATE TABLE shipment (ship_id INT PRIMARY KEY, order_id INT, line_no INT, FOREIGN KEY (line_no) REFERENCES order_line (line_no));

-- [3] Check · run as lab_a
SELECT index_name, column_name, seq_in_index FROM information_schema.statistics WHERE table_schema = 'lab_a' AND table_name = 'order_line' ORDER BY seq_in_index;

-- [4] After the fix · run as lab_a · expect no error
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

---
Source: [ErrorFixLab — 1822](https://errorfixlab.96ssg.com/en/mysql-1822/). Outputs are copied from the verification run, not written by hand.
