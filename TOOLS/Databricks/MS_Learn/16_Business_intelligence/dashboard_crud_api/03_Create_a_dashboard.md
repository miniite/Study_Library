---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/dashboard_crud_api/03_Create_a_dashboard"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/dashboard-crud-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use dashboard APIs to create and manage dashboards - Create a dashboard

[← Update a dashboard](<02_Update_a_dashboard.md>) · [Publish a dashboard →](<04_Publish_a_dashboard.md>) · section 3/5 of [Use dashboard APIs to create and manage dashboards](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Use the Dashboard API to manage dashboards, access, and permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/dashboard-crud-api](https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/dashboard-crud-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use the **Create dashboard** endpoint in the Lakeview API to move your dashboard between workspaces. The following example includes a sample request body and response that creates a new dashboard. The `serialized_dashboard` key from the previous example contains all the necessary details to create a duplicate draft dashboard.

The sample includes a new `warehouse_id` value corresponding to a warehouse in the new workspace. See [POST /api/2.0/lakeview/dashboards](https://docs.databricks.com/api/workspace/lakeview/create).

```
POST /api/2.0/lakeview/dashboards

Request body:

{
  "display_name": "Monthly Traffic Report 2",
  "warehouse_id": "5e2f98ab3476cfd0",
  "serialized_dashboard": "{\"pages\":[{\"name\":\"b532570b\",\"displayName\":\"New Page\"}]}",
  "parent_path": "/path/to/dir"
}

Response:

{
  "dashboard_id": "1e23fd84b6ac7894e2b053907dca9b2f",
  "display_name": "Monthly Traffic Report 2",
  "path": "/path/to/dir/Monthly Traffic Report 2.lvdash.json",
  "create_time": "2019-08-24T14:15:22Z",
  "update_time": "2019-08-24T14:15:22Z",
  "warehouse_id": "5e2f98ab3476cfd0",
  "etag": "14350695",
  "serialized_dashboard": "{\"pages\":[{\"name\":\"b532570b\",\"displayName\":\"New Page\"}]}",
  "lifecycle_state": "ACTIVE",
  "parent_path": "/path/to/dir"
}
```

The only required property in the request body is a `display_name`. This tool can copy dashboard content or create new, blank dashboards.
