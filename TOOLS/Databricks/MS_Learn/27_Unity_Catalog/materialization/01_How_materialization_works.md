---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/materialization/01_How_materialization_works"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/materialization"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Materialization for metric views - How materialization works

[← overview](<_index.md>) · [Requirements →](<02_Requirements.md>) · section 1/7 of [Materialization for metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Accelerate metric view queries with materialization: pre-computed aggregations, automatic incremental updates, and aggregate-aware query rewrite.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/materialization](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/materialization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Materialization for metric views involves two phases: defining the materialization and running queries against it.

### Definition phase

When you [define a metric view](<../create/_index.md>) with materialization, you specify your fields, measures, and refresh schedule in the metric view YAML. From that definition, Databricks creates a managed [Lakeflow pipeline](<../../07_Data_Engineering/ldp.md>) that builds and maintains the materialized views.

![Metric view definition and materialization pipeline](<../../_media/materialization_pipeline_updated_680545_93ed23.png>)

This keeps the metric definition separate from how it's stored:

- **The metric view** is a Unity Catalog object that defines the metric's fields, measures, and joins, along with the materialization configuration (schedule and granularity). It's the single source of truth for what the metric means.
- **The pipeline** materializes that definition into one or more materialized views, each pre-computed at a specific granularity. Databricks chooses which one to read at query time.

### Query execution

When you run `SELECT ... FROM <metric_view>`, the query optimizer uses aggregate-aware query rewriting to optimize performance:

![Query execution with aggregate-aware rewriting](<../../_media/query_execution_update_a24e0f_089b48.png>)

- **Fast path**: Reads from pre-computed materialized views when a suitable materialization exists.
- **Fallback path**: Reads from source data directly when no suitable materialization is available.

The query optimizer automatically balances performance and freshness by choosing between materialized and source data. You receive results transparently regardless of which path the optimizer uses. For more about running queries against metric views, see [Query metric views](<../query.md>).
