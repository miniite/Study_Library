---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/stateful_applications/03_Defining_a_StatefulProcessor"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build a custom stateful application with transformWithState - Defining a `StatefulProcessor`

[← What is transformWithState?](<02_What_is_transformWithState.md>) · [Use your state variables in methods with custom logic →](<04_Use_your_state_variables_in_method.md>) · section 3/9 of [Build a custom stateful application with transformWithState](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Build custom stateful streaming applications with transformWithState on Azure Databricks using state variables, timers, and TTL in Python and Scala.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/](https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You define a stateful processor by extending the `StatefulProcessor` class and implementing its methods.

Spark passes a `StatefulProcessorHandle` to the `init` method of your `StatefulProcessor`. Use the handle to create state variables and interact with the state store.

`transformWithState` supports three state types: `ValueState`, `ListState`, and `MapState`. Each type stores state for each grouping key using a different underlying data structure.

Implement the following methods to define your custom logic:

- Implement `handleInputRows` to control how your application processes data, updates state, and emits rows for each micro-batch. See [Handle input rows](#handle-input).
- Implement `handleExpiredTimer` to run time-based logic regardless of whether the grouping key receives new rows in a micro-batch. See [Handle expired timers](#timers).
- Optionally, implement `handleInitialState` to pre-populate state before your application processes any input rows. See [Handle initial state](#initial-state).

The following table compares the functional behaviors of these methods:

| Behavior | `handleInputRows` | `handleExpiredTimer` |
| --- | --- | --- |
| Get, put, update, or clear state values | Yes | Yes |
| Create or delete a timer | Yes | Yes |
| Emit rows | Yes | Yes |
| Iterate over rows in the current micro batch | Yes | No |
| Trigger logic based on elapsed time | No | Yes |

You can combine both `handleInputRows` and `handleExpiredTimer` to implement complex logic as needed.

For example, you could implement an application that uses `handleInputRows` to update state values for each micro-batch and set a timer of 10 seconds in the future. If no additional rows are processed, you can use `handleExpiredTimer` to emit the current values in the state store. If new rows are processed for the grouping key, you can clear the existing timer and set a new timer.

### `StatefulProcessorHandle`

In PySpark, the `StatefulProcessorHandle` class allows you to access functions that control how your code uses state information.

When initializing a `StatefulProcessor`, you must always import and pass the `StatefulProcessorHandle` to the `handle` variable. The `handle` variable ties the local variable in your Python class to the state variable.

Note

Scala uses the `getHandle` method.

### Custom state types

You can implement multiple state objects in a single stateful operator.

Choose a state type based on your complete application logic. For example, you could track sessions with a `ValueState` grouped by `user_id` and `session_id`. Or, to evaluate conditions across multiple sessions, use a `MapState` grouped by `user_id` with `session_id` as the map key.

If your state object uses a `StructType`, you must define unique names for each field in the struct for the schema. These names are visible when reading the state store. See [Read Structured Streaming state information](<../read_state.md>).

The following sections describe the state types supported by `transformWithState`:

#### `ValueState`

`ValueState` stores a value for each grouping key.

A value state can include complex types, such as a struct or tuple. For `ValueState`, you must implement logic to replace the entire value.

The time-to-live for a value state resets when the value updates. If you process a source key for `ValueState` without updating the stored `ValueState`, the time-to-live isn't reset.

#### `ListState`

`ListState` stores a list for each grouping key.

A list state is a collection of values, each of which can include complex types. Each value in a list has its own time-to-live.

You can add items to a list by appending individual items, appending a list of items, or overwriting the entire list with a `put`. To reset time-to-live, you must use a `put` operation.

#### `MapState`

`MapState` stores a map for each grouping key. Maps are the Apache Spark equivalent to a Python dictionary (`dict`).

A map state is a collection of distinct keys that each map to a value, each of which can include complex types. Each key-value pair in a map has its own time-to-live.

You can update the value of a specific key, or you can remove a key and its value. You can return an individual value using its key, list all keys, list all values, or return an iterator to work with the complete set of key-value pairs in the map.

Important

Grouping keys describe the fields specified in the `GROUP BY` clause of Structured Streaming query. Map states can contain an arbitrary number of key-value pairs for a grouping key.

For example, if your query uses `GROUP BY user_id` and you want to define a map for each `session_id`, your grouping key is `user_id` and the `MapState` key is `session_id`:

##### Python

```python
class SessionTracker(StatefulProcessor):
  def init(self, handle: StatefulProcessorHandle) -> None:
    self.sessions = handle.getMapState("sessions", "session_id string", "count long")

  def handleInputRows(self, key, rows: Iterator[Row], timerValues) -> Iterator[Row]:
    for row in rows:
      session_key = (row["session_id"],)  # session_id is the MapState key
      count = self.sessions.getValue(session_key)[0] if self.sessions.containsKey(session_key) else 0
      new_count = count + 1
      self.sessions.updateValue(session_key, (new_count,))
    yield from []

  def close(self) -> None:
    pass

df.groupBy("user_id").transformWithState(SessionTracker(), ...) # user_id is the grouping key
```

##### Scala

```scala
case class Event(userId: String, sessionId: String)

class SessionTracker extends StatefulProcessor[String, Event, (String, Long)] {
  @transient private var sessions: MapState[String, Long] = _

  override def init(outputMode: OutputMode, timeMode: TimeMode): Unit = {
    sessions = getHandle.getMapState[String, Long]("sessions", Encoders.STRING, Encoders.scalaLong, TTLConfig.NONE)
  }

  override def handleInputRows(
      key: String,
      rows: Iterator[Event],
      timerValues: TimerValues): Iterator[(String, Long)] = {
    rows.foreach { event =>
      val count = if (sessions.containsKey(event.sessionId)) sessions.getValue(event.sessionId) else 0L
      sessions.updateValue(event.sessionId, count + 1) // sessionId is the MapState key
    }
    Iterator.empty
  }
}

df.as[Event]
  .groupByKey(_.userId) // userId is the grouping key
  .transformWithState(new SessionTracker(), TimeMode.None(), OutputMode.Update())
```

#### Create a custom state variable in the `StatefulProcessor`

When you initialize your `StatefulProcessor`, you create a local variable for each state object that allows you to interact with state objects in your custom logic. Define and initialize state variables by overriding the built-in `init` method in the `StatefulProcessor` class.

You can define any number of state objects using the `getValueState`, `getListState`, and `getMapState` methods in your `StatefulProcessor`.

Each state object must have the following:

- A unique name
- A schema
  - In Python, you must specify the schema.
  - In Scala, you can pass an `Encoder` to specify state schema.

Optionally, you can also provide a time-to-live (TTL) duration in milliseconds. If implementing a map state, you must provide a separate schema definition for the map keys and the values.

Note

The `StatefulProcessor` handles logic separately for querying, updating, and emitting state information. See [Use your state variables in methods with custom logic](#state-variables).
