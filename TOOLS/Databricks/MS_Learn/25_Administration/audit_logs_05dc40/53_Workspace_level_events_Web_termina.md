---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/53_Workspace_level_events_Web_termina"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Web terminal events

[← Workspace-level events - SSH events](<52_Workspace_level_events_SSH_events.md>) · [Workspace-level events - Databricks Apps events →](<54_Workspace_level_events_Databricks.md>) · section 53/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 53/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to the [web terminal](<../../18_Compute/web_terminal.md>) feature.

These events are logged under the `service_name` of `webTerminal`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `startSession` | User starts a web terminal sessions. | - `socketGUID` - `clusterId` - `serverPort` - `ProxyTargetURI` |
| `closeSession` | User closes a web terminal session. | - `socketGUID` - `clusterId` - `serverPort` - `ProxyTargetURI` |
