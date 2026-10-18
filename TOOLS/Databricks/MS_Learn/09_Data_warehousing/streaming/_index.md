---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/streaming"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/streaming"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use standalone streaming tables

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/streaming)

<!-- explainer:start -->
> **From Microsoft Learn** - Create, refresh, and monitor standalone streaming tables with `CREATE OR REFRESH STREAMING TABLE`, including Auto Loader ingestion and AUTO CDC.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/streaming](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/streaming); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A standalone *streaming table* is a table registered to Unity Catalog with extra support for streaming or incremental data processing, defined outside of a Lakeflow pipeline. A pipeline is automatically created for each streaming table. You can use streaming tables for incremental data loading from Kafka and cloud object storage.

You can create and refresh standalone streaming tables from a Databricks SQL warehouse, or from a notebook running on serverless general compute. For details on the differences between the two compute options, see [Requirements for standalone pipelines](<../compute.md>).

To create and refresh standalone streaming tables with Python from a notebook, see [Use Python with standalone pipelines](<../using_python/_index.md>).

Note

To learn how to use Delta Lake tables as streaming sources and sinks, see [Delta Lake table streaming reads and writes](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/delta-lake).

## Sections (read in order)

1. [Requirements + Create streaming tables](<01_Requirements_Create_streaming_tabl.md>)
2. [Refresh a streaming table](<02_Refresh_a_streaming_table.md>)
3. [Control access to streaming tables](<03_Control_access_to_streaming_tables.md>)
4. [Permanently delete records from a streaming table](<04_Permanently_delete_records_from_a.md>)
5. [Monitor runs using query history](<05_Monitor_runs_using_query_history.md>)
