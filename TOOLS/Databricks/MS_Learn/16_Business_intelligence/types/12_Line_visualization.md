---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/types/12_Line_visualization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI/BI dashboard visualization types - Line visualization

[← Histogram chart](<11_Histogram_chart.md>) · [Pivot visualization →](<13_Pivot_visualization.md>) · section 12/17 of [AI/BI dashboard visualization types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/17)** - Learn about the types of visualizations available in AI/BI dashboards, including area, bar, line, maps, sankey, and more. For notebook and SQL visualizations, see notebook visualization types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Line visualizations present the change in one or more metrics over time.

![Line visualization example](<../../_media/line_167581_988dac.png>)

**Configuration values**: For this line visualization example, the following values were set:

- Dataset: samples.tpch.orders
- Visualization: Line
- Title: `Average price and order year by order priority and clerk`
- X-axis:
  - Field: `o_orderdate`
  - Scale Type: `Continuous`
  - Transform: `Yearly`
  - Display name: `Order year`
- Y-axis:
  - Field: `o_totalprice`
  - Scale Type: `Continuous`
  - Transform: `Average`
  - Display name: `Average price`
- Color:
  - Field: `o_orderpriority`
  - Legend title: `Order priority`

**SQL query**: For this line chart visualization, the following SQL query was used to generate the dataset named `Orders data`.

```sql
SELECT * FROM samples.tpch.orders;
```

### Line shape

For line and area visualizations, the **Line shape** control sets how the chart connects data points:

- **Linear**: Connects points with straight segments. This is the default.
- **Smooth**: Connects points with a curved line.
- **Step**: Connects points with horizontal and vertical segments that form a stepped line.

The **Line shape** control isn't available for a line that uses the **Size** encoding.

## Path map

Path maps display lines on a map. Each line is drawn from a geometry column in the result set or by connecting a sequence of points in order. Use them to visualize routes, transit lines, rivers, or point-by-point trajectories such as GPS tracks.



For a configuration example and path map options, see [Path map options](<../maps/04_Path_map_options.md#path-map-options>).

## Pie visualization

Pie visualizations show proportionality between metrics. They are *not* meant for conveying time series data.

![Pie visualization example](<../../_media/pie_fbb1c0_c3507c.png>)

**Configuration values**: For this pie visualization example, the following values were set:

- Dataset: samples.tpch.orders
- Visualization: Pie visualization
- Title: `Total price by order priority and clerk`
- Angle:
  - Field: `o_totalprice`
  - Transform: `Sum`
  - Display name: `Total price`
- Color:
  - Field: `o_orderpriority`
  - Legend title: `Order priority`
- Filter
  - Field: `TPCH orders.o_clerk`

**SQL query**: For this pie visualization, the following SQL query was used to generate the dataset named `TPCH orders`.

```sql
SELECT * FROM samples.tpch.orders;
```
