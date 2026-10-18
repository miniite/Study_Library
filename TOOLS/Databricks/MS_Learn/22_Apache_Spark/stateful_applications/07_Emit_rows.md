---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/stateful_applications/07_Emit_rows"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build a custom stateful application with transformWithState - Emit rows

[← Example stateful application](<06_Example_stateful_application.md>) · [Handle initial state →](<08_Handle_initial_state.md>) · section 7/9 of [Build a custom stateful application with transformWithState](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - Build custom stateful streaming applications with transformWithState on Azure Databricks using state variables, timers, and TTL in Python and Scala.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/](https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You must use `handleInputRows` or `handleExpiredTimer` to define how `transformWithState` emits rows for each grouping key. See [Handle input rows](#handle-input) and [Handle expired timers](#timers).

Custom stateful applications make no assumptions about how to use state information. For a given condition, the application might emit no rows, one row, or many rows.

Note

You can implement multiple state values and define multiple conditions for emitting rows, but all rows must use the same schema.

### Python (Pandas)

With `transformWithStateInPandas`, define your output schema with the `outputStructType` keyword.

Emit rows using a pandas DataFrame object and `yield`.

Optionally, you can `yield` an empty DataFrame. If you use `update` output mode and emit an empty DataFrame, this updates the values for the grouping key to be `null`.

### Python (row-based)

With `transformWithState`, define your output schema with the `outputStructType` keyword.

Emit rows using a `Row` object and `yield`.

Optionally, you can return an empty iterator. If you use `update` output mode and emit an empty iterator, this updates the values for the grouping key to be `null`.

### Scala

In Scala, you emit rows using an `Iterator` object. The schema derives itself automatically from the schema of the emitted rows.

Optionally, you can return an empty `Iterator`. If you use `update` output mode and emit an empty `Iterator`, this updates the values for the grouping key to be `null`.
