---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/types/13_Pivot_visualization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI/BI dashboard visualization types - Pivot visualization

[← Line visualization](<12_Line_visualization.md>) · [Sankey diagram →](<14_Sankey_diagram.md>) · section 13/17 of [AI/BI dashboard visualization types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/17)** - Learn about the types of visualizations available in AI/BI dashboards, including area, bar, line, maps, sankey, and more. For notebook and SQL visualizations, see notebook visualization types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A pivot visualization aggregates records from a query result into a tabular display. It's similar to `PIVOT` or `GROUP BY` statements in SQL. You configure the pivot visualization with drag-and-drop fields.

For detailed information about pivot table configuration options, including sticky headers, conditional formatting, and adding links, see [Pivot table configuration](<../tables/02_Pivot_table_configuration.md#pivot-table-configuration>).

![Pivot example](<../../_media/pivot_aec243_483b8d.png>)

**Configuration values**: For this pivot visualization example, the following values were set:

- Dataset: samples.tpch.lineitem
- Visualization: Pivot
- Title: `Line item quantity by return flag and ship mode by supplier`
- Rows:
  - Field: `l_returnflag`
  - Display total: Checked
- Columns:
  - Field: `l_shipmode`
  - Display total: Checked
- Values
  - Field: `l_quantity`
  - Transform: Sum

**SQL query**: For this pivot visualization, the following SQL query was used to generate the dataset named `TPCH lineitem`.

```sql
SELECT * FROM samples.tpch.lineitem;
```

## Point map

Point maps display quantitative data as symbols placed at specific map locations. Markers are positioned using latitude and longitude coordinates, which must be included as part of the result set for this chart type.

![Point map example](<../../_media/point_map_example_b00938_49cc59.png>)

For a configuration example and point map options, see [Point map options](<../maps/03_Point_map_options.md#point-map-options>).
