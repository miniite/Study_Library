---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/async/02_Run_a_query_with_an_async_processo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/async"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Asynchronous processing with transformWithState (Beta) - Run a query with an async processor

[← Implement an `AsyncStatefulProcessor`](<01_Implement_an_AsyncStatefulProcesso.md>) · [Async state and timer operations →](<03_Async_state_and_timer_operations.md>) · section 2/4 of [Asynchronous processing with transformWithState (Beta)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Use asynchronous processing with the Python transformWithState API to run state operations concurrently for higher throughput on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/async](https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/async); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To run a query with an async processor, pass your `AsyncStatefulProcessor` to `transformWithState`. The query uses the same syntax as the synchronous path. The async and synchronous APIs share the same state format, so you can switch an existing query between an `AsyncStatefulProcessor` and a synchronous `StatefulProcessor` while reusing the same checkpoint.

### Example: count events in the `events` sample dataset

The following example runs `AsyncCountProcessor` against the `events` sample dataset. Each record has a `time` field (epoch seconds) and an `action` field with the value `Open` or `Close`. The query groups by `action` and counts the events for each action type. For more sample datasets, see [Sample datasets](<../../06_Data_guides/databricks_datasets.md>).

The `input_schema` variable defines the schema of the source records, and the `output_schema` variable defines the schema of the rows the processor emits. To read the sample dataset as a stream, define both schemas, then start the query as in the following code:

```python
from pyspark.sql.types import StructType, StructField, StringType, LongType

input_schema = StructType([
  StructField("time", LongType(), True),
  StructField("action", StringType(), True),
])

output_schema = StructType([
  StructField("action", StringType(), True),
  StructField("count", LongType(), True),
])

events = (
  spark.readStream.schema(input_schema)
    .option("maxFilesPerTrigger", 10)
    .json("/databricks-datasets/structured-streaming/events")
)

q = (
  events.groupBy("action")
    .transformWithState(
      statefulProcessor=AsyncCountProcessor(),
      outputStructType=output_schema,
      outputMode="Update",
      timeMode="None",
    )
    .writeStream.format("memory")
    .queryName("async_counts")
    .trigger(availableNow=True)
    .start()
)

q.awaitTermination()
```

After the query completes, view the running count for each action type as in the following code:

```python
display(spark.sql("SELECT action, MAX(count) AS count FROM async_counts GROUP BY action ORDER BY action"))
```
