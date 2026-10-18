---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/cdc/07_Additional_resources"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# The AUTO CDC APIs: Simplify change data capture with pipelines - Additional resources

[← Limitations](<06_Limitations.md>) · [overview ↑](<_index.md>) · section 7/7 of [The AUTO CDC APIs: Simplify change data capture with pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Implement change data capture in Lakeflow pipelines with AUTO CDC and AUTO CDC FROM SNAPSHOT to build SCD Type 1 and 2 tables from change feeds or snapshots.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc](https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- [Change data capture and snapshots](<../what_is_cdc/_index.md>): Learn about CDC concepts, snapshots, and SCD types.
- [Replicate an external RDBMS table using `AUTO CDC`](<../database_replication.md>): Learn how to perform initial hydration with a `once` flow and then continue processing changes.
- [Backfilling historical data with pipelines](<../flows_backfill/_index.md>): Learn how to backfill append-only and AUTO CDC SCD Type 1 targets.
- [Advanced AUTO CDC topics](<../cdc_advanced/_index.md>): Learn about change operations on AUTO CDC targets, reading change data feeds, and processing metrics.
- [Rewind and replay a pipeline](<../rewind/_index.md>): Learn how to restore an AUTO CDC target to an earlier point in time and reprocess changes.
- [Tutorial: Build an ETL pipeline using change data capture](<../tutorial_pipelines/_index.md>)
