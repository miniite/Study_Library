---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/11_Workspace_level_events_Cluster_pol"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Cluster policy events

[← Workspace-level events - Cluster libraries events](<10_Workspace_level_events_Cluster_lib.md>) · [Workspace-level events - Serverless compute events →](<12_Workspace_level_events_Serverless.md>) · section 11/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This service is unavailable through Azure diagnostic settings. Enable the [audit log system table](<../audit_logs.md>) to access these events.

These events are logged at the workspace level. This service includes events related to [compute policies](<../policies/_index.md>).

These events are logged under the `service_name` of `clusterPolicies`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `create` | A user created a cluster policy. | - `name` - `libraries` - `max_clusters_per_user` - `policy_family_id` - `policy_family_version` |
| `edit` | A user edited a cluster policy. | - `policy_id` - `name` - `libraries` - `max_clusters_per_user` - `policy_family_id` - `policy_family_version` |
| `delete` | A user deleted a cluster policy. | - `policy_id` |
| `changeClusterPolicyAcl` | A workspace admin changes permissions for a cluster policy. | - `shardName` - `targetUserId` - `resourceId` - `aclPermissionSet` |
| `cancelAllPendingEnforcements` | A workspace admin cancels all pending deferred policy enforcements for a cluster policy. | - `policy_id` |
