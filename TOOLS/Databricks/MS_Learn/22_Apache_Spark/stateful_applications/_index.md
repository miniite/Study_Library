---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/stateful_applications"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build a custom stateful application with transformWithState

**Learn page, split into 9 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/)

<!-- explainer:start -->
> **From Microsoft Learn** - Build custom stateful streaming applications with transformWithState on Azure Databricks using state variables, timers, and TTL in Python and Scala.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/](https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use `transformWithState` to build stateful streaming applications and to implement low-latency and near real-time solutions. With custom stateful operators, you can create arbitrary stateful logic that allows you to build new operational use cases that are not possible with traditional Structured Streaming processing.

Note

For stateful operations such as aggregations, deduplication, and streaming joins, Databricks recommends using built-in Structured Streaming operators instead of custom logic. See [What is stateful streaming?](<../stateful_streaming.md>).

Databricks recommends using `transformWithState` instead of legacy operators, such as `flatMapGroupsWithState` and `mapGroupsWithState`, for arbitrary state transformations. See [Legacy arbitrary stateful operators](<../legacy.md>).

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [What is transformWithState?](<02_What_is_transformWithState.md>)
3. [Defining a `StatefulProcessor`](<03_Defining_a_StatefulProcessor.md>)
4. [Use your state variables in methods with custom logic](<04_Use_your_state_variables_in_method.md>)
5. [Handle expired timers](<05_Handle_expired_timers.md>)
6. [Example stateful application](<06_Example_stateful_application.md>)
7. [Emit rows](<07_Emit_rows.md>)
8. [Handle initial state](<08_Handle_initial_state.md>)
9. [Use `transformWithState` in Lakeflow pipelines](<09_Use_transformWithState_in_Lakeflow.md>)
