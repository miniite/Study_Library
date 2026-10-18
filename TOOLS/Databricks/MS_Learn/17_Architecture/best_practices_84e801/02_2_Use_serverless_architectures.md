---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/best_practices_84e801/02_2_Use_serverless_architectures"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for performance efficiency - 2. Use serverless architectures

[← 1. Vertical scaling, horizontal scaling, and linear scalability](<01_1_Vertical_scaling_horizontal_scal.md>) · [3. Design workloads for performance - Understand your data ingestion and access patterns →](<03_3_Design_workloads_for_performance.md>) · section 2/19 of [Best practices for performance efficiency](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/19)** - Best practices for performance efficiency on Azure Databricks: scale vertically and horizontally, right-size compute, cache data, and tune queries for throughput.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Use serverless compute

With [serverless compute](<../high_level_architecture.md#serverless>) on the Databricks Data + AI Platform, the compute layer runs in the customer's Azure Databricks account. The services are fully managed and continuously enhanced by Databricks. In addition to customers only paying for what they use, this results in improved productivity:

- Cloud administrators no longer have to manage complex cloud environments, such as adjusting quotas, creating and maintaining network resources, and connecting to billing sources. They can focus their time on higher-value projects instead of managing low-level cloud components.
- Users benefit from near-zero cluster startup latency and improved query concurrency.

Databricks provides managed services for different workloads:

- [Serverless SQL warehouses](<../../25_Administration/serverless.md>) for SQL workloads

  Workspace admins can create serverless SQL warehouses that enable instant compute and are managed by Databricks. Use them with Databricks SQL queries just as you usually would with the original Databricks SQL warehouses. Serverless compute comes with a very fast startup time for SQL warehouses, and the infrastructure is managed and optimized by Databricks.
- [Serverless jobs](<../../07_Data_Engineering/run_serverless_jobs/_index.md>) for efficient and reliable workflows

  Serverless compute for jobs allows you to run your Databricks job without configuring and deploying infrastructure. With serverless compute, you focus on implementing your data processing and analytics pipelines, and Databricks efficiently manages compute resources, including optimizing and scaling compute for your workloads. Autoscaling and Photon are automatically enabled for the compute resources running your job.

  You can monitor the cost of jobs that use serverless compute for jobs by querying the [billable usage system](<../../25_Administration/billing/_index.md>) table.
- [Serverless compute for notebooks](<../../18_Compute/notebooks.md>)

  If your workspace is enabled for serverless interactive compute, all users in the workspace have access to serverless compute for notebooks. No additional permissions are required.

### Use an enterprise grade model serving service

[Model Serving](<../../15_Machine_learning/model_serving/_index.md>) provides a unified interface to deploy, govern, and query AI models. Each model you serve is available as a REST API that you can integrate into your web or client application.

Model serving provides a highly available and low-latency service for deploying models. The service automatically scales up or down to meet demand changes, saving infrastructure costs while optimizing latency performance. This functionality uses serverless compute.
