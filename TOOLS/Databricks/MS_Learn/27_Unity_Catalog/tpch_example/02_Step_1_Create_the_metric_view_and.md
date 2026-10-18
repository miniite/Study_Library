---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/tpch_example/02_Step_1_Create_the_metric_view_and"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/tpch-example"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: build a metric view with joins and data modeling - Step 1: Create the metric view and open the editor

[← Requirements](<01_Requirements.md>) · [Step 2: Set up the metric view →](<03_Step_2_Set_up_the_metric_view.md>) · section 2/9 of [Tutorial: build a metric view with joins and data modeling](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Build a sales analytics metric view on the TPC-H dataset with snowflake joins, transformed fields, and composable, filtered, and window measures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/tpch-example](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/tpch-example); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can build this metric view in the Catalog Explorer UI, generate it with [Genie Code](<../../11_Genie/genie_code.md>), or write the full YAML definition directly. All three methods resolve to a single YAML definition that models the metric view. In each step that follows, select the **Catalog Explorer UI** or **YAML editor** tab to follow your preferred method. If you use the YAML editor, the example code in each step is the portion of the YAML definition that corresponds to what you build in that step.

Note

The YAML examples in this tutorial use the `fields` keyword. When you build a metric view in the low-code editor, the YAML it generates uses the equivalent `dimensions` keyword instead. See [Fields](<../yaml_reference/05_Fields.md#fields>).

If you're unfamiliar with the UI for creating metric views, see [Create a metric view](<../create/_index.md>).

To create the metric view, in Catalog Explorer:

1. Search for `samples.tpch.orders`.
2. Click the table name.
3. Click **Create** > **Metric view** and name the view.

For the detailed create steps, see [Create a metric view](<../create/_index.md>). When the editor opens, use the **UI** tab to build interactively, or click the `<>` button to edit the YAML definition directly.
