---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/tpch_example"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/tpch-example"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: build a metric view with joins and data modeling

**Learn page, split into 9 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/tpch-example)

<!-- explainer:start -->
> **From Microsoft Learn** - Build a sales analytics metric view on the TPC-H dataset with snowflake joins, transformed fields, and composable, filtered, and window measures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/tpch-example](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/tpch-example); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this tutorial, you build a sales analytics metric view on the TPC-H dataset. By the end, you'll have a metric view that:

- Joins orders and customers across multiple tables using a snowflake schema.
- Defines fields (also called dimensions) for time, geography, and order attributes.
- Calculates simple and complex measures including ratios, filtered aggregations, and window measures.
- Uses composability to build complex metrics from simpler measures.
- Defines a parameter to apply a discount rate at query time.
- Includes [agent metadata](<../agent_metadata/_index.md>) for dashboards and AI tools.

If you're new to metric views, start with [Create a metric view](<../create/_index.md>) to learn the basics. This tutorial extends that foundation with real-world complexity.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Step 1: Create the metric view and open the editor](<02_Step_1_Create_the_metric_view_and.md>)
3. [Step 2: Set up the metric view](<03_Step_2_Set_up_the_metric_view.md>)
4. [Step 3: Define the source and joins](<04_Step_3_Define_the_source_and_joins.md>)
5. [Step 5: Define fields](<05_Step_5_Define_fields.md>)
6. [Step 7: Define measures](<06_Step_7_Define_measures.md>)
7. [Review the complete definition](<07_Review_the_complete_definition.md>)
8. [Step 8: Query your metric view](<08_Step_8_Query_your_metric_view.md>)
9. [What you learned](<09_What_you_learned.md>)
