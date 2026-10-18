---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/stateful_applications/04_Use_your_state_variables_in_method"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build a custom stateful application with transformWithState - Use your state variables in methods with custom logic

[← Defining a `StatefulProcessor`](<03_Defining_a_StatefulProcessor.md>) · [Handle expired timers →](<05_Handle_expired_timers.md>) · section 4/9 of [Build a custom stateful application with transformWithState](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - Build custom stateful streaming applications with transformWithState on Azure Databricks using state variables, timers, and TTL in Python and Scala.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/](https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

State objects have methods for getting state, updating existing state information, and clearing the current state.

Each grouping key has dedicated state information.

- The `StatefulProcessor` emits rows based on your custom logic and specified output schema. See [Emit rows](#emit-rows).
- Use the `statestore` reader to access values in the state store. This reader is intended for batch workloads and isn't intended for low-latency workloads. See [Read Structured Streaming state information](<../read_state.md>).
- Logic specified using `handleInputRows` only runs if rows for the key are present in a micro-batch. See [Handle input rows](#handle-input).
- Use `handleExpiredTimer` to implement time-based logic that doesn't depend on observing rows to fire. See [Handle expired timers](#timers).

Note

State objects are isolated by grouping keys with the following implications:

- State values can't be affected by rows associated with a different grouping key.
- You **cannot** implement logic that depends on comparing values or updating state across grouping keys.

You can compare values within a grouping key. Use a `MapState` to implement logic with a second key that your custom logic can use. For example, grouping by `user_id` and using `ip_address` for your `MapState` key allows you to track simultaneous user sessions.

### Advanced considerations for working with state

State updates are fault-tolerant. If a task crashes before a micro-batch has finished processing, the retry uses the value from the last successful micro-batch.

For optimized performance, Databricks recommends that you process all values in the iterator for a given key and commit updates in a single write. When you write to a state variable, this triggers a write to RocksDB.

State values do not have defaults. If your logic requires reading existing state information, use the `exists` method.

To implement logic for null state, `MapState` variables allow you to check for individual keys or list all keys.

## Handle input rows

Use the `handleInputRows` method to define how your application processes rows and updates state values. This method runs each time your Structured Streaming query processes rows for a grouping key.

For most stateful applications implemented with `transformWithState`, the core logic is defined using `handleInputRows`.

For each micro-batch update processed, all rows in the micro-batch for a given grouping key are available using an iterator. User-defined logic can interact with all rows from the current microbatch and values in the statestore.
