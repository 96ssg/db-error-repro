# MySQL ERROR 1040 (08004): Too many connections

All connection slots allowed by max_connections are in use, so the server refuses the next login.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1040/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1040/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1040/)

## Causes

1. [Open connections reached max_connections](#1-max-connections-too-low)

## 1. Open connections reached max_connections
<a id="1-max-connections-too-low"></a>

With SET GLOBAL max_connections = 2, sessions A (lab_a) and B (lab_b) connected and ran a query normally. Session C, logging in as app_user with a correct password, was refused with ERROR 1040 (08004): Too many connections. The account and password were fine; there was simply no free slot.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1040 · Open connections reached max_connections
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER app_user IDENTIFIED BY 'App#2026';
SET GLOBAL max_connections = 2;

-- [2] Reproduce · expect ERROR 1040 · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
SELECT CURRENT_USER() AS who;
-- Session B · run as lab_b
SELECT CURRENT_USER() AS who;
-- Session C · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;

-- [3] Check · run as root
SHOW VARIABLES LIKE 'max_connections';
SHOW STATUS LIKE 'Max_used_connections';

-- [4] Fix · run as root
SET GLOBAL max_connections = 200;

-- [5] After the fix · expect no error · 3 sessions open at the same time (A, B, C), run in this order
-- Session A · run as lab_a
SELECT CURRENT_USER() AS who;
-- Session B · run as lab_b
SELECT CURRENT_USER() AS who;
-- Session C · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'App#2026'
SELECT CURRENT_USER() AS who;
```

Actual error output:

```
[A] +---------+
| who     |
+---------+
| lab_a@% |
+---------+
1 row in set (0.00 sec)
[B] +---------+
| who     |
+---------+
| lab_b@% |
+---------+
1 row in set (0.00 sec)
[C] ERROR 1040 (08004): Too many connections
```

After the fix:

```
[A] +---------+
| who     |
+---------+
| lab_a@% |
+---------+
1 row in set (0.00 sec)
[B] +---------+
| who     |
+---------+
| lab_b@% |
+---------+
1 row in set (0.00 sec)
[C] +------------+
| who        |
+------------+
| app_user@% |
+------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1040](https://errorfixlab.96ssg.com/en/mysql-1040/). Outputs are copied from the verification run, not written by hand.
