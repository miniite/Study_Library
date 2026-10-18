---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/stateful_applications/09_Use_transformWithState_in_Lakeflow"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build a custom stateful application with transformWithState - Use `transformWithState` in Lakeflow pipelines

[← Handle initial state](<08_Handle_initial_state.md>) · [overview ↑](<_index.md>) · section 9/9 of [Build a custom stateful application with transformWithState](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Build custom stateful streaming applications with transformWithState on Azure Databricks using state variables, timers, and TTL in Python and Scala.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/](https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the `transformWithState` operator within Lakeflow pipelines to implement arbitrary stateful logic in your streaming pipelines using Python.

To do so, complete the following steps:

1. Define the output schema and the stateful processor logic for your arbitrary stateful transformations. For examples, see [Example stateful applications](<../examples_ec2252/_index.md>).
2. Create a Lakeflow pipeline flow that invokes the `transformWithState` operator on a DataFrame. See [Tutorial: Create your first pipeline using the Lakeflow Pipelines Editor](<../../07_Data_Engineering/tutorial_get_started.md>).
3. Run your pipeline and validate the results on the target table or sink.

For an example that uses `transformWithState` to monitor sensor heartbeats, see [Example: Use `transformWithState` to monitor sensor heartbeats](<../../07_Data_Engineering/flow_examples/_index.md>).
