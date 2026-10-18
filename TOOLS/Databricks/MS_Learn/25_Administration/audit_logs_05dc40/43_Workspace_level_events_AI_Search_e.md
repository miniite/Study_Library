---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/43_Workspace_level_events_AI_Search_e"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - AI Search events

[← Workspace-level events - Unity Catalog HTTP connection events](<42_Workspace_level_events_Unity_Catal.md>) · [Workspace-level events - Databricks SQL events →](<44_Workspace_level_events_Databricks.md>) · section 43/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 43/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This service is unavailable through Azure diagnostic settings. Enable the [audit log system table](<../audit_logs.md>) to access these events.

These events are logged at the workspace level. This service includes events related to [AI Search](<../../13_Develop_agents/ai_search/_index.md>).

These events are logged under the `service_name` of `vectorSearch`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `createEndpoint` | User creates an AI Search endpoint. | - `name` - `endpoint_type` |
| `deleteEndpoint` | User deletes an AI Search endpoint. | - `name` |
| `changeEndpointAcl` | User updates permissions on an AI Search endpoint. | - `access_control_list` - `request_object_id` - `request_object_type` |
| `createVectorIndex` | User creates an AI Search index. | - `name` - `endpoint_name` - `primary_key` - `index_type` - `delta_sync_index_spec` - `direct_access_index_spec` |
| `deleteVectorIndex` | User deletes an AI Search index. | - `name` - `endpoint_name` (optional) - `delete_embedding_writeback_table` |
| `changeEndpointAcl` | User changes access control list for an endpoint. | - `name` - `endpoint_name` - `access_control_list` |
| `queryVectorIndex` | User queries an AI Search index. | - `name` - `endpoint_name` (optional) |
| `queryVectorIndexNextPage` | User reads the paginated results of an AI Search index query. | - `name` - `endpoint_name` (optional) |
| `scanVectorIndex` | User scans all data in an AI Search index. | - `name` - `endpoint_name` (optional) |
| `upsertDataVectorIndex` | User upserts data in a Direct Access AI Search index. | - `name` - `endpoint_name` (optional) |
| `deleteDataVectorIndex` | User deletes data in a Direct Access AI Search index. | - `name` - `endpoint_name` (optional) |
| `queryVectorIndexRouteOptimized` | User queries an AI Search index using a low-latency API route. | - `name` - `endpoint_name` (optional) |
| `queryVectorIndexNextPageRouteOptimized` | User reads the paginated results of an AI Search index query using a low-latency API route. | - `name` - `endpoint_name` (optional) |
| `scanVectorIndexRouteOptimized` | User scans all data in an AI Search index using a low-latency API route. | - `name` - `endpoint_name` (optional) |
| `upsertDataVectorIndexRouteOptimized` | User upserts data in a Direct Access AI Search index using a low-latency API route. | - `name` - `endpoint_name` (optional) |
| `deleteDataVectorIndexRouteOptimized` | User deletes data in a Direct Access AI Search index using a low-latency API route. | - `name` - `endpoint_name` (optional) |
