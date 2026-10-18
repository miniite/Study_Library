---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/load"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/load"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Load data in pipelines

**Learn page, split into 9 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/load)

<!-- explainer:start -->
> **From Microsoft Learn** - Load data into Lakeflow pipelines from cloud object storage, message buses, databases, and custom Python sources, using Auto Loader and streaming tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/load](https://learn.microsoft.com/en-us/azure/databricks/ldp/load); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can load data from any data source supported by Apache Spark on Azure Databricks using pipelines. You can define datasets (tables and views) in a pipeline against any query that returns a Spark DataFrame, including streaming DataFrames and Pandas for Spark DataFrames. For data ingestion tasks, Databricks recommends using streaming tables for most use cases. Streaming tables are useful for ingesting data from cloud object storage using Auto Loader or from message buses like Kafka. For more about streaming tables, the primary dataset type for ingestion, see [Streaming tables](<../streaming_tables.md>).

Not all data sources have SQL support for ingestion. However, you can mix SQL and Python sources in the same pipeline to use Python where needed. For details on working with libraries not packaged with pipelines by default, see [Manage Python dependencies for pipelines](<../external_dependencies.md>). For general information about ingestion in Azure Databricks, see [Ingest with SQL and Spark APIs](https://learn.microsoft.com/en-us/azure/databricks/ingestion/).

The following examples demonstrate some common data loading patterns.

## Sections (read in order)

1. [Identify your data sources and connection path](<01_Identify_your_data_sources_and_con.md>)
2. [Choose a file format and storage layer](<02_Choose_a_file_format_and_storage_l.md>)
3. [Load from an existing table](<03_Load_from_an_existing_table.md>)
4. [Load files from cloud object storage](<04_Load_files_from_cloud_object_stora.md>)
5. [Load data from a message bus](<05_Load_data_from_a_message_bus.md>)
6. [Load data from external systems](<06_Load_data_from_external_systems.md>)
7. [Load small or static datasets from cloud object storage](<07_Load_small_or_static_datasets_from.md>)
8. [Load data from a Python custom data source](<08_Load_data_from_a_Python_custom_dat.md>)
9. [Securely access storage credentials with secrets in a pipeline](<09_Securely_access_storage_credential.md>)
