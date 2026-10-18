---
id: "TOOLS/Databricks/MS_Learn/21_Tables/temporary_tables/01_When_to_use_temporary_tables_Creat"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/temporary-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Temporary tables in Databricks SQL and Databricks Runtime - When to use temporary tables + Create or replace a temporary table

[← overview](<_index.md>) · [Query temporary tables →](<02_Query_temporary_tables.md>) · section 1/6 of [Temporary tables in Databricks SQL and Databricks Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Temporary tables in Databricks SQL and Databricks Runtime store session-scoped data without creating permanent catalog objects. Data persists for up to 7 days or until the session ends.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/temporary-tables](https://learn.microsoft.com/en-us/azure/databricks/tables/temporary-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## When to use temporary tables

Use temporary tables when you need to:

- Store short-lived intermediate data during exploratory analysis or workflow development.
- Reuse query results across multiple operations within the same session.
- Use a table-like interface without adding objects to your catalog namespace.

If your data needs to persist beyond the current session or must be shared with other users or jobs, use a permanent Unity Catalog table instead. See [Unity Catalog managed tables for Delta Lake and Apache Iceberg](<../managed/_index.md>).

Create a temporary table using `CREATE TEMPORARY TABLE` or `CREATE TEMP TABLE` syntax. You can create an empty table with a defined schema or create a table from query results.

Replace a temporary table using `[CREATE OR] REPLACE TEMPORARY TABLE` or `[CREATE OR] REPLACE TEMP TABLE`. `CREATE OR` is optional. When specified, the command creates a new temporary table if a temporary table with the same name does not exist.

```sql
-- Create an empty temporary table with a defined schema
CREATE TEMPORARY TABLE temp_customers (
  id INT,
  name STRING
);

-- Replace the temporary table with a new defined schema
REPLACE TEMP TABLE temp_customers (
  id INT,
  name STRING,
  email STRING
);

-- Create or replace a temporary table from query results
CREATE OR REPLACE TEMP TABLE temp_recent_orders AS
SELECT order_id, customer_id, order_date, amount
FROM prod.sales.orders
WHERE order_date >= current_date() - INTERVAL 30 DAYS;

-- Create a temporary table using VALUES clause
CREATE TEMP TABLE temp_test_data AS
VALUES
  (9001, 101, 50.00),
  (9002, 204, 75.00),
  (9003, 101, 25.00)
AS t(order_id, customer_id, amount);
```

Note

- Don't specify the `USING` clause when creating temporary tables. Temporary tables use the Delta Lake format by default, and explicitly specifying a format causes an error.
- To `REPLACE` a temporary table, `TEMPORARY` or `TEMP` keyword must be specified. Without the `TEMPORARY` keyword, `REPLACE` only replaces a permanent table.
