# MySQL ERROR 1525 (HY000): Incorrect DATE value

A date column is compared with a string that is not a valid date ('', '0000-00-00', 2026-11-31).

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1525/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1525/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1525/)

## Causes

1. [Checking "not shipped" with shipped_at = ''](#1-empty-string-datetime)
2. [Legacy zero date '0000-00-00' in a WHERE clause](#2-zero-date)
3. [A day that does not exist (2026-11-31)](#3-invalid-calendar-date)

## 1. Checking "not shipped" with shipped_at = ''
<a id="1-empty-string-datetime"></a>

WHERE shipped_at = '' was meant to find orders not shipped yet. '' is not a valid DATETIME, so MySQL raised Incorrect DATETIME value: ''.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1525 · Checking "not shipped" with shipped_at = ''
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, order_date DATE NOT NULL, shipped_at DATETIME NULL);
INSERT INTO orders VALUES (1, '2026-11-30', '2026-12-01 10:00:00'), (2, '2026-12-01', NULL);

-- [2] Reproduce · run as lab_a · expect ERROR 1525
SELECT id, order_date FROM orders WHERE shipped_at = '';

-- [3] Check the cause · run as lab_a
SELECT id, shipped_at, shipped_at IS NULL AS is_null FROM orders;

-- [4] Fix · run as lab_a
CREATE VIEW unshipped_orders AS
SELECT id, order_date FROM orders WHERE shipped_at IS NULL;

-- [5] After the fix · run as lab_a · expect no error
SELECT * FROM unshipped_orders;
```

Actual error output:

```
ERROR 1525 (HY000): Incorrect DATETIME value: ''
```

After the fix:

```
+----+------------+
| id | order_date |
+----+------------+
|  2 | 2026-12-01 |
+----+------------+
1 row in set (0.00 sec)
```

## 2. Legacy zero date '0000-00-00' in a WHERE clause
<a id="2-zero-date"></a>

WHERE left_on = '0000-00-00' came from old code that stored zero dates for "none". MySQL 8.4 raised Incorrect DATE value: '0000-00-00'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1525 · Legacy zero date '0000-00-00' in a WHERE clause
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, name VARCHAR(20), left_on DATE NULL);
INSERT INTO members VALUES (1, 'kim', NULL), (2, 'lee', '2026-10-31');

-- [2] Reproduce · run as lab_a · expect ERROR 1525
SELECT id, name FROM members WHERE left_on = '0000-00-00';

-- [3] Check the cause · run as lab_a
SELECT @@sql_mode;

-- [4] Fix · run as lab_a
CREATE VIEW active_members AS
SELECT id, name FROM members WHERE left_on IS NULL;

-- [5] After the fix · run as lab_a · expect no error
SELECT * FROM active_members;
```

Actual error output:

```
ERROR 1525 (HY000): Incorrect DATE value: '0000-00-00'
```

After the fix:

```
+----+------+
| id | name |
+----+------+
|  1 | kim  |
+----+------+
1 row in set (0.00 sec)
```

## 3. A day that does not exist (2026-11-31)
<a id="3-invalid-calendar-date"></a>

A month-end query used '2026-11-31'. November has 30 days, so MySQL raised Incorrect DATE value: '2026-11-31'.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1525 · A day that does not exist (2026-11-31)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE payments (id INT PRIMARY KEY, paid_on DATE NOT NULL, amount INT);
INSERT INTO payments VALUES (1, '2026-11-30', 50000), (2, '2026-12-31', 70000);

-- [2] Reproduce · run as lab_a · expect ERROR 1525
SELECT id, amount FROM payments WHERE paid_on = '2026-11-31';

-- [3] Check the cause · run as lab_a
SELECT LAST_DAY('2026-11-01') AS nov_last_day;

-- [4] Fix · run as lab_a
CREATE VIEW nov_month_end_payments AS
SELECT id, amount FROM payments WHERE paid_on = LAST_DAY('2026-11-01');

-- [5] After the fix · run as lab_a · expect no error
SELECT * FROM nov_month_end_payments;
```

Actual error output:

```
ERROR 1525 (HY000): Incorrect DATE value: '2026-11-31'
```

After the fix:

```
+----+--------+
| id | amount |
+----+--------+
|  1 |  50000 |
+----+--------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1525](https://errorfixlab.96ssg.com/en/mysql-1525/). Outputs are copied from the verification run, not written by hand.
