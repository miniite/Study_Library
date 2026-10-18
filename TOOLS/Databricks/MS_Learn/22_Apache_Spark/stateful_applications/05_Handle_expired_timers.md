---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/stateful_applications/05_Handle_expired_timers"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build a custom stateful application with transformWithState - Handle expired timers

[← Use your state variables in methods with custom logic](<04_Use_your_state_variables_in_method.md>) · [Example stateful application →](<06_Example_stateful_application.md>) · section 5/9 of [Build a custom stateful application with transformWithState](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - Build custom stateful streaming applications with transformWithState on Azure Databricks using state variables, timers, and TTL in Python and Scala.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/](https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the `handleExpiredTimer` method to implement custom logic based on elapsed time.

Within a grouping key, timers are uniquely identified by their timestamp.

When a timer expires, the result is determined by the logic implemented in your application. Common patterns include:

- Emitting information stored in a state variable.
- Evicting stored state information.
- Creating a new timer.

Expired timers fire even if no rows for their associated key are processed in a micro-batch.

### Specify the time mode

When passing your `StatefulProcessor` to `transformWithState`, you must specify the time mode using the `timeMode` parameter.

The following options are supported:

| Time mode | Description |
| --- | --- |
| `ProcessingTime` | Timers and TTL are both supported and are evaluated based on the wall-clock time when Apache Spark processes each micro-batch. Use `ProcessingTime` when you want timers to fire at a fixed interval relative to when rows are processed, regardless of timestamps in the data. |
| `EventTime` | Timers are supported and are evaluated based on the event-time watermark. The watermark advances as Apache Spark observes timestamps in the input data. TTL is not supported with `EventTime`. Use `EventTime` when your data contains timestamps and you want timers to fire based on the progress of those timestamps. When using `EventTime`, you must also specify the `eventTimeColumnName` parameter. See [`eventTimeColumnName`](#event-time-param). |
| `NoTime` or `TimeMode.None()` | Timers and TTL are not supported. Use `NoTime` when your stateful application does not require time-based logic. |

#### `eventTimeColumnName`

When using the `EventTime` time mode, the `eventTimeColumnName` parameter specifies the name of the column in your output schema that contains the event timestamp. Apache Spark uses this column to propagate the watermark to the output stream, enabling correct downstream time-based operations.

##### Python

`eventTimeColumnName` is an additional argument for `transformWithState` or `transformWithStateInPandas`:

```python
q = (
  df.groupBy("key")
    .transformWithState(
      statefulProcessor=MyProcessor(),
      outputStructType=output_schema,
      outputMode="Append",
      timeMode="EventTime",
      eventTimeColumnName="outputTimestamp",
    )
    .writeStream...
)
```

##### Scala

`transformWithState` accepts `eventTimeColumnName` in place of `timeMode`. This approach always uses `EventTime` mode:

```scala
val q = spark
  .readStream
  .format("delta")
  .load(srcDeltaTableDir)
  .as[(String, String)]
  .groupByKey(x => x._1)
  .transformWithState(
    new MyProcessor(),
    "outputTimestamp",
    OutputMode.Append(),
  )
  .writeStream...
```

### Built-in timer values

Databricks recommends against invoking the system clock in your custom stateful application, as this can lead to unreliable retries on task failure. Use the methods in the `TimerValues` class when you must access the processing time or watermark:

| `TimerValues` | Description |
| --- | --- |
| `getCurrentProcessingTimeInMs` | Returns the timestamp of the processing time for the current batch in milliseconds since epoch. |
| `getCurrentWatermarkInMs` | Returns the timestamp of the watermark for the current batch in milliseconds since epoch. |

Note

Processing time describes the time that the micro-batch is processed by Apache Spark. Many streaming sources, such as Kafka, also include system processing time.

Watermarks on streaming queries are often defined against event time or the processing time of the streaming source. See [Apply watermarks to control data processing thresholds](<../watermarks/_index.md>).

Both watermarks and windows can be used in combination with `transformWithState`. You might implement similar functionality in your custom stateful application by leveraging TTL, timers, and `MapState` or `ListState` functionality.

### Time-to-live (TTL) for state types

To prevent out-of-memory errors and to remove stale state type values, `transformWithState` supports an optional time to live (TTL) value for each state type value. After expiration, TTL silently evicts state type values. TTL does not run `handleExpiredTimer` or any custom logic. To run code when state expires, use a timer instead.

Important

If you don't implement TTL, you must handle state eviction to avoid out-of-memory errors.

For all state types, TTL resets when updating state information. TTL is enforced for each state type value, with different rules for each state type:

- State variables are scoped to grouping keys.
- For `ValueState` objects, only a single value is stored per grouping key. TTL applies to this value.
- For `ListState` objects, the list can contain many values. TTL applies to each value in a list independently.
  - While TTL is scoped to individual values in a `ListState`, the only way to update an individual value is with the `put` method, which overwrites the entire contents of the `ListState` variable and resets TTL for all values in the list.
- For `MapState` objects, each map key has an associated state value. TTL applies independently to each key-value pair in a map.

Note

Timers allow you to define custom logic beyond state eviction, including emitting rows. Optionally, you can use timers to both clear state information for a given state value, and emit values or trigger conditional logic. See [Handle expired timers](#timers).
