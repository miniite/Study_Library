---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/concepts_44e824/05_Interactivity"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dashboard concepts - Interactivity

[← Visualizations](<04_Visualizations.md>) · [Publishing and sharing →](<06_Publishing_and_sharing.md>) · section 5/7 of [Dashboard concepts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Learn about AI/BI dashboards, a data visualization platform for building interactive reports and sharing insights across your organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/concepts](https://learn.microsoft.com/en-us/azure/databricks/dashboards/concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Filters and interactive features allow viewers to explore dashboards dynamically and focus on specific data. AI/BI dashboards support multiple filter scopes and types.

| Filter scope | Description |
| --- | --- |
| [Global filters](<../filters/01_Filter_interactivity_and_scope.md#global-filters>) | Apply across all pages and visualizations in the dashboard. Use for high-level filtering like date ranges or regions. |
| [Page-level filters](<../filters/_index.md>) | Apply only to visualizations on the current page. Use to create page-specific views of the data. |
| [Widget-level filters](<../filters/_index.md>) | Apply to individual visualizations. Use for visualization-specific filtering without affecting other widgets. |

Interactive capabilities include:

- **Field filters**: Filter on specific columns with operators like equals, contains, greater than, and more
- **Parameters**: Create dynamic filters that can be referenced in SQL queries and calculations
- **Cross-filtering**: Click on data points in one visualization to filter others on the same page
- **Drill-through**: Navigate between dashboard pages while preserving filter context

For details, see [Use dashboard filters](<../filters/_index.md>).

## Mobile layout

When a dashboard is viewed on a small screen in Genie One, it automatically switches to a mobile-friendly layout without rebuilding. No configuration is required. The layout adapts to the device orientation:

- In portrait orientation, widgets reflow to a single column and spacing adjusts for touch interaction, making the dashboard easy to read on small screens.
- In landscape orientation, the dashboard preserves its original design on both phones and tablets.

![A published dashboard displayed in a mobile-friendly single-column layout on a small screen.](<../../_media/mobile_layout_26f6a3_93da30.png>)
