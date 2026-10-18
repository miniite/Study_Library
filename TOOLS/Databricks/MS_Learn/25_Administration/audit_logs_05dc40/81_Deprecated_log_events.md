---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/81_Deprecated_log_events"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Deprecated log events

[← Additional security monitoring events - SQL table access events](<80_Additional_security_monitoring_eve.md>) · [overview ↑](<_index.md>) · section 81/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 81/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks has deprecated the following `serverlessRealTimeInference` diagnostic events. These events were associated with Legacy MLflow Model Serving, which reached end of life on September 15, 2025.

- `enable`
- `disable`

Databricks has deprecated the following `databrickssql` diagnostic events:

- `createAlertDestination` (now `createNotificationDestination`)
- `deleteAlertDestination` (now `deleteNotificationDestination`)
- `updateAlertDestination` (now `updateNotificationDestination`)
- `muteAlert`
- `unmuteAlert`

### SQL endpoint logs

If you create SQL warehouses using the deprecated SQL endpoint API (the former name for SQL warehouses), the corresponding audit event name will include the word `Endpoint` instead of `Warehouse`. Besides the name, these events are identical to the SQL warehouse events. To view descriptions and request parameters of these events, see their corresponding warehouse events in [Databricks SQL events](#dbsql).

The SQL endpoint events are:

- `changeEndpointAcls`
- `createEndpoint`
- `editEndpoint`
- `startEndpoint`
- `stopEndpoint`
- `deleteEndpoint`
- `setEndpointConfig`
