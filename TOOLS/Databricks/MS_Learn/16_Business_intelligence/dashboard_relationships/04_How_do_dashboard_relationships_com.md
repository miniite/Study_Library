---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/dashboard_relationships/04_How_do_dashboard_relationships_com"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/dashboard-relationships/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dashboard relationships - How do dashboard relationships compare to metric views?

[← How do cross-dataset measures work?](<03_How_do_cross_dataset_measures_work.md>) · [overview ↑](<_index.md>) · section 4/4 of [Dashboard relationships](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Dashboard relationships build multi-fact semantic models scoped to an AI/BI dashboard by defining how datasets join, without pre-joining data in SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/dashboard-relationships/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/dashboard-relationships/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Both can model the same join graph, but they solve different problems:

- **Metric views are fixed grain.** You query them directly with SQL, and they're a good fit for star and snowflake schemas.
- **Dashboard relationships are dynamic grain.** They let you mix and match fields and measures from any table across the semantic graph, so they're a better fit for modeling across multiple fact tables.

A dashboard relationship graph can include metric views as nodes, with relationships as the edges that connect them. The metric view handles the single-grain logic, and relationships handle the multi-fact layer on top.

| Aspect | Dashboard relationships | Metric views |
| --- | --- | --- |
| Scope | A single dashboard | Unity Catalog, shared across dashboards, Genie Agents, and other tools |
| Best for | Prototyping, dashboard-specific analysis, iterating quickly | Metrics that need to be governed and reused consistently |
| Creates a UC object | No | Yes |

If you start with a dashboard relationship and later need the same model governed and shared, you can promote it to a metric view. See [Unity Catalog metric views](<../../27_Unity_Catalog/metric_views.md>) and [Export to a Unity Catalog metric view](<../local_metric_views.md#export-to-uc>). For a broader comparison of all the data modeling options available in AI/BI dashboards, see [Choose the right approach](<../data_modeling.md#choose>).

### What is the difference between fixed grain and dynamic grain?

Granularity affects which fields you can select and the grain at which they're expressed. A metric view locks a table at a fixed granularity, such as customer-level, while relationships are dynamic, based on the fields used in the dashboard, such as customer-, order-, or shipment-level.

The difference comes down to the root. A metric view bakes the root into the dimension at definition time: `Customer` is always the root, so every query groups by `Customer`, and the field picker only ever offers `Customer` as a grouping field, even though it still pulls measures from any connected fact table. Dashboard relationships choose the root per query instead: either `Orders` or `Shipments` can serve as the root, depending on whichever field you add first, so the field picker lets you group by any of the connected tables rather than just the dimension.

![Figure 4: Metric view root fixed at definition time, compared with dashboard relationships choosing root per query](<../../_media/dashboard_relationships_grain_comparison_0c7b1a.png>)

*Figure 4. The root is fixed in a metric view but chosen per query in a dashboard relationship.*

Despite that difference, both share the same underlying limit: you still can't group one fact table's measure by another fact table's column directly, because the two only meet at the shared dimension.

### Why are dashboard relationships scoped to a dashboard?

Support for relationships in Unity Catalog is in progress.

## Additional resources

- [Create dashboard relationships](<../create_relationships.md>)
- [Data modeling in AI/BI dashboards](<../data_modeling.md>)
- [Local metric views](<../local_metric_views.md>)
- [Unity Catalog metric views](<../../27_Unity_Catalog/metric_views.md>)
