---
id: "TOOLS/Databricks/MS_Learn/02_What_is_Databricks/concepts/05_Computation_management"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/02_What_is_Databricks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks components - Computation management

[← Data management](<04_Data_management.md>) · [Data engineering →](<06_Data_engineering.md>) · section 5/8 of [Azure Databricks components](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Learn fundamental Azure Databricks components such as workspaces, data objects, clusters, machine learning models, and access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/concepts](https://learn.microsoft.com/en-us/azure/databricks/getting-started/concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes concepts that you need to know to run computations in Azure Databricks.

### Cluster

A set of computation resources and configurations on which you run notebooks and jobs. There are two types of clusters: all-purpose and job. See [Compute](<../../18_Compute/compute.md>).

- You create an *all-purpose cluster* using the UI, CLI, or REST API. You can manually terminate and restart an all-purpose cluster. Multiple users can share such clusters to do collaborative interactive analysis.
- The Azure Databricks job scheduler creates *a job cluster* when you run a job on a *new job cluster* and terminates the cluster when the job is complete. You *cannot* restart a job cluster.

### Pool

A set of idle, ready-to-use instances that reduce cluster start and auto-scaling times. When attached to a pool, a cluster allocates its driver and worker nodes from the pool. See [Pool configuration reference](<../../18_Compute/pools.md>).

If the pool does not have sufficient idle resources to accommodate the cluster's request, the pool expands by allocating new instances from the instance provider. When an attached cluster is terminated, the instances it used are returned to the pool and can be reused by a different cluster.

### Databricks runtime

The set of core components that run on the clusters managed by Azure Databricks. See [Compute](<../../18_Compute/compute.md>). Azure Databricks has the following runtimes:

- [Databricks Runtime](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/) includes Apache Spark but also adds a number of components and updates that substantially improve the usability, performance, and security of big data analytics.
- [Databricks Runtime for Machine Learning](<../../15_Machine_learning/machine_learning.md>) is built on Databricks Runtime and provides prebuilt machine learning infrastructure that is integrated with all of the capabilities of the Azure Databricks workspace. It contains multiple popular libraries, including TensorFlow, Keras, PyTorch, and XGBoost.

### Jobs & Pipelines UI

The **Jobs & Pipelines** workspace UI provides entry to the Jobs, Lakeflow pipelines, and Lakeflow Connect UIs, which are tools that allow you to orchestrate and schedule workflows.

### Jobs

A non-interactive mechanism for orchestrating and scheduling notebooks, libraries, and other tasks. See [Lakeflow Jobs](<../../07_Data_Engineering/jobs.md>)

### Pipelines

Lakeflow pipelines are built on Apache Spark™ Declarative Pipelines (SDP), a declarative framework for building reliable, maintainable, and testable data processing pipelines. See [Spark Declarative Pipelines on Lakeflow](<../../07_Data_Engineering/ldp.md>).

### Workload

Workload is the amount of processing capability needed to perform a task or group of tasks. Azure Databricks identifies two types of workloads: data engineering (job) and data analytics (all-purpose).

- **Data engineering** An (automated) workload runs on *a job cluster* which the Azure Databricks job scheduler creates for each workload.
- **Data analytics** An (interactive) workload runs on an *all-purpose cluster*. Interactive workloads typically run commands within an Azure Databricks [notebook](<../../20_Notebooks/notebooks.md>). However, running a *job* on an *existing all-purpose* cluster is also treated as an interactive workload.

### Execution context

The state for a read–eval–print loop (REPL) environment for each supported programming language. The languages supported are Python, R, Scala, and SQL.
