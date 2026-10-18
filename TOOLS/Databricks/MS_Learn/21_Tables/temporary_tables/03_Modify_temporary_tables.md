---
id: "TOOLS/Databricks/MS_Learn/21_Tables/temporary_tables/03_Modify_temporary_tables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/temporary-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Temporary tables in Databricks SQL and Databricks Runtime - Modify temporary tables

[← Query temporary tables](<02_Query_temporary_tables.md>) · [Storage and cleanup →](<04_Storage_and_cleanup.md>) · section 3/6 of [Temporary tables in Databricks SQL and Databricks Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Temporary tables in Databricks SQL and Databricks Runtime store session-scoped data without creating permanent catalog objects. Data persists for up to 7 days or until the session ends.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/temporary-tables](https://learn.microsoft.com/en-us/azure/databricks/tables/temporary-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can insert, update, and merge data into temporary tables using standard DML operations.

```sql
-- Insert data into a temporary table
INSERT INTO temp_customers VALUES (101, 'Jane Doe', 'jane@example.com');

-- Insert from a query
INSERT INTO temp_customers
SELECT id, name, email
FROM prod.customer.active_customers
WHERE region = 'US-WEST';

-- Update rows in a temporary table
UPDATE temp_recent_orders
SET amount = amount * 0.90
WHERE customer_id = 101;

-- Merge data into a temporary table
MERGE INTO temp_customers target
USING prod.customer.new_signups source
ON target.id = source.id
WHEN MATCHED THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *;
```

Note

`DELETE FROM` operations aren't supported for temporary tables. Use `MERGE INTO` with filtering conditions or recreate the table with filtered data instead.

## Drop temporary tables

Azure Databricks automatically drops temporary tables when your session ends. If you no longer need your temporary tables, you can explicitly drop them.

```sql
-- Drop a temporary table
DROP TEMP TABLE temp_customers;

-- Drop only if it exists
DROP TEMP TABLE IF EXISTS temp_recent_orders;
```

## Lifecycle and time limits

Temporary tables exist only within the Azure Databricks session where you create them. The maximum lifetime is seven days from session creation. Temporary tables become inaccessible when the session ends or after seven days, whichever comes first. These limits apply to notebooks, SQL Editor, jobs, and JDBC/ODBC sessions.
