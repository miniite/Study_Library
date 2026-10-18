---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/cdc/01_Requirements_How_AUTO_CDC_works"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# The AUTO CDC APIs: Simplify change data capture with pipelines - Requirements + How AUTO CDC works

[← overview](<_index.md>) · [How AUTO CDC FROM SNAPSHOT works →](<02_How_AUTO_CDC_FROM_SNAPSHOT_works.md>) · section 1/7 of [The AUTO CDC APIs: Simplify change data capture with pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Implement change data capture in Lakeflow pipelines with AUTO CDC and AUTO CDC FROM SNAPSHOT to build SCD Type 1 and 2 tables from change feeds or snapshots.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc](https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

To use the CDC APIs, your pipeline must be configured to use [serverless Lakeflow pipelines](<../serverless.md>) or the Lakeflow pipelines `Pro` or `Advanced` [editions](<../configure_pipeline/_index.md>).

To perform CDC processing with `AUTO CDC`, create a streaming table and then use the `AUTO CDC ... INTO` statement in SQL or the `create_auto_cdc_flow()` function in Python to specify the source, keys, and sequencing for the change feed. For an explanation of how sequencing and SCD logic work, see [Change data capture and snapshots](<../what_is_cdc/_index.md>). See the [AUTO CDC examples](#cdc-example).

For initial hydration from a source with a change feed, use `AUTO CDC` with a `once` flow and then continue processing the change feed. See [Replicate an external RDBMS table using AUTO CDC](<../database_replication.md>).

For syntax details, see [AUTO CDC INTO (pipelines)](<../ldp_sql_ref_apply_changes_into/_index.md>) or [create\_auto\_cdc\_flow](<../ldp_python_ref_apply_changes/_index.md>).
