---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/materialized/01_What_are_standalone_materialized_v"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use standalone materialized views - What are standalone materialized views?

[← overview](<_index.md>) · [Create a materialized view →](<02_Create_a_materialized_view.md>) · section 1/7 of [Use standalone materialized views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Create, refresh, and query standalone materialized views with `CREATE MATERIALIZED VIEW` to precompute results and speed up analytical queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A standalone materialized view is a Unity Catalog managed table that physically stores the results of a query, defined outside of a Lakeflow pipeline. Unlike standard views, which compute results on demand, materialized views cache the results and update them as the underlying source tables change, either on a schedule or automatically.

Materialized views are well-suited for serving precomputed results to dashboards and reports, and for transformations that clean, enrich, and denormalize base tables. By precomputing expensive or frequently used queries, Materialized views lower query latency and resource consumption. In many cases, they can [incrementally compute changes](#mv-refresh-processing) from source tables, further improving efficiency and end-user experience.

For batch extract, transform, and load (ETL) workloads that periodically overwrite a time window or a partition, such as corrections, late-arriving data, and compliance deletions, use a [REPLACE WHERE flow](<../flows_replace_where/_index.md>) instead. See [When to use REPLACE WHERE vs. materialized views](<../replace_where_vs_materialized_views.md>).

The following are common use cases for materialized views:

- Keeping a BI dashboard up to date with minimal end-user query latency.
- Building complex, layered transformations.
- Any use cases that demand consistent performance with up-to-date insights.

When you create a materialized view in a Databricks SQL warehouse, a [serverless pipeline](<../../07_Data_Engineering/serverless.md>) is created to process the create and refreshes to the materialized view. You can monitor the status of refresh operations in [Catalog Explorer](<../../06_Data_guides/catalog_explorer.md>). See [View details with `DESCRIBE EXTENDED`](<../materialized_monitor/_index.md>).

## Requirements

For compute options, permissions, and other requirements for creating, refreshing, and querying standalone materialized views, see [Requirements for standalone pipelines](<../compute.md>).

To learn about other restrictions on using materialized views, see [Limitations](#mv-limitations).
