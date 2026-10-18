---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/dashboard_crud_api/02_Update_a_dashboard"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/dashboard-crud-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use dashboard APIs to create and manage dashboards - Update a dashboard

[← Prerequisites + Get a draft dashboard](<01_Prerequisites_Get_a_draft_dashboar.md>) · [Create a dashboard →](<03_Create_a_dashboard.md>) · section 2/5 of [Use dashboard APIs to create and manage dashboards](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Use the Dashboard API to manage dashboards, access, and permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/dashboard-crud-api](https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/dashboard-crud-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use the `dashboard_id` in the previous response to update the new AI/BI dashboard created with that operation. The following example shows a sample request and response. The `dashboard_id` from the previous example is included as a path parameter.

The `display_name` and `warehouse_id` have been changed. The updated dashboard has a new name and assigned default warehouse, as shown in the response. The `etag` field is optional. If the version specified in the `etag` does not match the current version, the update is rejected.

```
PATCH /api/2.0/lakeview/dashboards/04aab30f99ea444490c10c85852f216c

Request body:

{
  "display_name": "Monthly Traffic Report 2",
  "warehouse_id": "c03a4f8a7162bc9f",
  "etag": "80611980"
}

Response:

{
  "dashboard_id": "04aab30f99ea444490c10c85852f216c",
  "display_name": "Monthly Traffic Report 2",
  "path": "/path/to/dir/Monthly Traffic Report 2.lvdash.json",
  "create_time": "2019-08-24T14:15:22Z",
  "update_time": "2019-08-24T14:15:22Z",
  "warehouse_id": "c03a4f8a7162bc9f",
  "etag": "80611981",
  "serialized_dashboard": "{\"pages\":[{\"name\":\"b532570b\",\"displayName\":\"New Page\"}]}",
  "lifecycle_state": "ACTIVE",
  "parent_path": "/path/to/dir"
}
```
