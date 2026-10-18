---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/for_each_batch/01_When_to_use_a_ForEachBatch_sink"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/for-each-batch"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use ForEachBatch to write to arbitrary data sinks in pipelines - When to use a ForEachBatch sink

[← overview](<_index.md>) · [Limitations →](<02_Limitations.md>) · section 1/4 of [Use ForEachBatch to write to arbitrary data sinks in pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Use the ForEachBatch sink in Lakeflow pipelines to process streaming data in micro-batches with custom Python logic, and write to one or more arbitrary sinks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/for-each-batch](https://learn.microsoft.com/en-us/azure/databricks/ldp/for-each-batch); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use a ForEachBatch sink whenever your pipeline requires functionality that is not available through a built-in sink format such as `delta`, or `kafka`. Typical use cases include:

- **Merging or upserting into a Delta Lake table**: Run custom merge logic for each micro-batch (for example, handling updated records).
- **Writing to multiple or unsupported destinations**: Write the output of each batch to multiple tables or external storage systems that do not support streaming writes (like certain JDBC sinks).
- **Applying custom logic or transformations**: Manipulate data in Python directly (for example, using specialized libraries or advanced transformations).

For information about the built-in sinks, or creating custom sinks with Python, see [Sinks in Lakeflow pipelines](<../sinks.md>).

For the `@dp.foreach_batch_sink()` Python API reference, see [foreach\_batch\_sink](<../ldp_python_ref_foreach_batch_sink.md>).

## Full refresh

Because ForEachBatch uses a streaming query, the pipeline tracks the checkpoint directory for each flow. On **full refresh**:

- The checkpoint directory is reset.
- Your sink function (`foreach_batch_sink` UDF) sees a brand-new `batch_id` cycle starting from 0.
- Data in your target system is *not* automatically cleaned up by the pipeline (because the pipeline does not know where your data is written). If you require a clean-slate scenario, you must manually drop or truncate the external tables or locations that your ForEachBatch sink populates.

## Using Unity Catalog features

All existing Unity Catalog capabilities in Spark Structured Streaming `foreach_batch_sink` remain available.

This includes writing to managed or external Unity Catalog tables. You can write micro-batches into Unity Catalog managed or external tables exactly as you would in any Apache Spark Structured Streaming job.

## Event log entries

When you create a ForEachBatch sink, a `SinkDefinition` event, with `"format": "foreachBatch"` is added to the pipeline's event log.

This allows you to track usage of ForEachBatch sinks, and see warnings about your sink.

## Using with Databricks Connect

If the function you supply is **not serializable** (an important requirement for Databricks Connect), the event log includes a `WARN` entry recommending that you simplify or refactor your code if Databricks Connect support is required.

For example, if you use `dbutils` to get parameters within a ForEachBatch UDF, you
can instead get the argument before using it in the UDF:

```python
# Instead of accessing parameters within the UDF...
def foreach_batch(df, batchId):
  value = dbutils.widgets.get ("X") + str (i)

# ...get the parameters first, and use them within the UDF:
argX = dbutils.widgets.get ("X")

def foreach_batch(df, batchId):
  value = argX + str (i)
```

## Best practices

1. **Keep your ForEachBatch function concise**: Avoid threading, heavy library dependencies, or large in-memory data manipulations. Complex or stateful logic can lead to serialization errors or performance bottlenecks.
2. **Monitor your checkpoint folder**: For streaming queries, the pipeline manages checkpoints by flow, not by sink. If you have multiple flows in your pipeline, each flow has its own checkpoint directory.
3. **Validate external dependencies**: If you rely on external systems or libraries, check that they are installed on all cluster nodes or in your container.
4. **Be mindful of Databricks Connect**: If your environment may move to Databricks Connect in the future, check that your code is serializable and does not rely on `dbutils` within the `foreach_batch_sink` UDF.
