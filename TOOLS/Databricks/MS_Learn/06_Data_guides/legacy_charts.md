---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/legacy_charts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/visualizations/legacy-charts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate legacy line charts

**Learn page** · `upgrade-and-migration-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/visualizations/legacy-charts)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about line charts in Azure Databricks and how to migrate to from the legacy Line.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/visualizations/legacy-charts](https://learn.microsoft.com/en-us/azure/databricks/visualizations/legacy-charts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Learn about line charts in Azure Databricks and how to migrate from the legacy Line charts. Azure Databricks has three types of line charts: **Line** and legacy charts **Line (v2)** and **Line (v1)**.

## Comparison: Line chart types with time-series data

**Line** has custom plot options: setting a Y-axis range, showing or hiding markers, and applying log scale to the Y-axis and a built-in toolbar that supports a rich set of client-side interactions.

In addition, **Line**, **Line (v2)**, and **Line (v1)** charts treat time-series data in different ways:

| Line and Line (v2) | Line (v1) |
| --- | --- |
| Date and timestamp are supported. Line (v2) formats a date to local time. | Date and timestamp are treated as text. |
| Key can only be date, timestamp, or number. | Key can be of any type. |
| X-axis is ordered:   - Natural, linear ordering of date, timestamp, and number. - Gaps in time appear as gaps on the chart. | X-axis is categorical:   - Not ordered unless the data is ordered. - Gaps in time do not appear on the chart. |

## Notebook example: Migrate to Line from legacy line charts

The notebook in this example converts the date as string into timestamp (including time zone) using `unix_timestamp`.

To migrate to **Line** from **Line (v1)** or **Line (v2)**:

1. Click ![Button Down](<../_media/button_down_fd54f0_044ca6.png>) next to the bar chart ![Chart Button](<../_media/chart_button_b5ca3d_2644b2.png>) and select **Line**.

   ![Chart types](<../_media/display_charts_262c30_567cf4.png>)
2. For a Line (v1) chart, if the key column is not a date, timestamp, or number, you must parse the column to a date, timestamp, or number explicitly as demonstrated in the following notebook.

#### Timestamp conversion notebook

[Get notebook](https://docs.databricks.com/notebooks/source/timestamp-conversion.html)

## Use legacy line charts

To use legacy line charts, select them from the **Legacy Charts** drop-down menu.

![Legacy chart types](<../_media/display_legacy_charts_c2e81e_d47111.png>)
