---
id: "TOOLS/Databricks/MS_Learn/21_Tables/tutorial_710484/01_Requirements_Set_up_sample_tables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/transactions/tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Coordinate transactions across tables - Requirements + Set up sample tables

[← overview](<_index.md>) · [Non-interactive transactions →](<02_Non_interactive_transactions.md>) · section 1/5 of [Tutorial: Coordinate transactions across tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Practice coordinating updates across multiple tables using transactions on Azure Databricks. Covers non-interactive (`BEGIN ATOMIC`) and interactive (`BEGIN TRANSACTION`) modes with hands-on examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/transactions/tutorial](https://learn.microsoft.com/en-us/azure/databricks/transactions/tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- **Environment**: Access to a Azure Databricks workspace.
- **Compute**: Supported compute types vary by transaction mode:
  - A classic or serverless [SQL warehouse](<../../18_Compute/sql_warehouse.md>) supports both transaction modes.
  - [Serverless compute](<../../18_Compute/serverless.md>) supports non-interactive transactions only.
  - Classic [clusters](<../../18_Compute/use_compute.md>) running Databricks Runtime 18.0 or above support non-interactive transactions only.
- **Privileges**: `CREATE TABLE` in a [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>) schema.

All tables written to in a multi-statement, multi-table transaction must:

- Be Unity Catalog managed tables (Delta or Iceberg)
- Have [Catalog commits](<../catalog_commits.md>) enabled

Create two sample tables in the [SQL Editor](<../../09_Data_warehousing/queries.md>) or a [notebook](<../../20_Notebooks/notebooks.md>). This tutorial uses the `main.default` schema. If you don't have `CREATE TABLE` permissions there, change the `USE CATALOG` and `USE SCHEMA` statements to a Unity Catalog schema where you do:

```sql
USE CATALOG main;
USE SCHEMA default;

-- Account data
CREATE TABLE IF NOT EXISTS sample_accounts (
  id INT,
  account_name STRING,
  balance DECIMAL(10,2)
) USING DELTA
TBLPROPERTIES (
  'delta.feature.catalogManaged' = 'supported'
);

-- Transaction records
CREATE TABLE IF NOT EXISTS sample_transactions (
  id INT,
  account_id INT,
  transaction_type STRING,
  amount DECIMAL(10,2)
) USING DELTA
TBLPROPERTIES (
  'delta.feature.catalogManaged' = 'supported'
);
```

Note

To enable transactions on an existing table, run:

```sql
ALTER TABLE <table_name> SET TBLPROPERTIES ('delta.feature.catalogManaged' = 'supported');
```

Insert sample data into both tables:

```sql
INSERT INTO sample_accounts VALUES
  (1, 'Alice', 1000.00),
  (2, 'Bob', 500.00);

INSERT INTO sample_transactions VALUES
  (1, 1, 'deposit', 100.00);
```

Verify the setup:

```sql
SELECT * FROM sample_accounts;
SELECT * FROM sample_transactions;
```

Output:

```
sample_accounts:
id	account_name	balance
1	  Alice	        1000.00
2	  Bob	          500.00

sample_transactions:
id	account_id	transaction_type	amount
1	           1	         deposit	100.00
```
