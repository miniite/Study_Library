---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/incremental_refresh/04_Refresh_types_for_materialized_vie"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/incremental-refresh"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incremental refresh for materialized views - Refresh types for materialized views

[← Optimize materialized views](<03_Optimize_materialized_views.md>) · [Support for materialized view incremental refresh →](<05_Support_for_materialized_view_incr.md>) · section 4/8 of [Incremental refresh for materialized views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Incremental refresh for materialized views detects changes in source data and recomputes only what changed, saving compute on serverless pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/incremental-refresh](https://learn.microsoft.com/en-us/azure/databricks/ldp/incremental-refresh); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a materialized view is updated, you can specify a refresh or a full refresh.

- A refresh attempts to do an incremental refresh, but will do a full recompute of the data if needed. Incremental refresh is only available when the compute you are connected to is serverless.
- A full refresh always recalculates all inputs to the materialized view, and resets all checkpoints.

To determine which refresh type an update used, see [Determine the refresh type of an update](#determine-refresh-type).

### Default refresh

The default refresh for a materialized view on serverless attempts to perform an *incremental refresh*. An incremental refresh processes changes in the underlying data after the last refresh and then appends that data to the table. Depending on the base tables and included operations, only certain types of materialized views can be incrementally refreshed. If an incremental refresh is not possible or the connected compute is classic instead of serverless, a full recompute is performed.

Note

Azure Databricks applies a full or incremental refresh. The decision is based on which option is more cost-effective, and whether a query supports incremental refresh. To change this behavior, see [Refresh policy](#refresh-policy).

The output of an incremental refresh and a full recompute are the same. Azure Databricks runs a cost analysis to choose the cheaper option between an incremental refresh and a full recompute.

Only materialized views updated using serverless pipelines can use incremental refresh. Materialized views that do not use serverless pipelines are always fully recomputed.

When you create materialized views with a SQL warehouse or serverless Lakeflow pipelines, Azure Databricks incrementally refreshes them if their queries are supported. If a query uses unsupported expressions, Azure Databricks runs a full recompute instead, which can increase costs.

To determine which refresh type an update used, see [Determine the refresh type of an update](#determine-refresh-type).

### Full refresh

A full refresh overwrites the results in the materialized view by clearing the table and checkpoints, and reprocessing all data available in the source.

To perform a full refresh on materialized views defined using Databricks SQL, use the following syntax:

```sql
REFRESH MATERIALIZED VIEW mv_name FULL
```

For materialized views defined in Lakeflow pipelines, you can choose to run a full refresh on selected datasets or on all datasets in a pipeline. See [Pipeline refresh semantics](<../updates/_index.md>).

Important

When a full refresh runs against a data source where records have been removed due to data retention threshold or manual deletion, removed records are not reflected in computed results. You may be unable to recover old data if the data is no longer available in the source. This might also change the schema for columns that no longer exist in the source data.
