# MySQL ERROR 1059 (42000): Identifier name is too long

A table or constraint name is longer than MySQL's 64-character identifier limit.

Verified on **MySQL 8.4.13** (`mysql:8.4`) · 2026-11-30

Full write-up with explanations and FAQ: [English](https://errorfixlab.96ssg.com/en/mysql-1059/) · [한국어](https://errorfixlab.96ssg.com/ko/mysql-1059/) · [日本語](https://errorfixlab.96ssg.com/ja/mysql-1059/)

## Causes

1. [The table name is longer than 64 characters](#1-long-table-name)
2. [The constraint (foreign key) name is longer than 64 characters](#2-long-constraint-name)

## 1. The table name is longer than 64 characters
<a id="1-long-table-name"></a>

CREATE TABLE customer_order_shipping_address_history_for_internal_audit_2026_v2 (id INT PRIMARY KEY); failed with ERROR 1059. SELECT CHAR_LENGTH('customer_order_shipping_address_history_for_internal_audit_2026_v2') returned 66.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1059 · The table name is longer than 64 characters
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Reproduce · run as lab_a · expect ERROR 1059
CREATE TABLE customer_order_shipping_address_history_for_internal_audit_2026_v2 (id INT PRIMARY KEY);

-- [2] Check · run as lab_a
SELECT CHAR_LENGTH('customer_order_shipping_address_history_for_internal_audit_2026_v2') AS name_length;

-- [3] After the fix · run as lab_a · expect no error
CREATE TABLE cust_ship_addr_hist_audit_2026 (id INT PRIMARY KEY);
SHOW TABLES;
```

Actual error output:

```
ERROR 1059 (42000): Identifier name 'customer_order_shipping_address_history_for_internal_audit_2026_v2' is too long
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

+--------------------------------+
| Tables_in_lab_a                |
+--------------------------------+
| cust_ship_addr_hist_audit_2026 |
+--------------------------------+
1 row in set (0.00 sec)
```

## 2. The constraint (foreign key) name is longer than 64 characters
<a id="2-long-constraint-name"></a>

The table name itself was fine. The foreign key name fk_warehouse_inventory_transaction_line_items_txn_id_reference_constraint is 73 characters, and the whole CREATE TABLE failed with ERROR 1059 naming that constraint.

Script (each `-- [n]` step is a separate session, run as the user shown):

```sql
-- 1059 · The constraint (foreign key) name is longer than 64 characters
-- Reproduced and fixed on MySQL 8.4.13 · 2026-11-30
-- Each [n] step is a separate session: connect as the account shown and run it in order.

-- [1] Setup · run as lab_a
CREATE TABLE warehouse_inventory_transactions (id INT PRIMARY KEY);

-- [2] Reproduce · run as lab_a · expect ERROR 1059
CREATE TABLE warehouse_inventory_transaction_line_items (
  id INT PRIMARY KEY,
  txn_id INT,
  CONSTRAINT fk_warehouse_inventory_transaction_line_items_txn_id_reference_constraint FOREIGN KEY (txn_id) REFERENCES warehouse_inventory_transactions (id)
);

-- [3] Check · run as lab_a
SELECT CHAR_LENGTH('fk_warehouse_inventory_transaction_line_items_txn_id_reference_constraint') AS name_length;

-- [4] After the fix · run as lab_a · expect no error
CREATE TABLE warehouse_inventory_transaction_line_items (
  id INT PRIMARY KEY,
  txn_id INT,
  CONSTRAINT fk_wh_inv_line_txn FOREIGN KEY (txn_id) REFERENCES warehouse_inventory_transactions (id)
);
SELECT constraint_name FROM information_schema.table_constraints WHERE table_schema = 'lab_a' AND constraint_type = 'FOREIGN KEY';
```

Actual error output:

```
ERROR 1059 (42000): Identifier name 'fk_warehouse_inventory_transaction_line_items_txn_id_reference_constraint' is too long
```

After the fix:

```
Query OK, 0 rows affected (0.02 sec)

+--------------------+
| CONSTRAINT_NAME    |
+--------------------+
| fk_wh_inv_line_txn |
+--------------------+
1 row in set (0.00 sec)
```

---
Source: [ErrorFixLab — 1059](https://errorfixlab.96ssg.com/en/mysql-1059/). Outputs are copied from the verification run, not written by hand.
