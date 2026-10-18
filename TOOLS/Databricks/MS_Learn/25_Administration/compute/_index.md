---
id: "TOOLS/Databricks/MS_Learn/25_Administration/compute"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/compute"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute system tables reference

**Learn page, split into 5 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/compute)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the available compute system tables to monitor cluster changes, available node types, instance events, and instance pools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/compute](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/compute); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article provides you with a reference guide for the compute system tables. You can use these tables to monitor the activity and metrics of classic all-purpose compute, jobs compute, and Lakeflow pipelines compute in your account. These classic compute tables include:

- `clusters`: Records compute configurations in your account.
- `node_types`: Includes a single record for each of the currently available node types, including hardware information.
- `node_timeline`: Includes minute-by-minute records of your compute's utilization metrics.
- `instance_events`: Captures state transitions of classic compute instances.
- `instance_pools`: Records instance pool configurations in your account.

## Sections (read in order)

1. [Cluster table schema](<01_Cluster_table_schema.md>)
2. [Node timeline table schema](<02_Node_timeline_table_schema.md>)
3. [Instance events table schema](<03_Instance_events_table_schema.md>)
4. [Instance pools table schema](<04_Instance_pools_table_schema.md>)
5. [Sample queries](<05_Sample_queries.md>)
