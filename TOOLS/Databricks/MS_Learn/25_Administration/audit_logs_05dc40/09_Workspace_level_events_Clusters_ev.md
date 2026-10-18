---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/09_Workspace_level_events_Clusters_ev"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Clusters events

[← Workspace-level events - Alerts events](<08_Workspace_level_events_Alerts_even.md>) · [Workspace-level events - Cluster libraries events →](<10_Workspace_level_events_Cluster_lib.md>) · section 9/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to [classic clusters](<../../18_Compute/use_compute.md>).

These events are logged under the `service_name` of `clusters`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `changeClusterAcl` | A user changes the cluster ACL. | - `shardName` - `aclPermissionSet` - `targetUserId` - `resourceId` |
| `changeOwner` | A user changes the owner of a cluster. | - `cluster_id` - `owner_username` |
| `clusterPolicyEnforcementEdit` | A user enforces a cluster policy on a cluster. | - `cluster_id` - `validate_only` |
| `create` | A user creates a cluster. | - `access_mode` - `acl_path_prefix` - `apply_policy_default_values` - `assigned_principal` - `autoscale` - `autotermination_minutes` - `azure_attributes` - `budget_policy_id` - `clone_from` - `cluster_creator` - `cluster_log_conf` - `cluster_name` - `cluster_source` - `cpu_architecture` - `custom_tags` - `data_security_mode` - `disk_spec` - `docker_image` - `driver_instance_pool_id` - `driver_instance_source` - `driver_node_type_id` - `effective_spark_version` - `enable_elastic_disk` - `enable_jobs_autostart` - `enable_local_disk_encryption` - `enable_serverless_compute` - `idempotency_token` - `init_scripts` - `instance_pool_id` - `instance_source` - `is_single_node` - `kind` - `nephos_virtual_driver_size` - `nephos_virtual_worker_size` - `no_driver_daemon` - `node_type_id` - `num_workers` - `organization_id` - `performance_target` - `platform_channel` - `policy_id` - `runtime_engine` - `single_user_name` - `spark_conf` - `spark_env_vars` - `spark_image_key` - `spark_version` - `ssh_public_keys` - `start_cluster` - `use_ml_runtime` - `user_id` - `validate_cluster_name_uniqueness` - `virtual_cluster_size` - `workload_type` |
| `createResult` | Results from cluster creation. In conjunction with `create`. | - `clusterName` - `clusterState` - `clusterId` - `clusterTerminationReasonCode` - `clusterWorkers` - `clusterOwnerUserId` |
| `delete` | A cluster is terminated. | - `cluster_id` - `termination_reason` |
| `deleteResult` | Results from cluster termination. In conjunction with `delete`. | - `clusterName` - `clusterState` - `clusterId` - `clusterTerminationReasonCode` - `clusterWorkers` - `clusterOwnerUserId` |
| `edit` | A user makes changes to cluster settings. This logs all changes except for changes in cluster size or autoscaling behavior. | - `acl_path_prefix` - `apply_policy_default_values` - `assigned_principal` - `autoscale` - `autotermination_minutes` - `azure_attributes` - `cluster_creator` - `cluster_id` - `cluster_log_conf` - `cluster_name` - `cluster_source` - `custom_tags` - `data_security_mode` - `docker_image` - `driver_instance_pool_id` - `driver_node_type_id` - `effective_spark_version` - `enable_elastic_disk` - `enable_local_disk_encryption` - `idempotency_token` - `init_scripts` - `instance_pool_id` - `is_single_node` - `kind` - `no_driver_daemon` - `node_type_id` - `num_workers` - `organization_id` - `policy_id` - `runtime_engine` - `single_user_name` - `spark_conf` - `spark_env_vars` - `spark_version` - `ssh_public_keys` - `start_cluster` - `use_ml_runtime` - `user_id` - `validate_cluster_name_uniqueness` - `virtual_cluster_size` - `workload_type` |
| `pendingClusterPolicyEnforcementCanceled` | A scheduled deferred policy enforcement on a cluster is canceled. | - `allow_missing` - `cluster_id` |
| `pendingClusterPolicyEnforcementExecuted` | A scheduled deferred policy enforcement is applied when a cluster terminates. | - `clusterId` |
| `permanentDelete` | A cluster is deleted from the UI. | - `cluster_id` |
| `resize` | Cluster resizes. This is logged on running clusters where the only property that changes is either the cluster size or autoscaling behavior. | - `avoid_containers` - `autoscale` - `cluster_id` - `num_workers` |
| `resizeResult` | Results from cluster resize. In conjunction with `resize`. | - `clusterName` - `clusterState` - `clusterId` - `clusterWorkers` - `clusterOwnerUserId` |
| `restart` | A user restarts a running cluster. | - `cluster_id` |
| `restartResult` | Results from cluster restart. In conjunction with `restart`. | - `clusterName` - `clusterState` - `clusterId` - `clusterTerminationReasonCode` - `clusterWorkers` - `clusterOwnerUserId` |
| `start` | A user starts a cluster. | - `cluster_id` - `init_scripts_safe_mode` |
| `startResult` | Results from cluster start. In conjunction with `start`. | - `clusterName` - `clusterState` - `clusterId` - `clusterTerminationReasonCode` - `clusterWorkers` - `clusterOwnerUserId` |
