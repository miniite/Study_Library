---
id: "TOOLS/Databricks/MS_Learn/18_Compute/choose_compute"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/choose-compute"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute selection recommendations

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/choose-compute)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn which compute type to use for your workload.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/choose-compute](https://learn.microsoft.com/en-us/azure/databricks/compute/choose-compute); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page explains how to choose the right compute type for your workload. Depending on your permissions, you might have the option to choose or create a number of different types of compute resources.

For guidance on configuring classic compute resources, see [Classic compute configuration best practices](<cluster_config_best_practices/_index.md>).

## Choose compute for your interactive notebooks

| Compute type | When to use |
| --- | --- |
| Serverless compute | Generally recommended. Offers faster start-up, automatic scaling, and lower cost. |
| Serverless SQL warehouse | For SQL-based analytics and reporting. Optimized for SQL query performance. |
| Classic all-purpose compute | When you need RDD APIs or R language support. |

For more on notebook compute, see [Notebook compute resources](<../20_Notebooks/notebook_compute.md>).

## Choose compute for your jobs

When configuring a job, select a compute resource for each task.

| Compute type | When to use |
| --- | --- |
| Serverless compute | Recommended choice for most automated workloads. Fewer settings to manage, faster start-up, automatic scaling, and lower cost. Choose either [performance optimized or standard performance mode](<../07_Data_Engineering/run_serverless_jobs/_index.md>) based on your latency and cost needs. |
| SQL warehouse | For SQL tasks. Use a warehouse type that fits your latency and cost needs. |
| Classic jobs compute | For non-SQL jobs that require custom cluster settings not available in serverless. |
| Classic all-purpose compute | Generally avoid. Not optimized for automated workloads. |

To view a table of recommended compute types for each task type, see [Recommended compute for each task](<../07_Data_Engineering/compute.md#compute-recommendations>).

### Choose compute for pipelines

When configuring a pipeline, either use serverless compute or a classic pipeline.

| Compute type | When to use |
| --- | --- |
| Serverless compute | Recommended choice for most automated workloads. Fewer settings to manage, faster start-up, automatic scaling, and lower cost. Choose either [performance optimized or standard performance mode](<../07_Data_Engineering/serverless.md#performance>) based on your latency and cost needs. |
| Classic pipeline compute | When you access to a feature not supported in serverless or when you are working with the legacy Hive metastore. |

## Choose a SQL warehouse type for your SQL workloads

There are three SQL warehouse types you can choose from:

| Warehouse type | When to use |
| --- | --- |
| Serverless SQL warehouse | Recommended for BI, ETL, and exploratory analysis. Startup typically 2–6 seconds and scales rapidly. |
| Pro SQL warehouse | Use when serverless is not available or you require custom networking (for example, federation or hybrid). |
| Classic SQL warehouse | Entry-level performance. Use for basic interactive exploration when serverless or pro are not options. |

For more considerations on choosing a SQL warehouse type, see [SQL warehouse types](<warehouse_types.md>).
