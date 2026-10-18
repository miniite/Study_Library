---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/examples_ec2252"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/examples"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Example stateful applications

**Learn page, split into 6 sections** · `sample` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/examples)

<!-- explainer:start -->
> **From Microsoft Learn** - See examples of using transformWithState to implement custom stateful streaming applications on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/examples](https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/examples); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page has code examples for custom stateful streaming applications using the `transformWithState` operator. Databricks recommends using built-in stateful methods for common operations such as aggregations and joins.

See [Build a custom stateful application with `transformWithState`](<../stateful_applications/_index.md>).

Note

Python supports both the row-based `transformWithState` API (available in microbatch mode and real-time mode) and the Pandas-based `transformWithStateInPandas` operator. The examples below provide code using `transformWithStateInPandas` in Python and `transformWithState` in Scala.

Note

The runnable examples on this page create tables in a dedicated `main.stateful_examples` schema so they can run without affecting your existing data. If you don't have permission to create schemas in the `main` catalog, change the catalog and schema in the examples to a location where you can create tables.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Slowly changing dimension (SCD) type 1](<02_Slowly_changing_dimension_SCD_type.md>)
3. [Downtime detector](<03_Downtime_detector.md>)
4. [Migrate existing state information](<04_Migrate_existing_state_information.md>)
5. [Custom stream-stream join using `transformWithState`](<05_Custom_stream_stream_join_using_tr.md>)
6. [Top-K computation](<06_Top_K_computation.md>)
