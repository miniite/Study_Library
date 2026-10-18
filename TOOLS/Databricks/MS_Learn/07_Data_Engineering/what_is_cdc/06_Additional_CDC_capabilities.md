---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/what_is_cdc/06_Additional_CDC_capabilities"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-engineering/what-is-cdc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Change data capture and snapshots - Additional CDC capabilities

[← Automatically process snapshots](<05_Automatically_process_snapshots.md>) · [Recommendations →](<07_Recommendations.md>) · section 6/7 of [Change data capture and snapshots](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Understand change data capture (CDC), snapshots, and slowly changing dimensions (SCD Type 1 and Type 2), and how to process each in Lakeflow pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-engineering/what-is-cdc](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/what-is-cdc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Change operations on AUTO CDC targets

Unlike standard streaming tables, Unity Catalog tables that are `AUTO CDC` targets support `INSERT`, `UPDATE`, `DELETE`, and `MERGE` statements even while the pipeline is running. For details and limitations, see [Add, change, or delete data in a target streaming table](<../cdc_advanced/_index.md>).

### Reading change data feeds from AUTO CDC targets

`AUTO CDC` target streaming tables can emit their own Change Data Feed (CDF), allowing downstream pipelines to consume changes from the `AUTO CDC` output. For details, see [Read a change data feed from an AUTO CDC target table](<../cdc_advanced/_index.md>).

### Reading change data feeds from materialized views

Materialized views can emit their own Change Data Feed (CDF), so downstream consumers can process materialized view changes, including replicating them outside Azure Databricks. This feature is in Beta. For details, see [Read a change data feed from a materialized view](<../cdc_advanced/_index.md>).

### Metrics and monitoring

`AUTO CDC` automatically captures `num_upserted_rows` and `num_deleted_rows` metrics on each pipeline run. For details, see [Advanced AUTO CDC topics](<../cdc_advanced/_index.md>).

### Tracking column subsets for SCD Type 2

By default, SCD Type 2 creates a new version whenever any column value changes. `AUTO CDC` allows you to specify which columns to track for history, so that changes to untracked columns update the current version in place rather than creating a new historical record. This reduces storage costs and query complexity while preserving history for critical attributes. For an example, see [Track a column subset with SCD Type 2](<../cdc/_index.md>).
