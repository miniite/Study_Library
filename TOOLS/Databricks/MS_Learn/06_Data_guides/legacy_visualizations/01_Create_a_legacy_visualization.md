---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/legacy_visualizations/01_Create_a_legacy_visualization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/visualizations/legacy-visualizations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Legacy visualizations - Create a legacy visualization

[← overview](<_index.md>) · [Machine learning visualizations →](<02_Machine_learning_visualizations.md>) · section 1/7 of [Legacy visualizations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Learn about legacy visualizations in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/visualizations/legacy-visualizations](https://learn.microsoft.com/en-us/azure/databricks/visualizations/legacy-visualizations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To create a legacy visualization from a results cell, click **+** and select **Legacy Visualization**.

Legacy visualizations support a rich set of plot types:

![Chart types](<../../_media/display_charts_262c30_567cf4.png>)

### Choose and configure a legacy chart type

To choose a bar chart, click the bar chart icon ![Chart Button](<../../_media/chart_button_b5ca3d_2644b2.png>):

![Bar chart icon](<../../_media/diamonds_bar_chart_03b22d_b8b9bc.png>)

To choose another plot type, click ![Button Down](<../../_media/button_down_fd54f0_044ca6.png>) to the right of the bar chart ![Chart Button](<../../_media/chart_button_b5ca3d_2644b2.png>) and choose the plot type.

### Legacy chart toolbar

Both line and bar charts have a built-in toolbar that support a rich set of client-side interactions.

![Chart toolbar](<../../_media/chart_toolbar_4680c7_ccd2ad.png>)

To configure a chart, click **Plot Options…**.

![Plot options](<../../_media/plot_options_1d112d_cfbe44.png>)

The line chart has a few custom chart options: setting a Y-axis range, showing and hiding points, and displaying the Y-axis with a log scale.

For information about legacy chart types, see:

- [Migrate legacy line charts](<../legacy_charts.md>)

### Color consistency across charts

Azure Databricks supports two kinds of color consistency across legacy charts: series set and global.

*Series set* color consistency assigns the same color to the same value if you have series with the
same values but in different orders (for example, A = `["Apple", "Orange", "Banana"]` and B =
`["Orange", "Banana", "Apple"]`). The values are sorted before plotting, so both legends are sorted
the same way (`["Apple", "Banana", "Orange"]`), and the same values are given the same colors. However,
if you have a series C = `["Orange", "Banana"]`, it would not be color consistent with set
A because the set isn't the same. The sorting algorithm would assign the first color to “Banana” in
set C but the second color to “Banana” in set A. If you want these series to be color consistent,
you can specify that charts should have global color consistency.

In *global* color consistency, each value is always mapped to the same color no matter what values
the series have. To enable this for each chart, select the **Global color consistency** checkbox.



Note

To achieve this consistency, Azure Databricks hashes directly from values to colors. To avoid
collisions (where two values go to the exact same color), the hash is to a large set of colors,
which has the side effect that nice-looking or easily distinguishable colors cannot be guaranteed;
with many colors there are bound to be some that are very similar looking.
