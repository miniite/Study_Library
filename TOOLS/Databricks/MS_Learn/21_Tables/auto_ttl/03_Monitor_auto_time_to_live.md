---
id: "TOOLS/Databricks/MS_Learn/21_Tables/auto_ttl/03_Monitor_auto_time_to_live"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/operations/auto-ttl"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic row deletion with auto time-to-live - Monitor auto time-to-live

[← Data lifecycle](<02_Data_lifecycle.md>) · [Limitations →](<04_Limitations.md>) · section 3/4 of [Automatic row deletion with auto time-to-live](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Use auto time-to-live to automatically delete rows from Unity Catalog managed tables after a configurable time period.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/operations/auto-ttl](https://learn.microsoft.com/en-us/azure/databricks/tables/operations/auto-ttl); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

With system tables you can verify auto time-to-live events, monitor costs, and set alerts for failures.

### System tables

Verify auto time-to-live events with the [predictive optimization system table](<../../25_Administration/predictive_optimization/_index.md>). Predictive optimization runs `DELETE` to remove expired rows, `VACUUM` to delete them from storage, and optionally `PURGE` for tables with deletion vectors enabled to create new files without deleted rows.

Run the following query to review auto time-to-live operations across all tables in the past 7 days:

```sql
WITH tables_with_deletes AS (
  SELECT DISTINCT catalog_name, schema_name, table_name
  FROM system.storage.predictive_optimization_operations_history
  WHERE
    operation_type = 'DELETE'
    AND timestampdiff(day, start_time, now()) < 7
)
SELECT hist.*
FROM system.storage.predictive_optimization_operations_history AS hist
INNER JOIN tables_with_deletes AS t
  ON hist.catalog_name = t.catalog_name
  AND hist.schema_name = t.schema_name
  AND hist.table_name = t.table_name
WHERE
  hist.operation_type IN ('DELETE', 'PURGE', 'VACUUM')
  AND timestampdiff(day, hist.start_time, now()) < 7
ORDER BY hist.start_time DESC;
```

### Set an alert for auto time-to-live failures

To receive notifications when auto time-to-live operations fail, create a Databricks SQL alert with a query that checks for failed operations in the predictive optimization system table. See [Databricks SQL alert](<../../09_Data_warehousing/alerts.md>) for instructions on how to create alerts, and [system tables documentation](<../../25_Administration/predictive_optimization/_index.md>) for query examples.

### Estimate auto time-to-live costs

Use the following query to see how many DBUs auto time-to-live operations consumed in the past 30 days:

```sql
WITH tables_with_deletes AS (
  SELECT DISTINCT table_name
  FROM system.storage.predictive_optimization_operations_history
  WHERE
    operation_type = 'DELETE'
    AND timestampdiff(day, start_time, now()) < 30
)
SELECT SUM(usage_quantity) AS total_estimated_dbu
FROM system.storage.predictive_optimization_operations_history AS hist
INNER JOIN tables_with_deletes AS t
  ON hist.table_name = t.table_name
WHERE
  hist.operation_type IN ('DELETE', 'PURGE', 'VACUUM')
  AND hist.usage_unit = 'ESTIMATED_DBU'
  AND timestampdiff(day, hist.start_time, now()) < 30;
```

### Review operations on a specific table

Use `DESCRIBE HISTORY` to see recent operations run on a specific table:

```sql
DESCRIBE HISTORY table_name;
```
