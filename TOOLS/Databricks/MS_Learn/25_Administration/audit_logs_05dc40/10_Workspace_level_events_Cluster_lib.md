---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/10_Workspace_level_events_Cluster_lib"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Cluster libraries events

[← Workspace-level events - Clusters events](<09_Workspace_level_events_Clusters_ev.md>) · [Workspace-level events - Cluster policy events →](<11_Workspace_level_events_Cluster_pol.md>) · section 10/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events logged at the workspace level. This service includes events related to [compute-scoped libraries](<../../18_Compute/cluster_libraries.md>).

These events are logged under the `service_name` of `clusterLibraries`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `installLibraries` | User installs a library on a cluster. | - `cluster_id` - `libraries` - `are_installed_via_policy` - `replace` |
| `uninstallLibraries` | User uninstalls a library on a cluster. | - `cluster_id` - `libraries` |
