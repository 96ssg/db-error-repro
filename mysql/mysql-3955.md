# MySQL ERROR 3955 (HY000): Account is blocked due to consecutive failed logins

Too many wrong passwords in a row locked the account, so even the correct password is now refused.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-3955/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-3955/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-3955/)

## Causes

1. [Wrong password typed until the FAILED_LOGIN_ATTEMPTS limit](#1-failed-login-attempts)
2. [The app keeps retrying the old password after a password change](#2-old-password-retries-after-rotation)

## 1. Wrong password typed until the FAILED_LOGIN_ATTEMPTS limit
<a id="1-failed-login-attempts"></a>

The account has FAILED_LOGIN_ATTEMPTS 2 PASSWORD_LOCK_TIME 1. The first wrong password (shop2026 instead of Shop2026) gives the usual 1045. The second wrong one already returns 3955, and from then on the correct password is refused with 3955 as well. The message tells you the lock time and the remaining days.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3955 · Wrong password typed until the FAILED_LOGIN_ATTEMPTS limit
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER app_user IDENTIFIED BY 'Shop2026' FAILED_LOGIN_ATTEMPTS 2 PASSWORD_LOCK_TIME 1;

-- [2] Setup · run as app_user · expect 1045
-- $ mysql -h 127.0.0.1 -u app_user -p'shop2026'
SELECT CURRENT_USER();

-- [3] Setup · run as app_user · expect 3955
-- $ mysql -h 127.0.0.1 -u app_user -p'shop2026'
SELECT CURRENT_USER();

-- [4] Reproduce · run as app_user · expect ERROR 3955
-- $ mysql -h 127.0.0.1 -u app_user -p'Shop2026'
SELECT CURRENT_USER();

-- [5] Check · run as root
SELECT user, host, JSON_EXTRACT(user_attributes, '$.Password_locking') AS password_locking FROM mysql.user WHERE user = 'app_user';

-- [6] Fix · run as root
ALTER USER app_user ACCOUNT UNLOCK;

-- [7] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'Shop2026'
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 3955 (HY000): Access denied for user 'app_user'@'127.0.0.1'. Account is blocked for 1 day(s) (1 day(s) remaining) due to 2 consecutive failed logins.
```

After the fix:

```
+----------------+
| CURRENT_USER() |
+----------------+
| app_user@%     |
+----------------+
1 row in set (0.00 sec)
```

## 2. The app keeps retrying the old password after a password change
<a id="2-old-password-retries-after-rotation"></a>

The password was changed to New2026pw, but an app or batch job still uses Old2025pw. Its retries count as failed logins: two 1045s, then 3955 on the third. With PASSWORD_LOCK_TIME UNBOUNDED the message says blocked for unlimited day(s), and the person using the new password is locked out too.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 3955 · The app keeps retrying the old password after a password change
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER app_user IDENTIFIED BY 'Old2025pw' FAILED_LOGIN_ATTEMPTS 3 PASSWORD_LOCK_TIME UNBOUNDED;
ALTER USER app_user IDENTIFIED BY 'New2026pw';

-- [2] Setup · run as app_user · expect 1045
-- $ mysql -h 127.0.0.1 -u app_user -p'Old2025pw'
SELECT CURRENT_USER();

-- [3] Setup · run as app_user · expect 1045
-- $ mysql -h 127.0.0.1 -u app_user -p'Old2025pw'
SELECT CURRENT_USER();

-- [4] Setup · run as app_user · expect 3955
-- $ mysql -h 127.0.0.1 -u app_user -p'Old2025pw'
SELECT CURRENT_USER();

-- [5] Reproduce · run as app_user · expect ERROR 3955
-- $ mysql -h 127.0.0.1 -u app_user -p'New2026pw'
SELECT CURRENT_USER();

-- [6] Fix · run as root
ALTER USER app_user ACCOUNT UNLOCK;

-- [7] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'New2026pw'
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 3955 (HY000): Access denied for user 'app_user'@'127.0.0.1'. Account is blocked for unlimited day(s) (unlimited day(s) remaining) due to 3 consecutive failed logins.
```

After the fix:

```
+----------------+
| CURRENT_USER() |
+----------------+
| app_user@%     |
+----------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 3955](https://errorfixlab.96ssg.com/en/mysql-3955/). Outputs are copied from the verification run, not written by hand.
