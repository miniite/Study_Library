---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/level_of_detail/04_Examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/level-of-detail"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Level of detail (LOD) expressions - Examples

[← Defining expressions at a coarser level of detail](<03_Defining_expressions_at_a_coarser.md>) · [Limitations →](<05_Limitations.md>) · section 4/5 of [Level of detail (LOD) expressions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Use level of detail expressions to control aggregation granularity independently of the grouping in your visualizations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/level-of-detail](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/level-of-detail); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Product sale frequency

Calculating the number of sales for each product is straightforward, but calculating the total count of products within specific sales ranges requires a different approach. For example, consider how you would create a histogram that shows counts of products grouped by sales volume buckets.

Custom calculations:

- Define `sale_count` as a fixed level of detail expression: `COUNT(*) OVER (PARTITION BY Product)`

Usage: Create a bar chart grouped by `sale_count` on the x-axis, and select `COUNT(*)` on the y-axis.

### Compare to cohort average

How do deal sizes compare to the average deal size in their same region?

Custom calculations:

- Define `average_deal_amount_by_region` as a fixed level of detail expression: `AVG(deal_amount) OVER (PARTITION BY Region)`
- Define `percentage_of_region_average` as `deal_amount - average_deal_amount_by_region`

The above two expressions can also be combined into a single calculation.

Usage: Define a table and select `percentage_of_region_average` alongside any other dimension needed for the visualization
