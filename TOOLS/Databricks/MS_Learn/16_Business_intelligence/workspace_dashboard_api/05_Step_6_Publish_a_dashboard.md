---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/workspace_dashboard_api/05_Step_6_Publish_a_dashboard"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/workspace-dashboard-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage dashboards with Workspace APIs - Step 6: Publish a dashboard

[← Step 5: Retrieve metadata](<04_Step_5_Retrieve_metadata.md>) · [overview ↑](<_index.md>) · section 5/5 of [Manage dashboards with Workspace APIs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Use the Databricks REST APIs to create and manage dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/workspace-dashboard-api](https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/workspace-dashboard-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The previous examples used the Workspace API, enabling work with AI/BI dashboards as generic workspace objects. The following example uses the Lakeview API to perform a publish operation specific to AI/BI dashboards. See [POST /api/2.0/lakeview/dashboards/{dashboard\_id}/published](https://docs.databricks.com/api/workspace/lakeview/publish).

The path to the API endpoint includes the `"resource_id"` property returned in the previous example. In the request parameters, `"embed_credentials"` is set to `true` so that the publisher's credentials are embedded in the dashboard. The publisher, in this case, is the user who is making the authorized API request. The publisher cannot embed different user's credentials. See [Publish a dashboard](<../share/_index.md>) to learn how the **Share with data permissions** setting works.

The `"warehouse_id"` property sets the warehouse to be used for the published dashboard. If specified, this property overrides the warehouse specified for the draft dashboard, if any.

```
POST /api/2.0/lakeview/dashboards/9c1fbf4ad3449be67d6cb64c8acc730b/published

Request parameters
{
  "embed_credentials": true,
  "warehouse_id": "1234567890ABCD12"
}

Response:
{}
```

The published dashboard can be accessed from your browser when the command is complete. The following example shows how to construct the link to your published dashboard.

```
https://<deployment-url>/dashboardsv3/<resource_id>/published
```

To construct your unique link:

- Replace `<deployment-url>` with your deployment URL. This link is the address in your browser address bar when you are on your Azure Databricks workspace homepage.
- Replace `<resource_id>` with the value of the `"resource_id"` property that you identified in [retrieve metadata](#retrieve-metadata).

## Step 7: Delete a dashboard

To delete a dashboard, use the Workspace API. See [POST /api/2.0/workspace/delete](https://docs.databricks.com/api/workspace/workspace/delete).

Important

This is a hard delete. When the command completes, the dashboard is permanently deleted.

In the following example, the request includes the path to the file created in the previous steps.

```
POST /api/2.0/workspace/delete

Query parameters:
{
        "path": "/Users/first.last@example.com/examples_folder/myseconddashboard.lvdash.json"
}

Response:
{}
```

## Next steps

- To learn more about dashboards, see [Dashboards](<../dashboards.md>).
- To learn more about the REST API, see [Databricks REST API reference](https://docs.databricks.com/api/workspace/introduction).
