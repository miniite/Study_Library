---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/types/10_Heatmap_chart"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI/BI dashboard visualization types - Heatmap chart

[← Gantt chart](<09_Gantt_chart.md>) · [Histogram chart →](<11_Histogram_chart.md>) · section 10/17 of [AI/BI dashboard visualization types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/17)** - Learn about the types of visualizations available in AI/BI dashboards, including area, bar, line, maps, sankey, and more. For notebook and SQL visualizations, see notebook visualization types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Heatmap charts blend features of bar charts, stacked charts, and bubble charts, allowing you to visualize numerical data using colors.

For example, the following heatmap visualizes the count of orders based on their priority and shipping method. The x-axis represents different order priorities, while the y-axis represents various shipping methods. The color intensity indicates the sum of order counts, with a legend showing the order count scale.

Note

Heatmaps can display up to 64K rows or 10MB.

![Heatmap example](<../../_media/heatmap_db929a_f484e1.png>)

**Configuration values**: For this heatmap chart visualization, the following values were set:

- Dataset: samples.tpch.orders
- Visualization: Heatmap
- X axis: `priority`
- Y axis: `ship_mode`
- Color column:
  - Dataset column: `order_count`
  - Aggregation type: `SUM`
- X-axis name (override default value): `Order Priority`
- Y-axis name(override default value): `Shipping method`
- Color ramp: `Green Blue`

**SQL query**: For this heatmap chart visualization, the following SQL query was used to generate the dataset.

```sql
SELECT
    o.o_orderpriority AS priority,
    l.l_shipmode AS ship_mode,
    COUNT(*) AS order_count,
    o.o_orderdate
FROM
    samples.tpch.orders AS o
JOIN
    samples.tpch.lineitem AS l
ON
    o.o_orderkey = l.l_orderkey
GROUP BY
    o.o_orderpriority,
    l.l_shipmode,
    o.o_orderdate
ORDER BY
    priority,
    ship_mode;
```
