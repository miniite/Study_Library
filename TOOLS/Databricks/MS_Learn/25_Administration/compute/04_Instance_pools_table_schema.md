---
id: "TOOLS/Databricks/MS_Learn/25_Administration/compute/04_Instance_pools_table_schema"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/compute"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute system tables reference - Instance pools table schema

[← Instance events table schema](<03_Instance_events_table_schema.md>) · [Sample queries →](<05_Sample_queries.md>) · section 4/5 of [Compute system tables reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to use the available compute system tables to monitor cluster changes, available node types, instance events, and instance pools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/compute](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/compute); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This system table is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

The instance pools table is a slow-changing dimension table that contains the full history of instance pool configurations over time. When a configuration changes, a new row is emitted, logically replacing the previous one.

**Table path**: This system table is located at `system.compute.instance_pools`.

| Column name | Data type | Description | Example |
| --- | --- | --- | --- |
| `account_id` | string | ID of the account where this instance pool was created. | `23e22ba4-87b9-` `4cc2-9770-d10b894b7118` |
| `workspace_id` | string | ID of the workspace where this instance pool was created. | `1234567890123456` |
| `instance_pool_id` | string | ID of the instance pool. | `1107-555555-pool-abcd1234` |
| `change_time` | timestamp | Timestamp of change to instance pool configuration. | `2024-01-15 10:30:00.000` |
| `create_time` | timestamp | Timestamp of instance pool creation. | `2024-01-10 08:00:00.000` |
| `delete_time` | timestamp | Timestamp of instance pool deletion. The value is `null` if the instance pool is not deleted. | `null` |
| `instance_pool_name` | string | User defined name of the instance pool. | `My instance pool` |
| `tags` | map | User-defined tags for the instance pool (does not include default tags). | `{"team":"data-engineering"}` |
| `node_type` | string | Node type used for instances in the pool. This matches the instance type name from the cloud provider. | `Standard_D16s_v3` |
| `idle_instance_autotermination_minutes` | bigint | The number of minutes that idle instances in the pool cache are automatically terminated after they are inactive. | `120` |
| `min_idle_instances` | bigint | Minimum number of idle instances to keep in the instance pool. | `2` |
| `max_capacity` | bigint | Maximum number of outstanding instances to keep in the pool, including both instances used by clusters and idle instances. | `10` |
| `enable_elastic_disk` | boolean | Autoscaling Local Storage: when enabled, instances in this pool dynamically acquire additional disk space when Spark workers are running low on disk space. | `true` |
| `disk_spec` | struct | The specification of the disks that are attached to all Spark containers. | `{` `"disk_type": "PREMIUM_LRS",` `"disk_count": 2,` `"disk_size": 100` `}` |
| `preloaded_docker_images` | array | Custom Docker images preloaded on the pool. | `[]` |
| `preloaded_spark_version` | string | Preloaded Spark image version for the pool, if defined. | `14.3.x-scala2.12` |
| `aws_attributes` | struct | Attributes related to instance pools running on AWS. | `null` |
| `azure_attributes` | struct | Attributes related to instance pools running on Azure. | `{` `"availability": "ON_DEMAND_AZURE",` `"spot_bid_max_price": -1` `}` |
| `gcp_attributes` | struct | Attributes related to instance pools running on GCP. | `null` |

## Known limitations

- Compute resources that were marked deleted before October 23, 2023 do not appear in the clusters table. This might result in joins from the `system.billing.usage` table not matching records in the clusters table. All active compute resources have been backfilled.
- These tables only includes records for all-purpose and jobs compute. They do not contain records for serverless compute or SQL warehouses.
- Nodes that ran for less than 10 minutes might not appear in the `node_timeline` table.
