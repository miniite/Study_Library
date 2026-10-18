---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/dashboard_relationships/03_How_do_cross_dataset_measures_work"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/dashboard-relationships/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dashboard relationships - How do cross-dataset measures work?

[← What data models are supported?](<02_What_data_models_are_supported.md>) · [How do dashboard relationships compare to metric views? →](<04_How_do_dashboard_relationships_com.md>) · section 3/4 of [Dashboard relationships](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Dashboard relationships build multi-fact semantic models scoped to an AI/BI dashboard by defining how datasets join, without pre-joining data in SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/dashboard-relationships/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/dashboard-relationships/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When fact tables share a conformed dimension, you can define a measure once at the model level and have it draw on more than one fact table. The query engine aggregates each fact table independently and combines the results at the shared dimension, so the measure stays correct no matter which fields a viewer adds to the visualization.

For example, with `Orders`, `Shipments`, and `Returns` joined through shared dimensions, you could define cross-dataset measures like these at the model level:

```
Net Revenue      = SUM(Orders.revenue) - SUM(Returns.refund)
Fulfillment Rate = SUM(Shipments.units) / SUM(Orders.units)
Return Rate      = SUM(Returns.units) / SUM(Orders.units)
```

Each of these draws on two fact tables at once, without fan-out or double-counting. [Figure 1](#full-model-diagram) shows the shared dimensions this relies on, where three fact tables meet at four conformed dimensions.

## Why field order matters

The first field you add sets the root, the table every other field is resolved against. From that root, three kinds of fields behave differently:

| Field type | Reachable from a non-root table? |
| --- | --- |
| Field (dimension) | Yes, through any many-to-one chain, however many hops |
| Measure (aggregate) | Yes, it aggregates independently, then joins at the shared dimension |
| Native column (unaggregated) | No, unless that fact table is the root |

So starting from `orders revenue` makes `customer region` and `shipments cost` both available, but not `ship mode`: a raw column on `Shipments`, unreachable because `Shipments` isn't the root. Start from `ship mode` instead, and the root flips, so now `Shipments`' own columns are available too.
