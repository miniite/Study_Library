---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/cdc/02_How_AUTO_CDC_FROM_SNAPSHOT_works"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# The AUTO CDC APIs: Simplify change data capture with pipelines - How AUTO CDC FROM SNAPSHOT works

[← Requirements + How AUTO CDC works](<01_Requirements_How_AUTO_CDC_works.md>) · [Combine AUTO CDC FROM SNAPSHOT and AUTO CDC →](<03_Combine_AUTO_CDC_FROM_SNAPSHOT_and.md>) · section 2/7 of [The AUTO CDC APIs: Simplify change data capture with pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Implement change data capture in Lakeflow pipelines with AUTO CDC and AUTO CDC FROM SNAPSHOT to build SCD Type 1 and 2 tables from change feeds or snapshots.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc](https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

`AUTO CDC FROM SNAPSHOT` determines changes in source data by comparing in-order snapshots. You can read snapshots from a Delta table, cloud storage files, or JDBC directly. It is supported in both the pipeline SQL and Python interfaces.

To perform CDC processing with `AUTO CDC FROM SNAPSHOT`, create a streaming table and then define the flow:

- In SQL, use the `AUTO CDC ... FROM SNAPSHOT` form of the `CREATE FLOW` statement or the embedded `FLOW AUTO CDC` clause of `CREATE STREAMING TABLE`. The source is a required `FROM SNAPSHOT (snapshot_query)` clause and an optional `WITH VERSION (version_query)` clause that selects the next snapshot version to process. See [CREATE FLOW (pipelines)](<../ldp_sql_ref_create_flow/_index.md>).
- In Python, use the `create_auto_cdc_from_snapshot_flow()` function to specify the snapshot, keys, and other arguments. See [create\_auto\_cdc\_from\_snapshot\_flow](<../ldp_python_ref_apply_changes_from_snapshot.md>).

For details on the two ingestion patterns and when to use each, see [Snapshot processing patterns](<../what_is_cdc/05_Automatically_process_snapshots.md#snapshot-processing-patterns>). See the [AUTO CDC FROM SNAPSHOT examples](#acfs-examples).
