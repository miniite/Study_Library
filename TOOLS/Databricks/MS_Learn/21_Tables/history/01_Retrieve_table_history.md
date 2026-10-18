---
id: "TOOLS/Databricks/MS_Learn/21_Tables/history/01_Retrieve_table_history"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/history"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with table history - Retrieve table history

[← overview](<_index.md>) · [Identify the type of `OPTIMIZE` operation →](<02_Identify_the_type_of_OPTIMIZE_oper.md>) · section 1/5 of [Work with table history](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Audit every write to a Delta Lake or Apache Iceberg table with DESCRIBE HISTORY, query earlier versions with time travel, and restore a table to a past state.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/history](https://learn.microsoft.com/en-us/azure/databricks/tables/history); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Run the `DESCRIBE HISTORY` command to retrieve information including the operations, user, and timestamp for each write to a table. The operations are returned in reverse chronological order.

For the columns that `DESCRIBE HISTORY` returns, the values in the `operationParameters` column, and the per-operation metrics in the `operationMetrics` column, see [Table history schema and operation metrics](<../history_schema/_index.md>).

Table history retention is determined by the table setting `logRetentionDuration`, which is 30 days by default.

Note

Time travel and table history are controlled by different retention thresholds. See [Time travel](#time-travel).

```sql
DESCRIBE HISTORY table_name       -- get the full history of the table

DESCRIBE HISTORY table_name LIMIT 1  -- get the last operation only
```

For Spark SQL syntax details, see [DESCRIBE HISTORY](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-describe-history).

For Scala, Java, and Python syntax details, see the [Delta Lake API documentation](<../delta/_index.md>).

[Catalog Explorer](<../../06_Data_guides/catalog_explorer.md>) shows table history visually on the **History** tab.
