# MySQL ERROR 1524 (HY000): Plugin 'mysql_native_password' is not loaded

MySQL 8.4 ships with mysql_native_password disabled, so account statements that ask for it fail.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1524/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1524/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1524/)

## Causes

1. [CREATE USER ... IDENTIFIED WITH mysql_native_password (old script)](#1-create-user-native-password)
2. [ALTER USER ... IDENTIFIED WITH mysql_native_password (for an old client)](#2-alter-user-native-password)

## 1. CREATE USER ... IDENTIFIED WITH mysql_native_password (old script)
<a id="1-create-user-native-password"></a>

Running CREATE USER 'app_user'@'%' IDENTIFIED WITH mysql_native_password BY '...' failed with Plugin 'mysql_native_password' is not loaded, and no user was created.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1524 · CREATE USER ... IDENTIFIED WITH mysql_native_password (old script)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;

-- [2] Reproduce · run as root · expect ERROR 1524
CREATE USER 'app_user'@'%' IDENTIFIED WITH mysql_native_password BY 'App_Pw_2026';

-- [3] Check · run as root
SELECT plugin_name, plugin_status FROM information_schema.plugins WHERE plugin_name IN ('mysql_native_password', 'caching_sha2_password');

-- [4] Fix · run as root
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';
SELECT user, host, plugin FROM mysql.user WHERE user = 'app_user';

-- [5] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 1524 (HY000): Plugin 'mysql_native_password' is not loaded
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

## 2. ALTER USER ... IDENTIFIED WITH mysql_native_password (for an old client)
<a id="2-alter-user-native-password"></a>

A common workaround for old drivers is to switch an existing user to the old plugin. On 8.4 ALTER USER 'app_user'@'%' IDENTIFIED WITH mysql_native_password BY '...' failed with ERROR 1524.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1524 · ALTER USER ... IDENTIFIED WITH mysql_native_password (for an old client)
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE DATABASE shop;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'App_Pw_2026';
GRANT ALL ON shop.* TO 'app_user'@'%';

-- [2] Reproduce · run as root · expect ERROR 1524
ALTER USER 'app_user'@'%' IDENTIFIED WITH mysql_native_password BY 'App_Pw_2026';

-- [3] Fix · run as root
ALTER USER 'app_user'@'%' IDENTIFIED WITH caching_sha2_password BY 'App_Pw_2026';
SELECT user, host, plugin FROM mysql.user WHERE user = 'app_user';

-- [4] After the fix · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'App_Pw_2026' shop
SELECT CURRENT_USER();
```

Actual error output:

```
ERROR 1524 (HY000): Plugin 'mysql_native_password' is not loaded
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
Source: [ErrorFixLab — 1524](https://errorfixlab.96ssg.com/en/mysql-1524/). Outputs are copied from the verification run, not written by hand.
