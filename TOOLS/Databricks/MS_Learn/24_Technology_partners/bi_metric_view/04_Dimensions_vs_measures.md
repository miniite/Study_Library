---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/bi_metric_view/04_Dimensions_vs_measures"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/bi-metric-view"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use BI compatibility mode to query metric views - Dimensions vs. measures

[← Supported scenarios](<03_Supported_scenarios.md>) · [Limitations →](<05_Limitations.md>) · section 4/5 of [Use BI compatibility mode to query metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to enable BI compatibility mode to query Databricks Unity Catalog metric views from external BI tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/bi-metric-view](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/bi-metric-view); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Metric views contain two types of columns: measures and dimensions. Understanding the difference is important when building reports.

- **Measures**: The aggregation logic of a measure is defined in the metric view (for example, `SUM(price * quantity)` or `COUNT(DISTINCT customer_id)`). In your BI tool, always leave the aggregation set to `SUM` for measure columns. The SQL engine automatically applies the correct measure logic. If you need a different aggregation, modify the measure definition in the metric view itself. Don't change the aggregation on the BI tool side.
- **Dimensions**: Dimensions behave like regular table columns. You can apply any standard BI operation to dimensions, including aggregations, grouping, filtering, sorting, and bucketing. If a numeric field acts as a dimension (not a measure), all standard aggregation types work normally on that field.

## Best practices

- Always include a single metric view in your data set. The metric view is your semantic definition.
- Create folders to organize dimension columns (for example, a "Date" folder for every dimension column from the Date dimension).
- Rename dimensions to have user-friendly names.
- Change numeric dimension columns to a non-aggregate summarization type.
- Create wrapper measures using `SUM()` for each measure column and hide the original measure columns (for example, `Total Sales = SUM('Store Sales'[total_sales])`).
- Organize the measures into a dedicated folder.
- Use only wrapper measures in your visuals.
