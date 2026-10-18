---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/21_Workspace_level_events_Ingestion_e"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Ingestion events

[← Workspace-level events - Cloud storage metadata events](<20_Workspace_level_events_Cloud_stora.md>) · [Workspace-level events - Zerobus Ingest events →](<22_Workspace_level_events_Zerobus_Ing.md>) · section 21/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 21/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following event is logged at the workspace level and is related to file uploads.

These events are logged under the `service_name` of `ingestion`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `proxyFileUpload` | A user uploads a file to their Azure Databricks workspace. | - `x-databricks-content-length-0` - `x-databricks-total-files` |
