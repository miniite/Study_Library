---
id: "TOOLS/Databricks/MS_Learn/21_Tables/history_schema"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/history-schema"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Table history schema and operation metrics

**Learn page, split into 3 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/tables/history-schema)

<!-- explainer:start -->
> **From Microsoft Learn** - Look up the columns DESCRIBE HISTORY returns for Delta Lake and Apache Iceberg tables, plus the operationParameters and operationMetrics values per operation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/history-schema](https://learn.microsoft.com/en-us/azure/databricks/tables/history-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `DESCRIBE HISTORY` command returns 14 columns for Apache Iceberg and Delta Lake tables that describe the history of table operations. Use this reference to interpret each column.

For guidance on retrieving table history, querying earlier table versions, and restoring a table, see [Work with table history](<../history/_index.md>).

## Sections (read in order)

1. [History schema](<01_History_schema.md>)
2. [Understanding `partitionBy` in operation parameters](<02_Understanding_partitionBy_in_opera.md>)
3. [Operation metrics](<03_Operation_metrics.md>)
