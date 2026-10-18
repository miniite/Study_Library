---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/filters/01_Filter_interactivity_and_scope"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use dashboard filters - Filter interactivity and scope

[← overview](<_index.md>) · [Filter widgets →](<02_Filter_widgets.md>) · section 1/8 of [Use dashboard filters](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Learn how to use filter widgets on dashboards to focus on selected dataset fields and parameters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Dashboard authors can configure filters to be interactive, enabling viewers to adjust values dynamically or statically, where the dashboard author predefines filter values. Interactive filters let dashboard viewers select the dataset values in related visualizations. A dashboard editor configures static filter values and applies them only to the widget where they are configured, enabling unique views of the same dataset across widgets.

Dashboard filters operate at different scopes, each with specific characteristics:

- **Global filters:** Interactive filters that apply across all pages in a dashboard for visualizations that share one or more datasets. Viewers can adjust these values dynamically, and changes affect the entire dashboard. See  [Global filters](#global-filters).
- **Page-level filters:** Interactive filter widgets that apply to all visualizations on the same page that share one or more datasets. Viewers can modify these values to change the view for that specific page.
- **Widget-level filters:** Static filters that apply only to individual visualization widgets where they are configured. Dashboard authors set filters with values that viewers cannot change. These filters create unique views of the same dataset across different widgets.
- **Ignored filters:** A per-widget setting that makes an individual visualization ignore selected filters or cross-filter selections, or all of them in a tier, so that widget stays fixed while the rest of the dashboard keeps filtering. See  [Ignore filters for a widget](#ignored-filters).
- **Drill-through:** An interactive navigation method that lets viewers click a chart element to open a target page with filters automatically populated based on their selection. See [Use drill-through to filter data](#drill-through-filter).

## Active filter bar

All active filters on a dashboard are shown in the active filter bar near the top of the dashboard. Any filter (global or page-level) not set to **All**, as well as any cross-filtering, appears in this bar. The active filter bar displays all global and page-level filters along with their values, whether the value is set by the user or inherited from a default.

![Active filter bar on a published dashboard.](<../../_media/active_filters_bar_1058d8_842069.png>)

## Filter application behavior

By default, filters apply immediately when a viewer selects a value from a drop-down menu. Dashboard authors can configure filters to apply only when the viewer clicks an **Apply** button, allowing viewers to select multiple filter values before updating the dashboard. To configure filter application behavior, see [Configure filter application behavior](<../settings.md#apply-filters>).

## Copy and paste filters

You can copy and paste filters between the canvas and the global filter panel to quickly reorganize your dashboard layout:

1. Select a filter widget on the canvas or in the global filter panel.
2. Right-click and select **Cut** or **Copy**, or use keyboard shortcuts (Ctrl+X or Ctrl+C on Windows/Linux, Cmd+X or Cmd+C on macOS).
3. Right-click an empty space in the global filter panel or on the page canvas.
4. Select **Paste**, or use the keyboard shortcut (Ctrl+V on Windows/Linux, Cmd+V on macOS).

This feature only works within the same dashboard. You cannot copy filters across different dashboards.

## Global filters

To view all global filters, click the ![Filter icon.](<../../_media/filtericon_1da994_2884a6.svg>) filter icon in the upper-left corner of the dashboard. A panel opens on the right side of the dashboard.

To create a global filter:

1. Click the ![Filter icon.](<../../_media/filtericon_1da994_2884a6.svg>) filter icon in the upper-left corner of the dashboard canvas.
2. Click **+**. The filter configuration panel opens on the right side of the canvas.
3. Set up the filter configuration as you would any other interactive filter widget. For examples of setting up filter widgets, see [Dashboard filter types](<../filter_types.md>).

Note

When you publish a dashboard with the global filters panel open, the panel remains open for viewers when they first load the published dashboard.
