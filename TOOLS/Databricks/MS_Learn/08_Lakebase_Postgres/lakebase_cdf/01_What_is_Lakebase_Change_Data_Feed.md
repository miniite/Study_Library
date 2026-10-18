---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/lakebase_cdf/01_What_is_Lakebase_Change_Data_Feed"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-cdf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase Change Data Feed - What is Lakebase Change Data Feed?

[← overview](<_index.md>) · [Use cases →](<02_Use_cases.md>) · section 1/9 of [Lakebase Change Data Feed](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Store row-level changes from your Lakebase Postgres tables as Unity Catalog managed Delta tables with Lakebase Change Data Feed (CDF)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-cdf](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-cdf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakebase introduces a native Change Data Feed (CDF), unlocking your operational data for downstream pipelines, models, and applications. Every insert, update, and delete on a Lakebase Postgres table is captured from the write-ahead log and stored as a new row in a Unity Catalog managed Delta table, batched and flushed every ~15 seconds. The change history is stored in an open format that any compute engine can read.

The destination tables follow the same shape as [Delta Change Data Feed](<../../21_Tables/change_data_feed/_index.md>): each row carries a `_pg_change_type`, an LSN, a transaction ID, and a timestamp. Operational changes become a first-class source for ETL, audit, and downstream consumers — without standing up an external CDC stack.

![Lakebase CDF data flow from Postgres through wal2delta to Delta tables in Unity Catalog.](<../../_media/lakebase_cdf_e447c0_df5ef7.png>)
