---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/44_Workspace_level_events_Databricks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Databricks SQL events

[← Workspace-level events - AI Search events](<43_Workspace_level_events_AI_Search_e.md>) · [Workspace-level events - Notebook events →](<45_Workspace_level_events_Notebook_ev.md>) · section 44/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 44/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to [Databricks SQL](<../../09_Data_warehousing/sql.md>).

Note

If you manage your SQL warehouses using the legacy SQL endpoints API, your SQL warehouse audit events will have different action names. See [SQL endpoint logs](#endpoints).

These events are logged under the `service_name` of `databrickssql`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `cancelQueryExecution` | A query execution is cancelled from the SQL editor UI. This does not include cancellations that originate from the Query History UI or Databricks SQL Execution API. | - `queryExecutionId`: Only emitted when the legacy SQL editor is used. - `query_id`: Only emitted when the [new SQL editor](<../../09_Data_warehousing/sql_editor.md>) is used. |
| `changeEndpointAcls` | A warehouse manager updates permissions on a SQL warehouse. | - `aclPermissionSet` - `resourceId` - `shardName` - `targetUserId` |
| `cloneFolderNode` | A user clones a folder in the workspace browser. | - `dashboardId` |
| `commandFinish` | Only in verbose audit logs. Generated when a command on a SQL warehouse completes or is canceled, regardless of the origin of the cancellation request. | - `warehouseId` - `commandId` |
| `commandSubmit` | Only in verbose audit logs. Generated when a command is submitted to a SQL warehouse, regardless of origin of the request. | - `warehouseId` - `commandId` - `validation` - `commandText` - `commandParameters` |
| `createAlert` | A user creates a [legacy alert](<../../09_Data_warehousing/legacy/_index.md>). | - `alertId` - `queryId` |
| `createQuery` | A user creates a new query. | - `queryId` |
| `getQuery` | A user opens a query in SQL editor page or calls the Databricks SQL [Get a query API](https://docs.databricks.com/api/workspace/queries/get). Only emitted when the legacy SQL editor or Databricks SQL REST API is used. | - `queryId` |
| `createQueryDraft` | A user creates a query draft. Only emitted when the legacy SQL editor is used. | - `queryId` |
| `createQuerySnippet` | A user creates a query snippet. | - `querySnippetId` |
| `createVisualization` | A user generates a visualization using the SQL editor. Excludes default results tables and visualizations in notebooks that utilize SQL warehouses. Only emitted when the legacy SQL editor is used. | - `queryId` - `visualizationId` |
| `createWarehouse` | A user with the cluster create entitlement creates a SQL warehouse. | - `auto_resume` - `auto_stop_mins` - `channel` - `warehouse_type` - `cluster_size` - `conf_pairs` - `custom_cluster_confs` - `enable_databricks_compute` - `enable_photon` - `enable_serverless_compute` - `instance_profile_arn` - `max_num_clusters` - `min_num_clusters` - `name` - `size` - `spot_instance_policy` - `tags` - `test_overrides` |
| `deleteAlert` | A user deletes a [legacy alert](<../../09_Data_warehousing/legacy/_index.md>) through the API. Excludes deletions from the file browser UI or from the legacy alert interface. | - `alertId` |
| `deleteNotificationDestination` | A workspace admin deletes a notification destination. | - `notificationDestinationId` |
| `deleteWarehouse` | A warehouse manager deletes a SQL warehouse. | - `id` |
| `deleteQuery` | A user deletes a query, either from the query interface or through API. Excludes deletion via the file browser UI. | - `queryId` |
| `deleteQueryDraft` | A user deletes a query draft. Only emitted when the legacy SQL editor is used. | - `queryId` |
| `deleteQuerySnippet` | A user deletes a query snippet. | - `querySnippetId` |
| `deleteVisualization` | A user deletes a visualization from a query in the SQL Editor. Only emitted when the legacy SQL editor is used. | - `visualizationId` |
| `downloadQueryResult` | A user downloads a query result from the SQL Editor. Excludes downloads from dashboards. | - `fileType` - `queryId` - `queryResultId`: Only emitted when the legacy SQL editor is used. - `credentialsEmbedded` - `credentialsEmbeddedId` |
| `editWarehouse` | A warehouse manager makes edits to a SQL warehouse. | - `auto_stop_mins` - `channel` - `warehouse_type` - `cluster_size` - `confs` - `enable_photon` - `enable_serverless_compute` - `id` - `instance_profile_arn` - `max_num_clusters` - `min_num_clusters` - `name` - `spot_instance_policy` - `tags` |
| `executeAdhocQuery` | Generated by one of the following:   - A user runs a query draft in the SQL editor - A query is executed from a visualization aggregation - A user loads a dashboard and executes underlying queries. | - `dataSourceId`: Only emitted when the legacy SQL editor is used. Equivalent to the SQL warehouse ID. - `warehouse_id`: Only emitted when the [new SQL editor](<../../09_Data_warehousing/sql_editor.md>) is used. - `query_id`: Only emitted when the [new SQL editor](<../../09_Data_warehousing/sql_editor.md>) is used. Corresponds to the current query text in the new SQL editor, which may be equivalent to the original saved query. |
| `executeSavedQuery` | A user runs a saved query. Only emitted when the legacy SQL editor is used. | - `queryId` |
| `favoriteQuery` | A user favorites a query. | - `queryId` |
| `forkQuery` | A user clones a query. | - `originalQueryId` - `queryId` |
| `getAlert` | A user opens a [legacy alert's](<../../09_Data_warehousing/legacy/_index.md>) details page or calls the legacy get alert API. | - `id`: ID of the alert |
| `getHistoryQueriesByLookupKeys` | A user gets details for one or more query executions using lookup keys. | - `lookup_keys` - `include_metrics` |
| `getHistoryQuery` | A user gets details for a query execution using the UI. | - `id` - `queryId` - `include_metrics` - `include_plans` - `include_json_plans` |
| `listHistoryQueries` | A user opens the query history page or calls the Query History [List Queries API](https://docs.databricks.com/api/workspace/queryhistory/list). | - `filter_by` - `include_metrics` - `max_results` - `page_token` - `order_by` |
| `moveAlertToTrash` | A user moves an [legacy alert](<../../09_Data_warehousing/legacy/_index.md>) to the trash using the API. Excludes deletions from the file browser UI or from the legacy alert interface. | - `alertId` |
| `moveQueryToTrash` | A user moves a query to the trash. | - `queryId` - `treestoreId`: Only emitted when the [new SQL editor](<../../09_Data_warehousing/sql_editor.md>) is used and a valid `queryId` cannot be returned. |
| `restoreAlert` | A user restores a [legacy alert](<../../09_Data_warehousing/legacy/_index.md>) from the trash. | - `alertId` |
| `restoreQuery` | A user restores a query from the trash. | - `queryId` |
| `setWarehouseConfig` | A workspace admin updates their workspace's SQL warehouse settings, including configuration parameters and data access properties. | - `data_access_config` - `enable_serverless_compute` - `instance_profile_arn` - `security_policy` - `serverless_agreement` - `sql_configuration_parameters` |
| `startWarehouse` | A SQL warehouse is started. | - `id` |
| `stopWarehouse` | A warehouse manager stops a SQL warehouse. Excludes autostopped warehouses. | - `id` |
| `transferObjectOwnership` | A workspace admin transfers the ownership of a dashboard, query, or legacy alert to an active user through the transfer object ownership API. Ownership transfer done through the UI or update APIs is not captured by this audit log event. | - `newOwner` - `objectId` - `objectType` |
| `unfavoriteQuery` | A user removes a query from their favorites. | - `queryId` |
| `updateAlert` | A user makes updates to a [legacy alert](<../../09_Data_warehousing/legacy/_index.md>). `ownerUserName` is populated if the legacy alert ownership is transferred using the API. | - `alertId` - `queryId` - `ownerUserName` |
| `updateNotificationDestination` | A workspace admin makes an update to a notification destination. | - `notificationDestinationId` |
| `updateFolderNode` | A user updates a folder node in the workspace browser. | - `name` |
| `updateOrganizationSetting` | A workspace admin makes updates to the workspace's SQL settings. | - `has_configured_data_access` - `has_explored_sql_warehouses` - `has_granted_permissions` - `hide_plotly_mode_bar` - `send_email_on_failed_dashboards` - `allow_downloads` |
| `updateQuery` | A user makes an update to a query. `ownerUserName` is populated if the query ownership is transferred using the API. | - `queryId` - `ownerUserName` |
| `updateQueryDraft` | A user makes an update to a query draft. Only emitted when the legacy SQL editor is used. | - `queryId` |
| `updateQuerySnippet` | A user makes an update to a query snippet. | - `querySnippetId` |
| `updateVisualization` | A user updates a visualization from the SQL Editor. Only emitted when the legacy SQL editor is used. | - `visualizationId` |
