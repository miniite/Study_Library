---
id: "TOOLS/Databricks/MS_Learn/25_Administration/compute/02_Node_timeline_table_schema"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/compute"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute system tables reference - Node timeline table schema

[← Cluster table schema](<01_Cluster_table_schema.md>) · [Instance events table schema →](<03_Instance_events_table_schema.md>) · section 2/5 of [Compute system tables reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to use the available compute system tables to monitor cluster changes, available node types, instance events, and instance pools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/compute](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/compute); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The node timeline table captures node-level resource utilization data at minute granularity. Each record contains data for a given minute of time per instance. This table captures node timelines for the all-purpose compute, jobs compute, Lakeflow pipelines compute, and pipeline maintenance compute resources in your account.

**Table path**: This system table is located at `system.compute.node_timeline`.

| Column name | Data type | Description | Example |
| --- | --- | --- | --- |
| `account_id` | string | ID of the account where this compute resource is running. | `23e22ba4-87b9-4cc2-9770-d10b894b7118` |
| `workspace_id` | string | ID of the workspace where this compute resource is running. | `1234567890123456` |
| `cluster_id` | string | ID of the compute resource. | `0000-123456-crmpt124` |
| `instance_id` | string | ID for the specific instance. | `i-1234a6c12a2681234` |
| `start_time` | timestamp | Start time for the record in UTC. | `2024-07-16T12:00:00Z` |
| `end_time` | timestamp | End time for the record in UTC. | `2024-07-16T13:00:00Z` |
| `driver` | boolean | Whether the instance is a driver or worker node. | `true` |
| `cpu_user_percent` | double | Percentage of time the CPU spent in userland. | `34.76163817234407` |
| `cpu_system_percent` | double | Percentage of time the CPU spent in the kernel. | `1.0895310279488264` |
| `cpu_wait_percent` | double | Percentage of time the CPU spent waiting for I/O. | `0.03445157400629276` |
| `mem_used_percent` | double | Percentage of the compute's memory that was used during the time period (including memory used by background processes running on the compute). | `45.34858216779041` |
| `mem_swap_percent` | double | Percentage of memory usage attributed to memory swap. | `0.014648443087939` |
| `network_sent_bytes` | bigint | The number of bytes sent out in network traffic. | `517376` |
| `network_received_bytes` | bigint | The number of received bytes from network traffic. | `179234` |
| `disk_free_bytes_per_mount_point` | map | The disk utilization grouped by mount point. This is ephemeral storage provisioned only while the compute is running. | `{"/var/lib/lxc":123455551234,"/":` `123456789123,"/local_disk0":123412341234}` |
| `node_type` | string | The name of the node type. This matches the instance type name from the cloud provider. | `Standard_D16s_v3` |
| `private_ip` | string | The private IP address assigned to the node. | `10.0.0.42` |
