---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/custom_visualizations/03_Filter_other_widgets_on_selection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/custom-visualizations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom visualizations in AI/BI dashboards - Filter other widgets on selection

[← Inherit the dashboard theme](<02_Inherit_the_dashboard_theme.md>) · [Example visualizations →](<04_Example_visualizations.md>) · section 3/10 of [Custom visualizations in AI/BI dashboards](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/10)** - Use custom visualizations to build Vega-Lite charts in AI/BI dashboards, including gauge, radar, bullet, sunburst, and radial charts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/custom-visualizations](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/custom-visualizations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A custom visualization can act as a cross-filter source: when a user clicks a mark, the selection filters the other widgets on the dashboard. To enable this, add a point selection parameter with the reserved name `databricks_mark_selection`. The renderer detects this name and connects the selection to the dashboard's cross-filter state.

```json
"params": [
  {
    "name": "databricks_mark_selection",
    "select": { "type": "point", "fields": ["categoryName"] }
  }
]
```

The following requirements apply:

- The parameter `name` must be exactly `databricks_mark_selection`. Any other name is treated as a regular parameter and does not drive cross-filtering.
- `select.type` must be `point`. Interval (brush) selections are not supported as cross-filter sources.
- `select.fields` must list the field names defined in the **Fields** section of the widget configuration, not the raw column names.
- List only dimension (grouping) fields in `select.fields`. Aggregated measures, such as `SUM(...)` or `AVG(...)`, cannot drive a cross-filter.
- To select on multiple fields, list them together: `"fields": ["categoryName", "regionName"]`.

### Highlight selected marks

To highlight selected marks, use `stroke` and `strokeWidth` conditions on a fill-based mark (such as `bar`, `arc`, or `rect`) and keep the `color` encoding bound to your field. Use `{ "expr": "colors.markHighlightColor" }` for the stroke so the highlight stays legible in both light and dark modes.

The following example filters the rest of the dashboard by `categoryName` when a bar is clicked. Selected bars get a themed stroke, and unselected bars dim while keeping their color encoding.

JSON specification

```json
{
  "$schema": "https://vega.github.io/schema/vega-lite/v6.json",
  "data": { "name": "databricks_query" },
  "width": "container",
  "height": "container",
  "config": { "autosize": { "type": "fit", "contains": "padding" } },
  "params": [
    {
      "name": "databricks_mark_selection",
      "select": { "type": "point", "fields": ["categoryName"] }
    }
  ],
  "mark": { "type": "bar", "stroke": null },
  "encoding": {
    "x": { "field": "categoryName", "type": "nominal" },
    "y": { "field": "salesValue", "type": "quantitative" },
    "color": { "field": "categoryName", "type": "nominal" },
    "fillOpacity": {
      "condition": { "param": "databricks_mark_selection", "value": 1 },
      "value": 0.3
    },
    "stroke": {
      "condition": {
        "param": "databricks_mark_selection",
        "empty": false,
        "value": { "expr": "colors.markHighlightColor" }
      },
      "value": null
    },
    "strokeWidth": {
      "condition": { "param": "databricks_mark_selection", "empty": false, "value": 2 },
      "value": 0
    }
  }
}
```

## Resize a chart automatically

To make a chart resize to fit its container, add the following settings at the top level of your specification:

```json
"width": "container",
"height": "container",
"config": {
  "autosize": {
    "type": "fit",
    "contains": "padding"
  }
}
```
