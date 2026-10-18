---
id: "TOOLS/Databricks/MS_Learn/25_Administration/compute/01_Cluster_table_schema"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/compute"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute system tables reference - Cluster table schema

[← overview](<_index.md>) · [Node timeline table schema →](<02_Node_timeline_table_schema.md>) · section 1/5 of [Compute system tables reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to use the available compute system tables to monitor cluster changes, available node types, instance events, and instance pools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/compute](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/compute); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The cluster table is a slow-changing dimension table that contains the full history of compute configurations over time for all-purpose compute, jobs compute, Lakeflow pipelines compute, and pipeline maintenance compute.

**Table path**: This system table is located at `system.compute.clusters`

| Column name | Data type | Description | Example |
| --- | --- | --- | --- |
| `account_id` | string | ID of the account where this cluster was created. | `23e22ba4-87b9-` `4cc2-9770-d10b894b7118` |
| `workspace_id` | string | ID of the workspace where this cluster was created. | `1234567890123456` |
| `cluster_id` | string | ID of the cluster for which this record is associated. | `0000-123456-crmpt124` |
| `cluster_name` | string | User defined name for the cluster. | `My cluster` |
| `owned_by` | string | Username of the cluster owner. Defaults to the cluster creator, but can be changed through the [Clusters API](https://docs.databricks.com/api/workspace/clusters/changeowner). | `sample_user@email.com` |
| `create_time` | timestamp | Timestamp of the change to this compute definition. | `2023-01-09 11:00:00.000` |
| `delete_time` | timestamp | Timestamp of when the cluster was deleted. The value is `null` if the cluster is not deleted. | `2023-01-09 11:00:00.000` |
| `driver_node_type` | string | Driver node type name. This matches the instance type name from the cloud provider. | `Standard_D16s_v3` |
| `worker_node_type` | string | Worker node type name. This matches the instance type name from the cloud provider. | `Standard_D16s_v3` |
| `worker_count` | bigint | Number of workers. Defined for fixed-size clusters only. | `4` |
| `min_autoscale_workers` | bigint | The set minimum number of workers. This field is valid only for autoscaling clusters. | `1` |
| `max_autoscale_workers` | bigint | The set maximum number of workers. This field is valid only for autoscaling clusters. | `1` |
| `auto_termination_minutes` | bigint | The configured autotermination duration. | `120` |
| `enable_elastic_disk` | boolean | Autoscaling disk enablement status. | `true` |
| `tags` | map | User-defined tags for the cluster (does not include default tags). | `{"ResourceClass":"SingleNode"}` |
| `cluster_source` | string | Source of the cluster. The `UI` or `API` values only apply to all-purpose compute. All job compute is logged as `JOB`. Pipelines are `PIPELINE` or `PIPELINE_MAINTENANCE`. | `UI` |
| `init_scripts` | array | Set of paths for init scripts. | `"/Users/example@email.com` `/files/scripts/install-python-pacakges.sh"` |
| `aws_attributes` | struct | AWS specific settings. | `null` |
| `azure_attributes` | struct | Azure specific settings. | `{` `"first_on_demand": "0",` `"availability": "ON_DEMAND_AZURE",` `"spot_bid_max_price": "—1"` `}` |
| `gcp_attributes` | struct | GCP specific settings. This field will be empty. | `null` |
| `driver_instance_pool_id` | string | Instance pool ID if the driver is configured on top of an instance pool. | `1107-555555-crhod16-pool-DIdnjazB` |
| `worker_instance_pool_id` | string | Instance Pool ID if the worker is configured on top of an instance pool. | `1107-555555-crhod16-pool-DIdnjazB` |
| `dbr_version` | string | The Databricks Runtime of the cluster. | `14.x-snapshot-scala2.12` |
| `change_time` | timestamp | Timestamp of change to the compute definition. | `2023-01-09 11:00:00.000` |
| `change_date` | date | Change date. Used for retention. | `2023-01-09` |
| `data_security_mode` | string | The access mode of the compute resource. See [Access mode reference](#access-mode). | `USER_ISOLATION` |
| `policy_id` | string | ID of the cluster's compute policy, if applicable. | `1234F35636110A5B` |

### Access mode reference

The following table translates the possible values contained in the `data_security_mode` column. The column can also be `null` for certain pipelines and system-created clusters.

| Value | Access mode |
| --- | --- |
| `USER_ISOLATION` | Standard |
| `SINGLE_USER` | Dedicated |

The legacy access modes are recorded with the following values:

| Value | Access mode |
| --- | --- |
| `LEGACY_PASSTHROUGH` | Credential passthrough (shared) |
| `LEGACY_SINGLE_USER` | Credential passthrough (single user) |
| `LEGACY_TABLE_ACL` | Custom |
| `NONE` | No isolation shared |

## Node types table schema

The node type table captures the currently available node types with their basic hardware information.

**Table path**: This system table is located at `system.compute.node_types`.

| Column name | Data type | Description | Example |
| --- | --- | --- | --- |
| `account_id` | string | ID of the account where this cluster was created. | `23e22ba4-87b9-4cc2-9770-d10b894b7118` |
| `node_type` | string | Unique identifier for node type. | `Standard_D16s_v3` |
| `core_count` | double | Number of vCPUs for the instance. | `48.0` |
| `memory_mb` | long | Total memory for the instance. | `393216` |
| `gpu_count` | long | Number of GPUs for the instance. | `0` |
