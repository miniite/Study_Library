---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/legacy_visualizations/03_Structured_Streaming_DataFrames"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/visualizations/legacy-visualizations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Legacy visualizations - Structured Streaming DataFrames

[← Machine learning visualizations](<02_Machine_learning_visualizations.md>) · [`displayHTML` function →](<04_displayHTML_function.md>) · section 3/7 of [Legacy visualizations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn about legacy visualizations in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/visualizations/legacy-visualizations](https://learn.microsoft.com/en-us/azure/databricks/visualizations/legacy-visualizations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To visualize the result of a streaming query in real time you can `display` a Structured Streaming DataFrame in Scala and Python.

### Python

```python
streaming_df = spark.readStream.format("rate").load()
display(streaming_df.groupBy().count())
```

### Scala

```scala
val streaming_df = spark.readStream.format("rate").load()
display(streaming_df.groupBy().count())
```

`display` supports the following optional parameters:

- `streamName`: the streaming query name.
- `trigger` (Scala) and `processingTime` (Python): defines how often the streaming query is run. If not specified, the system checks for availability of new data as soon as the previous processing has completed. To reduce the cost in production, Databricks recommends that you *always* set a trigger interval. The default trigger interval is 500 ms.
- `checkpointLocation`: the location where the system writes all the checkpoint information. If it is not specified, the system automatically generates a temporary checkpoint location on DBFS. In order for your stream to continue processing data from where it left off, you must provide a checkpoint location. Databricks recommends that in production you *always* specify the `checkpointLocation` option.

### Python

```python
streaming_df = spark.readStream.format("rate").load()
display(streaming_df.groupBy().count(), processingTime = "5 seconds", checkpointLocation = "dbfs:/<checkpoint-path>")
```

### Scala

```scala
import org.apache.spark.sql.streaming.Trigger

val streaming_df = spark.readStream.format("rate").load()
display(streaming_df.groupBy().count(), trigger = Trigger.ProcessingTime("5 seconds"), checkpointLocation = "dbfs:/<checkpoint-path>")
```

For more information about these parameters, see [Starting Streaming Queries](http://spark.apache.org/docs/latest/structured-streaming-programming-guide.html#starting-streaming-queries).
