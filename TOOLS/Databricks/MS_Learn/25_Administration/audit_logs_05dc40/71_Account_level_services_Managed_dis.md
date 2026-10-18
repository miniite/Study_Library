---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/71_Account_level_services_Managed_dis"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Account-level services - Managed disaster recovery events

[← Account-level services - Tag policy events](<70_Account_level_services_Tag_policy.md>) · [Account-level services - Pages events →](<72_Account_level_services_Pages_event.md>) · section 71/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 71/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the account level and are related to [managed disaster recovery](<../managed_disaster_recovery/_index.md>), including failover groups and stable URLs.

These events are logged under the `service_name` of `disasterRecovery`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `createFailoverGroup` | An account admin creates a failover group. | - `parent` - `failover_group_id` - `failover_group.name` - `failover_group.initial_primary_region` - `failover_group.regions` - `failover_group.unity_catalog_assets` - `failover_group.workspace_sets` |
| `getFailoverGroup` | An account admin requests the details of a failover group. | - `name` |
| `listFailoverGroups` | An account admin lists the failover groups in the account. | - `parent` |
| `updateFailoverGroup` | An account admin updates a failover group. | - `failover_group.name` - `failover_group.regions` - `failover_group.unity_catalog_assets` - `failover_group.workspace_sets` |
| `deleteFailoverGroup` | An account admin deletes a failover group. | - `name` |
| `failoverFailoverGroup` | An account admin triggers a failover for a failover group. | - `name` - `failover_type` - `target_primary_region` |
| `createStableUrl` | An account admin creates a stable URL. | - `parent` - `stable_url_id` - `stable_url.name` - `stable_url.failover_group_name` - `stable_url.initial_workspace_id` - `stable_url.url` |
| `getStableUrl` | An account admin requests the details of a stable URL. | - `name` |
| `listStableUrls` | An account admin lists the stable URLs in the account. | - `parent` |
| `deleteStableUrl` | An account admin deletes a stable URL. | - `name` |
