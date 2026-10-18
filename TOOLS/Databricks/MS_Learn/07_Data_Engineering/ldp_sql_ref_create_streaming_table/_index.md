---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/ldp_sql_ref_create_streaming_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-streaming-table"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE STREAMING TABLE (pipelines)

**Learn page, split into 4 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-streaming-table)

<!-- explainer:start -->
> **From Microsoft Learn** - Create a streaming table in Lakeflow pipelines SQL with the `CREATE STREAMING TABLE` statement, backed by a pipeline for incremental data processing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-streaming-table](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-streaming-table); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A *[streaming table](<../streaming_tables.md>)* is a table with support for streaming or incremental data processing. Streaming tables are backed by pipelines. Each time an streaming table is refreshed, data added to the source tables is appended to the streaming table. You can refresh streaming tables manually or on a schedule.

To learn more about how to perform or schedule refreshes, see [Run a pipeline update](<../updates/_index.md>).

## Sections (read in order)

1. [Syntax](<01_Syntax.md>)
2. [Parameters](<02_Parameters.md>)
3. [Required permissions](<03_Required_permissions.md>)
4. [Examples](<04_Examples.md>)
