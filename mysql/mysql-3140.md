# MySQL ERROR 3140 (22032): Invalid JSON text in value for column

A value going into a JSON column is not valid JSON text.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-3140/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-3140/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-3140/)

## Causes

1. [JSON written with single quotes](#1-single-quoted-keys)
2. [Inserting an empty string into a JSON column](#2-empty-string-into-json)
3. [Converting a TEXT column with bad rows to JSON](#3-alter-text-to-json)

## 1. JSON written with single quotes
<a id="1-single-quoted-keys"></a>

INSERT INTO settings VALUES (1, "{'theme': 'dark', 'size': 12}"); failed with "Missing a name for object member." at position 1. JSON keys and strings must use double quotes, so the parser could not read 'theme' as a member name.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3140 · JSON written with single quotes
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE settings (id INT PRIMARY KEY, options JSON);

-- [2] Reproduce · run as lab_a · expect ERROR 3140
INSERT INTO settings VALUES (1, "{'theme': 'dark', 'size': 12}");

-- [3] Check · run as lab_a
SELECT JSON_VALID("{'theme': 'dark'}") AS single_quote, JSON_VALID('{"theme": "dark"}') AS double_quote;

-- [4] After the fix · run as lab_a · expect no error
INSERT INTO settings VALUES (1, '{"theme": "dark", "size": 12}');
SELECT id, options, options->>'$.theme' AS theme FROM settings;
```

Actual error output:

```
ERROR 3140 (22032): Invalid JSON text: "Missing a name for object member." at position 1 in value for column 'settings.options'.
```

After the fix:

```
Query OK, 1 row affected (0.01 sec)

+----+-------------------------------+-------+
| id | options                       | theme |
+----+-------------------------------+-------+
|  1 | {"size": 12, "theme": "dark"} | dark  |
+----+-------------------------------+-------+
1 row in set (0.00 sec)
```

## 2. Inserting an empty string into a JSON column
<a id="2-empty-string-into-json"></a>

INSERT INTO settings VALUES (2, ''); failed with "The document is empty." at position 0. An empty string is not JSON, and MySQL does not turn it into NULL.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3140 · Inserting an empty string into a JSON column
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE settings (id INT PRIMARY KEY, options JSON);

-- [2] Reproduce · run as lab_a · expect ERROR 3140
INSERT INTO settings VALUES (2, '');

-- [3] Check · run as lab_a
SELECT JSON_VALID('') AS empty_string, JSON_VALID('{}') AS empty_object;

-- [4] After the fix · run as lab_a · expect no error
INSERT INTO settings VALUES (2, NULL), (3, '{}');
SELECT id, options FROM settings ORDER BY id;
```

Actual error output:

```
ERROR 3140 (22032): Invalid JSON text: "The document is empty." at position 0 in value for column 'settings.options'.
```

After the fix:

```
Query OK, 2 rows affected (0.00 sec)
Records: 2  Duplicates: 0  Warnings: 0

+----+---------+
| id | options |
+----+---------+
|  2 | NULL    |
|  3 | {}      |
+----+---------+
2 rows in set (0.00 sec)
```

## 3. Converting a TEXT column with bad rows to JSON
<a id="3-alter-text-to-json"></a>

events.payload was TEXT with three rows. ALTER TABLE events MODIFY payload JSON; failed with "Invalid value.". The column name in the message was a temporary table such as '#sql-1_d6.payload', not events.payload, because the error came while copying rows.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3140 · Converting a TEXT column with bad rows to JSON
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE events (id INT PRIMARY KEY, payload TEXT);
INSERT INTO events VALUES (1, '{"type": "login"}'), (2, 'type=logout'), (3, '{"type": "view",}');

-- [2] Reproduce · run as lab_a · expect ERROR 3140
ALTER TABLE events MODIFY payload JSON;

-- [3] Check · run as lab_a
SELECT id, payload FROM events WHERE JSON_VALID(payload) = 0;

-- [4] Fix · run as lab_a
UPDATE events SET payload = '{"type": "logout"}' WHERE id = 2;
UPDATE events SET payload = '{"type": "view"}' WHERE id = 3;

-- [5] After the fix · run as lab_a · expect no error
ALTER TABLE events MODIFY payload JSON;
SELECT id, payload->>'$.type' AS type FROM events ORDER BY id;
```

Actual error output:

```
ERROR 3140 (22032): Invalid JSON text: "Invalid value." at position 1 in value for column '#sql-1_d6.payload'.
```

After the fix:

```
Query OK, 3 rows affected (0.03 sec)
Records: 3  Duplicates: 0  Warnings: 0

+----+--------+
| id | type   |
+----+--------+
|  1 | login  |
|  2 | logout |
|  3 | view   |
+----+--------+
3 rows in set (0.00 sec)
```

---
Source: [ErrorFixLab — 3140](https://errorfixlab.96ssg.com/en/mysql-3140/). Outputs are copied from the verification run, not written by hand.
