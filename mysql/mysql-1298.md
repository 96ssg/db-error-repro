# MySQL ERROR 1298 (HY000): Unknown or incorrect time zone

The value is neither a name found in MySQL's own time zone tables nor an offset written like +09:00.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2027-01-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1298/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1298/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1298/)

## Causes

1. [The time zone tables are empty, so even 'UTC' fails](#1-time-zone-tables-empty)
2. [A time zone abbreviation such as KST or JST](#2-timezone-abbreviation-kst)
3. [The offset is written as UTC+9](#3-utc-plus-offset-format)
4. [AT TIME ZONE 'Asia/Seoul' inside CAST](#4-at-time-zone-named-zone)
5. [The offset has no colon: +0900](#5-offset-without-colon)
6. [The offset has no sign: 09:00](#6-offset-without-sign)
7. ['Z' taken from an ISO 8601 timestamp](#7-iso-8601-z)
8. [A Windows time zone name such as Korea Standard Time](#8-windows-time-zone-name)
9. [PST fails although EST works](#9-us-abbreviation-pst)
10. [A real city that has no zone of its own](#10-city-not-in-the-list)
11. [A space instead of an underscore: America/New York](#11-misspelled-zone-name)
12. [A trailing space in a stored setting](#12-trailing-space-in-setting)
13. [A minus sign pasted from a web page: −05:00](#13-unicode-minus-sign)
14. [An empty string from an unset setting](#14-empty-value)
15. [DEFAULT written in quotes](#15-quoted-default)
16. [A typo when changing the server default with SET PERSIST](#16-set-global-time-zone)
17. [Bad zone values stored per user](#17-per-user-zone-in-procedure)

## 1. The time zone tables are empty, so even 'UTC' fails
<a id="1-time-zone-tables-empty"></a>

SET time_zone = '+00:00'; succeeded but SET time_zone = 'UTC'; failed. Offsets need no table, names do. To get this state we emptied the tables and restarted the server; without the restart, a name used earlier kept working.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1298 · The time zone tables are empty, so even 'UTC' fails
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
TRUNCATE TABLE mysql.time_zone;
TRUNCATE TABLE mysql.time_zone_name;
TRUNCATE TABLE mysql.time_zone_transition;
TRUNCATE TABLE mysql.time_zone_transition_type;
-- The database server was restarted after this step.

-- [2] Reproduce · run as lab_a · expect ERROR 1298
SET time_zone = '+00:00';
SET time_zone = 'UTC';

-- [3] Check the cause · run as root
SELECT COUNT(*) AS zone_names FROM mysql.time_zone_name;
SELECT CONVERT_TZ('2026-12-01 00:00:00', 'UTC', 'Asia/Seoul') AS seoul_time;

-- [4] Fix · run as root
\! mysql_tzinfo_to_sql /usr/share/zoneinfo | mysql -uroot mysql
SELECT COUNT(*) AS zone_names FROM mysql.time_zone_name;

-- [5] After the fix · run as lab_a · expect no error
SET time_zone = 'UTC';
SET time_zone = 'Asia/Seoul';
SELECT @@session.time_zone, CONVERT_TZ('2026-12-01 00:00:00', 'UTC', 'Asia/Seoul') AS seoul_time;
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1298 (HY000): Unknown or incorrect time zone: 'UTC'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+---------------------+---------------------+
| @@session.time_zone | seoul_time          |
+---------------------+---------------------+
| Asia/Seoul          | 2026-12-01 09:00:00 |
+---------------------+---------------------+
1 row in set (0.00 sec)
```

## 2. A time zone abbreviation such as KST or JST
<a id="2-timezone-abbreviation-kst"></a>

KST is how people write Korea time, but it is not a zone name in MySQL.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1298 · A time zone abbreviation such as KST or JST
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1298
SET time_zone = 'KST';

-- [2] Check the cause · run as root
SELECT Name FROM mysql.time_zone_name
WHERE Name IN ('KST', 'JST', 'Asia/Seoul', 'Asia/Tokyo', 'ROK', 'Japan');

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
SET time_zone = 'Asia/Seoul';
SELECT CONVERT_TZ('2026-12-01 00:00:00', 'UTC', 'Asia/Seoul') AS seoul_time;
```

Actual error output:

```
ERROR 1298 (HY000): Unknown or incorrect time zone: 'KST'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+---------------------+
| seoul_time          |
+---------------------+
| 2026-12-01 09:00:00 |
+---------------------+
1 row in set (0.00 sec)
```

## 3. The offset is written as UTC+9
<a id="3-utc-plus-offset-format"></a>

UTC+9 mixes a name and an offset. MySQL takes one or the other.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1298 · The offset is written as UTC+9
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1298
SET time_zone = 'UTC+9';

-- [2] Check the cause · run as lab_a
SELECT CONVERT_TZ('2026-12-01 00:00:00', '+00:00', 'UTC+9') AS utc_plus_9,
       CONVERT_TZ('2026-12-01 00:00:00', '+00:00', '+09:00') AS plus_0900,
       CONVERT_TZ('2026-12-01 00:00:00', '+00:00', 'Etc/GMT+9') AS etc_gmt_plus_9;

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
SET time_zone = '+09:00';
SELECT NOW() = CONVERT_TZ(UTC_TIMESTAMP(), '+00:00', '+09:00') AS is_kst;
```

Actual error output:

```
ERROR 1298 (HY000): Unknown or incorrect time zone: 'UTC+9'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+--------+
| is_kst |
+--------+
|      1 |
+--------+
1 row in set (0.00 sec)
```

## 4. AT TIME ZONE 'Asia/Seoul' inside CAST
<a id="4-at-time-zone-named-zone"></a>

PostgreSQL users write AT TIME ZONE 'Asia/Seoul' by habit. In MySQL the operator exists only inside CAST, and here it rejected the named zone.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1298 · AT TIME ZONE 'Asia/Seoul' inside CAST
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE orders (id INT PRIMARY KEY, ordered_at TIMESTAMP);
SET time_zone = '+00:00';
INSERT INTO orders VALUES (1, '2026-12-01 00:00:00');

-- [2] Reproduce · run as lab_a · expect ERROR 1298
SELECT id, CAST(ordered_at AT TIME ZONE 'Asia/Seoul' AS DATETIME) AS seoul_time
FROM orders;

-- [3] Check the cause · run as lab_a
SELECT CONVERT_TZ('2026-12-01 00:00:00', '+00:00', 'Asia/Seoul') AS zone_exists;
SELECT id, CAST(ordered_at AT TIME ZONE 'UTC' AS DATETIME) AS in_utc FROM orders;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT id, CONVERT_TZ(ordered_at, @@session.time_zone, 'Asia/Seoul') AS seoul_time
FROM orders;
```

Actual error output:

```
ERROR 1298 (HY000): Unknown or incorrect time zone: 'Asia/Seoul'
```

After the fix:

```
+----+---------------------+
| id | seoul_time          |
+----+---------------------+
|  1 | 2026-12-01 09:00:00 |
+----+---------------------+
1 row in set (0.00 sec)
```

## 5. The offset has no colon: +0900
<a id="5-offset-without-colon"></a>

Date formatters such as %z often print +0900. MySQL needs the colon.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1298 · The offset has no colon: +0900
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1298
SET time_zone = '+0900';

-- [2] Check the cause · run as lab_a
SELECT v AS value, CONVERT_TZ('2026-12-01 00:00:00', '+00:00', v) AS converted
FROM (SELECT '+0900' AS v UNION ALL SELECT '+09' UNION ALL SELECT '+9'
      UNION ALL SELECT '+9:00' UNION ALL SELECT '+09:00') t;

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
SET @tz = '+0900';
SET time_zone = CONCAT(LEFT(@tz, 3), ':', RIGHT(@tz, 2));
SELECT @@session.time_zone;
```

Actual error output:

```
ERROR 1298 (HY000): Unknown or incorrect time zone: '+0900'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+---------------------+
| @@session.time_zone |
+---------------------+
| +09:00              |
+---------------------+
1 row in set (0.00 sec)
```

## 6. The offset has no sign: 09:00
<a id="6-offset-without-sign"></a>

09:00 looks like a time of day. An offset must start with + or -.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1298 · The offset has no sign: 09:00
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1298
SET time_zone = '09:00';

-- [2] Check the cause · run as lab_a
SELECT CONVERT_TZ('2026-12-01 00:00:00', '+00:00', '09:00') AS no_sign,
       CONVERT_TZ('2026-12-01 00:00:00', '+00:00', '+09:00') AS with_sign;

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
SET time_zone = '+09:00';
SELECT @@session.time_zone;
```

Actual error output:

```
ERROR 1298 (HY000): Unknown or incorrect time zone: '09:00'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+---------------------+
| @@session.time_zone |
+---------------------+
| +09:00              |
+---------------------+
1 row in set (0.00 sec)
```

## 7. 'Z' taken from an ISO 8601 timestamp
<a id="7-iso-8601-z"></a>

The Z at the end of 2026-12-01T00:00:00Z means UTC, but it is not a MySQL zone name.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1298 · 'Z' taken from an ISO 8601 timestamp
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1298
SET time_zone = 'Z';

-- [2] Check the cause · run as root
SELECT Name FROM mysql.time_zone_name WHERE Name IN ('Z', 'Zulu', 'UTC', 'GMT');

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
SET time_zone = '+00:00';
SELECT @@session.time_zone, NOW() = UTC_TIMESTAMP() AS is_utc;
```

Actual error output:

```
ERROR 1298 (HY000): Unknown or incorrect time zone: 'Z'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+---------------------+--------+
| @@session.time_zone | is_utc |
+---------------------+--------+
| +00:00              |      1 |
+---------------------+--------+
1 row in set (0.00 sec)
```

## 8. A Windows time zone name such as Korea Standard Time
<a id="8-windows-time-zone-name"></a>

Windows and .NET use their own names, for example Korea Standard Time or Tokyo Standard Time. MySQL uses IANA names.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1298 · A Windows time zone name such as Korea Standard Time
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1298
SET time_zone = 'Korea Standard Time';

-- [2] Check the cause · run as root
SELECT COUNT(*) AS windows_names FROM mysql.time_zone_name WHERE Name LIKE '%Standard Time';
SELECT Name FROM mysql.time_zone_name WHERE Name LIKE 'Asia/Seo%' OR Name LIKE 'Asia/Tok%';

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
SET time_zone = 'Asia/Seoul';
SELECT @@session.time_zone;
```

Actual error output:

```
ERROR 1298 (HY000): Unknown or incorrect time zone: 'Korea Standard Time'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+---------------------+
| @@session.time_zone |
+---------------------+
| Asia/Seoul          |
+---------------------+
1 row in set (0.00 sec)
```

## 9. PST fails although EST works
<a id="9-us-abbreviation-pst"></a>

PST is rejected while EST is accepted, which makes abbreviations look supported. They are not in general.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1298 · PST fails although EST works
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1298
SET time_zone = 'PST';

-- [2] Check the cause · run as root
SELECT Name FROM mysql.time_zone_name
WHERE Name IN ('PST', 'PDT', 'CST', 'EST', 'EDT', 'MST', 'America/Los_Angeles', 'America/New_York');
SELECT CONVERT_TZ('2026-07-01 12:00:00', 'UTC', 'EST') AS est_july,
       CONVERT_TZ('2026-07-01 12:00:00', 'UTC', 'America/New_York') AS new_york_july;

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
SET time_zone = 'America/Los_Angeles';
SELECT CONVERT_TZ('2026-01-01 12:00:00', 'UTC', 'America/Los_Angeles') AS january,
       CONVERT_TZ('2026-07-01 12:00:00', 'UTC', 'America/Los_Angeles') AS july;
```

Actual error output:

```
ERROR 1298 (HY000): Unknown or incorrect time zone: 'PST'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+---------------------+---------------------+
| january             | july                |
+---------------------+---------------------+
| 2026-01-01 04:00:00 | 2026-07-01 05:00:00 |
+---------------------+---------------------+
1 row in set (0.00 sec)
```

## 10. A real city that has no zone of its own
<a id="10-city-not-in-the-list"></a>

Not every big city is a zone name. Asia/Beijing does not exist.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1298 · A real city that has no zone of its own
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1298
SET time_zone = 'Asia/Beijing';

-- [2] Check the cause · run as root
SELECT Name FROM mysql.time_zone_name
WHERE Name IN ('Asia/Beijing', 'Asia/Shanghai', 'Asia/Busan', 'Asia/Seoul', 'Asia/Osaka', 'Asia/Tokyo', 'Asia/Hanoi', 'Asia/Ho_Chi_Minh');

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
SET time_zone = 'Asia/Shanghai';
SELECT CONVERT_TZ('2026-12-01 00:00:00', 'UTC', 'Asia/Shanghai') AS china_time;
```

Actual error output:

```
ERROR 1298 (HY000): Unknown or incorrect time zone: 'Asia/Beijing'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+---------------------+
| china_time          |
+---------------------+
| 2026-12-01 08:00:00 |
+---------------------+
1 row in set (0.00 sec)
```

## 11. A space instead of an underscore: America/New York
<a id="11-misspelled-zone-name"></a>

Zone names have no spaces. America/New York must be America/New_York.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1298 · A space instead of an underscore: America/New York
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1298
SET time_zone = 'America/New York';

-- [2] Check the cause · run as root
SELECT Name FROM mysql.time_zone_name
WHERE Name LIKE 'America/New%';

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
SET time_zone = 'America/New_York';
SELECT @@session.time_zone;
```

Actual error output:

```
ERROR 1298 (HY000): Unknown or incorrect time zone: 'America/New York'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+---------------------+
| @@session.time_zone |
+---------------------+
| America/New_York    |
+---------------------+
1 row in set (0.00 sec)
```

## 12. A trailing space in a stored setting
<a id="12-trailing-space-in-setting"></a>

The value looks right in the list, but the message shows it: '+09:00 ' has a space before the closing quote.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1298 · A trailing space in a stored setting
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE app_settings (name VARCHAR(30) PRIMARY KEY, value VARCHAR(50));
INSERT INTO app_settings VALUES ('time_zone', '+09:00 ');

-- [2] Reproduce · run as lab_a · expect ERROR 1298
SELECT value INTO @tz FROM app_settings WHERE name = 'time_zone';
SET time_zone = @tz;

-- [3] Check the cause · run as lab_a
SELECT CONCAT('[', value, ']') AS value, CHAR_LENGTH(value) AS len, HEX(value) AS hex
FROM app_settings WHERE name = 'time_zone';

-- [4] Fix · run as lab_a
UPDATE app_settings SET value = TRIM(value) WHERE name = 'time_zone';

-- [5] After the fix · run as lab_a · expect no error
SELECT value INTO @tz FROM app_settings WHERE name = 'time_zone';
SET time_zone = @tz;
SELECT @@session.time_zone;
```

Actual error output:

```
Query OK, 1 row affected (0.00 sec)

ERROR 1298 (HY000): Unknown or incorrect time zone: '+09:00 '
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+---------------------+
| @@session.time_zone |
+---------------------+
| +09:00              |
+---------------------+
1 row in set (0.00 sec)
```

## 13. A minus sign pasted from a web page: −05:00
<a id="13-unicode-minus-sign"></a>

− (U+2212) and the keyboard - look almost the same but are different characters.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1298 · A minus sign pasted from a web page: −05:00
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1298
SET time_zone = '−05:00';

-- [2] Check the cause · run as lab_a
SELECT HEX('−05:00') AS pasted, HEX('-05:00') AS typed;

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
SET time_zone = '-05:00';
SELECT @@session.time_zone;
```

Actual error output:

```
ERROR 1298 (HY000): Unknown or incorrect time zone: '−05:00'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+---------------------+
| @@session.time_zone |
+---------------------+
| -05:00              |
+---------------------+
1 row in set (0.00 sec)
```

## 14. An empty string from an unset setting
<a id="14-empty-value"></a>

The message ends with two quotes and nothing between them: Unknown or incorrect time zone: ''. The setting exists but has no value.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1298 · An empty string from an unset setting
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE app_settings (name VARCHAR(30) PRIMARY KEY, value VARCHAR(50));
INSERT INTO app_settings VALUES ('time_zone', '');

-- [2] Reproduce · run as lab_a · expect ERROR 1298
SELECT value INTO @tz FROM app_settings WHERE name = 'time_zone';
SET time_zone = @tz;

-- [3] Check the cause · run as lab_a
SELECT name, value = '' AS is_empty, value IS NULL AS is_null FROM app_settings;

-- [4] Fix: run the corrected statement · run as lab_a · expect no error
SELECT value INTO @tz FROM app_settings WHERE name = 'time_zone';
SET time_zone = COALESCE(NULLIF(@tz, ''), '+09:00');
SELECT @@session.time_zone;
```

Actual error output:

```
Query OK, 1 row affected (0.00 sec)

ERROR 1298 (HY000): Unknown or incorrect time zone: ''
```

After the fix:

```
Query OK, 1 row affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+---------------------+
| @@session.time_zone |
+---------------------+
| +09:00              |
+---------------------+
1 row in set (0.00 sec)
```

## 15. DEFAULT written in quotes
<a id="15-quoted-default"></a>

'DEFAULT' in quotes is a string, so MySQL looks for a zone with that name.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1298 · DEFAULT written in quotes
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1298
SET time_zone = 'DEFAULT';

-- [2] Check the cause · run as lab_a
SELECT @@global.time_zone, @@session.time_zone, @@system_time_zone;

-- [3] Fix: run the corrected statement · run as lab_a · expect no error
SET time_zone = DEFAULT;
SELECT @@session.time_zone;
```

Actual error output:

```
ERROR 1298 (HY000): Unknown or incorrect time zone: 'DEFAULT'
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

+---------------------+
| @@session.time_zone |
+---------------------+
| SYSTEM              |
+---------------------+
1 row in set (0.00 sec)
```

## 16. A typo when changing the server default with SET PERSIST
<a id="16-set-global-time-zone"></a>

SET PERSIST time_zone = 'Asia/Seol'; is checked right away, so the typo is caught before it is saved.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1298 · A typo when changing the server default with SET PERSIST
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as root · expect ERROR 1298
SET PERSIST time_zone = 'Asia/Seol';

-- [2] Check the cause · run as root
SELECT @@global.time_zone;
SELECT COUNT(*) AS saved FROM performance_schema.persisted_variables WHERE VARIABLE_NAME = 'time_zone';
SELECT Name FROM mysql.time_zone_name WHERE Name LIKE 'Asia/Seo%';

-- [3] Fix · run as root
SET PERSIST time_zone = 'Asia/Seoul';
SELECT VARIABLE_NAME, VARIABLE_VALUE FROM performance_schema.persisted_variables;

-- [4] After the fix · run as lab_a · expect no error
SELECT @@global.time_zone, @@session.time_zone;
```

Actual error output:

```
ERROR 1298 (HY000): Unknown or incorrect time zone: 'Asia/Seol'
```

After the fix:

```
+--------------------+---------------------+
| @@global.time_zone | @@session.time_zone |
+--------------------+---------------------+
| Asia/Seoul         | Asia/Seoul          |
+--------------------+---------------------+
1 row in set (0.00 sec)
```

## 17. Bad zone values stored per user
<a id="17-per-user-zone-in-procedure"></a>

The procedure worked for member 1 and failed for member 2. The SET line is fine; the data is not.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1298 · Bad zone values stored per user
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE members (id INT PRIMARY KEY, name VARCHAR(20), tz VARCHAR(50));
INSERT INTO members VALUES (1, 'Kim', 'Asia/Seoul'), (2, 'Sato', 'JST'), (3, 'Lee', 'GMT+9');
DELIMITER //
CREATE PROCEDURE use_member_zone(IN p_id INT)
BEGIN
  DECLARE v_tz VARCHAR(50);
  SELECT tz INTO v_tz FROM members WHERE id = p_id;
  SET time_zone = v_tz;
  SELECT p_id AS id, @@session.time_zone AS zone;
END//
DELIMITER ;
CALL use_member_zone(1);

-- [2] Reproduce · run as lab_a · expect ERROR 1298
CALL use_member_zone(2);

-- [3] Check the cause · run as lab_a
SELECT id, name, tz FROM members
WHERE CONVERT_TZ('2026-12-01 00:00:00', '+00:00', tz) IS NULL;

-- [4] Fix · run as lab_a
UPDATE members SET tz = 'Asia/Tokyo' WHERE tz = 'JST';
UPDATE members SET tz = '+09:00' WHERE tz = 'GMT+9';

-- [5] After the fix · run as lab_a · expect no error
CALL use_member_zone(2);
CALL use_member_zone(3);
```

Actual error output:

```
ERROR 1298 (HY000): Unknown or incorrect time zone: 'JST'
```

After the fix:

```
+------+------------+
| id   | zone       |
+------+------------+
|    2 | Asia/Tokyo |
+------+------------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

+------+--------+
| id   | zone   |
+------+--------+
|    3 | +09:00 |
+------+--------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

---
Source: [ErrorFixLab — 1298](https://errorfixlab.96ssg.com/en/mysql-1298/). Outputs are copied from the verification run, not written by hand.
