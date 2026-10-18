---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/performance_insights/03_Compute_and_resource_insights"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/performance-insights"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query performance insights - Compute and resource insights

[← Data layout insights](<02_Data_layout_insights.md>) · [Applied accelerations →](<04_Applied_accelerations.md>) · section 3/4 of [Query performance insights](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Databricks returns query performance insights in query history and query profile, with recommendations to fix small files, data skew, and missing statistics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/performance-insights](https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/performance-insights); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### DATA\_SPILL

Data spilled to disk during query execution because the data did not fit in memory.

**Recommendation:** Increase the warehouse [size](<../../18_Compute/warehouse_behavior.md#sizing-a-serverless-sql-warehouse>) to add memory. Reduce the number of rows, columns, or the size of large columns (strings, arrays, maps, structs) to reduce memory usage.

### EXCESSIVE\_QUEUE\_TIME

The query waited in the [warehouse](<../../18_Compute/sql_warehouse.md>) queue.

**Recommendation:** Increase the maximum [number of clusters](<../../18_Compute/warehouse_behavior.md#queuing-and-autoscaling-logic>) on the warehouse to reduce queue time.

### IO\_THROTTLING

A [cloud storage](<../../06_Data_guides/cloud_storage/_index.md>) request was throttled by the cloud provider.

**Recommendation:** Contact your administrator to request increased storage request limits from your cloud provider.
