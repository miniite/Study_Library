---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/types/03_Box_chart"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI/BI dashboard visualization types - Box chart

[← Bar chart](<02_Bar_chart.md>) · [Bubble chart →](<04_Bubble_chart.md>) · section 3/17 of [AI/BI dashboard visualization types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/17)** - Learn about the types of visualizations available in AI/BI dashboards, including area, bar, line, maps, sankey, and more. For notebook and SQL visualizations, see notebook visualization types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The box chart visualization shows the distribution summary of numerical data, optionally grouped by category. Using a box chart visualization, you can quickly compare the value ranges across categories and visualize the locality, spread, and skewness groups of the values through their quartiles. In each box, the darker line shows the interquartile range. For more information about interpreting box plot visualizations, see the [Box chart article](https://en.wikipedia.org/wiki/Box_plot) on Wikipedia.

![Box chart example](<../../_media/box_b42b7f_87fa4a.png>)

For the provided box chart example, the following values were set:

- X column (dataset column): `l-returnflag`
- Y columns (dataset column): `l_extendedprice`
- X display name: `Return flag1`
- Y display name: `Extended price`

**SQL query**: For this box chart visualization, the following SQL query was used to generate the dataset.

```sql
SELECT * FROM samples.tpch.lineitem;
```
