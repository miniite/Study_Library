---
id: "TOOLS/Databricks/MS_Learn/21_Tables/temporary_tables/02_Query_temporary_tables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/temporary-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Temporary tables in Databricks SQL and Databricks Runtime - Query temporary tables

[← When to use temporary tables + Create or replace a temporary table](<01_When_to_use_temporary_tables_Creat.md>) · [Modify temporary tables →](<03_Modify_temporary_tables.md>) · section 2/6 of [Temporary tables in Databricks SQL and Databricks Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Temporary tables in Databricks SQL and Databricks Runtime store session-scoped data without creating permanent catalog objects. Data persists for up to 7 days or until the session ends.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/temporary-tables](https://learn.microsoft.com/en-us/azure/databricks/tables/temporary-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Reference temporary tables using only the table name. Don't specify a catalog or schema.

```sql
-- Query a temporary table
SELECT * FROM temp_customers;

-- Join temporary tables with permanent tables
SELECT
  c.name,
  o.order_id,
  o.amount
FROM temp_customers c
INNER JOIN temp_recent_orders o
  ON c.id = o.customer_id;
```

When you reference a table using only the table name, Azure Databricks searches in the following order:

1. Temporary tables in the current session
2. Permanent tables in the current schema

If you create a temporary table with the same name as an existing permanent table, the temporary table takes precedence within your session. To explicitly reference a permanent table that has the same name as a temporary table, use a fully qualified name in the three-level namespace:

```sql
-- References temporary table (if it exists)
SELECT * FROM customers;

-- Explicitly references permanent table
SELECT * FROM prod.sales.customers;
```

For more information about name resolution in Azure Databricks, see [Name resolution](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-name-resolution).
