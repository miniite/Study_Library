---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/workspace_dashboard_api/01_Prerequisites_Step_1_Explore_a_wor"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/workspace-dashboard-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage dashboards with Workspace APIs - Prerequisites + Step 1: Explore a workspace directory

[← overview](<_index.md>) · [Step 2: Export a dashboard →](<02_Step_2_Export_a_dashboard.md>) · section 1/5 of [Manage dashboards with Workspace APIs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Use the Databricks REST APIs to create and manage dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/workspace-dashboard-api](https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/workspace-dashboard-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

- Set up authentication to access Azure Databricks resources. To learn about authentication options and get setup instructions, see [Authorize access to Azure Databricks resources](<../../23_Developers/auth.md>).
- You need the workspace URL(s) that you want to access. See [Workspace instance names, URLs, and IDs](<../../05_Workspace_UI/workspace_details.md#workspace-instance-names-urls-and-ids>).
- Familiarity with the [Databricks REST API reference](https://docs.databricks.com/api/workspace/introduction).

The Workspace List API [GET /api/2.0/workspace/list](https://docs.databricks.com/api/workspace/workspace/list) allows you to explore the directory structure of your workspace. For example, you can retrieve a list of all files and directories in your current workspace.

In the following example, the `path` property in the request points to a folder named `examples_folder` stored in a user's home folder. The username is provided in the path, `first.last@example.com`.

The response shows that the folder contains a text file, a directory, and an AI/BI dashboard.

```
GET /api/2.0/workspace/list

Query Parameters:
{
"path": "/Users/first.last@example.com/examples_folder"
}

Response:
{
  "objects": [
    {
      "object_type": "FILE",
      "path": "/Users/first.last@example.com/examples_folder/myfile.txt",
      "created_at": 1706822278103,
      "modified_at": 1706822278103,
      "object_id": 3976707922053539,
      "resource_id": "3976707922053539"
  },
  {
      "object_type": "DIRECTORY",
      "path": "/Users/first.last@example.com/examples_folder/another_folder",
      "object_id": 2514959868792596,
      "resource_id": "2514959868792596"
  },
  {
      "object_type": "DASHBOARD",
      "path": "/Users/first.last@example.com/examples_folder/mydashboard.lvdash.json",
      "object_id": 7944020886653361,
      "resource_id": "01eec14769f616949d7a44244a53ed10"
    }
  ]
}
```
