---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/incremental_refresh/05_Support_for_materialized_view_incr"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/incremental-refresh"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incremental refresh for materialized views - Support for materialized view incremental refresh

[← Refresh types for materialized views](<04_Refresh_types_for_materialized_vie.md>) · [Incrementalization insights →](<06_Incrementalization_insights.md>) · section 5/8 of [Incremental refresh for materialized views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Incremental refresh for materialized views detects changes in source data and recomputes only what changed, saving compute on serverless pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/incremental-refresh](https://learn.microsoft.com/en-us/azure/databricks/ldp/incremental-refresh); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table lists support for incremental refresh by SQL keyword or clause. To test a specific query for incrementalizability, you can use [EXPLAIN CREATE MATERIALIZED VIEW](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-explain-materialized-view).

Important

Some keywords and clauses require row-tracking to be enabled on the queried data sources. See [Row tracking in Azure Databricks](<../../21_Tables/row_tracking.md>).

These keywords and clauses are marked with a star (\*) in the following table.

| SQL keyword or clause | PySpark dataframe equivalent | Support for incremental refresh |
| --- | --- | --- |
| `SELECT` expressions\* | `df.select()` or `df.selectExpr()` | Yes, expressions including deterministic built-in functions and immutable user-defined functions (UDFs) are supported. |
| `GROUP BY` | `df.groupBy().agg()` | Yes |
| `WITH` | Chaining dataframe variables. | Yes, common table expressions are supported. |
| `WITH RECURSIVE` | N/A | No. Materialized views that use recursive CTEs are not eligible for incremental refresh and fall back to a full recompute. |
| `UNION ALL`\* | `df.union` or `df.unionAll` | Yes |
| `FROM` | `df = spark.read...` | Supported base tables include Delta tables, Unity Catalog managed Iceberg tables, materialized views, and streaming tables. |
| `WHERE`, `HAVING`\* | `df.filter()`, `df.where()`, `df.groupBy().filter()` | Filter clauses such as `WHERE` and `HAVING` are supported. |
| `INNER JOIN`\* | `df.join()` | Yes |
| `LEFT OUTER JOIN`\* | `df.join(... how="left")` | Yes |
| `FULL OUTER JOIN`\* | `df.join(... how="full")` | Yes |
| `RIGHT OUTER JOIN`\* | `df.join(... how="right")` | Yes |
| `OVER` | `df.over(window.partitionBy)` functions | Yes. `PARTITION_BY` columns must be specified for incrementalization on window functions. |
| `QUALIFY` | `df.over(w).filter(...)` | Yes |
| `EXPECTATIONS` | `@dp.expect` | Yes, materialized views that include expectations can be incrementally refreshed. However, incremental refresh is not supported for the following cases:   - When the materialized view reads from a view that contains expectations. - When the materialized view has a `DROP` expectation and includes `NOT NULL` columns in its schema. |
| UDFs | UDFs | Azure Databricks attempts to detect when a UDF changes behavior and perform a full refresh. However, UDFs that call other functions or libraries may change behavior in ways that Azure Databricks does not recognize. When the behavior of a UDF changes, it is your responsibility to perform a full refresh to apply the updated UDF to the full materialized view. |
| Non-deterministic functions | Non-deterministic functions | Non-deterministic time functions are supported in `WHERE` clauses. This includes functions such as `current_date()`, `current_timestamp()`, and `now()`. Other non-deterministic functions are not supported. |
| Non-deterministic data types | Non-deterministic data types | Aggregations that sum floating-point values, such as `SUM`, `AVG`, and covariance, can produce non-deterministic results over `FLOAT` or `DOUBLE` columns and force a full refresh. Cast these columns to `DECIMAL` in the expression (for example, `SUM(CAST(revenue AS DECIMAL(18,2)))`) to allow incremental refresh. |
| Unsupported sources | Unsupported sources | Sources such as volumes, external locations, and foreign catalogs are not supported. Foreign Iceberg tables are supported as sources, but not for incremental refresh. Unity Catalog managed Iceberg tables are supported. |
