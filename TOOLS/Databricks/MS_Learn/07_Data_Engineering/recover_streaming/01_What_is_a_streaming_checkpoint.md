---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/recover_streaming/01_What_is_a_streaming_checkpoint"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/recover-streaming"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Recover a pipeline from streaming checkpoint failure - What is a streaming checkpoint?

[← overview](<_index.md>) · [Pipeline checkpoints →](<02_Pipeline_checkpoints.md>) · section 1/4 of [Recover a pipeline from streaming checkpoint failure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Recover a pipeline from an invalid or corrupted streaming checkpoint using a full refresh, backup and backfill, or a selective checkpoint reset.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/recover-streaming](https://learn.microsoft.com/en-us/azure/databricks/ldp/recover-streaming); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Apache Spark Structured Streaming, a checkpoint is a mechanism used to persist the state of a streaming query. This state includes:

- **Progress information**: Which offsets from the source have been processed.
- **Intermediate state**: Data that needs to be maintained across micro-batches for stateful operations (for example, aggregations, `mapGroupsWithState`).
- **Metadata**: Information about the streaming query's execution.

Checkpoints are essential for ensuring fault tolerance and data consistency in streaming applications:

- **Fault tolerance**: If a streaming application fails (for example, due to a node failure, application crash), the checkpoint allows the application to restart from the last successful checkpointed state instead of reprocessing all data from the beginning. This prevents data loss and ensures incremental processing.
- **Exactly-once processing**: For many streaming sources, checkpoints, in conjunction with idempotent sinks, enable exactly-once processing guarantees that each record is processed exactly once, even in the face of failures, preventing duplicates or omissions.
- **State management**: For stateful transformations, checkpoints persist the internal state of these operations, allowing the streaming query to correctly continue processing new data based on the accumulated historical state.
