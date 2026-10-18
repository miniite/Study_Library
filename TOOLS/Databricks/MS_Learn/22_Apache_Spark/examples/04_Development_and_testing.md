---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/examples/04_Development_and_testing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/real-time/examples"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Real-time mode examples - Development and testing

[← Stateful query examples](<03_Stateful_query_examples.md>) · [Custom sink examples →](<05_Custom_sink_examples.md>) · section 4/5 of [Real-time mode examples](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Explore code examples for real-time mode (RTM) in Structured Streaming, including Kafka and Lakebase sinks, stateful queries, aggregations, and custom sinks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/real-time/examples](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/real-time/examples); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use the `display` function to visualize real-time streaming data directly in a notebook and to verify your query logic and data transformations before deploying to production with Kafka or custom sinks. This is useful for interactive development, testing, and debugging real-time mode queries without setting up external sinks or production infrastructure.

The `display` function with `realTime` trigger is available in Databricks Runtime 17.1 and above. For a complete example using the rate source with `display`, see [Tutorial: Run a real-time streaming workload](<../tutorial_f2e6f7.md>).

### Display rate source

In this example, you read from a rate source and display the streaming DataFrame in a notebook.

#### Python

```python
inputDF = (
  spark
  .readStream
  .format("rate")
  .option("numPartitions", 2)
  .option("rowsPerSecond", 1)
  .load()
)
display(inputDF, realTime="5 minutes", outputMode="update")
```

#### Scala

```scala
import org.apache.spark.sql.streaming.Trigger
import org.apache.spark.sql.streaming.OutputMode

val inputDF = spark
  .readStream
  .format("rate")
  .option("numPartitions", 2)
  .option("rowsPerSecond", 1)
  .load()
display(inputDF, trigger=Trigger.RealTime(), outputMode=OutputMode.Update())
```
