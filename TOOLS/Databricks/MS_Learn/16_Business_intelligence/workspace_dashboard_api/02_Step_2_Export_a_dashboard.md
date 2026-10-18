---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/workspace_dashboard_api/02_Step_2_Export_a_dashboard"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/workspace-dashboard-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage dashboards with Workspace APIs - Step 2: Export a dashboard

[← Prerequisites + Step 1: Explore a workspace directory](<01_Prerequisites_Step_1_Explore_a_wor.md>) · [Step 3: Import a dashboard →](<03_Step_3_Import_a_dashboard.md>) · section 2/5 of [Manage dashboards with Workspace APIs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Use the Databricks REST APIs to create and manage dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/workspace-dashboard-api](https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/workspace-dashboard-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Workspace Export API [GET /api/2.0/workspace/export](https://docs.databricks.com/api/workspace/workspace/export) allows you to export the contents of a dashboard as a file. AI/BI dashboard files reflect the draft version of a dashboard. The response in the following examples shows the contents of a minimal dashboard definition. To explore and understand more serialization details, try exporting some of your own dashboards.

### Download the exported file

The following example shows how to download a dashboard file using the API.

The `"path"` property in this example ends with the file type extension `lvdash.json`, an AI/BI dashboard. The filename, as it appears in the workspace, precedes that extension. In this case, it's `mydashboard`.

Additionally, the `"direct_download"` property for this request is set to `true` so the response is the exported file itself, and the `"format"` property is set to `"AUTO"`.

Note

The `"displayName"` property, shown in the pages property of the response, does not reflect the visible name of the dashboard in the workspace.

```
GET /api/2.0/workspace/export

Query parameters:
{
  "path": "/Users/first.last@example.com/examples_folder/mydashboard.lvdash.json",
  "direct_download": true,
  "format": "AUTO"
}

Response:
{
  "pages": [
    {
      "name": "880de22a",
      "displayName": "New Page"
    }
  ]
}
```

### Encode the exported file

The following code shows an example response where `"direct_download"` property is set to false. The response contains content as a base64 encoded string.

```
GET /api/2.0/workspace/export

Query parameters:
{
    "path": "/Users/first.last@example.com/examples_folder/mydashboard.lvdash.json",
    "direct_download": false
}

Response:
{
    "content": "IORd/DYYsCNElspwM9XBZS/i5Z9dYgW5SkLpKJs48dR5p5KkIW8OmEHU8lx6CZotiCDS9hkppQG=",
    "file_type": "lvdash.json"
}
```
