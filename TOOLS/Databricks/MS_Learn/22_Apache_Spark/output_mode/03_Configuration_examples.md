---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/output_mode/03_Configuration_examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/output-mode"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Select an output mode for Structured Streaming - Configuration examples

[← Production considerations](<02_Production_considerations.md>) · [Stateful streaming and output modes example →](<04_Stateful_streaming_and_output_mode.md>) · section 3/4 of [Select an output mode for Structured Streaming](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Structured Streaming has three output modes for stateful queries: append, update, and complete. Choose one based on your sink and downstream latency needs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/output-mode](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/output-mode); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following code examples show configuring output mode for streaming updates to Unity Catalog tables:

### Python

```python
# Append output mode (default)
(df.writeStream
  .toTable("target_table")
)

# Append output mode (same as default behavior)
(df.writeStream
  .outputMode("append")
  .toTable("target_table")
)

# Update output mode
(df.writeStream
  .outputMode("update")
  .toTable("target_table")
)

# Complete output mode
(df.writeStream
  .outputMode("complete")
  .toTable("target_table")
)
```

### Scala

```scala
// Append output mode (default)
df.writeStream
  .toTable("target_table")

// Append output mode (same as default behavior)
df.writeStream
  .outputMode("append")
  .toTable("target_table")

// Update output mode
df.writeStream
  .outputMode("update")
  .toTable("target_table")

// Complete output mode
df.writeStream
  .outputMode("complete")
  .toTable("target_table")
```

Note

The preceding examples write to Unity Catalog managed tables, which use Delta Lake format by default. Delta Lake sinks support only append and complete modes, so the update output mode example fails against a managed table. For behavior similar to update mode with Delta Lake sinks, see [Merge in streaming](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/delta-lake#merge-in-streaming).

See OSS docs for [PySpark DataStreamWriter.outputMode](https://spark.apache.org/docs/latest/api/python/reference/pyspark.ss/api/pyspark.sql.streaming.DataStreamWriter.outputMode.html) or [Scala DataStreamWriter.outputMode](https://spark.apache.org/docs/latest/api/scala/org/apache/spark/sql/streaming/DataStreamWriter.html).
