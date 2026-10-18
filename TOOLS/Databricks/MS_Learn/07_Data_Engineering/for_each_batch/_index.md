---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/for_each_batch"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/for-each-batch"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use ForEachBatch to write to arbitrary data sinks in pipelines

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/for-each-batch)

<!-- explainer:start -->
> **From Microsoft Learn** - Use the ForEachBatch sink in Lakeflow pipelines to process streaming data in micro-batches with custom Python logic, and write to one or more arbitrary sinks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/for-each-batch](https://learn.microsoft.com/en-us/azure/databricks/ldp/for-each-batch); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The ForEachBatch sink processes a stream as a series of micro-batches. Each batch can be processed in Python with custom logic similar to Apache Spark Structured Streaming's `foreachBatch`. With the Lakeflow pipelines ForEachBatch sink, you can transform, merge, or write streaming data to one or more targets that do not natively support streaming writes.

ForEachBatch sink provides the following functionality:

- **Custom logic for each micro-batch**: ForEachBatch is a flexible streaming sink. You can apply arbitrary actions (such as merging into an external table, writing to multiple destinations, or performing upserts) with Python code.
- **Full refresh support**: Pipelines manage checkpoints on a per-flow basis, so checkpoints reset automatically when you perform a full refresh of your pipeline. With ForEachBatch sink, you are responsible for managing the downstream data reset when this happens.
- **Unity Catalog support**: ForEachBatch sink supports all Unity Catalog features, such as reading from or writing to Unity Catalog volumes or tables.
- **Limited housekeeping**: The pipeline does not track what data is written from a ForEachBatch sink, so cannot clean up that data. You are responsible for any downstream data management.
- **Event log entries**: The pipeline event log records the creation and usage of each ForEachBatch sink. If your Python function is not serializable, you see a warning entry in the event log with additional suggestions.

Note

- The ForEachBatch sink is designed for streaming queries, such as `append_flow`. It is not intended for batch-only pipelines or for `AutoCDC` semantics.
- The ForEachBatch sink described on this page is for pipelines. Apache Spark Structured Streaming also supports `foreachBatch`. For information about the Structured Streaming `foreachBatch`, see [Use foreachBatch to write to arbitrary data sinks](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/foreach).

## Sections (read in order)

1. [When to use a ForEachBatch sink](<01_When_to_use_a_ForEachBatch_sink.md>)
2. [Limitations](<02_Limitations.md>)
3. [Examples](<03_Examples.md>)
4. [Frequently asked questions (FAQ)](<04_Frequently_asked_questions_FAQ.md>)
