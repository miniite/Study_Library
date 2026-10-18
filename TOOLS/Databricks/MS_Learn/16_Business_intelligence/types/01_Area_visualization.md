---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/types/01_Area_visualization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI/BI dashboard visualization types - Area visualization

[← overview](<_index.md>) · [Bar chart →](<02_Bar_chart.md>) · section 1/17 of [AI/BI dashboard visualization types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/17)** - Learn about the types of visualizations available in AI/BI dashboards, including area, bar, line, maps, sankey, and more. For notebook and SQL visualizations, see notebook visualization types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Area visualizations combine the line and bar visualizations to show how one or more groups' numeric values change over the progression of a second variable, typically that of time. They are often used to show sales funnel changes through time.

To adjust the layout:

- Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu in the **Y Axis** section of the visualization editing panel.
- In the **Layout** section, choose **Stack** or **100% Stack**.

![Area visualization example](<../../_media/area_529239_a5f652.png>)

**Configuration values**: For the provided area visualization example, the following values were set:

- Dataset: samples.tpch.orders
- Visualization: Area
- Title: `Total price and order year by order priority and clerk`
- X-axis:
  - Field: `o_orderdate`
  - Transform: `Yearly`
  - Scale Type: `Continuous`
  - Display name: `Order year`
- Y-axis:
  - Field: `o_totalprice`
  - Display name: `Total price`
  - Scale Type: `Continuous`
  - Transform: `Sum`
- Color:
  - Field: `o_orderpriority`
  - Legend title: `Order priority`
- Filter
  - Field: `TPCH orders.o_clerk`

**SQL query**: For this area visualization, the following SQL query was used to generate the dataset named `TPCH orders`.

```sql
SELECT * FROM samples.tpch.orders;
```
