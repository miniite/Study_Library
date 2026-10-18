---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/materialized"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use standalone materialized views

**Learn page, split into 7 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized)

<!-- explainer:start -->
> **From Microsoft Learn** - Create, refresh, and query standalone materialized views with `CREATE MATERIALIZED VIEW` to precompute results and speed up analytical queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Standalone materialized views pre-compute and cache query results to improve performance and reduce the cost of your data processing and analysis workloads.

You can create and refresh standalone materialized views from a Databricks SQL warehouse, or from a notebook running on serverless general compute. For details on the differences between the two compute options, see [Requirements for standalone pipelines](<../compute.md>).

To create and refresh standalone materialized views with Python from a notebook, see [Use Python with standalone pipelines](<../using_python/_index.md>).

## Sections (read in order)

1. [What are standalone materialized views?](<01_What_are_standalone_materialized_v.md>)
2. [Create a materialized view](<02_Create_a_materialized_view.md>)
3. [Refresh a materialized view](<03_Refresh_a_materialized_view.md>)
4. [Permanently delete records from a materialized view with deletion vectors enabled](<04_Permanently_delete_records_from_a.md>)
5. [Drop a materialized view](<05_Drop_a_materialized_view.md>)
6. [Understand the costs of a materialized view](<06_Understand_the_costs_of_a_material.md>)
7. [Limitations](<07_Limitations.md>)
