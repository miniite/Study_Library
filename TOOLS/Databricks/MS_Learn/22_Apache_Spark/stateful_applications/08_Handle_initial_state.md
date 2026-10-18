---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/stateful_applications/08_Handle_initial_state"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build a custom stateful application with transformWithState - Handle initial state

[← Emit rows](<07_Emit_rows.md>) · [Use `transformWithState` in Lakeflow pipelines →](<09_Use_transformWithState_in_Lakeflow.md>) · section 8/9 of [Build a custom stateful application with transformWithState](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Build custom stateful streaming applications with transformWithState on Azure Databricks using state variables, timers, and TTL in Python and Scala.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/](https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Optionally, you can pass an initial state to the first micro-batch.

For example, you might use this to:

- Migrate an existing workflow to a new custom application.
- Upgrade a stateful operator to change your schema or logic.
- Repair a failure that can't be automatically repaired and requires manual intervention.

Note

Use the state store reader to query state information from an existing checkpoint. See [Read Structured Streaming state information](<../read_state.md>).

If you are converting an existing Delta table to a stateful application, read the table using `spark.read.table("table_name")` and pass the resulting DataFrame. You can optionally select or modify fields to conform to your new stateful application.

You provide an initial state using a DataFrame with the same grouping key schema as the input rows.

Note

Python uses `handleInitialState` to specify the initial state while defining a `StatefulProcessor`. Scala uses the distinct class `StatefulProcessorWithInitialState`.

The following example seeds a per-key counter from an existing Delta table:

### Python (row-based)

```python
from pyspark.sql import Row
from pyspark.sql.streaming import StatefulProcessor, StatefulProcessorHandle
from pyspark.sql.types import StructType, StructField, IntegerType, StringType
from typing import Iterator

class CounterWithInitialState(StatefulProcessor):
  def init(self, handle: StatefulProcessorHandle) -> None:
    state_schema = StructType([StructField("count", IntegerType(), True)])
    self.count_state = handle.getValueState("countState", state_schema)

  def handleInitialState(self, key, initialState: Row, timerValues) -> None:
    self.count_state.update((initialState["count"],))

  def handleInputRows(self, key, rows: Iterator[Row], timerValues) -> Iterator[Row]:
    count = self.count_state.get()[0] if self.count_state.exists() else 0
    for _ in rows:
      count += 1
    self.count_state.update((count,))
    yield Row(id=key[0], count=count)

  def close(self) -> None:
    pass

output_schema = StructType([
  StructField("id", StringType(), True),
  StructField("count", IntegerType(), True),
])

import uuid

# Create a dedicated schema for the example tables
spark.sql("CREATE SCHEMA IF NOT EXISTS main.stateful_examples")

# Seed existing per-key counts to load as the initial state
spark.sql("DROP TABLE IF EXISTS main.stateful_examples.existing_counts")
spark.createDataFrame(
  [("x", 10)],
  "id string, count int",
).write.saveAsTable("main.stateful_examples.existing_counts")

# Seed a small Delta table to use as the streaming source
spark.sql("DROP TABLE IF EXISTS main.stateful_examples.tws_initial_source")
spark.createDataFrame(
  [("x", "a"), ("x", "b")],
  "id string, value string",
).write.saveAsTable("main.stateful_examples.tws_initial_source")

df = spark.readStream.table("main.stateful_examples.tws_initial_source")

# Load existing counts as initial state — must use the same grouping key as the input
initial_state = spark.read.table("main.stateful_examples.existing_counts").groupBy("id")

q = (
  df.groupBy("id")
    .transformWithState(
      statefulProcessor=CounterWithInitialState(),
      outputStructType=output_schema,
      outputMode="Update",
      timeMode="None",
      initialState=initial_state,
    )
    .writeStream.format("memory")
    .queryName("initial_state_output")
    .option("checkpointLocation", f"/tmp/checkpoint_{uuid.uuid4()}")
    .trigger(availableNow=True)
    .start()
)

q.awaitTermination()

# The initial state seeds "x" with 10, and the source adds two rows, so the count is 12
display(spark.sql("SELECT id, count FROM initial_state_output ORDER BY id"))
```

### Scala

```scala
import org.apache.spark.sql.streaming._
import org.apache.spark.sql.Encoders

class CounterWithInitialState
    extends StatefulProcessorWithInitialState[String, (String, String), (String, String), (String, Int)] {

  @transient private var countState: ValueState[Int] = _

  override def init(outputMode: OutputMode, timeMode: TimeMode): Unit = {
    countState = getHandle.getValueState[Int]("countState", Encoders.scalaInt, TTLConfig.NONE)
  }

  override def handleInitialState(
      key: String, initialState: (String, Int), timerValues: TimerValues): Unit = {
    countState.update(initialState._2)
  }

  override def handleInputRows(
      key: String,
      rows: Iterator[(String, String)],
      timerValues: TimerValues): Iterator[(String, String)] = {
    val count = if (countState.exists()) countState.get() else 0
    val newCount = count + rows.size
    countState.update(newCount)
    Iterator((key, newCount.toString))
  }
}

// Load existing counts as initial state — must use the same grouping key as the input
val initialState = spark.read.table("existing_counts")
  .as[(String, Int)]
  .groupByKey(_._1)

val q = spark
  .readStream
  .format("delta")
  .load(srcDeltaTableDir)
  .as[(String, String)]
  .groupByKey(_._1)
  .transformWithState(
    new CounterWithInitialState(),
    TimeMode.None(),
    OutputMode.Update(),
    initialState,
  )
  .writeStream...
```

## Asynchronous processing (Beta)

Python `transformWithState` supports asynchronous processing using [asyncio](https://docs.python.org/3/library/asyncio.html) to run state operations and user logic concurrently. Asynchronous processing has higher throughput than synchronous processing and requires only minor code changes, without any third-party async libraries. To use asynchronous processing, implement an `AsyncStatefulProcessor` instead of the synchronous `StatefulProcessor`. See [Asynchronous processing with `transformWithState` (Beta)](<../async/_index.md>).
