# MySQL ERROR 1298 (HY000): Unknown or incorrect time zone

The time zone value is neither a named zone MySQL knows nor an offset in +HH:MM form.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1298/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1298/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1298/)

## Causes

1. [A time zone abbreviation such as KST](#1-timezone-abbreviation-kst)
2. [The offset is written as UTC+9](#2-utc-plus-offset-format)

## 1. A time zone abbreviation such as KST
<a id="1-timezone-abbreviation-kst"></a>

SET time_zone = 'KST'; failed. Abbreviations like KST are not zone names in MySQL.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1298 · A time zone abbreviation such as KST
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1298
SET time_zone = 'KST';

-- [2] Check the cause · run as root
SELECT Name FROM mysql.time_zone_name WHERE Name IN ('KST', 'Asia/Seoul', 'Asia/Tokyo');

-- [3] Check · run as lab_a
SET time_zone = 'Asia/Seoul';
SELECT @@session.time_zone;

-- [4] After the fix · run as lab_a · expect no error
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

## 2. The offset is written as UTC+9
<a id="2-utc-plus-offset-format"></a>

SET time_zone = 'UTC+9'; failed. An offset must be written as +HH:MM.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1298 · The offset is written as UTC+9
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1298
SET time_zone = 'UTC+9';

-- [2] Check · run as lab_a
SET time_zone = '+09:00';
SELECT @@session.time_zone;

-- [3] After the fix · run as lab_a · expect no error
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

---
Source: [ErrorFixLab — 1298](https://errorfixlab.96ssg.com/en/mysql-1298/). Outputs are copied from the verification run, not written by hand.
