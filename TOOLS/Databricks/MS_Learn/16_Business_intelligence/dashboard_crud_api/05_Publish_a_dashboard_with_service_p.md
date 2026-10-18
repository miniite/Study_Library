---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/dashboard_crud_api/05_Publish_a_dashboard_with_service_p"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/dashboard-crud-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use dashboard APIs to create and manage dashboards - Publish a dashboard with service principal credentials

[← Publish a dashboard](<04_Publish_a_dashboard.md>) · [overview ↑](<_index.md>) · section 5/5 of [Use dashboard APIs to create and manage dashboards](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Use the Dashboard API to manage dashboards, access, and permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/dashboard-crud-api](https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/dashboard-crud-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can publish a dashboard with service principal credentials embedded by authenticating as a service principal when making the API call. When you publish using a service principal's token, the dashboard is published with that service principal's data and compute permissions, allowing users without direct data access to view the dashboard.

Before publishing, the service principal must have at least CAN MANAGE permissions on the dashboard, `SELECT` privileges on all data sources used in the dashboard, and CAN USE permissions on the warehouse. For details on creating service principals and generating OAuth secrets, see [Service principals](<../../25_Administration/service_principals.md>) and [Authorize service principal access to Azure Databricks with OAuth](<../../23_Developers/oauth_m2m/_index.md>).

First, authenticate as the service principal to obtain an access token:

```
POST https://<databricks-instance>/oidc/v1/token

Request body (form-urlencoded):

grant_type=client_credentials&scope=all-apis

Authorization header:

Basic <base64-encoded-client-id:client-secret>

Response:

{
  "access_token": "eyJraWQiOiJkYTA4ZTVjZ...",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

Then, use the access token to publish the dashboard with the service principal's credentials:

```
POST /api/2.0/lakeview/dashboards/1e23fd84b6ac7894e2b053907dca9b2f/published

Authorization header:

Bearer <service-principal-access-token>

Request body:

{
  "embed_credentials": true,
  "warehouse_id": "5e2f98ab3476cfd0"
}

Response:

{
  "display_name": "Monthly Traffic Report 2",
  "warehouse_id": "5e2f98ab3476cfd0",
  "embed_credentials": true,
  "revision_create_time": "2019-08-24T14:15:22Z"
}
```

When `embed_credentials` is set to `true`, viewers of the dashboard use the service principal's permissions to access data and compute resources. Users only need permissions to access the dashboard object itself. All dashboard queries run using the service principal's identity, so audit logs show the service principal as the query executor.

## Get published dashboard

The response from [GET /api/2.0/lakeview/dashboards/{dashboard\_id}/published](https://docs.databricks.com/api/workspace/lakeview/getpublished) is similar to the response provided in the previous example. The `dashboard_id` is included as a path parameter.

```
GET /api/2.0/lakeview/dashboards/1e23fd84b6ac7894e2b053907dca9b2f/published

Response:

{
  "display_name": "Monthly Traffic Report 2",
  "warehouse_id": "5e2f98ab3476cfd0",
  "embed_credentials": false,
  "revision_create_time": "2019-08-24T14:15:22Z"
}
```

## Unpublish a dashboard

The draft dashboard is retained when you use the Lakeview API to unpublish a dashboard. This request deletes the published version of the dashboard.

The following example uses the `dashboard_id` from the previous example. A successful request yields a `200` status code. There is no response body.

```
DELETE /api/2.0/lakeview/dashboards/1e23fd84b6ac7894e2b053907dca9b2f/published
```

## Trash dashboard

Use [DELETE /api/2.0/lakeview/dashboards/{dashboard\_id}](https://docs.databricks.com/api/workspace/lakeview/trash) to send a draft dashboard to the trash. The dashboard can still be recovered.

The following example uses the `dashboard_id` from the previous example. A successful request yields a `200` status code. There is no response body.

```
DELETE /api/2.0/lakeview/dashboards/1e23fd84b6ac7894e2b053907dca9b2f
```

Note

To perform a permanent delete, use [POST /api.2.0/workspace/delete](https://docs.databricks.com/api/workspace/workspace/delete)

## Next steps

- To learn more about dashboards, see [Dashboards](<../dashboards.md>).
- See [Databricks REST API reference](https://docs.databricks.com/api/workspace/introduction) to learn more about the REST API.
