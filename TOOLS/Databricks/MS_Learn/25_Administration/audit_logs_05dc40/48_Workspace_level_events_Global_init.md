---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/48_Workspace_level_events_Global_init"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Global init scripts events

[← Workspace-level events - Git credential events](<47_Workspace_level_events_Git_credent.md>) · [Workspace-level events - Remote history service events →](<49_Workspace_level_events_Remote_hist.md>) · section 48/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 48/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related [global init scripts](<../../18_Compute/global.md>).

These events are logged under the `service_name` of `globalInitScripts`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `batch-reorder` | A workspace admin reorders global initialization scripts. | - `script_ids` |
| `create` | A workspace admin creates a global initialization script. | - `name` - `position` - `script-SHA256` - `enabled` |
| `update` | A workspace admin updates a global initialization script. | - `script_id` - `name` - `position` - `script-SHA256` - `enabled` |
| `delete` | A workspace admin deletes a global initialization script. | - `script_id` |
