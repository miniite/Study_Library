---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/33_Workspace_level_events_Workspace_f"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Workspace files events

[← Workspace-level events - Files events](<32_Workspace_level_events_Files_event.md>) · [Workspace-level events - Agent evaluation events →](<34_Workspace_level_events_Agent_evalu.md>) · section 33/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 33/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to [workspaces files](<../../06_Data_guides/workspace.md>).

These events are logged under the `service_name` of `workspaceFiles`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `wsfsStreamingRead` | A workspace file is read by a user or programmatically as part of a workflow. | - `path` |
| `wsfsStreamingWrite` | A workspace file is written to by a user or programmatically as part of a workflow. | - `path` |
| `wsfsImportFile` | A user imports a file into the workspace. | - `path` |
