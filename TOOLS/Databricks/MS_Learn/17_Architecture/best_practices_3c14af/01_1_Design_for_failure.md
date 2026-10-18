---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/best_practices_3c14af/01_1_Design_for_failure"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/reliability/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for reliability - 1. Design for failure

[← overview](<_index.md>) · [2. Manage data quality →](<02_2_Manage_data_quality.md>) · section 1/4 of [Best practices for reliability](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Best practices for reliability on Azure Databricks: design for failure, use ACID Delta Lake storage, autoscale workloads, automate recovery, and test resilience.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/reliability/best-practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/reliability/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Use a data format that supports ACID transactions

ACID transactions are a critical feature for maintaining data integrity and consistency. Choosing a data format that supports ACID transactions helps build pipelines that are simpler and much more reliable.

[Delta Lake](<../../21_Tables/delta/_index.md>) is an open source storage framework that provides [ACID transactions](<../acid.md>) as well as schema enforcement, scalable metadata handling, and unifies streaming and batch data processing. Delta Lake is fully compatible with the Apache Spark APIs and is designed for tight integration with structured streaming, allowing you to easily use a single copy of data for both batch and streaming operations and provide incremental processing at scale.

### Use a resilient distributed data engine for all workloads

Apache Spark, as the compute engine of Azure Databricks, is based on resilient distributed data processing. If an internal Spark task does not return a result as expected, Apache Spark automatically reschedules the missing tasks and continues to execute the entire job. This is helpful for out-of-code failures, such as a brief network problem or a revoked Spot VM. Working with both the SQL API and the Spark DataFrame API, this resiliency is built into the engine.

In the Databricks platform, [Photon](<../../18_Compute/photon.md>), a native vectorized engine entirely written in C++, is a high performance compute compatible with Apache Spark APIs.

### Automatically rescue invalid or nonconforming data

Invalid or nonconforming data can cause workloads that rely on an established data format to crash. To increase the end-to-end resiliency of the entire process, it is best practice to filter out invalid and nonconforming data at ingest. Support for rescued data ensures that you never lose or miss data during ingest or ETL. The rescued data column contains any data that was not parsed, either because it was missing from the given schema, because there was a type mismatch, or because the column body in the record or file did not match that in the schema.

- **Databricks Auto Loader:** [Auto Loader](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/) is the ideal tool for streaming the file ingestion. It supports [rescued data](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/schema#what-is-the-rescued-data-column) for JSON and CSV. For example, for JSON, the rescued data column contains any data that was not parsed, possibly because it was missing from the given schema, because there was a type mismatch, or because the casing of the column did not match. The rescued data column is part of the schema returned by Auto Loader as `_rescued_data` by default when the schema is being inferred.
- **Pipelines:** Another option to build workflows for resilience is to use [Lakeflow pipelines](<../../07_Data_Engineering/ldp.md>) with quality constraints. See [Manage data quality with pipeline expectations](<../../07_Data_Engineering/expectations/_index.md>). Lakeflow pipelines support three modes by default: retain, drop, and fail on invalid records. To quarantine identified invalid records, expectation rules can be defined in a specific way so that invalid records are stored (“quarantined”) in another table. See [Quarantine invalid records](<../../07_Data_Engineering/expectation_patterns/_index.md>).

### Configure jobs for automatic retries and termination

Distributed systems are complex, and a failure at one point can potentially cascade throughout the system.

- Lakeflow Jobs supports retry policies for tasks that determines when and how many times failed runs are retried. See [Set a retry policy](<../../07_Data_Engineering/configure_task/_index.md>).
- You can configure optional duration thresholds for a task, including an [expected completion time](<../../07_Data_Engineering/configure_task/_index.md>) for the task and a maximum completion time for the task.
- [Lakeflow pipelines](<../../07_Data_Engineering/ldp.md>) also automate failure recovery by using escalating retries to balance speed and reliability. See [Update run behavior](<../../07_Data_Engineering/updates/_index.md>).

On the other hand, a hanging task can prevent the entire job from completing, resulting in high costs. Lakeflow Jobs support timeout configuration to kill jobs that take longer than expected.

### Use scalable and production-grade model serving infrastructure

For batch and streaming inference, use Lakeflow Jobs and MLflow to deploy models as Apache Spark UDFs to leverage job scheduling, retries, autoscaling, and so on. See [Deploy models for batch inference and prediction](<../../15_Machine_learning/model_inference.md>).

[Model serving](<../../15_Machine_learning/model_serving/_index.md>) provides a scalable and production-grade infrastructure for real-time model serving. It processes your machine learning models using MLflow and exposes them as REST API endpoints. This functionality uses serverless compute, which means that the endpoints and associated compute resources are managed and run in the Azure Databricks cloud account.

### Use managed services where possible

Leverage managed services ([serverless compute](<../high_level_architecture.md#serverless>)) from the Databricks Data + AI Platform, such as:

- [serverless SQL warehouses](<../../18_Compute/warehouse_types.md#serverless-sql-warehouses>)
- [model serving](<../../15_Machine_learning/model_serving/_index.md>)
- [serverless jobs](<../../07_Data_Engineering/run_serverless_jobs/_index.md>)
- [serverless compute for notebooks](<../../18_Compute/notebooks.md>)
- [Lakeflow pipelines](<../../07_Data_Engineering/ldp.md>)

These services are operated by Databricks in a reliable and scalable manner, making workloads more reliable.
