---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/bi_metric_view/03_Supported_scenarios"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/bi-metric-view"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use BI compatibility mode to query metric views - Supported scenarios

[← How BI compatibility mode works](<02_How_BI_compatibility_mode_works.md>) · [Dimensions vs. measures →](<04_Dimensions_vs_measures.md>) · section 3/5 of [Use BI compatibility mode to query metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to enable BI compatibility mode to query Databricks Unity Catalog metric views from external BI tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/bi-metric-view](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/bi-metric-view); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following BI tool features work for most BI tools when you enable BI compatibility mode.

| Scenario | Description |
| --- | --- |
| Basic measure visualization | Use a measure in a chart or table value field to display aggregated results. |
| Filters | Apply filters to dimension or measure columns in your visuals. |
| Dimension slicers | Use dimension columns as slicer or filter controls. |
| Cross-filtering | Click a value in one visual to filter related visuals on the same page. |
| Drill-through | Drill into a detail page filtered by a specific value. |
| TopN filtering | Show the top or bottom N values ranked by a column. |
| Data preview | Use data preview and schema discovery. Measures display as null in previews. |
| Visual calculations | Client-side calculations applied to already-aggregated results (for example, running totals and ranking). |
