---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/filters/02_Filter_widgets"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use dashboard filters - Filter widgets

[← Filter interactivity and scope](<01_Filter_interactivity_and_scope.md>) · [Should I filter on a field or a parameter? →](<03_Should_I_filter_on_a_field_or_a_pa.md>) · section 2/8 of [Use dashboard filters](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Learn how to use filter widgets on dashboards to focus on selected dataset fields and parameters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Filter widgets are interactive elements that allow viewers to adjust page-level filter values on dataset fields and parameters.

To create a filter widget:

1. Click ![Filter icon.](<../../_media/filtericon_1da994_2884a6.svg>) **Add a filter (field/parameter)** to add a filter widget. Then, place the filter on a page in the dashboard canvas. The filter is selected and a configuration panel opens on the right side of the screen.
2. Turn on **Widget title** to show a title field in the widget. Edit the title on the widget.
3. Turn on **Description**.
4. From the **Filter** drop-down menu in the configuration panel, select **Date range picker**.
5. Click the ![New icon.](<../../_media/plusicon_83f045_936c65.svg>) plus icon next to the **Fields** menu. Click **tpep\_pickup\_datetime** from the drop-down menu.

Note

Query-based parameters combine a field filter and a parameter filter in a single widget. For more information, see [Query-based parameters](<../parameters/06_Query_based_parameters.md#query-based-parameters>).

## Set default filter values

Default values are used when the dashboard is refreshed without selecting a new filter value. To set a default value, select a value from the **Default value** drop-down in the filter widget's configuration settings.

Filters apply to the entire dataset. For small datasets, filters are applied in the browser to optimize performance. If the dataset is larger, the filter is added to the query that is run in the SQL warehouse. See [Dataset optimization and caching](<../caching.md>).
