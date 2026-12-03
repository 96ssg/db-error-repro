# MySQL ERROR 1153 (08S01): Got a packet bigger than 'max_allowed_packet' bytes

One statement sent to the server is larger than max_allowed_packet.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1153/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1153/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1153/)

## Causes

1. [Multi-row INSERT larger than max_allowed_packet](#1-bulk-insert-over-packet)

## 1. Multi-row INSERT larger than max_allowed_packet
<a id="1-bulk-insert-over-packet"></a>

A 30-row INSERT ... VALUES is sent as one statement of more than 1 KB. With max_allowed_packet = 1024 the server stops it with ERROR 1153 (08S01) and no rows are inserted.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1153 · Multi-row INSERT larger than max_allowed_packet
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
SET GLOBAL net_buffer_length = 1024;
SET GLOBAL max_allowed_packet = 1024;

-- [2] Setup · run as lab_a
CREATE TABLE order_memo (memo_id INT PRIMARY KEY, memo VARCHAR(100));

-- [3] Reproduce · run as lab_a · expect ERROR 1153
INSERT INTO order_memo VALUES
(1, 'order memo 01 - deliver before noon'),
(2, 'order memo 02 - deliver before noon'),
(3, 'order memo 03 - deliver before noon'),
(4, 'order memo 04 - deliver before noon'),
(5, 'order memo 05 - deliver before noon'),
(6, 'order memo 06 - deliver before noon'),
(7, 'order memo 07 - deliver before noon'),
(8, 'order memo 08 - deliver before noon'),
(9, 'order memo 09 - deliver before noon'),
(10, 'order memo 10 - deliver before noon'),
(11, 'order memo 11 - deliver before noon'),
(12, 'order memo 12 - deliver before noon'),
(13, 'order memo 13 - deliver before noon'),
(14, 'order memo 14 - deliver before noon'),
(15, 'order memo 15 - deliver before noon'),
(16, 'order memo 16 - deliver before noon'),
(17, 'order memo 17 - deliver before noon'),
(18, 'order memo 18 - deliver before noon'),
(19, 'order memo 19 - deliver before noon'),
(20, 'order memo 20 - deliver before noon'),
(21, 'order memo 21 - deliver before noon'),
(22, 'order memo 22 - deliver before noon'),
(23, 'order memo 23 - deliver before noon'),
(24, 'order memo 24 - deliver before noon'),
(25, 'order memo 25 - deliver before noon'),
(26, 'order memo 26 - deliver before noon'),
(27, 'order memo 27 - deliver before noon'),
(28, 'order memo 28 - deliver before noon'),
(29, 'order memo 29 - deliver before noon'),
(30, 'order memo 30 - deliver before noon');

-- [4] Check the cause · run as lab_a
SELECT @@SESSION.max_allowed_packet, @@SESSION.net_buffer_length;

-- [5] Fix · run as root
SET GLOBAL max_allowed_packet = 67108864;
SET GLOBAL net_buffer_length = 16384;
SELECT @@GLOBAL.max_allowed_packet, @@GLOBAL.net_buffer_length;

-- [6] After the fix · run as lab_a · expect no error
INSERT INTO order_memo VALUES
(1, 'order memo 01 - deliver before noon'),
(2, 'order memo 02 - deliver before noon'),
(3, 'order memo 03 - deliver before noon'),
(4, 'order memo 04 - deliver before noon'),
(5, 'order memo 05 - deliver before noon'),
(6, 'order memo 06 - deliver before noon'),
(7, 'order memo 07 - deliver before noon'),
(8, 'order memo 08 - deliver before noon'),
(9, 'order memo 09 - deliver before noon'),
(10, 'order memo 10 - deliver before noon'),
(11, 'order memo 11 - deliver before noon'),
(12, 'order memo 12 - deliver before noon'),
(13, 'order memo 13 - deliver before noon'),
(14, 'order memo 14 - deliver before noon'),
(15, 'order memo 15 - deliver before noon'),
(16, 'order memo 16 - deliver before noon'),
(17, 'order memo 17 - deliver before noon'),
(18, 'order memo 18 - deliver before noon'),
(19, 'order memo 19 - deliver before noon'),
(20, 'order memo 20 - deliver before noon'),
(21, 'order memo 21 - deliver before noon'),
(22, 'order memo 22 - deliver before noon'),
(23, 'order memo 23 - deliver before noon'),
(24, 'order memo 24 - deliver before noon'),
(25, 'order memo 25 - deliver before noon'),
(26, 'order memo 26 - deliver before noon'),
(27, 'order memo 27 - deliver before noon'),
(28, 'order memo 28 - deliver before noon'),
(29, 'order memo 29 - deliver before noon'),
(30, 'order memo 30 - deliver before noon');
SELECT COUNT(*) FROM order_memo;
```

Actual error output:

```
ERROR 1153 (08S01): Got a packet bigger than 'max_allowed_packet' bytes
```

After the fix:

```
Query OK, 30 rows affected (0.00 sec)
Records: 30  Duplicates: 0  Warnings: 0

+----------+
| COUNT(*) |
+----------+
|       30 |
+----------+
1 row in set (0.01 sec)
```

---
Source: [ErrorFixLab — 1153](https://errorfixlab.96ssg.com/en/mysql-1153/). Outputs are copied from the verification run, not written by hand.
