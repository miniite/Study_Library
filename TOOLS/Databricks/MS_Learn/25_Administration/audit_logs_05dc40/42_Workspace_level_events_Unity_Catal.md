---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/42_Workspace_level_events_Unity_Catal"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Unity Catalog HTTP connection events

[← Workspace-level events - Feature store events](<41_Workspace_level_events_Feature_sto.md>) · [Workspace-level events - AI Search events →](<43_Workspace_level_events_AI_Search_e.md>) · section 42/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 42/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level when requests are proxied through a Unity Catalog [HTTP connection](<../../06_Data_guides/http/_index.md>), such as when calling external functions or connecting to external MCP servers.

These events are logged under the `service_name` of `ucHttpConnection`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `ucHttpConnectionProxiedRequest` | A request is proxied through a Unity Catalog HTTP connection to an external endpoint. | - `auth_type` - `connection_id` - `connection_name` - `http_method` |
