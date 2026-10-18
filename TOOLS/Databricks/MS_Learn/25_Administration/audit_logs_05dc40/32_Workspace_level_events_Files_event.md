---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/32_Workspace_level_events_Files_event"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Files events

[← Workspace-level events - DBFS events](<31_Workspace_level_events_DBFS_events.md>) · [Workspace-level events - Workspace files events →](<33_Workspace_level_events_Workspace_f.md>) · section 32/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 32/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to file management, which includes interacting with files using the Files API or in the volumes UI.

These events are logged under the `service_name` of `filesystem`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `directoriesDelete` | A user deletes a directory using the Files API or the volumes UI. | - `path` |
| `directoriesGet` | A user lists the contents of a directory using the Files API or the volumes UI. | - `path` |
| `directoriesHead` | A user gets information about a directory using the Files API or the volumes UI. | - `path` |
| `directoriesPut` | A user creates a directory using the Files API or the volumes UI. | - `path` |
| `filesDelete` | User deletes a file using the Files API or the volumes UI. | - `path` |
| `filesGet` | User downloads a file using the Files API or the volumes UI. | - `path` - `transferredSize`: The number of bytes transferred to the client. |
| `filesHead` | User gets information about a file using the Files API or the volumes UI. | - `path` |
| `filesPut` | User uploads a file using the Files API or the volumes UI. | - `path` - `receivedSize`: The number of bytes received from the client. |
