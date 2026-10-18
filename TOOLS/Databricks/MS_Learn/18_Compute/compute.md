---
id: "TOOLS/Databricks/MS_Learn/18_Compute/compute"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the types of Azure Databricks compute available in your workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/](https://learn.microsoft.com/en-us/azure/databricks/compute/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks compute refers to the selection of computing resources available on Azure Databricks to run your data engineering, data science, and analytics workloads. Choose from serverless compute for on-demand scaling, classic compute for customizable resources, or SQL warehouses for optimized analytics.

For pricing details across compute types, see the [Azure Databricks pricing page](https://databricks.com/product/pricing).

## Serverless compute

On-demand, automatically managed compute that scales based on your workload requirements.

| Topic | Description |
| --- | --- |
| [Serverless compute for notebooks](<notebooks.md>) | Interactive Python and SQL execution in notebooks with automatic scaling and no infrastructure management. |
| [Serverless compute for jobs](<../07_Data_Engineering/run_serverless_jobs/_index.md>) | Run Lakeflow Jobs without configuring or deploying infrastructure. Automatically provisions and scales compute resources. |
| [Serverless pipelines](<../07_Data_Engineering/serverless.md>) | Run Lakeflow pipelines without configuring or deploying infrastructure. Automatically provisions and scales compute resources. |
| [Serverless compute limitations](<limitations/_index.md>) | Understanding limitations and requirements for serverless workloads and supported configurations. |

## Classic compute

Provisioned compute resources that you create, configure, and manage for your workloads.

| Topic | Description |
| --- | --- |
| [Classic compute overview](<use_compute.md>) | Overview of who can access and create classic compute resources. |
| [Configure compute](<configure/_index.md>) | Create and configure compute for interactive data analysis in notebooks or automated workflows with Lakeflow Jobs. |
| [Standard compute](<standard_overview.md>) | Multi-user compute with shared resources for cost-effective collaboration. [Lakeguard](<lakeguard.md>) provides secure user isolation. |
| [Dedicated compute](<dedicated_overview.md>) | Compute resource assigned to a single user or group. |
| [Instance pools](https://learn.microsoft.com/en-us/azure/databricks/compute/pool-) | Pre-configured instances that reduce compute startup time and provide cost savings for frequent workloads. |

## SQL warehouses

Optimized compute resources for specific use cases and advanced functionality. SQL warehouses can be configured as serverless or classic.

| Topic | Description |
| --- | --- |
| [SQL warehouses](<sql_warehouse.md>) | Optimized compute for **SQL** queries, analytics, and business intelligence workloads with **serverless** or **classic** options. |
| [SQL warehouse types](<warehouse_types.md>) | Understanding the differences between serverless and classic SQL warehouse options to choose the right type for your workloads. |

## Additional topics

| Topic | Description |
| --- | --- |
| [What is Photon?](<photon.md>) | High-performance query engine that accelerates **SQL** workloads and provides faster data processing. |
| [What is Lakeguard?](<lakeguard.md>) | Security framework that provides data governance and access control for compute resources. |

For information about working with compute using the command line or APIs, see [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) and the [Databricks REST API reference](https://docs.databricks.com/api/workspace).

## Reserved ports

Certain ports on the driver node are reserved for internal Databricks services. To avoid conflicts, do not bind services to the following ports:

- 1023
- 6059
- 6060
- 6061
- 6062: Occupied by ipywidgets by default. You can change the port if needed. See [ipywidgets](<../20_Notebooks/ipywidgets.md#requirements>).
- 7071
- 7077
- 10000
- 15001
- 15002
- 36423
- 38841
- 39909
- 40000
- 40001
- 41063
