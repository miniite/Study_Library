---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/data_engineering"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-engineering/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data engineering with Databricks

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/)

<!-- explainer:start -->
> **From Microsoft Learn** - Databricks provides Lakeflow for data ingestion, transformation, and orchestration: Lakeflow Connect, Lakeflow pipelines, Lakeflow Designer, and Lakeflow Jobs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-engineering/](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks provides Lakeflow, an end-to-end data engineering solution that helps data engineers, software developers, SQL developers, analysts, and data scientists deliver high-quality data for downstream analytics, AI, and operational applications. Lakeflow is a unified solution for ingestion, transformation, and orchestration of your data, and includes Lakeflow Connect, Lakeflow pipelines, Lakeflow Designer, and Lakeflow Jobs.

## Lakeflow Connect

Lakeflow Connect simplifies data ingestion with connectors to popular enterprise applications, databases, cloud storage, message buses, and local files. See [Lakeflow Connect](https://learn.microsoft.com/en-us/azure/databricks/ingestion/overview).

| Feature | Description |
| --- | --- |
| [Lakeflow Connect](https://learn.microsoft.com/en-us/azure/databricks/ingestion/overview) | Lakeflow Connect has connectors to ingest data from databases, enterprise applications, files, and streaming sources. Choose fully managed connectors for minimal operational overhead, or SQL and Spark APIs for access to a wider range of sources from within your pipelines and queries. |

## Lakeflow pipelines

Lakeflow pipelines lower the complexity of building and managing efficient batch and streaming data pipelines. Built on Apache Spark™ Declarative Pipelines (SDP), the declarative framework for batch and streaming pipelines in SQL and Python, Lakeflow pipelines run on the performance-optimized Databricks Runtime and remain interoperable with it. A pipeline automatically orchestrates the execution of flows, sinks, streaming tables, and materialized views. See [Lakeflow pipelines](<ldp.md>).

| Feature | Description |
| --- | --- |
| [Flows](<flows.md>) | Flows process data in pipelines. The flows API uses the same DataFrame API as Apache Spark and Structured Streaming. A flow can write into streaming tables and sinks, such as a Kafka topic, using streaming semantics, or it can write to a materialized view using batch semantics. |
| [Streaming tables](<streaming_tables.md>) | A streaming table is a Delta table with additional support for streaming or incremental data processing. It acts as a target for one or more flows in pipelines. |
| [Materialized views](<materialized_views.md>) | A materialized view is a view with cached results for faster access. A materialized view acts as a target for pipelines. |
| [Sinks](<sinks.md>) | Pipelines support external data sinks as targets. These sinks can include event streaming services, like Apache Kafka or Azure Event Hubs, external tables managed by Unity Catalog, or custom sinks defined in Python. |

## Lakeflow Designer

Lakeflow Designer is a visual data preparation tool in Azure Databricks. Build and explore transformation workflows using a drag-and-drop canvas or natural language prompts. All designer workflows are backed by production-ready code governed by Unity Catalog. See [Lakeflow Designer](<designer.md>).

| Feature | Description |
| --- | --- |
| [Visual data prep](<build_transformation/_index.md>) | Build data transformation workflows using a drag-and-drop canvas. |
| [Ingest data](<ingest_data.md>) | Bring any data accessible through Azure Databricks into a visual data prep in Lakeflow Designer. |
| [Built-in operators](<built_in_operators/_index.md>) | Use built-in operators for filtering, aggregating, joining, and reshaping data. |
| [Updates using natural language](<what_is_lakeflow_designer.md#genie>) | Generate or update transformations using natural language prompts in [Genie Code](<../11_Genie/genie_code.md>). |

## Lakeflow Jobs

Lakeflow Jobs provide reliable orchestration and production monitoring for any data and AI workload. A job can consist of one or more tasks that run notebooks, pipelines, managed connectors, SQL queries, machine learning training, and model deployment and inference. Jobs also support custom control flow logic, such as branching with if / else statements, and looping with for each statements. See [Lakeflow Jobs](<jobs.md>).

| Feature | Description |
| --- | --- |
| [Jobs](<configure_job/_index.md>) | Jobs are the primary resource for orchestration. They represent a process that you want to perform on a scheduled basis. |
| [Tasks](<configure_task/_index.md>) | A specific unit of work within a job. There are a variety of task types that give you a range of options that can be performed within a job. |
| [Control flow in jobs](<control_flow.md>) | Control flow tasks allow you to control whether to run other tasks, or the order of tasks to run. |

## Databricks Runtime for Apache Spark

The Databricks Runtime is a reliable and performance-optimized compute environment for running Spark workloads, including batch and streaming. Databricks Runtime provides Photon, a high-performance Databricks-native vectorized query engine, and various infrastructure optimizations like autoscaling. You can run your Spark and Structured Streaming workloads on the Databricks Runtime by building your Spark programs as notebooks, JARs, or Python wheels. See [Databricks Runtime for Apache Spark](<../22_Apache_Spark/spark.md>).

| Feature | Description |
| --- | --- |
| [Apache Spark on Databricks](<../22_Apache_Spark/spark.md>) | Spark is at the heart of the Databricks Data + AI Platform. |
| [Structured Streaming](<../22_Apache_Spark/concepts.md>) | Structured Streaming is the Spark near real-time processing engine for streaming data. |

## What happened to Delta Live Tables (DLT)?

If you are familiar with Delta Live Tables (DLT), see [What happened to Delta Live Tables (DLT)?](<where_is_dlt.md>).

## Additional resources

- [Data engineering concepts](<concepts.md>) describes data engineering concepts in Azure Databricks.
- [Delta Lake](<../21_Tables/delta/_index.md>) is the optimized storage layer that provides the foundation for tables in a lakehouse in Azure Databricks.
- [Data engineering best practices](<best_practices_5fad8f.md>) teaches you about best practices for data engineering in Azure Databricks.
- [Choose an ETL approach on Azure Databricks](<choose_etl_approach.md>) compares the ways to build extract, transform, and load (ETL) pipelines in Azure Databricks.
- [Databricks notebooks](<../20_Notebooks/notebooks.md>) are a popular tool for collaboration and development.
- [Databricks SQL](<../09_Data_warehousing/sql.md>) describes using SQL queries and BI tools in Azure Databricks.
- [Machine learning on Azure Databricks](<../15_Machine_learning/machine_learning.md>) describes architecting machine learning solutions.
