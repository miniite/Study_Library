---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/materialization/04_Query_rewrite_mode"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/materialization"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Materialization for metric views - Query rewrite mode

[← Configuration reference](<03_Configuration_reference.md>) · [Types of materializations for metric views →](<05_Types_of_materializations_for_metr.md>) · section 4/7 of [Materialization for metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Accelerate metric view queries with materialization: pre-computed aggregations, automatic incremental updates, and aggregate-aware query rewrite.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/materialization](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/materialization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In `relaxed` mode, automatic query rewrite only verifies whether candidate materialized views have the necessary fields and measures to serve the query.

The following checks are skipped:

- **Freshness**: It doesn't verify that the materialization is up to date.
- **SQL settings**: It doesn't verify that settings such as `TIMEZONE` or `ANSI_MODE` match.
- **Determinism**: It doesn't verify that the materialized results are fully deterministic.

Queries that match a materialization use the last refresh. Queries that don't match fall back to source and return live data. As a result, data freshness can vary depending on whether a query qualifies for rewrite. To verify consistency, align your materialization refresh schedule with your source pipeline. For example, if your source updates daily with a batch pipeline, schedule materialization refreshes to run after that pipeline completes. Alternatively, use an unaggregated materialization to guarantee that all queries read from the same snapshot.

You can't create a materialization when the metric view or any of its source tables uses:

- [Row-level security (RLS)](<../filters_and_masks/01_What_are_row_filters.md#what-are-row-filters>), [column-level masking (CLM)](<../filters_and_masks/01_What_are_row_filters.md#what-are-column-masks>), or [ABAC policies](<../abac.md>). Pre-computed results can bypass per-user access controls that are meant to be enforced at query time.
- Invoker-dependent expressions, whose result changes based on who runs the query (for example, `current_user()` or `is_member()`). A materialization is pre-computed once and shared, so serving it to a different user would return incorrect or insecure results.

Databricks validates this restriction when you create, alter, or refresh a materialization. These operations fail with the error condition `METRIC_VIEW_MATERIALIZATION_WITH_INVOKER_DEPENDENT_EXPRESSIONS_NOT_SUPPORTED` (`SQLSTATE 42K0E`). See [METRIC\_VIEW\_MATERIALIZATION\_WITH\_INVOKER\_DEPENDENT\_EXPRESSIONS\_NOT\_SUPPORTED](https://learn.microsoft.com/en-us/azure/databricks/error-messages/error-classes#metric_view_materialization_with_invoker_dependent_expressions_not_supported).
