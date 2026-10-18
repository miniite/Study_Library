---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/basic_modeling/06_Best_practices"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/basic-modeling"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Model metric views - Best practices

[← Work with joins](<05_Work_with_joins.md>) · [overview ↑](<_index.md>) · section 6/6 of [Model metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Define the core components of a Unity Catalog metric view: sources, fields, measures, filters, and joins, so every user reports the same value for each KPI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/basic-modeling](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/basic-modeling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following guidelines when modeling metric views:

- **Model atomic measures**: Start by defining the simplest measures first (for example, `SUM(revenue)`, `COUNT(DISTINCT customer_id)`). Build complex measures using composability.
- **Standardize field values**: Use transformations (such as `CASE` statements) to convert database codes into clear business names (for example, convert order status 'O' to 'Open' and 'F' to 'Fulfilled').
- **Define scope with filters**: If a metric view should only include completed orders, define that filter in the metric view so users can't accidentally include incomplete data.
- **Use clear naming**: Metric names should be recognizable to business users (for example, "Customer Lifetime Value" instead of `cltv_agg_measure`).
- **Separate time fields**: Include granular time fields (such as "Order Date") and truncated time fields (such as "Order Month" or "Order Week") to enable both detail-level and trend analysis.

## Additional resources

- [Joins in metric views](<../joins/_index.md>)
- [Advanced techniques for metric views](<../advanced_techniques/_index.md>)
- [Agent metadata in metric views](<../agent_metadata/_index.md>)
- [Materialization for metric views](<../materialization/_index.md>)
- [Metric view YAML syntax reference](<../yaml_reference/_index.md>)
