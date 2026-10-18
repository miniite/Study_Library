---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/custom_visualizations/10_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/custom-visualizations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom visualizations in AI/BI dashboards - Limitations

[← More chart specifications - Sunburst chart](<09_More_chart_specifications_Sunburst.md>) · [overview ↑](<_index.md>) · section 10/10 of [Custom visualizations in AI/BI dashboards](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/10)** - Use custom visualizations to build Vega-Lite charts in AI/BI dashboards, including gauge, radar, bullet, sunburst, and radial charts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/custom-visualizations](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/custom-visualizations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Treemap charts aren't supported. Vega-Lite doesn't support treemaps.
- Image marks support only inline base64 `data:` image URLs (for example, `data:image/png;base64,...`) of 37 KB or less, in PNG, JPEG, or WebP format. Remote image URLs (`https:` or `http:`), relative URLs, SVG images, and field- or expression-driven image URLs aren't supported.
