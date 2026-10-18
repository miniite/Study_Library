---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/lakebase_cdf/02_Use_cases"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-cdf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase Change Data Feed - Use cases

[← What is Lakebase Change Data Feed?](<01_What_is_Lakebase_Change_Data_Feed.md>) · [Requirements →](<03_Requirements.md>) · section 2/9 of [Lakebase Change Data Feed](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Store row-level changes from your Lakebase Postgres tables as Unity Catalog managed Delta tables with Lakebase Change Data Feed (CDF)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-cdf](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-cdf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakebase CDF brings operational data into the lakehouse so downstream pipelines and applications can react to changes as they happen.

| Use case | Description |
| --- | --- |
| **ETL pipelines** | Use Lakebase as the bronze source for medallion pipelines. Build incremental [Lakeflow pipelines](<../../07_Data_Engineering/ldp.md>) or Spark Structured Streaming jobs against the change feed and update downstream silver and gold tables. |
| **Audit logs** | Maintain a complete, queryable history of every insert, update, and delete on a Lakebase table for compliance and forensics. The history is immutable Delta. |
| **External systems** | Store Lakebase change data in an open format that any engine can consume. Because the destination is a Delta table in Unity Catalog, external systems and non-Databricks readers can access the feed directly. |

## Enable this preview

A workspace admin must enable the **Lakebase Change Data Feed** preview from the workspace [Previews page](<../../25_Administration/manage_previews.md>).
