---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/stateful_applications/02_What_is_transformWithState"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build a custom stateful application with transformWithState - What is transformWithState?

[← Requirements](<01_Requirements.md>) · [Defining a `StatefulProcessor` →](<03_Defining_a_StatefulProcessor.md>) · section 2/9 of [Build a custom stateful application with transformWithState](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Build custom stateful streaming applications with transformWithState on Azure Databricks using state variables, timers, and TTL in Python and Scala.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/](https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `transformWithState` operator applies a custom stateful processor to a Structured Streaming query. You must implement a custom stateful processor to use `transformWithState`. Structured Streaming includes APIs for building your stateful processor using Python, Scala, or Java.

Use `transformWithState` to apply custom logic to a grouping key. The following describes the high-level design:

- Define one or more state variables.
- State information persists for each grouping key. You can access each state variable in user-defined code.
- For each micro batch processed, all rows for the key are available as an iterator.
- Use the `StatefulProcessorHandle` with timers and user-defined conditions to control how to emit rows.
- To manage state expiration and state size, state values support individual time-to-live (TTL) definitions.

Because `transformWithState` supports schema evolution in the state store, you can iterate and update your production applications without losing historical state information. After updating the state schema, you aren't required to reprocess rows, which simplifies code deployments and maintenance. See [Schema evolution in the state store](<../schema_evolution/_index.md>).

Important

Azure Databricks documentation uses `transformWithState` to describe both Python and Scala implementations:

- PySpark supports both the row-based `transformWithState` API and the Pandas-based `transformWithStateInPandas` operator.
  - `transformWithStateInPandas` is not supported in real-time mode. Instead, use `transformWithState`. For details, see [`transformWithState` in real-time mode](<../reference.md#transformWithState>).
  - The row-based `transformWithState` API supports asynchronous processing with `asyncio` for higher throughput. On serverless compute, asynchronous processing requires environment version 6 or above. See [Asynchronous processing (Beta)](#async).
- Scala supports only the row-based `transformWithState` API.

The Scala and Python implementations of `transformWithState` have the same capabilities, but with some differences in syntax.
