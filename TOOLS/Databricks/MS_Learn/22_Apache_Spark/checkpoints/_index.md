---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/checkpoints"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/checkpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Structured Streaming checkpoints

**Learn page, split into 2 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/checkpoints)

<!-- explainer:start -->
> **From Microsoft Learn** - This article provides an overview of Structured Streaming checkpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/checkpoints](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/checkpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Checkpoints and write-ahead logs work together to provide processing guarantees for Structured Streaming workloads. The checkpoint tracks the information that identifies the query, including state information and processed records. When you delete the files in a checkpoint directory or change to a new checkpoint location, the next run of the query begins fresh.

A checkpoint directory contains the following:

- **Offsets**: The source offsets processed in each micro-batch. This allows the query to resume from exactly where it left off without reprocessing data.
- **Commits**: A record of which micro-batches have been committed to the sink, enabling exactly-once semantics.
- **State**: For stateful queries (aggregations, stream-stream joins, deduplication, and custom stateful operators like `transformWithState`), the checkpoint stores metadata about the stateful operator, the state schema, and the checkpointed state store contents managed by the state store provider.
- **Metadata**: The unique query ID used to identify the query. Configuration settings are stored as part of the offset log.

Each query must have a different checkpoint location. Multiple queries should never share the same location.

Note

This article covers Structured Streaming checkpoints for streaming queries. For information about using `DataFrame.checkpoint()` with Unity Catalog volumes to truncate execution plans of non-streaming DataFrames, see [DataFrame checkpoints in volumes](<../../06_Data_guides/volume_files/_index.md>).

## Sections (read in order)

1. [Enable checkpointing for Structured Streaming queries + Recover after changes in a Structured Streaming query](<01_Enable_checkpointing_for_Structure.md>)
2. [Change streaming sources with source evolution](<02_Change_streaming_sources_with_sour.md>)
