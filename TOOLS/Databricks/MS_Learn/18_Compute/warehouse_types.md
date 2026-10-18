---
id: "TOOLS/Databricks/MS_Learn/18_Compute/warehouse_types"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/warehouse-types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL warehouse types

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/warehouse-types)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the available types of SQL warehouses for data warehousing on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/warehouse-types](https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/warehouse-types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks SQL supports serverless, pro, and classic types. This article outlines the features available for each type and compares performance and features.

Additionally, [Lakehouse Real-Time](<real_time/_index.md>) (Beta) is a specialized serverless warehouse type for sub-second, high-concurrency read queries. See [Lakehouse Real-Time SQL warehouses](#real-time).

## Performance capabilities by type

Each SQL warehouse type has different performance capabilities. The following table shows the performance features supported by each SQL warehouse type.

| Warehouse type | Photon Engine | Predictive IO | Intelligent Workload Management |
| --- | --- | --- | --- |
| Serverless | ✓ | ✓ | ✓ |
| Pro | ✓ | ✓ |  |
| Classic | ✓ |  |  |

The following list describes each performance feature:

- **Photon**: The built-in vectorized query engine on Databricks. It makes your existing SQL and DataFrame API calls faster and reduces your total cost per workload.
- **Predictive IO**: A suite of features for speeding up selective scan operations in SQL queries. Predictive IO can provide a wide range of speedups.
- **Intelligent workload management (IWM)**: A set of features that enhances Databricks SQL Serverless's ability to process large numbers of queries quickly and cost-effectively. Using AI-powered prediction and dynamic management techniques, IWM works to verify that workloads have the right amount of resources quickly. The key difference lies in the AI capabilities in Databricks SQL to respond dynamically to workload demands rather than using static thresholds.

  Note

  For pricing for each warehouse type and a detailed feature comparison, see [Databricks SQL](https://www.databricks.com/product/pricing/databricks-sql). To learn about the latest Databricks SQL features, see [Databricks SQL release notes](https://learn.microsoft.com/en-us/azure/databricks/sql/release-notes/).

## Performance differences between SQL warehouse types

Each SQL warehouse type has different performance characteristics.

### Serverless SQL warehouses

Using the Azure Databricks [serverless architecture](<../17_Architecture/high_level_architecture.md>), a serverless SQL warehouse supports all of the performance features of Databricks SQL. With a serverless SQL warehouse and its performance features, you get:

- Rapid startup time (typically between 2 and 6 seconds).
- Rapid upscaling to acquire more compute when needed for maintaining low latency.
- Query admittance is closer to the hardware's limitation than the virtual machine.
- Quick downscaling to minimize costs when demand is low, providing consistent performance with optimized costs and resources.

Choose a serverless SQL warehouse for the best startup performance, the most efficient IO, smarter handling of query demand that varies greatly over time, and rapid autoscaling when query queuing occurs. See [Intelligent Workload Management and autoscaling](<warehouse_behavior.md#serverless-autoscaling>).

A serverless SQL warehouse performs well with these types of workloads:

- ETL
- Business intelligence
- Exploratory analysis

Important

SQL warehouses do not support [credential passthrough](https://learn.microsoft.com/en-us/azure/databricks/archive/credential-passthrough/). Databricks recommends using Unity Catalog for data governance. See [What is Unity Catalog?](<../27_Unity_Catalog/unity_catalog.md>).

### Pro SQL warehouses

A pro SQL warehouse supports Photon and Predictive IO, but does not support Intelligent Workload Management. With a pro SQL warehouse (unlike a serverless SQL warehouse), the compute layer exists in your Azure subscription account rather than in your Azure Databricks account. Without Intelligent Workload Management, warehouses are less responsive to query demand that varies greatly over time and cannot autoscale as rapidly as a serverless SQL warehouse. A pro SQL warehouse takes several minutes to start up (typically approximately 4 minutes) and scales up and down with less responsiveness than a serverless SQL warehouse. See [Queuing and autoscaling logic](<warehouse_behavior.md#scaling>).

Use a pro SQL warehouse when:

- Serverless SQL warehouses are not available in a region.
- You have custom-defined networking and want to connect to databases in your network in the cloud or on-premises for federation or a hybrid-type architecture. For example, use a pro SQL warehouse if you want to put other services into your network such as an event bus or databases, or you want to connect your network to your on-premises network.

### Classic SQL warehouses

A classic SQL warehouse supports Photon but does not support Predictive IO or Intelligent Workload Management. With a classic SQL warehouse (unlike a serverless SQL warehouse), the compute layer exists in your Azure subscription account rather than in your Azure Databricks account. Without support for Predictive IO or Intelligent Workload Management, a classic SQL warehouse provides only entry-level performance and less performance than a serverless or a pro SQL warehouse. A classic SQL warehouse also takes several minutes to start up (typically approximately 4 minutes) and scales up and down with less responsiveness than a serverless SQL warehouse. See [Queuing and autoscaling logic](<warehouse_behavior.md#scaling>).

Use a classic SQL warehouse to run interactive queries for data exploration with entry-level performance and Databricks SQL features.

Note

For information about sizing your SQL warehouse and how it scales in response to query queuing, see [Queuing and autoscaling logic](<warehouse_behavior.md#scaling>).

### Lakehouse Real-Time SQL warehouses

Important

[Lakehouse Real-Time](<real_time/_index.md>) (Lakehouse//RT) is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Lakehouse Real-Time (Lakehouse//RT) is a serverless warehouse type built for low-latency, high-concurrency workloads. It delivers sub-second SQL read queries against Unity Catalog tables, making it suited to serving analytical data to applications, running operational analytics, and powering BI dashboards with hundreds to thousands of concurrent users.

Lakehouse//RT supports (`SELECT`) queries only. For details, requirements, and limitations, see [Lakehouse Real-Time](<real_time/_index.md>).

## What are the warehouse type defaults?

For workspaces in [regions](https://learn.microsoft.com/en-us/azure/databricks/resources/supported-regions) that support serverless SQL warehouses and satisfy the [requirements](<../25_Administration/serverless.md#requirements>):

- Using the UI, the default SQL warehouse type is serverless.
- Using the [SQL warehouses API](https://docs.databricks.com/api/workspace/warehouses) with default parameters, the default SQL warehouse type is classic. To use serverless, set the `enable_serverless_compute` parameter to `true` and `warehouse_type` to `pro`. If this workspace used the SQL warehouses API to create a warehouse between November 1, 2022 and May 19, 2023, and fits the requirements for serverless SQL warehouses, the default remains set to `true`. To avoid ambiguity, especially for organizations with many workspaces, Databricks recommends always setting this field.
- If the workspace uses a [legacy external Hive metastore](https://learn.microsoft.com/en-us/azure/databricks/archive/external-metastores/external-hive-metastore), serverless SQL warehouses are not supported. The default SQL warehouse type is the same as if serverless compute were disabled, which is pro in the UI and classic using the API. Also, contact your Azure Databricks account team to learn more about Unity Catalog or other options.

For workspaces that do not support serverless SQL warehouses:

- Using the UI, the default SQL warehouse type is pro.
- Using the [SQL warehouses API](https://docs.databricks.com/api/workspace/warehouses) with default parameters, the default SQL warehouse type is classic.
