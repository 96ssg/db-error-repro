# MySQL ERROR 1819 (HY000): Your password does not satisfy the current policy requirements

The validate_password check refused the new password. By default it wants 8 characters with a capital, a small letter, a digit and a special character.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2027-01-01

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1819/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1819/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1819/)

## Causes

1. [The password has no capital letter and no special character](#1-no-capital-or-special-character)
2. [A long passphrase in small letters only](#2-long-passphrase-still-refused)
3. [SET GLOBAL validate_password_policy, copied from a 5.7 guide](#3-underscore-name-from-old-guides)
4. [Policy is LOW, but the password is shorter than 8](#4-low-policy-still-needs-eight)
5. [It worked yesterday: the policy went back to MEDIUM after a restart](#5-policy-back-after-restart)
6. [The new password is the same as your login name](#6-password-same-as-login-name)
7. ['root' as the password of another account, with every rule lowered](#7-root-as-password-for-another-account)
8. [CREATE USER without any password](#8-account-created-without-password)
9. [A locked account that nobody will log in to](#9-locked-account-for-definer)
10. [CREATE USER used where a role was meant](#10-role-made-with-create-user)
11. [An install script: 1819 first, then 1410 on the GRANT](#11-setup-script-goes-on-to-grant)
12. [CREATE USER IF NOT EXISTS fails although the user exists](#12-if-not-exists-on-an-existing-account)
13. [Setting the same old password again](#13-old-weak-password-set-again)
14. [A normal user who tries to lower the policy](#14-not-allowed-to-change-the-policy)
15. [The shell removed part of the password at the $ sign](#15-dollar-sign-eaten-by-the-shell)
16. [The only special character was a backslash](#16-backslash-was-the-special-character)
17. [Korean letters in the password](#17-hangul-counts-as-what)
18. [The server asks for more than the default](#18-stricter-counts-than-default)
19. [Policy STRONG: the password contains a listed word](#19-word-from-the-dictionary-file)
20. [The old plugin is installed, so the name with a dot does not exist](#20-old-plugin-and-dotted-name)
21. [Plugin and component are both installed, and you changed the wrong one](#21-plugin-and-component-both-on)

## 1. The password has no capital letter and no special character
<a id="1-no-capital-or-special-character"></a>

shop1234 is 8 characters long with letters and a digit, which many sites accept. MEDIUM also wants one capital and one special character.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1819 · The password has no capital letter and no special character
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
INSTALL COMPONENT 'file://component_validate_password';

-- [2] Reproduce · run as root · expect ERROR 1819
CREATE USER 'app_user'@'%' IDENTIFIED BY 'shop1234';

-- [3] Check the cause · run as root
SHOW VARIABLES LIKE 'validate_password%';
SELECT VALIDATE_PASSWORD_STRENGTH('shop1234') AS `shop1234`,
       VALIDATE_PASSWORD_STRENGTH('Shop_1234_db') AS `Shop_1234_db`;

-- [4] Fix: run the corrected statement · run as root · expect no error
CREATE USER 'app_user'@'%' IDENTIFIED BY 'Shop_1234_db';
```

Actual error output:

```
ERROR 1819 (HY000): Your password does not satisfy the current policy requirements
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
```

## 2. A long passphrase in small letters only
<a id="2-long-passphrase-still-refused"></a>

correct horse battery staple has 28 characters, but length does not make up for a missing capital or digit.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1819 · A long passphrase in small letters only
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
INSTALL COMPONENT 'file://component_validate_password';

-- [2] Reproduce · run as root · expect ERROR 1819
CREATE USER 'app_user'@'%' IDENTIFIED BY 'correct horse battery staple';

-- [3] Check the cause · run as root
SELECT CHAR_LENGTH('correct horse battery staple') AS len,
       VALIDATE_PASSWORD_STRENGTH('correct horse battery staple') AS lower_only,
       VALIDATE_PASSWORD_STRENGTH('Correct horse battery staple 7') AS with_capital_and_digit;

-- [4] Fix: run the corrected statement · run as root · expect no error
CREATE USER 'app_user'@'%' IDENTIFIED BY 'Correct horse battery staple 7';
```

Actual error output:

```
ERROR 1819 (HY000): Your password does not satisfy the current policy requirements
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
```

## 3. SET GLOBAL validate_password_policy, copied from a 5.7 guide
<a id="3-underscore-name-from-old-guides"></a>

The first line failed with ERROR 1193, so the policy never changed and CREATE USER was refused as before. In the 8.x component the name has a dot, not an underscore.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1819 · SET GLOBAL validate_password_policy, copied from a 5.7 guide
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
INSTALL COMPONENT 'file://component_validate_password';

-- [2] Reproduce · run as root · expect ERROR 1819
SET GLOBAL validate_password_policy = LOW;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'shop1234';

-- [3] Check the cause · run as root
SHOW VARIABLES LIKE 'validate%policy';

-- [4] Fix · run as root
SET GLOBAL validate_password.policy = LOW;

-- [5] After the fix · run as root · expect no error
CREATE USER 'app_user'@'%' IDENTIFIED BY 'shop1234';
```

Actual error output:

```
ERROR 1193 (HY000): Unknown system variable 'validate_password_policy'
ERROR 1819 (HY000): Your password does not satisfy the current policy requirements
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
```

## 4. Policy is LOW, but the password is shorter than 8
<a id="4-low-policy-still-needs-eight"></a>

LOW drops the rules about kinds of characters. It keeps the length rule, so 1234 is still refused.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1819 · Policy is LOW, but the password is shorter than 8
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
INSTALL COMPONENT 'file://component_validate_password';
SET GLOBAL validate_password.policy = LOW;

-- [2] Reproduce · run as root · expect ERROR 1819
CREATE USER 'dev'@'%' IDENTIFIED BY '1234';

-- [3] Check the cause · run as root
SELECT @@validate_password.policy AS policy, @@validate_password.length AS min_length,
       CHAR_LENGTH('1234') AS password_length;

-- [4] Fix · run as root
SET GLOBAL validate_password.length = 4;
SELECT @@validate_password.length AS min_length;

-- [5] After the fix · run as root · expect no error
CREATE USER 'dev'@'%' IDENTIFIED BY '1234';
```

Actual error output:

```
ERROR 1819 (HY000): Your password does not satisfy the current policy requirements
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
```

## 5. It worked yesterday: the policy went back to MEDIUM after a restart
<a id="5-policy-back-after-restart"></a>

SET GLOBAL lasts until the server stops. dev1 was created under LOW; after the restart the same kind of password was refused for dev2.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1819 · It worked yesterday: the policy went back to MEDIUM after a restart
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
INSTALL COMPONENT 'file://component_validate_password';
SET GLOBAL validate_password.policy = LOW;
CREATE USER 'dev1'@'%' IDENTIFIED BY 'devpass01';
-- The database server was restarted after this step.

-- [2] Reproduce · run as root · expect ERROR 1819
CREATE USER 'dev2'@'%' IDENTIFIED BY 'devpass02';

-- [3] Check the cause · run as root
SELECT @@validate_password.policy AS policy;
SELECT variable_name, variable_value
  FROM performance_schema.persisted_variables
 WHERE variable_name LIKE 'validate_password%';

-- [4] Fix · run as root
SET PERSIST validate_password.policy = LOW;
-- The database server was restarted after this step.

-- [5] After the fix · run as root · expect no error
CREATE USER 'dev2'@'%' IDENTIFIED BY 'devpass02';
```

Actual error output:

```
ERROR 1819 (HY000): Your password does not satisfy the current policy requirements
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
```

## 6. The new password is the same as your login name
<a id="6-password-same-as-login-name"></a>

Shop_App1 has all four kinds of character, but it is also the name of the logged-in user. That is refused whatever the characters are.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1819 · The new password is the same as your login name
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
INSTALL COMPONENT 'file://component_validate_password';
CREATE USER 'Shop_App1'@'%' IDENTIFIED BY 'Start_2026!';

-- [2] Reproduce · run as Shop_App1 · expect ERROR 1819
-- $ mysql -h 127.0.0.1 -u Shop_App1 -p'Start_2026!'
ALTER USER USER() IDENTIFIED BY 'Shop_App1';

-- [3] Check the cause · run as Shop_App1
-- $ mysql -h 127.0.0.1 -u Shop_App1 -p'Start_2026!'
SELECT USER(),
       VALIDATE_PASSWORD_STRENGTH('Shop_App1') AS same_as_name,
       VALIDATE_PASSWORD_STRENGTH('1ppA_pohS') AS name_reversed,
       VALIDATE_PASSWORD_STRENGTH('Shop_App1_77') AS name_plus_more;

-- [4] Fix: run the corrected statement · run as Shop_App1 · expect no error
-- $ mysql -h 127.0.0.1 -u Shop_App1 -p'Start_2026!'
ALTER USER USER() IDENTIFIED BY 'Blue_Kite_77!';
```

Actual error output:

```
ERROR 1819 (HY000): Your password does not satisfy the current policy requirements
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
```

## 7. 'root' as the password of another account, with every rule lowered
<a id="7-root-as-password-for-another-account"></a>

Policy LOW and length 4, yet root is refused for the new user dev. The check compares the password with the account running the statement, here root, not with the account being created.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1819 · 'root' as the password of another account, with every rule lowered
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
INSTALL COMPONENT 'file://component_validate_password';
SET GLOBAL validate_password.policy = LOW;
SET GLOBAL validate_password.length = 4;

-- [2] Reproduce · run as root · expect ERROR 1819
CREATE USER 'dev'@'%' IDENTIFIED BY 'root';

-- [3] Check the cause · run as root
SELECT USER(), @@validate_password.check_user_name AS check_user_name;
SELECT VALIDATE_PASSWORD_STRENGTH('root') AS `root`,
       VALIDATE_PASSWORD_STRENGTH('toor') AS `toor`,
       VALIDATE_PASSWORD_STRENGTH('kite') AS `kite`;

-- [4] Fix: run the corrected statement · run as root · expect no error
CREATE USER 'dev'@'%' IDENTIFIED BY 'kite';
```

Actual error output:

```
ERROR 1819 (HY000): Your password does not satisfy the current policy requirements
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
```

## 8. CREATE USER without any password
<a id="8-account-created-without-password"></a>

CREATE USER 'batch'@'localhost'; works on a server without the check. With it, no password means an empty password, and that is refused.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1819 · CREATE USER without any password
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
INSTALL COMPONENT 'file://component_validate_password';

-- [2] Reproduce · run as root · expect ERROR 1819
CREATE USER 'batch'@'localhost';

-- [3] Check the cause · run as root
SELECT VALIDATE_PASSWORD_STRENGTH('') AS empty_password,
       @@validate_password.policy AS policy;

-- [4] Fix: run the corrected statement · run as root · expect no error
CREATE USER 'batch'@'localhost' IDENTIFIED BY 'Night_Batch_26';
```

Actual error output:

```
ERROR 1819 (HY000): Your password does not satisfy the current policy requirements
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)
```

## 9. A locked account that nobody will log in to
<a id="9-locked-account-for-definer"></a>

An account that only owns views and procedures is often made with ACCOUNT LOCK and no password. The lock does not skip the password check.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1819 · A locked account that nobody will log in to
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
INSTALL COMPONENT 'file://component_validate_password';

-- [2] Reproduce · run as root · expect ERROR 1819
CREATE USER 'shop_owner'@'localhost' ACCOUNT LOCK;

-- [3] Check the cause · run as root
SELECT COUNT(*) AS shop_owner_exists FROM mysql.user WHERE user = 'shop_owner';

-- [4] Fix: run the corrected statement · run as root · expect no error
CREATE USER 'shop_owner'@'localhost' IDENTIFIED BY RANDOM PASSWORD ACCOUNT LOCK;
SELECT user, host, account_locked FROM mysql.user WHERE user = 'shop_owner';
```

Actual error output:

```
ERROR 1819 (HY000): Your password does not satisfy the current policy requirements
```

After the fix:

```
+------------+-----------+----------------------+-------------+
| user       | host      | generated password   | auth_factor |
+------------+-----------+----------------------+-------------+
| shop_owner | localhost | 4ulewpQeVA17;X+*eL35 |           1 |
+------------+-----------+----------------------+-------------+
1 row in set (0.00 sec)

+------------+-----------+----------------+
| user       | host      | account_locked |
+------------+-----------+----------------+
| shop_owner | localhost | Y              |
+------------+-----------+----------------+
1 row in set (0.00 sec)
```

## 10. CREATE USER used where a role was meant
<a id="10-role-made-with-create-user"></a>

shop_read was meant as a bundle of privileges. As a user it needs a password, so it fails with 1819 and the GRANT after it fails with 1410.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1819 · CREATE USER used where a role was meant
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
INSTALL COMPONENT 'file://component_validate_password';
CREATE DATABASE shop;

-- [2] Reproduce · run as root · expect ERROR 1819
CREATE USER 'shop_read';
GRANT SELECT ON shop.* TO 'shop_read';

-- [3] Check the cause · run as root
SELECT COUNT(*) AS shop_read_exists FROM mysql.user WHERE user = 'shop_read';

-- [4] Fix: run the corrected statement · run as root · expect no error
CREATE ROLE 'shop_read';
GRANT SELECT ON shop.* TO 'shop_read';
SHOW GRANTS FOR 'shop_read';
```

Actual error output:

```
ERROR 1819 (HY000): Your password does not satisfy the current policy requirements
ERROR 1410 (42000): You are not allowed to create a user with GRANT
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)

Query OK, 0 rows affected (0.00 sec)

+---------------------------------------------+
| Grants for shop_read@%                      |
+---------------------------------------------+
| GRANT USAGE ON *.* TO `shop_read`@`%`       |
| GRANT SELECT ON `shop`.* TO `shop_read`@`%` |
+---------------------------------------------+
2 rows in set (0.00 sec)
```

## 11. An install script: 1819 first, then 1410 on the GRANT
<a id="11-setup-script-goes-on-to-grant"></a>

The script creates wp with the password wordpress and then grants rights. Only the last error tends to be noticed, and it talks about GRANT.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1819 · An install script: 1819 first, then 1410 on the GRANT
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
INSTALL COMPONENT 'file://component_validate_password';
CREATE DATABASE wordpress;

-- [2] Reproduce · run as root · expect ERROR 1819
CREATE USER 'wp'@'localhost' IDENTIFIED BY 'wordpress';
GRANT ALL ON wordpress.* TO 'wp'@'localhost';

-- [3] Check the cause · run as root
SELECT user, host FROM mysql.user WHERE user = 'wp';
SELECT VALIDATE_PASSWORD_STRENGTH('wordpress') AS `wordpress`;

-- [4] Fix: run the corrected statement · run as root · expect no error
CREATE USER 'wp'@'localhost' IDENTIFIED BY 'Blog_Key_2026';
GRANT ALL ON wordpress.* TO 'wp'@'localhost';
SHOW GRANTS FOR 'wp'@'localhost';
```

Actual error output:

```
ERROR 1819 (HY000): Your password does not satisfy the current policy requirements
ERROR 1410 (42000): You are not allowed to create a user with GRANT
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected, 1 warning (0.01 sec)

+-----------------------------------------------------------+
| Grants for wp@localhost                                   |
+-----------------------------------------------------------+
| GRANT USAGE ON *.* TO `wp`@`localhost`                    |
| GRANT ALL PRIVILEGES ON `wordpress`.* TO `wp`@`localhost` |
+-----------------------------------------------------------+
2 rows in set (0.00 sec)
```

## 12. CREATE USER IF NOT EXISTS fails although the user exists
<a id="12-if-not-exists-on-an-existing-account"></a>

The account was made before the check was installed. When the deploy script runs again, the password is checked before MySQL decides there is nothing to create.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1819 · CREATE USER IF NOT EXISTS fails although the user exists
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER 'app_user'@'%' IDENTIFIED BY 'shop1234';
INSTALL COMPONENT 'file://component_validate_password';

-- [2] Reproduce · run as root · expect ERROR 1819
CREATE USER IF NOT EXISTS 'app_user'@'%' IDENTIFIED BY 'shop1234';

-- [3] Check the cause · run as root
SELECT user, host, password_last_changed IS NOT NULL AS has_password
  FROM mysql.user WHERE user = 'app_user';
SELECT VALIDATE_PASSWORD_STRENGTH('shop1234') AS `shop1234`;

-- [4] Fix: run the corrected statement · run as root · expect no error
CREATE USER IF NOT EXISTS 'app_user'@'%' IDENTIFIED BY 'Shop_1234_db';
SHOW WARNINGS;
ALTER USER 'app_user'@'%' IDENTIFIED BY 'Shop_1234_db';
```

Actual error output:

```
ERROR 1819 (HY000): Your password does not satisfy the current policy requirements
```

After the fix:

```
Query OK, 0 rows affected, 1 warning (0.00 sec)

+-------+------+-------------------------------------------------+
| Level | Code | Message                                         |
+-------+------+-------------------------------------------------+
| Note  | 3163 | Authorization ID 'app_user'@'%' already exists. |
+-------+------+-------------------------------------------------+
1 row in set (0.00 sec)

Query OK, 0 rows affected (0.01 sec)
```

## 13. Setting the same old password again
<a id="13-old-weak-password-set-again"></a>

shop1234 was set before the check existed, and logging in with it still works. Setting it again, for example to renew it, is treated as a new password and refused.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1819 · Setting the same old password again
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
CREATE USER 'app_user'@'%' IDENTIFIED BY 'shop1234';
INSTALL COMPONENT 'file://component_validate_password';

-- [2] Setup · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'shop1234'
SELECT 'login still works' AS result;

-- [3] Reproduce · run as app_user · expect ERROR 1819
-- $ mysql -h 127.0.0.1 -u app_user -p'shop1234'
ALTER USER USER() IDENTIFIED BY 'shop1234';

-- [4] Check the cause · run as root
SELECT VALIDATE_PASSWORD_STRENGTH('shop1234') AS `shop1234`;
SELECT user, password_last_changed < NOW() AS set_earlier FROM mysql.user WHERE user = 'app_user';

-- [5] Fix: run the corrected statement · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'shop1234'
ALTER USER USER() IDENTIFIED BY 'Shop_1234_db';
```

Actual error output:

```
ERROR 1819 (HY000): Your password does not satisfy the current policy requirements
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)
```

## 14. A normal user who tries to lower the policy
<a id="14-not-allowed-to-change-the-policy"></a>

app_user tried to switch the policy to LOW first. That gave ERROR 1227, and then the password was refused with 1819.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1819 · A normal user who tries to lower the policy
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
INSTALL COMPONENT 'file://component_validate_password';
CREATE USER 'app_user'@'%' IDENTIFIED BY 'Start_2026!';

-- [2] Reproduce · run as app_user · expect ERROR 1819
-- $ mysql -h 127.0.0.1 -u app_user -p'Start_2026!'
SET GLOBAL validate_password.policy = LOW;
ALTER USER USER() IDENTIFIED BY 'summer2027';

-- [3] Check the cause · run as app_user
-- $ mysql -h 127.0.0.1 -u app_user -p'Start_2026!'
SHOW GRANTS;
SELECT @@validate_password.policy AS policy,
       VALIDATE_PASSWORD_STRENGTH('summer2027') AS `summer2027`,
       VALIDATE_PASSWORD_STRENGTH('Summer-2027') AS `Summer-2027`;

-- [4] Fix: run the corrected statement · run as app_user · expect no error
-- $ mysql -h 127.0.0.1 -u app_user -p'Start_2026!'
ALTER USER USER() IDENTIFIED BY 'Summer-2027';
```

Actual error output:

```
ERROR 1227 (42000): Access denied; you need (at least one of) the SUPER or SYSTEM_VARIABLES_ADMIN privilege(s) for this operation
ERROR 1819 (HY000): Your password does not satisfy the current policy requirements
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)
```

## 15. The shell removed part of the password at the $ sign
<a id="15-dollar-sign-eaten-by-the-shell"></a>

Shop$App2026 is a fine password, but inside double quotes the shell replaces $App2026 with an empty variable before MySQL sees it.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1819 · The shell removed part of the password at the $ sign
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
INSTALL COMPONENT 'file://component_validate_password';
CREATE USER 'dba'@'%' IDENTIFIED BY 'Dba_Start_2026';
GRANT CREATE USER ON *.* TO 'dba'@'%';

-- [2] Reproduce · run as root · expect ERROR 1819
\! MYSQL_PWD=Dba_Start_2026 mysql -h 127.0.0.1 -u dba -e "CREATE USER 'app_user'@'%' IDENTIFIED BY 'Shop$App2026'"

-- [3] Check the cause · run as root
\! echo "CREATE USER 'app_user'@'%' IDENTIFIED BY 'Shop$App2026'"

-- [4] Fix: run the corrected statement · run as root · expect no error
\! MYSQL_PWD=Dba_Start_2026 mysql -h 127.0.0.1 -u dba -e 'CREATE USER "app_user"@"%" IDENTIFIED BY "Shop$App2026"'
\! MYSQL_PWD='Shop$App2026' mysql -h 127.0.0.1 -u app_user -t -e 'SELECT USER()'
```

Actual error output:

```
ERROR 1819 (HY000): Your password does not satisfy the current policy requirements
```

After the fix:

```
+--------------------+
| USER()             |
+--------------------+
| app_user@127.0.0.1 |
+--------------------+
```

## 16. The only special character was a backslash
<a id="16-backslash-was-the-special-character"></a>

In a MySQL string a backslash starts an escape. 'Shop\2026' becomes Shop2026, which has no special character left.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1819 · The only special character was a backslash
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
INSTALL COMPONENT 'file://component_validate_password';

-- [2] Reproduce · run as root · expect ERROR 1819
CREATE USER 'app_user'@'%' IDENTIFIED BY 'Shop\2026';

-- [3] Check the cause · run as root
SELECT 'Shop\2026' AS what_mysql_sees,
       VALIDATE_PASSWORD_STRENGTH('Shop\2026') AS one_backslash,
       VALIDATE_PASSWORD_STRENGTH('Shop\\2026') AS two_backslashes;

-- [4] Fix: run the corrected statement · run as root · expect no error
CREATE USER 'app_user'@'%' IDENTIFIED BY 'Shop\\2026';
```

Actual error output:

```
ERROR 1819 (HY000): Your password does not satisfy the current policy requirements
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)
```

## 17. Korean letters in the password
<a id="17-hangul-counts-as-what"></a>

비밀번호2026쇼핑몰 has 11 characters. Hangul counts toward the length, but not as a capital, a small letter or a special character.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1819 · Korean letters in the password
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
INSTALL COMPONENT 'file://component_validate_password';

-- [2] Reproduce · run as root · expect ERROR 1819
CREATE USER 'app_user'@'%' IDENTIFIED BY '비밀번호2026쇼핑몰';

-- [3] Check the cause · run as root
SELECT CHAR_LENGTH('비밀번호2026쇼핑몰') AS len,
       VALIDATE_PASSWORD_STRENGTH('비밀번호2026쇼핑몰') AS hangul_digits,
       VALIDATE_PASSWORD_STRENGTH('비밀번호2026쇼핑몰Aa') AS plus_letters,
       VALIDATE_PASSWORD_STRENGTH('비밀번호2026쇼핑몰Aa!') AS plus_letters_and_mark;

-- [4] Fix: run the corrected statement · run as root · expect no error
CREATE USER 'app_user'@'%' IDENTIFIED BY '비밀번호2026쇼핑몰Aa!';
```

Actual error output:

```
ERROR 1819 (HY000): Your password does not satisfy the current policy requirements
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
```

## 18. The server asks for more than the default
<a id="18-stricter-counts-than-default"></a>

Shop1234shopdb! would pass the default rules. This server wants 12 characters and two special ones.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1819 · The server asks for more than the default
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
INSTALL COMPONENT 'file://component_validate_password';
SET GLOBAL validate_password.length = 12;
SET GLOBAL validate_password.special_char_count = 2;

-- [2] Reproduce · run as root · expect ERROR 1819
CREATE USER 'app_user'@'%' IDENTIFIED BY 'Shop1234shopdb!';

-- [3] Check the cause · run as root
SHOW VARIABLES LIKE 'validate_password%';
SELECT VALIDATE_PASSWORD_STRENGTH('Shop1234shopdb!') AS `Shop1234shopdb!`,
       VALIDATE_PASSWORD_STRENGTH('Shop1234-shopdb!') AS `Shop1234-shopdb!`;

-- [4] Fix: run the corrected statement · run as root · expect no error
CREATE USER 'app_user'@'%' IDENTIFIED BY 'Shop1234-shopdb!';
```

Actual error output:

```
ERROR 1819 (HY000): Your password does not satisfy the current policy requirements
```

After the fix:

```
Query OK, 0 rows affected (0.00 sec)
```

## 19. Policy STRONG: the password contains a listed word
<a id="19-word-from-the-dictionary-file"></a>

Welcome_2026! has every kind of character. STRONG also compares it with a word file, and welcome is in it. Capitals make no difference.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1819 · Policy STRONG: the password contains a listed word
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
\! (echo welcome && echo company && echo shop) > /tmp/shop_words.txt
INSTALL COMPONENT 'file://component_validate_password';
SET GLOBAL validate_password.dictionary_file = '/tmp/shop_words.txt';
SET GLOBAL validate_password.policy = STRONG;

-- [2] Reproduce · run as root · expect ERROR 1819
CREATE USER 'app_user'@'%' IDENTIFIED BY 'Welcome_2026!';

-- [3] Check the cause · run as root
SELECT @@validate_password.policy AS policy, @@validate_password.dictionary_file AS dictionary_file;
SHOW STATUS LIKE 'validate_password%words_count';
SELECT VALIDATE_PASSWORD_STRENGTH('Welcome_2026!') AS `Welcome_2026!`,
       VALIDATE_PASSWORD_STRENGTH('Blue_Kite_77!') AS `Blue_Kite_77!`;

-- [4] Fix: run the corrected statement · run as root · expect no error
CREATE USER 'app_user'@'%' IDENTIFIED BY 'Blue_Kite_77!';
```

Actual error output:

```
ERROR 1819 (HY000): Your password does not satisfy the current policy requirements
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
```

## 20. The old plugin is installed, so the name with a dot does not exist
<a id="20-old-plugin-and-dotted-name"></a>

The reverse of cause 3. This server runs the older validate_password plugin, as an upgraded 5.7 server may, and the dotted name gives ERROR 1193.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1819 · The old plugin is installed, so the name with a dot does not exist
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
INSTALL PLUGIN validate_password SONAME 'validate_password.so';

-- [2] Reproduce · run as root · expect ERROR 1819
SET GLOBAL validate_password.policy = LOW;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'shop1234';

-- [3] Check the cause · run as root
SELECT plugin_name, plugin_status FROM information_schema.plugins
 WHERE plugin_name = 'validate_password';
SELECT component_urn FROM mysql.component;
SHOW VARIABLES LIKE 'validate%policy';

-- [4] Fix · run as root
SET GLOBAL validate_password_policy = LOW;

-- [5] After the fix · run as root · expect no error
CREATE USER 'app_user'@'%' IDENTIFIED BY 'shop1234';
```

Actual error output:

```
ERROR 1193 (HY000): Unknown system variable 'validate_password.policy'
ERROR 1819 (HY000): Your password does not satisfy the current policy requirements
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
```

## 21. Plugin and component are both installed, and you changed the wrong one
<a id="21-plugin-and-component-both-on"></a>

SET GLOBAL validate_password_policy = LOW returned Query OK, and the password was still refused. That setting belongs to the old plugin. The component decided.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1819 · Plugin and component are both installed, and you changed the wrong one
-- Reproduced and fixed on MySQL 8.4.13 · 2027-01-01
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as root
INSTALL PLUGIN validate_password SONAME 'validate_password.so';
INSTALL COMPONENT 'file://component_validate_password';

-- [2] Reproduce · run as root · expect ERROR 1819
SET GLOBAL validate_password_policy = LOW;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'shop1234';

-- [3] Check the cause · run as root
SHOW VARIABLES LIKE 'validate%policy';

-- [4] Fix · run as root
UNINSTALL PLUGIN validate_password;
SET GLOBAL validate_password.policy = LOW;
SHOW VARIABLES LIKE 'validate%policy';

-- [5] After the fix · run as root · expect no error
CREATE USER 'app_user'@'%' IDENTIFIED BY 'shop1234';
```

Actual error output:

```
Query OK, 0 rows affected (0.00 sec)

ERROR 1819 (HY000): Your password does not satisfy the current policy requirements
```

After the fix:

```
Query OK, 0 rows affected (0.01 sec)
```

---
Source: [ErrorFixLab — 1819](https://errorfixlab.96ssg.com/en/mysql-1819/). Outputs are copied from the verification run, not written by hand.
