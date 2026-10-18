---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/types/02_Bar_chart"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI/BI dashboard visualization types - Bar chart

[← Area visualization](<01_Area_visualization.md>) · [Box chart →](<03_Box_chart.md>) · section 2/17 of [AI/BI dashboard visualization types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/17)** - Learn about the types of visualizations available in AI/BI dashboards, including area, bar, line, maps, sankey, and more. For notebook and SQL visualizations, see notebook visualization types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Bar charts represent the change in metrics over time or across categories and show proportionality, similar to a [pie](#pie) visualization.

![Bar visualization example](<../../_media/bar_e326c6_53986c.png>)

To adjust the layout:

- Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu in the **Y Axis** section of the visualization editing panel.
- In the **Layout** section, choose **Stack** or **100% Stack**, or **Group**.

**Configuration values**: For the provided bar chart example, the following values were set:

- Dataset: samples.tpch.orders
- Visualization: Bar
- Title: `Total price and order month by order priority and clerk`
- X-axis:
  - Field: `o_orderdate`
  - Transform: `Monthly`
  - Scale Type: `Continuous`
  - Display name: `Order month`
- Y-axis:
  - Field: `o_totalprice`
  - Scale Type: `Continuous`
  - Transform: `Sum`
  - Display name: `Total price`
- Color:
  - Field: `o_orderpriority`
  - Legend title: `Order priority`
- Filter
  - Field: `TPCH orders.o_clerk`

**SQL query**: The following SQL query generated the dataset `TPCH orders` for this bar visualization.

```sql
SELECT * FROM samples.tpch.orders;
```
