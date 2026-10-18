---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/best_practices_79a101/01_1_Choose_optimal_resources"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/cost-optimization/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for cost optimization - 1. Choose optimal resources

[← overview](<_index.md>) · [2. Dynamically allocate resources →](<02_2_Dynamically_allocate_resources.md>) · section 1/4 of [Best practices for cost optimization](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Best practices for cost optimization on Azure Databricks: choose optimal resources, dynamically allocate and scale compute, monitor spend, and design cost-effective workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/cost-optimization/best-practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/cost-optimization/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Use performance optimized data formats

To get the most out of the Databricks Data + AI Platform, you must use Delta Lake as your storage framework. It helps build simpler and more reliable ETL pipelines, and comes with many performance enhancements that can significantly speed up workloads compared to using Parquet, ORC, and JSON. See [Optimization recommendations on Azure Databricks](<../../21_Tables/optimizations.md>). If the workload is also running on a job compute, this directly translates into shorter uptime of compute resources leading to lower costs.

### Use job compute

A job is a way to run non-interactive code on a Databricks compute instance. For example, you can run an extract, transform, and load (ETL) workload interactively or on a schedule. Of course, you can also run jobs interactively in the notebook UI. However, on job compute, the non-interactive workloads will cost significantly less than on all-purpose compute. See the [pricing overview](https://www.databricks.com/product/azure-pricing) to compare Jobs Compute and All-Purpose Compute.

An additional benefit for some jobs is that each job can run on a new compute instance, isolating workloads from each other. However, multitask jobs can also reuse compute resources for all tasks, so the compute startup time occurs only once per job. See [Configure compute for jobs](<../../07_Data_Engineering/compute.md>).

### Use SQL warehouse for SQL workloads

For interactive SQL workloads, a [Databricks SQL warehouse](<../../18_Compute/warehouse_types.md>) is the most cost-efficient engine. See the [pricing overview](https://www.databricks.com/product/azure-pricing). All SQL warehouses come with Photon by default, which accelerates your existing SQL and DataFrame API calls and reduces your overall cost per workload.

In addition, serverless SQL warehouses support intelligent workload management (IWM), a set of features that enhances Databricks SQL serverless ability to process large numbers of queries quickly and cost-effectively.

### Use up-to-date runtimes for your workloads

The Azure Databricks platform provides different runtimes that are optimized for data engineering tasks ([Databricks Runtime](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/)) or machine learning tasks ([Databricks Runtime for Machine Learning](<../../15_Machine_learning/machine_learning.md>)). The runtimes are built to provide the best selection of libraries for the tasks, and to ensure that all libraries provided are up-to-date and work together optimally. The Databricks Runtimes are released on a regular cadence, providing performance improvements between major releases. These performance improvements often result in cost savings due to more efficient use of compute resources.

### Only use GPUs for the right workloads

Virtual machines with GPUs can dramatically speed up computations for deep learning, but are significantly more expensive than CPU-only machines. Use GPU instances only for workloads that have GPU-accelerated libraries.

Most workloads do not use GPU-accelerated libraries, so they do not benefit from GPU-enabled instances. Workspace administrators can restrict GPU machines and compute resources to prevent unnecessary usage. See the blog post [“Are GPUs Really Expensive? Benchmarking GPUs for Inference on Databricks Clusters”](https://www.databricks.com/blog/2021/12/15/are-gpus-really-expensive-benchmarking-gpus-for-inference-on-the-databricks-clusters.html).

### Use serverless services for your workloads

**BI use cases**

BI workloads typically consume data in bursts and generate multiple concurrent queries. For example, someone using a BI tool might update a dashboard or write a query and then simply analyze the results without further interaction with the platform. In this scenario the data platform:

- Terminates idle compute resources to save costs.
- Quickly provides the compute resources when the user requests new or updated data with the BI tool.

Non-serverless Azure Databricks SQL warehouses have a startup time of minutes, so many users tend to accept the higher cost and do not terminate them during idle periods. On the other hand, [serverless SQL warehouses](<../../18_Compute/warehouse_types.md>) start and scale up in seconds, so both instant availability and idle termination can be achieved. This results in a great user experience and overall cost savings.

Additionally, serverless SQL warehouses scale down earlier than non-serverless warehouses, again, resulting in lower costs.

**ML and AI model serving**

Most models are served as a REST API for integration into your web or client application; the model serving service receives varying loads of requests over time, and a model serving platform should always provide sufficient resources, but only as many as are actually needed (upscaling and downscaling).

[Model Serving](<../../15_Machine_learning/model_serving/_index.md>) uses serverless compute and provides a highly available and low latency service for deploying models. The service automatically scales up or down to meet changes in demand, reducing infrastructure costs while optimizing latency performance.

### Use the right instance type

Using the latest generation of cloud instance types almost always provides performance benefits, as they offer the best performance and the latest features.

Based on your workloads, it is also important to choose the right instance family to get the best performance/price ratio. Some simple rules of thumb are:

- Memory optimized for ML, heavy shuffle and spill workloads
- Compute optimized for structured streaming workloads and maintenance jobs (such as optimize and vacuum)
- Storage optimized for workloads that benefit from caching, such as ad-hoc and interactive data analysis
- GPU optimized for specific ML and DL workloads
- General purpose in the absence of specific requirements

### Choose the most efficient compute size

Azure Databricks runs one executor per worker node. Therefore, the terms executor and worker are used interchangeably in the context of the Azure Databricks architecture. People often think of cluster size in terms of the number of workers, but there are other important factors to consider:

- Total executor cores (compute): The total number of cores across all executors. This determines the maximum parallelism of a compute instance.
- Total executor memory: The total amount of RAM across all executors. This determines how much data can be stored in memory before spilling it to disk.
- Executor local storage: The type and amount of local disk storage. Local disk is primarily used in the case of spills during shuffles and caching.

Additional considerations include worker instance type and size, which also influence the preceding factors. When sizing your compute, consider the following:

- How much data will your workload consume?
- What's the computational complexity of your workload?
- Where are you reading data from?
- How is the data partitioned in external storage?
- How much parallelism do you need?

Details and examples can be found under [Compute sizing considerations](<../../18_Compute/cluster_config_best_practices/_index.md>).

### Right-size compute resources at deployment

Establish compute sizing standards and policies during deployment to ensure cost-effective resource allocation:

**Classic compute sizing for different workload types**

- **Development/testing**: Single node or small classic compute (2-4 workers) with autoscaling.
- **Batch ETL**: Medium classic compute (8-16 workers) with memory-optimized instances and autoscaling enabled.
- **Streaming**: Small to medium classic compute (4-8 workers) with autoscaling for variable throughput.
- **Machine learning**: GPU instances sized based on model and data volume.

**SQL warehouse sizing**: Size SQL warehouses based on concurrent user count and query complexity. Start with Small or Medium warehouses and enable autoscaling. Use Serverless SQL warehouses for instant startup and automatic scaling.

**Classic compute policies for cost control**: Create classic compute policies to enforce sizing standards, limit expensive instance types, require autoscaling, and set maximum worker counts. Define T-shirt size policies (that is, Small, Medium, or Large) for standardized compute configurations.

For detailed compute sizing tables, SQL warehouse configuration, and classic compute policy examples, see [Design cluster sizing strategy](<../compute/_index.md>).

### Evaluate performance-optimized query engines

[Photon](<../../18_Compute/photon.md>) is a high-performance Databricks-native vectorized query engine that speeds up your SQL workloads and DataFrame API calls (for data ingestion, ETL, streaming, data science, and interactive queries). Photon is compatible with Apache Spark APIs, so getting started is as easy as turning it on – no code changes and no lock-in.

The observed speedup can lead to significant cost savings, and jobs that run regularly should be evaluated to see whether they are not only faster but also cheaper with Photon.
