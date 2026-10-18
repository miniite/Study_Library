---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/dashboard_crud_api/01_Prerequisites_Get_a_draft_dashboar"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/dashboard-crud-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use dashboard APIs to create and manage dashboards - Prerequisites + Get a draft dashboard

[← overview](<_index.md>) · [Update a dashboard →](<02_Update_a_dashboard.md>) · section 1/5 of [Use dashboard APIs to create and manage dashboards](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Use the Dashboard API to manage dashboards, access, and permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/dashboard-crud-api](https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/dashboard-crud-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

- Set up authentication to access Azure Databricks resources. To learn about authentication options and get setup instructions, see [Authorize access to Azure Databricks resources](<../../23_Developers/auth.md>).
- You need the workspace URL(s) that you want to access. See [Workspace instance names, URLs, and IDs](<../../05_Workspace_UI/workspace_details.md#workspace-instance-names-urls-and-ids>).
- Familiarity with the [Databricks REST API reference](https://docs.databricks.com/api/workspace/introduction).

You can use the `dashboard_id` to pull dashboard details from a draft dashboard. The following sample request and response includes details for the current version of the draft dashboard in the workspace.

The `etag` field tracks the latest version of the dashboard. You can use this to verify the version before making additional updates.

```
GET /api/2.0/lakeview/dashboards/04aab30f99ea444490c10c85852f216c

Response:

{
  "dashboard_id": "04aab30f99ea444490c10c85852f216c",
  "display_name": "Monthly Traffic Report",
  "path": "/path/to/dir/Monthly Traffic Report.lvdash.json",
  "create_time": "2019-08-24T14:15:22Z",
  "update_time": "2019-08-24T14:15:22Z",
  "warehouse_id": "47bb1c472649e711",
  "etag": "80611980",
  "serialized_dashboard": "{\"pages\":[{\"name\":\"b532570b\",\"displayName\":\"New Page\"}]}",
  "lifecycle_state": "ACTIVE",
  "parent_path": "/path/to/dir"
}
```
