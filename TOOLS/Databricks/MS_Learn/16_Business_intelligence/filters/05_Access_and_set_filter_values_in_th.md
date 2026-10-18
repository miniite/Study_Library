---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/filters/05_Access_and_set_filter_values_in_th"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use dashboard filters - Access and set filter values in the URL

[← Filters in published dashboard URLs](<04_Filters_in_published_dashboard_URL.md>) · [Apply cross-filtering →](<06_Apply_cross_filtering.md>) · section 5/8 of [Use dashboard filters](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Learn how to use filter widgets on dashboards to focus on selected dataset fields and parameters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example shows a URL for a published dashboard that includes a selected filter value:

```
<databricks-instance>/dashboardsv3/<dashboard-id>/published?o=<workspace-id>&f_53eadf26~3490f286=10013
```

This example references a dashboard with three filters: **Time Range**, **Pickup Zip**, and **Dropoff Zip**. Only the **Pickup Zip** filter is assigned a value. In the URL, it has been set to `10013` using the identifier `f_53eadf26~3490f286`.

To create a dashboard similar to the one used in this example, see [Create a dashboard](<../create_dashboard/_index.md>).

### Specify relative date range values in the URL

If a relative time filter is used, such as **Last 5 minutes** or **Last 12 hours**, the corresponding value appears in the URL.

The following example shows a URL with the **Last 12 hours** selected.

```
<databricks-instance>/dashboardsv3/<dashboard-id>/published?o=<workspace-id>&f_53eadf26~3490f286=now-12h
```

In this case, the filter identifier `f_53eadf26~3490f286` is set to the relative value `now-12h`.

To specify day-level precision, use the `/d` modifier, which rounds the value to the start of the day. For example, `now-30d/d` represents 30 days ago at the start of the day. Gor more information about configuring date range parameters, see [Apply date range parameters](<../parameters/_index.md>).
