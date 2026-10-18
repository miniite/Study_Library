---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/filters/07_Ignore_filters_for_a_widget"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use dashboard filters - Ignore filters for a widget

[← Apply cross-filtering](<06_Apply_cross_filtering.md>) · [Use drill-through to filter data →](<08_Use_drill_through_to_filter_data.md>) · section 7/8 of [Use dashboard filters](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Learn how to use filter widgets on dashboards to focus on selected dataset fields and parameters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, a filter or a cross-filter selection applies to every visualization built on the same dataset. When a dashboard uses a semantic model, defined through dashboard relationships, selections also flow across related datasets through the join graph. The ignored filters setting lets a dashboard author override this behavior for a single widget, so that widget ignores specific filters or cross-filter selections while the rest of the dashboard continues to respond. This is useful when you want to keep a reference value in view. For example, you can keep a "Total revenue (all regions)" counter fixed even when a viewer applies a **Region** filter elsewhere on the page. For more information about semantic models, see [Dashboard relationships](<../dashboard_relationships/_index.md>).

A dashboard author sets ignored filters on each widget. The ignored filters setting applies to filters and cross-filtering only. Parameters aren't affected.

To set ignored filters for a widget:

1. Select the widget on the canvas. The configuration panel opens on the right side of the screen.
2. In the configuration panel, find **Ignored filters** and open the picker.
3. Select the filters and visualizations you want the widget to ignore. The picker groups the available sources into two tiers:
   - **Global filters:** The global filters defined for the dashboard.
   - **Page filters:** The sources on the current page, grouped into **Filter** (filter widgets) and **Visualization** (visualizations that support cross-filtering).
4. To make the widget ignore every source in a tier, select **All** for that tier.

![The Ignored filters picker open on a widget, showing the Global filters and Page filters tiers with the Filter and Visualization sub-groups.](<../../_media/ignored_filters_picker_8f719b_c7c216.png>)

The widget stops responding to the sources you select. If the dashboard uses a semantic model, an ignored source is suppressed even where it would otherwise reach the widget across the join path. Other widgets on the dashboard continue to filter as before.

Note

The ignored filters setting doesn't affect drill-through. A widget still responds to drill-through selections, even for a source it ignores. See [Use drill-through to filter data](#drill-through-filter).

### Set ignored filters with the assistant

You can set ignored filters with natural language instead of configuring the widget by hand. Describe what you want in the dashboard authoring assistant, and it sets the widget's ignored filters for you. For example: "Keep this total independent of the Region filter." A single request can name several filters or cross-filter visualizations for the widget to ignore.
