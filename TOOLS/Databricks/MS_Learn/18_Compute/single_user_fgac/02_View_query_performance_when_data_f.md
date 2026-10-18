---
id: "TOOLS/Databricks/MS_Learn/18_Compute/single_user_fgac/02_View_query_performance_when_data_f"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/single-user-fgac"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Fine-grained access control on dedicated compute - View query performance when data filtering is engaged

[← Requirements + How data filtering works on dedicated compute](<01_Requirements_How_data_filtering_wo.md>) · [Limitations →](<03_Limitations.md>) · section 2/3 of [Fine-grained access control on dedicated compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how serverless compute provides data filtering with dedicated compute, enabling users to use dedicated compute to query tables that use row filters and column masks, dynamic views, materialized views, and streaming tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/single-user-fgac](https://learn.microsoft.com/en-us/azure/databricks/compute/single-user-fgac); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Spark UI for dedicated compute displays metrics that you can use to understand the performance of your queries. For each query that you run on the compute resource, the **SQL/Dataframe** tab displays the query graph representation. If a query was involved in data filtering, the UI displays a **RemoteSparkConnectScan** operator node at the bottom of the graph. That node displays metrics that you can use to investigate query performance. See [View compute information in the Spark UI](<../clusters_manage/_index.md>).

![SparkUI showing RemoteSparkConnectScan node](<../../_media/spark_ui_fgac_insights_f78e60_43b611.png>)

Expand the **RemoteSparkConnectScan** operator node to see metrics that address such questions as the following:

- How much time did data filtering take? View “total remote execution time.”
- How many rows remained after data filtering? View “rows output.”
- How much data (in bytes) was returned after data filtering? View “rows output size.”
- How many data files were partition-pruned and did not have to be read from storage? View “Files pruned” and “Size of files pruned.”
- How many data files could not be pruned and had to be read from storage? View “Files read” and “Size of files read.”
- Of the files that had to be read, how many were already in the cache? View “Cache hits size” and “Cache misses size.”
