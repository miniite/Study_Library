---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/dashboard_crud_api/04_Publish_a_dashboard"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/dashboard-crud-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use dashboard APIs to create and manage dashboards - Publish a dashboard

[← Create a dashboard](<03_Create_a_dashboard.md>) · [Publish a dashboard with service principal credentials →](<05_Publish_a_dashboard_with_service_p.md>) · section 4/5 of [Use dashboard APIs to create and manage dashboards](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Use the Dashboard API to manage dashboards, access, and permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/dashboard-crud-api](https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/dashboard-crud-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use the **Publish dashboard** endpoint to publish a dashboard, set credentials for viewers, and override the `warehouse_id` set in the draft dashboard. You must include the dashboard's UUID as a path parameter.

The request body sets the `embed_credentials` property to `false`. By default, `embed_credentials` is set to `true`. Embedding credentials allows account-level users to view dashboard data. See [Publish a dashboard](<../share/_index.md>). A new `warehouse_id` value is omitted, so the published dashboard uses the same warehouse assigned to the draft dashboard.

```
POST /api/2.0/lakeview/dashboards/1e23fd84b6ac7894e2b053907dca9b2f/published

Request body:

{
  "embed_credentials": false
}

Response:

{
  "display_name": "Monthly Traffic Report 2",
  "warehouse_id": "5e2f98ab3476cfd0",
  "embed_credentials": false,
  "revision_create_time": "2019-08-24T14:15:22Z"
}
```
