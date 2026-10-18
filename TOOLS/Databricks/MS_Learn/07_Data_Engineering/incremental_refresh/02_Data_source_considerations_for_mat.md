---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/incremental_refresh/02_Data_source_considerations_for_mat"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/incremental-refresh"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incremental refresh for materialized views - Data source considerations for materialized views

[← Refreshes run on serverless compute + What are the refresh semantics for materialized views?](<01_Refreshes_run_on_serverless_comput.md>) · [Optimize materialized views →](<03_Optimize_materialized_views.md>) · section 2/8 of [Incremental refresh for materialized views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Incremental refresh for materialized views detects changes in source data and recomputes only what changed, saving compute on serverless pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/incremental-refresh](https://learn.microsoft.com/en-us/azure/databricks/ldp/incremental-refresh); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

While you can define a materialized view against any data source, not all data sources are well-suited to materialized views. Consider the following caveats and recommendations:

Important

Materialized views make a best-effort attempt to incrementally refresh results for supported operations. Some changes in data sources require a full refresh. You can define a [refresh policy](#refresh-policy) that fails rather than run a full refresh.

All data sources for materialized views should be robust to full refresh semantics, even if the query that defines the materialized view supports incremental refresh.

- For queries where a full refresh would be cost-prohibitive, use streaming tables to guarantee exactly-once processing. Examples include very large tables.
- Do not define a materialized view against a data source if records should only be processed once. Instead, use streaming tables. Examples include the following:
  - Data sources that don't retain data history, such as Kafka.
  - Ingest operations, such as queries that use Auto Loader to ingest data from cloud object storage.
  - Any data source where you plan to delete or archive data after processing but need to retain information in downstream tables. For example, a date-partitioned table where you plan to delete records older than a certain threshold.
- Not all data sources support incremental refreshes. The following data sources support incremental refresh:
  - Delta tables, including Unity Catalog managed tables and external tables backed by Delta Lake.
  - Materialized views.
  - Streaming tables, including the targets of `AUTO CDC ... INTO` operations.
  - Unity Catalog managed Iceberg tables (v2 and v3). Iceberg v3 is recommended for best incremental refresh support. See [Use Apache Iceberg v3 features](<../../21_Tables/iceberg_v3.md>).
- Materialized views can read foreign Iceberg tables, but incremental refresh isn't supported for these sources.
- Some incremental refresh operations require row-tracking to be enabled on the queried data sources. Row-tracking is a Delta Lake feature only supported by Delta tables, which include materialized views, streaming tables, and Unity Catalog managed tables. See [Row tracking in Azure Databricks](<../../21_Tables/row_tracking.md>).
