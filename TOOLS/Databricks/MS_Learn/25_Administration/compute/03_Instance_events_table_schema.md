---
id: "TOOLS/Databricks/MS_Learn/25_Administration/compute/03_Instance_events_table_schema"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/compute"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute system tables reference - Instance events table schema

[← Node timeline table schema](<02_Node_timeline_table_schema.md>) · [Instance pools table schema →](<04_Instance_pools_table_schema.md>) · section 3/5 of [Compute system tables reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to use the available compute system tables to monitor cluster changes, available node types, instance events, and instance pools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/compute](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/compute); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This system table is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

The instance events table captures state transitions of classic compute instances. Each row represents a state change for a single instance. This table includes records for all-purpose compute, jobs compute, and Lakeflow pipelines compute from all workspaces in your account deployed within the same cloud region.

**Table path**: This system table is located at `system.compute.instance_events`.

| Column name | Data type | Description | Example |
| --- | --- | --- | --- |
| `account_id` | string | ID of the account where this instance is launched. | `23e22ba4-87b9-` `4cc2-9770-d10b894b7118` |
| `workspace_id` | string | ID of the workspace where this instance is launched. | `1234567890123456` |
| `instance_id` | string | ID of the instance. | `i-0a1b2c3d4e5f67890` |
| `event_time` | timestamp | Timestamp of the event. | `2024-01-15 10:30:00.000` |
| `event_type` | string | Event type. Possible values are `INSTANCE_LAUNCHING` and `STATE_TRANSITION`. | `STATE_TRANSITION` |
| `instance_pool_id` | string | Instance pool ID if the instance belongs to a pool. | `1107-555555-pool-abcd1234` |
| `cluster_id` | string | ID of the cluster this instance is placed on. Only populated when `state` is `INSTANCE_PLACED`. See [cluster\_id details](#cluster-id-empty). | `0000-123456-xxxxxxxx` |
| `node_type` | string | The name of the node type. This matches the instance type name from the cloud provider. | `Standard_D16s_v3` |
| `state` | string | Instance state. See [Instance states](#instance-states). | `INSTANCE_PLACED` |
| `availability_type` | string | Availability type of the instance. Possible values are `ON_DEMAND` and `SPOT` (AWS, Azure) or `ON_DEMAND` and `PREEMPTIBLE` (GCP). | `ON_DEMAND` |

### Instance states

- `INSTANCE_LAUNCHING`: The instance is being initialized.
- `INSTANCE_READY`: The instance is fully initialized and ready to be used, but not currently in use.
- `INSTANCE_PLACED`: The instance is currently in use (joined a cluster).
- `INSTANCE_TERMINATED`: The instance is terminated.

### When is cluster\_id populated?

The `cluster_id` field is only populated when the instance is in the `INSTANCE_PLACED` state. For all other states (`INSTANCE_LAUNCHING`, `INSTANCE_READY`, `INSTANCE_TERMINATED`), `cluster_id` is `null`. This behavior is consistent for both pooled and non-pooled instances.

The `instance_events` table only includes placement events for all-purpose, jobs, and Lakeflow pipelines compute. Placement events for other workloads, such as SQL warehouses, are not included in this table.
