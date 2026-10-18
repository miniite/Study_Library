---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/stateful_processing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/stateful-processing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimize stateful processing with watermarks

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/stateful-processing)

<!-- explainer:start -->
> **From Microsoft Learn** - Use watermarks for stateful stream processing in Lakeflow pipelines (aggregations, joins, and deduplication) to bound state and enable incremental processing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/stateful-processing](https://learn.microsoft.com/en-us/azure/databricks/ldp/stateful-processing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To effectively manage the data kept in state, use watermarks when performing stateful stream processing in Lakeflow pipelines, including aggregations, joins, and deduplication. The following sections show how to apply watermarks in your pipeline queries, with examples of the recommended operations.

For more about streaming tables, see [Streaming tables](<../streaming_tables.md>).

Note

To ensure queries that perform aggregations are processed incrementally and not fully recomputed with each update, you must use watermarks.

## Sections (read in order)

1. [What is a watermark?](<01_What_is_a_watermark.md>)
2. [How do you define a watermark?](<02_How_do_you_define_a_watermark.md>)
3. [Use watermarks with stream-stream joins](<03_Use_watermarks_with_stream_stream.md>)
4. [Perform windowed aggregations with watermarks](<04_Perform_windowed_aggregations_with.md>)
5. [Deduplicate streaming records](<05_Deduplicate_streaming_records.md>)
6. [Optimize pipeline configuration for stateful processing](<06_Optimize_pipeline_configuration_fo.md>)
