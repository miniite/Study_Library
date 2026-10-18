---
id: "TOOLS/Databricks/MS_Learn/18_Compute/warehouse_behavior"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/warehouse-behavior"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL warehouse sizing, scaling, and queuing behavior

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/warehouse-behavior)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about SQL warehouse sizing, autoscaling, and queuing behavior.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/warehouse-behavior](https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/warehouse-behavior); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article explains how to size, scale, and manage query queues for Databricks SQL warehouses to optimize performance and cost. Databricks recommends using a serverless SQL warehouse for most workloads. Serverless SQL warehouses deliver the best performance and efficiency by dynamically managing resources for your queries.

## Serverless SQL warehouse management

Serverless SQL warehouses use *Intelligent Workload Management* (IWM) to automatically manage query workloads. IWM is a set of AI-powered features that process queries quickly and cost-effectively without requiring you to manage infrastructure.

### Intelligent Workload Management and autoscaling

IWM uses machine learning models to dynamically manage compute resources:

- When a new query arrives, IWM predicts its resource requirements and checks available capacity.
  - If capacity exists, the query starts immediately.
  - If not, the query is placed in a queue.
- IWM continuously monitors the queue. If wait times increase, the autoscaler quickly provisions more clusters to process queued queries.
- When demand drops, IWM scales down resources to reduce costs while keeping enough capacity to handle recent peak loads.

This approach provides:

- Rapid upscaling to maintain low query latency.
- High throughput by admitting queries as soon as hardware is available.
- Quick downscaling to save costs during low demand.

### Sizing a serverless SQL warehouse

Cluster size (for example, X-Small, Medium, Large) determines the compute resources available for a single cluster. The autoscaler adds or removes clusters of that size as needed.

Use the following guidelines to help choose the right size:

- Start with a single larger warehouse and let serverless features manage concurrency and performance. It is usually more efficient to size down if necessary than to start small and scale up.
- If queries are spilling to disk, increase the cluster size. Check for spills in the query profile.
- For workloads with many concurrent queries, configure a sufficient maximum number of clusters to handle peak loads. Monitor the **Peak Queued Queries** metric on the warehouse monitoring page.

Note

For serverless SQL warehouses, the cluster sizes may, in some cases, use different instance types than the ones listed in the documentation for pro and classic SQL warehouses for equivalent cluster size. In general, the price/performance ratio of the cluster sizes for serverless SQL warehouses is similar to those for pro and classic SQL warehouses.

## Statement timeout

Important

Warehouse-level statement timeouts are in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). A workspace admin must enable the **Warehouse Statement Timeout** preview from the **Previews** page. See [Manage Azure Databricks previews](<../25_Administration/manage_previews.md>).

You can set a statement timeout on a single SQL warehouse so that long-running queries on that warehouse are timed out after a duration you specify. Use a warehouse-level timeout when different warehouses run workloads with different expected run times.

Set the timeout with the `statement_timeout` field in the [Create](https://docs.databricks.com/api/workspace/warehouses/create) or [Update](https://docs.databricks.com/api/workspace/warehouses/edit) warehouse APIs. For details, including the value range, how to remove the timeout, and restart behavior, see [Warehouse-level timeout](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/parameters/statement_timeout#warehouse-level-timeout).

When the timeout is set at multiple scopes, session takes precedence over warehouse, which takes precedence over workspace. For details, see [Precedence](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/parameters/statement_timeout#precedence).

## Monitoring warehouse performance

You can monitor and right-size any SQL warehouse using these tools. The maximum number of queries in a queue for all warehouse types is 1,000.

- **Monitoring page:** On the SQL warehouse monitoring tab, check **Peak Queued Queries**. A consistent value above 0 indicates that you may need a larger cluster size or more clusters.
- **Query history:** Review historical query performance to identify bottlenecks.
- **Query profile:** Inspect execution plans for metrics such as **Bytes spilled to disk**, which indicates that the warehouse size may be too small.

## Classic and pro SQL warehouses

Classic and pro warehouses use a manual scaling model where you configure the number of clusters.

### Sizing and cluster provisioning

Important

The 5X-Large cluster size is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types) for pro and serverless SQL warehouses in all regions. Workspace admins can control access to this feature from the **Previews** page. See [Manage Azure Databricks previews](<../25_Administration/manage_previews.md>).

When creating a classic or pro warehouse, choose a cluster size and set the minimum and maximum number of clusters. These SKUs have a fixed limit of one cluster per 10 concurrent queries.

| Cluster size | Driver instance type | Worker count |
| --- | --- | --- |
| 2X-Small | Standard\_E8ds\_v4 | 1 x Standard\_E8ds\_v4 |
| X-Small | Standard\_E8ds\_v4 | 2 x Standard\_E8ds\_v4 |
| Small | Standard\_E16ds\_v4 | 4 x Standard\_E8ds\_v4 |
| Medium | Standard\_E32ds\_v4 | 8 x Standard\_E8ds\_v4 |
| Large | Standard\_E32ds\_v4 | 16 x Standard\_E8ds\_v4 |
| X-Large | Standard\_E64ds\_v4 | 32 x Standard\_E8ds\_v4 |
| 2X-Large | Standard\_E64ds\_v4 | 64 x Standard\_E8ds\_v4 |
| 3X-Large | Standard\_E64ds\_v4 | 128 x Standard\_E8ds\_v4 |
| 4X-Large | Standard\_E64ds\_v4 | 256 x Standard\_E8ds\_v4 |
| 5X-Large | Standard\_E64ds\_v4 | 512 x Standard\_E8ds\_v4 |

The instance size of all workers is Standard\_E8ds\_v4.

Each driver and worker has one 256 GB Premium SSD LRS managed disk attached. The attached disks are charged hourly.

### Required Azure vCPU quota for classic and pro SQL warehouses

To start a classic or pro SQL warehouse, you must have adequate Azure vCPU quota for Standard\_E8ds\_v4 instances in your Azure account. Use the following guidelines to determine the required vCPU quota:

If you have only one or two SQL warehouses, verify that you have 8 Azure vCPU available for each core in the cluster. This ensures that you have adequate Azure vCPU to allow for your warehouse's re-provisioning, which happens approximately every 24 hours. You might need to increase the multiplier if your SQL warehouses use autoscaling or multi-cluster load balancing.

- As the number of SQL warehouses increases, allow for between 4 and 8 Azure vCPU for each core in the cluster. Databricks recommends starting with a larger number and monitoring for stability.
- Azure vCPUs used by SQL warehouses are in addition to Azure vCPUs used by clusters used by Data Science & Engineering or by non-Databricks workloads.

To request additional Azure vCPU quota, see [Standard quota: Increase limits by VM series](https://learn.microsoft.com/en-us/azure/azure-portal/supportability/per-vm-quota-requests) in the Azure documentation.

Note

The information in this table can vary based on product or region availability and workspace type.

### Queuing and autoscaling logic

For classic and pro warehouses, autoscaling adds clusters based on the estimated time to process all running and queued queries:

- 2-6 minutes of query load: Add 1 cluster.
- 6-12 minutes: Add 2 clusters.
- 12-22 minutes: Add 3 clusters.
- Over 22 minutes: Add 3 clusters plus 1 more for every additional 15 minutes of load.

Additional rules:

- If a query waits in the queue for 5 minutes, the warehouse scales up.
- If load remains low for 15 consecutive minutes, the warehouse scales down to the minimum needed to handle the peak load from that period.
