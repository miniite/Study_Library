---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/sync_tables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/sync-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serve lakehouse data with synced tables

**Learn page, split into 8 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/sync-tables)

<!-- explainer:start -->
> **From Microsoft Learn** - Serve lakehouse data through Lakebase for operational analytics and real-time applications
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/sync-tables](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/sync-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Synced tables let you serve lakehouse data through Lakebase Postgres. Unity Catalog tables sync into Postgres so applications can query lakehouse data directly with low latency. This process is commonly known as reverse ETL. The lakehouse is optimized for analytics and enrichment, while Lakebase is designed for operational workloads that require fast lookup-style queries and transactional consistency.

![Architecture diagram showing data flow from lakehouse to Lakebase to applications](<../../_media/reverse_etl_architecture_7814f9_524f2f.png>)

## Sections (read in order)

1. [What are synced tables? + How it works](<01_What_are_synced_tables_How_it_work.md>)
2. [Create a synced table](<02_Create_a_synced_table.md>)
3. [Schedule or trigger subsequent syncs](<03_Schedule_or_trigger_subsequent_syn.md>)
4. [Check sync status](<04_Check_sync_status.md>)
5. [Data types and compatibility](<05_Data_types_and_compatibility.md>)
6. [Capacity planning](<06_Capacity_planning.md>)
7. [Ownership and permissions](<07_Ownership_and_permissions.md>)
8. [Delete a synced table](<08_Delete_a_synced_table.md>)
