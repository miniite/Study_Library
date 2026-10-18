---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/output_mode/02_Production_considerations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/output-mode"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Select an output mode for Structured Streaming - Production considerations

[← What is output mode?](<01_What_is_output_mode.md>) · [Configuration examples →](<03_Configuration_examples.md>) · section 2/4 of [Select an output mode for Structured Streaming](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Structured Streaming has three output modes for stateful queries: append, update, and complete. Choose one based on your sink and downstream latency needs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/output-mode](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/output-mode); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For many stateful streaming operations, you must choose between append and update modes. The following sections outline considerations that might inform your decision.

Note

Complete mode has some applications, but can perform poorly as data scales. Databricks recommends using materialized views to get semantic guarantees associated with complete mode with incremental processing for many stateful operations. See [Materialized views](<../../07_Data_Engineering/materialized_views.md>).

### Application semantics

Application semantics describe how downstream applications use the streaming data.

If downstream services need to take a single action for every downstream write, use append mode in most cases. For example, if you have a downstream notification service sending notifications for every new record written to the sink, append mode ensures each record is only written once. Update mode writes the record every time the state information changes, which would result in numerous updates.

If downstream services need fresh results, update mode ensures your sink stays as up-to-date as possible. Examples include a machine learning model that reads features in real-time or an analytics dashboard tracking real-time aggregates.

### Operator and sink compatibility

Structured Streaming does not support all operations available in Apache Spark, and some streaming operations are not supported in all output modes. For more on operator limitations, see the [OSS streaming docs](https://spark.apache.org/docs/latest/streaming/apis-on-dataframes-and-datasets.html#unsupported-operations).

Not all sinks support all output modes. Kafka supports all output modes. Delta Lake, which backs all Unity Catalog managed tables, supports append and complete modes but not update mode. For behavior similar to update mode with Delta Lake sinks, see [Merge in streaming](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/delta-lake#merge-in-streaming).

For more on sink compatibility, see the [OSS streaming docs](https://spark.apache.org/docs/latest/streaming/apis-on-dataframes-and-datasets.html#output-sinks).

### Latency and cost

Output mode impacts how much time must elapse before writing a record, and the frequency and amount of data written can impact costs associated with streaming pipelines.

Append mode forces stateful operators to emit results only after stateful results are finalized, which is at least as long as your watermark delay. A watermark delay of `1 hour` in the append output mode means that your records have at least a 1-hour delay before being emitted downstream.

Update mode results in one write per trigger per aggregate value. If your sink charges per write per record, this can be expensive if records update many times before the watermark delay passes.
