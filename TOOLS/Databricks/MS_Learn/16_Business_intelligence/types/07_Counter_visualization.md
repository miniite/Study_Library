---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/types/07_Counter_visualization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI/BI dashboard visualization types - Counter visualization

[← Combo chart](<06_Combo_chart.md>) · [Funnel chart →](<08_Funnel_chart.md>) · section 7/17 of [AI/BI dashboard visualization types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/17)** - Learn about the types of visualizations available in AI/BI dashboards, including area, bar, line, maps, sankey, and more. For notebook and SQL visualizations, see notebook visualization types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Counters display a single value prominently, with an option to compare them against an offset value. To use counters, specify which data to display on the counter visualization for the **Value** and **Comparison** columns. Optionally, choose a date column and aggregation to show a sparkline in the chart.

![Counter example](<../../_media/counter_87d453_ee4e1b.png>)

You can set conditional formatting and customize the text style in the **Value** configuration details.

![Conditional formatting options for the displayed counter chart.](<../../_media/counter_customization_options_58ff31_53916e.png>)

### Hide date labels and the sparkline

By default, the counter shows date labels beside the current and comparison values, along with a background sparkline. You can hide each element independently. These controls change only the display, so existing dashboards continue to show both elements.

- To hide the background sparkline, turn off the **Show sparkline** switch in the **Sparkline** section of the counter editor. Hiding the sparkline removes only the background chart. It does not change the counter value, the comparison, or the underlying query.
- To hide the dates shown beside the current and comparison values, select **Hide date labels** in the date field's settings popover. Hiding the date labels does not remove the date field, which remains active for sorting and period comparisons.

### Format template

To add custom prefix or suffix text around a counter value, enable **Format template** in the **Value** configuration details. Use `{{ }}` syntax to reference values in the template:

- `{{ @ }}` — the raw counter value
- `{{ @formatted }}` — the formatted counter value, with any number formatting applied
- `{{ FieldName }}` — any other dataset field, such as `{{ Region }}` or `{{ SUM(Profit) }}`

**Configuration values**: For this counter visualization example, the following values were set:

- Dataset: `samples.tpch.orders`
- Visualization: Counter
- Title: `Orders: Total price by date (compared to the previous day)`
- Value:
  - Date: `DAILY(o_orderdate)`
  - Value: `total price`
- Comparison:
  - Field: `o_orderdate`
  - Days ago offset: -1

**SQL query**: For this counter visualization, the following SQL query was used to generate the dataset:

```sql
SELECT
  SUM(o_totalprice) AS `total price`,
  o_orderdate
FROM
  samples.tpch.orders
GROUP BY o_orderdate
ORDER BY o_orderdate DESC;
```

## Custom visualization

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Custom visualizations let you build charts with the [Vega-Lite](https://vega.github.io/vega-lite/) library when you need a chart type or customization beyond the built-in options. Select **Custom Viz** under the **Advanced** visualization section. For more information, see [Custom visualizations in AI/BI dashboards](<../custom_visualizations/_index.md>).
