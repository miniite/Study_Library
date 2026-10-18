---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/dbsql_api_latest"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/dbsql-api-latest"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update to the latest Databricks SQL API version

**Learn page** · `upgrade-and-migration-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/sql/dbsql-api-latest)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the changes in the latest version of the Databricks SQL REST API.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/dbsql-api-latest](https://learn.microsoft.com/en-us/azure/databricks/sql/dbsql-api-latest); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes changes to the Queries, Alerts, Permissions, Data Sources, and Visualizations APIs included in the latest version of the Databricks SQL API. The legacy API is deprecated and support will end soon. Use this page to migrate your applications and integrations to the new API version.

## Changes to the Queries API

The new Queries API includes a more user-friendly experience with more descriptive names, paginated responses, and list responses automatically sorted by creation time. The following list describes the changes to the Queries API:

- The API path is now `api/2.0/sql/queries`, replacing the legacy path of `/api/2.0/preview/sql/queries`.
- Includes a new query definition with more descriptive field names and types.
- The update endpoint now supports partial updates by using `PATCH` instead of `POST`.
- The update endpoint now supports transferring the ownership of queries. Previously, this was only allowed using the [transfer object ownership API](https://docs.databricks.com/api/workspace/dbsqlpermissions/transferownership).
- The list endpoint responses are now paginated using token-based pagination.
- The list endpoint no longer supports filtering by name or custom ordering. Instead, all accessible queries are returned and sorted in ascending order by their creation time.
- The restore endpoint is no longer supported. Trashed queries can continue to be restored through the Azure Databricks UI.

For complete documentation on the updated Queries API, see [Queries](https://docs.databricks.com/api/workspace/queries).

## Changes to the Alerts API

The new Alerts API includes a more user-friendly experience with more descriptive field names and types, paginated responses to list endpoints, and support for partial updates. The following list describes the changes to the Alerts API:

- The API path is now `api/2.0/sql/alerts`, replacing the legacy path of `/api/2.0/preview/sql/alerts`.
- Includes a new alert definition with more descriptive field names and types is used.
- The update endpoint now supports partial updates by using `PATCH` instead of `POST`.
- The update endpoint now supports transferring the ownership of queries. Previously, this was only allowed using the [transfer object ownership API](https://docs.databricks.com/api/workspace/dbsqlpermissions/transferownership).
- The list endpoint responses are now paginated using token-based pagination.
- The delete endpoint now moves the alert to the trash instead of permanently deleting the alert. Trashed alerts will be automatically cleaned up after 30 days. Trashed alerts can be restored within 30 days of deletion through the Azure Databricks UI.

For complete documentation on the updated Alerts API, see [Alerts](https://docs.databricks.com/api/workspace/alerts).

## Permissions API deprecated

The [Permissions](https://docs.databricks.com/api/workspace/dbsqlpermissions) API is now marked as deprecated. Use the [Workspace API](https://docs.databricks.com/api/workspace/workspace) to manage object permissions. Use the queries and alerts update APIs to transfer object ownership.

## Data Sources API deprecated

The [Data Sources](https://docs.databricks.com/api/workspace/datasources) API is now marked as deprecated. Currently, its functionality is limited to getting a list of SQL warehouses. Because the new Queries API supports passing in and returning SQL warehouse IDs instead of data source IDs, a separate API call to convert between data sources and SQL warehouses is no longer required.

## Upgrading SDK versions

If you're accessing the legacy Databricks SQL API through Databricks SDKs, upgrade to the latest SDK version and migrate to the new APIs. See [Databricks SDKs](<../23_Developers/sdks.md>) for SDK documentation.

## Migrating CLI commands

If you're accessing the legacy Databricks SQL API through the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/), migrate from these deprecated command groups:

| Deprecated | Use Instead |
| --- | --- |
| [queries-legacy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/queries-legacy-commands) | [queries](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/queries-commands) |
| [alerts-legacy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/alerts-legacy-commands) | [alerts](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/alerts-commands) |
| [data-sources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/data-sources-commands) | No replacement |

## Migrating Terraform resources

If you use Terraform to manage your Databricks SQL resources, migrate to the new resource definitions:

| Deprecated Resource | Use Instead | Migration Guide |
| --- | --- | --- |
| [databricks\_sql\_query](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/sql_query) | [databricks\_query](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/query) | [Migration guide](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/query#migrating-from-databricks_sql_query-resource) |
| [databricks\_sql\_alert](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/sql_alert) | [databricks\_alert](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/alert) | [Migration guide](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/alert#migrating-from-databricks_sql_alert-resource) |
| [databricks\_sql\_visualization](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/sql_visualization) | [databricks\_dashboard](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/dashboard) | No migration guide |

For [databricks\_sql\_endpoint](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/sql_endpoint) and [databricks\_sql\_warehouse](https://registry.terraform.io/providers/databricks/databricks/latest/docs/data-sources/sql_warehouse):

Upgrade to Databricks Terraform provider v1.105.0 or later. The `data_source_id` field is deprecated. Upgrade to prevent errors when the deprecated data sources API is turned off.
