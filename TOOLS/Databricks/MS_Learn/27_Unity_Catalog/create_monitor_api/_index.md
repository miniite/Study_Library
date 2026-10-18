---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/create_monitor_api"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/create-monitor-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a data profile using the API

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/create-monitor-api)

<!-- explainer:start -->
> **From Microsoft Learn** - Deprecated. Learn how to use the legacy quality\_monitors API to create a data profile for a table. Learn about the types of profiles available.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/create-monitor-api](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/create-monitor-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to create a data profile in Databricks using the Databricks SDK and describes the parameters used in API calls. You can also create and manage a data profile using the REST API.

For reference information, see the [data profiling SDK reference](https://databricks-sdk-py.readthedocs.io/en/latest/workspace/dataquality/data_quality.html) and the [REST API reference](https://docs.databricks.com/api/workspace/dataquality).

You can create a profile on any managed or external Delta table registered in Unity Catalog. Only a single profile can be created in a Unity Catalog metastore for any table.

Note

For information about the deprecated `quality_monitors` API, see [Create a data profile using the `quality_monitors` API (deprecated)](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/create-monitor-api-legacy).

## Sections (read in order)

1. [Requirements + Profile types](<01_Requirements_Profile_types.md>)
2. [Refresh and view results](<02_Refresh_and_view_results.md>)
3. [Schedule](<03_Schedule.md>)
4. [Notifications](<04_Notifications.md>)
