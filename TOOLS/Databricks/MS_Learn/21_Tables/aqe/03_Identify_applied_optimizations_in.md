---
id: "TOOLS/Databricks/MS_Learn/21_Tables/aqe/03_Identify_applied_optimizations_in"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/aqe"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Adaptive query execution - Identify applied optimizations in a query plan

[← Query plans](<02_Query_plans.md>) · [Configuration →](<04_Configuration.md>) · section 3/5 of [Adaptive query execution](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Adaptive query execution (AQE) re-optimizes Spark queries at runtime in Azure Databricks, coalescing partitions, switching join strategies, and handling skew.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/aqe](https://learn.microsoft.com/en-us/azure/databricks/optimizations/aqe); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When AQE applies an optimization, the query plan changes. To identify which optimizations took effect, compare the current or final plan with the initial plan. Each optimization changes the plan in a specific way:

- **Join strategy change.** The current or final plan has a different physical join node than the initial plan.

  ![Join strategy string](<../../_media/join_strategy_string_d5312d_2b4276.png>)
- **Partition coalescing.** The plan contains a `CustomShuffleReader` node with the `Coalesced` property.

  ![Custom shuffle reader](<../../_media/custom_shuffle_reader_feabe2_3b519c.png>)

  ![Custom shuffle reader string](<../../_media/custom_shuffle_reader_string_917b79_204435.png>)
- **Skew join handling.** The plan contains a `SortMergeJoin` node with the `isSkew` field set to `true`.

  ![Skew join plan](<../../_media/skew_join_plan_11780f_bb4211.png>)

  ![Skew join string](<../../_media/skew_join_string_66364f_d42246.png>)
- **Empty relation propagation.** A `LocalTableScan` node with an empty relation field replaces part or all of the plan.

  ![Local table scan](<../../_media/local_table_scan_1fdcfb_f3b3d9.png>)

  ![Local table scan string](<../../_media/local_table_scan_string_dfe656_20e25b.png>)
