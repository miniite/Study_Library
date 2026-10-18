---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/incremental_refresh/03_Optimize_materialized_views"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/incremental-refresh"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incremental refresh for materialized views - Optimize materialized views

[← Data source considerations for materialized views](<02_Data_source_considerations_for_mat.md>) · [Refresh types for materialized views →](<04_Refresh_types_for_materialized_vie.md>) · section 3/8 of [Incremental refresh for materialized views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Incremental refresh for materialized views detects changes in source data and recomputes only what changed, saving compute on serverless pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/incremental-refresh](https://learn.microsoft.com/en-us/azure/databricks/ldp/incremental-refresh); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To get the best performance, Databricks recommends enabling the following features on all materialized view source tables:

- [Deletion vectors](<../../21_Tables/deletion_vectors.md>)
- [Row tracking](<../../21_Tables/row_tracking.md>)
- [Change data feed](<../../21_Tables/change_data_feed/_index.md>)

You can set these features during creation, or later with the [ALTER TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-table) statement (run from Databricks SQL). For example:

```sql
ALTER TABLE <table-name> SET TBLPROPERTIES (
  delta.enableDeletionVectors = true,
  delta.enableRowTracking = true,
  delta.enableChangeDataFeed = true);
```

If your source tables have primary key, foreign key, or unique constraints, consider declaring them as [informational constraints](<../../21_Tables/constraints.md>) with the `RELY` option. Azure Databricks doesn't enforce these constraints, but the query optimizer can use them to generate more efficient plans for the query behind your materialized view, such as eliminating unnecessary joins and aggregations. See [Query optimization using primary key and unique constraints](<../../09_Data_warehousing/query_optimization_constraints.md>).
