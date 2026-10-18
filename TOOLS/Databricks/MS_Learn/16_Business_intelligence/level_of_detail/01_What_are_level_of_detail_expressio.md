---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/level_of_detail/01_What_are_level_of_detail_expressio"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/level-of-detail"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Level of detail (LOD) expressions - What are level of detail expressions?

[← overview](<_index.md>) · [Defining expressions at a fixed level of detail →](<02_Defining_expressions_at_a_fixed_le.md>) · section 1/5 of [Level of detail (LOD) expressions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Use level of detail expressions to control aggregation granularity independently of the grouping in your visualizations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/level-of-detail](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/level-of-detail); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Level of detail expressions allow you to specify exactly which dimensions should be used when calculating an aggregate, regardless of the dimensions present in your visualization. This gives you fine-grained control over the scope of your calculations. Level of detail expressions can be either dimensions or measures.

There are two types of level of detail expressions:

- **Fixed level of detail**: Aggregate over pre-defined set of dimensions specified in the expression itself, ignoring all other dimensions in the visualization.
- **Coarser level of detail**: Aggregate at a coarser level than the visualization by excluding a specific dimension from the grouping set.

Level of detail expressions are authored using [window functions in dataset calculations](<../custom_calculations/_index.md>) in specific usage patterns.

### When to use level of detail expressions

Use level of detail expressions when you need to:

- Calculate percentages of total (for example, each category's share of total sales).
- Compare individual values to dataset-wide aggregates (for example, sales versus average sales).
- Create cohort or segment-level metrics that remain constant across different groupings.
- Perform multi-level aggregations in a single calculation.
