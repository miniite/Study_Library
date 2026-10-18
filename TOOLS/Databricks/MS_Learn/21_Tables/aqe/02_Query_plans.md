---
id: "TOOLS/Databricks/MS_Learn/21_Tables/aqe/02_Query_plans"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/aqe"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Adaptive query execution - Query plans

[← Capabilities](<01_Capabilities.md>) · [Identify applied optimizations in a query plan →](<03_Identify_applied_optimizations_in.md>) · section 2/5 of [Adaptive query execution](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Adaptive query execution (AQE) re-optimizes Spark queries at runtime in Azure Databricks, coalescing partitions, switching join strategies, and handling skew.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/aqe](https://learn.microsoft.com/en-us/azure/databricks/optimizations/aqe); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

AQE-applied queries contain one or more `AdaptiveSparkPlan` nodes, usually as the root node of each main query or sub-query. Each `AdaptiveSparkPlan` node has an `isFinalPlan` flag. The flag is `false` before and during query execution, and changes to `true` when the query finishes.

To view a query plan, use the Spark UI, `DataFrame.explain()`, or `SQL EXPLAIN`. Each one shows different information about how AQE changes the plan.

### Spark UI

The query plan diagram in the Spark UI shows the most current plan and updates as the query runs. Nodes that have already run, and have metrics, don't change. Nodes that haven't run yet might change as AQE re-optimizes the plan.

This example shows a query plan diagram:

![Query plan diagram](<../../_media/query_plan_diagram_77aeee_528f15.png>)

### `DataFrame.explain()`

`DataFrame.explain()` shows two plans under each `AdaptiveSparkPlan` node: the initial plan, before AQE applies any optimizations, and the current plan. The current plan changes as the query runs and becomes the final plan when the query finishes.

The output includes data statistics for each shuffle and broadcast stage. The statistics depend on whether the stage has run:

- Before and during the stage run, `isRuntime` is `false` and the statistics are compile-time estimates. For example, `Statistics(sizeInBytes=1024.0 KiB, rowCount=4, isRuntime=false)`.
- After the stage runs, `isRuntime` is `true` and the statistics are runtime measurements. For example, `Statistics(sizeInBytes=658.1 KiB, rowCount=2.81E+4, isRuntime=true)`.

These screenshots show `DataFrame.explain()` output before, during, and after execution:

- Before execution

  ![Before execution](<../../_media/before_execution_fd427d_b33379.png>)
- During execution

  ![During execution](<../../_media/during_execution_c99926_fa9d09.png>)
- After execution

  ![After execution](<../../_media/after_execution_e59141_3e1efe.png>)

### `SQL EXPLAIN`

`SQL EXPLAIN` doesn't run the query, so AQE can't re-optimize it. The output shows only the initial plan, which might differ from the plan that AQE runs.

This example shows `SQL EXPLAIN` output:

![SQL explain](<../../_media/sql_explain_927002_2e071b.png>)
