---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/workspace_dashboard_api/04_Step_5_Retrieve_metadata"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/workspace-dashboard-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage dashboards with Workspace APIs - Step 5: Retrieve metadata

[← Step 3: Import a dashboard](<03_Step_3_Import_a_dashboard.md>) · [Step 6: Publish a dashboard →](<05_Step_6_Publish_a_dashboard.md>) · section 4/5 of [Manage dashboards with Workspace APIs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Use the Databricks REST APIs to create and manage dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/workspace-dashboard-api](https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/workspace-dashboard-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can retrieve metadata for any workspace object, including an AI/BI dashboard. See [GET /api/2.0/workspace/get-status](https://docs.databricks.com/api/workspace/workspace/getstatus).

The following example shows a `get-status` request for the imported dashboard from the previous example. The response includes details affirming that the file has been successfully imported as a `"DASHBOARD"`. Also, it consists of a `"resource_id"` property that you can use as an identifier with the Lakeview API.

```
GET /api/2.0/workspace/get-status

Query parameters:
{
        "path": "/Users/first.last@example.com/examples_folder/myseconddashboard.lvdash.json"
}

Response:
{
        "object_type": "DASHBOARD",
        "path": "/Users/first.last@example.com/examples_folder/myseconddashboard.lvdash.json",
        "object_id": 7616304051637820,
        "resource_id": "9c1fbf4ad3449be67d6cb64c8acc730b"
}
```
