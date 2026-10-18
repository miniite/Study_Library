---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/level_of_detail/05_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/level-of-detail"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Level of detail (LOD) expressions - Limitations

[← Examples](<04_Examples.md>) · [overview ↑](<_index.md>) · section 5/5 of [Level of detail (LOD) expressions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Use level of detail expressions to control aggregation granularity independently of the grouping in your visualizations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/level-of-detail](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/level-of-detail); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### DISTINCT in scalar window functions

You can't use `DISTINCT` directly in scalar window functions. For example, this doesn't work:

```sql
COUNT(DISTINCT customer_id) OVER (PARTITION BY region)
```

Instead, use `ARRAY_SIZE` with `COLLECT_SET`:

```sql
ARRAY_SIZE(COLLECT_SET(customer_id) OVER (PARTITION BY region))
```

### Aggregating scalar window functions

You can't directly aggregate a scalar window function (used for fixed level of detail) when authoring a measure expression.

Pattern 1: Define the window function as a separate dimension calculation and reference it in the measure expression, as in the [percent of total example](#fixed-example-pct-total) above.

Pattern 2: Alternatively, for decomposable aggregates like `SUM`, you can use nested aggregation, which first computes the inner aggregate (not windowed) in each group, and then aggregates across the group results in a second pass:

```sql
SUM(quantity) / SUM(SUM(quantity)) OVER ()
```

This pattern works for functions like `SUM`, `MIN`, `MAX`, and `COUNT`, but not for functions like `MEDIAN` or `PERCENTILE` which are not decomposable. Note the order of operations carefully as defined by the parentheses; an expression like `SUM(SUM(quantity) OVER ())`, though similar, will not be recognized as valid and should be expressed using the first pattern in this section.

Note

Do not use Pattern 2 in a pivot table. This might yield unexpected results because the window function applies after grouping, causing values to be counted more than once. Use Pattern 1 instead.

## Additional resources

- [What are custom calculations?](<../custom_calculations/_index.md>): Create reusable calculations that can reference other calculations.
- [Define calculations over a window](<../custom_calculations/_index.md>): The underlying syntax that powers level of detail expressions.
- [Custom calculation function reference](<../function_reference/_index.md>): Complete list of available aggregate and window functions.
- [Use level of detail (LOD) expressions in metric views](<../../27_Unity_Catalog/level_of_detail/_index.md>): LOD expressions in metric views.
