---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/15_Workspace_level_events_Instance_po"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Instance pool events

[← Workspace-level events - Genie Agent events](<14_Workspace_level_events_Genie_Agent.md>) · [Workspace-level events - Job events →](<16_Workspace_level_events_Job_events.md>) · section 15/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 15/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to [pools](https://learn.microsoft.com/en-us/azure/databricks/compute/pool-).

These events are logged under the `service_name` of `instancePools`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `changeInstancePoolAcl` | A user changes an instance pool's permissions. | - `shardName` - `resourceId` - `targetUserId` - `aclPermissionSet` |
| `create` | A user creates an instance pool. | - `azure_attributes` - `custom_tags` - `disk_spec` - `enable_elastic_disk` - `idle_instance_autotermination_minutes` - `instance_pool_name` - `max_capacity` - `min_idle_instances` - `node_type_flexibility` - `node_type_id` - `preloaded_docker_images` - `preloaded_spark_versions` |
| `delete` | A user deletes an instance pool. | - `instance_pool_id` |
| `edit` | A user edits an instance pool. | - `azure_attributes` - `custom_tags` - `disk_spec` - `enable_elastic_disk` - `idle_instance_autotermination_minutes` - `instance_pool_id` - `instance_pool_name` - `max_capacity` - `min_idle_instances` - `node_type_flexibility` - `node_type_id` - `preloaded_docker_images` - `preloaded_spark_versions` |
