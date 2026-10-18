---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/ldp_python_ref_foreach_batch_sink"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-foreach-batch-sink"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# foreach_batch_sink

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-foreach-batch-sink)

<!-- explainer:start -->
> **From Microsoft Learn** - Process streaming data as micro-batches with custom per-batch Python logic in Lakeflow pipelines using the `@dp.foreach_batch_sink()` decorator.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-foreach-batch-sink](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-foreach-batch-sink); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `@dp.foreach_batch_sink()` decorator defines a ForEachBatch sink, which processes a stream as a series of micro-batches that you handle in Python with custom logic. You reference the sink as a `target` in an [append flow](<ldp_python_ref_append_flow.md>) to write the transformed data. For conceptual guidance, considerations, and examples, see [Use ForEachBatch to write to arbitrary data sinks in pipelines](<for_each_batch/_index.md>).

## Syntax

```python
from pyspark import pipelines as dp

@dp.foreach_batch_sink(name="<name>")
def batch_handler(df, batch_id):
    """
    Required:
      - `df`: a Spark DataFrame representing the rows of this micro-batch.
      - `batch_id`: unique integer ID for each micro-batch in the query.
    """
    # Your custom write or transformation logic here
    # Example:
    # df.write.format("some-target-system").save("...")
    #
    # To access the sparkSession inside the batch handler, use df.sparkSession.
```

## Parameters

| Parameter | Description |
| --- | --- |
| **name** | Optional. A unique name to identify the sink within the pipeline. Defaults to the name of the UDF, when not included. |
| **batch\_handler** | This is the user-defined function (UDF) that is called for each micro-batch. |
| **df** | Spark DataFrame containing data for the current micro-batch. |
| **batch\_id** | The integer ID of the micro-batch. Spark increments this ID for each trigger interval. A `batch_id` of `0` represents the start of a stream, or the beginning of a full refresh. The `foreach_batch_sink` code should properly handle a full refresh for downstream data sources. For more information, see [Full refresh](<for_each_batch/01_When_to_use_a_ForEachBatch_sink.md#full-refresh>). |
