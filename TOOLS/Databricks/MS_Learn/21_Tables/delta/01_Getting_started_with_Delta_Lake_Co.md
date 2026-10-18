---
id: "TOOLS/Databricks/MS_Learn/21_Tables/delta/01_Getting_started_with_Delta_Lake_Co"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/delta/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Delta Lake in Azure Databricks? - Getting started with Delta Lake + Converting and ingesting data to Delta Lake

[← overview](<_index.md>) · [Updating and modifying Delta Lake tables →](<02_Updating_and_modifying_Delta_Lake.md>) · section 1/4 of [What is Delta Lake in Azure Databricks?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Delta Lake is the default open-source storage format for all Azure Databricks tables, providing ACID transactions, scalable metadata handling, and unified support for batch and streaming workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/delta/](https://learn.microsoft.com/en-us/azure/databricks/delta/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Getting started with Delta Lake

All tables on Azure Databricks are Delta Lake tables by default. Whether you're using Apache Spark [DataFrames](<../../22_Apache_Spark/dataframes/_index.md>) or SQL, you get all the benefits of Delta Lake just by saving your data to the lakehouse with default settings.

For examples of basic Delta Lake operations such as creating tables, reading, writing, and updating data, see [Tutorial: Create and manage Delta Lake tables](<../tutorial/_index.md>).

For Databricks recommendations and best practices on using Delta Lake, see [Best practices: Delta Lake](<../best_practices.md>).

Azure Databricks has many features to accelerate and simplify loading data to your lakehouse.

| Method | Description |
| --- | --- |
| [Tutorial: Build an ETL pipeline with Lakeflow pipelines](<../../04_Get_started_tutorials/data_pipeline_get_started/_index.md>) | Build an end-to-end ETL pipeline using Lakeflow pipelines. |
| [Set up incremental ingestion from Azure Data Lake Storage](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/onboard-data) | Set up incremental ingestion from cloud storage using Auto Loader and Lakeflow pipelines. |
| [Streaming tables](<../../07_Data_Engineering/streaming_tables.md>) | Use streaming tables for append-only ingestion and low-latency streaming in Lakeflow pipelines. |
| [Get started using COPY INTO to load data](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/copy-into/) | Load data incrementally and idempotently from cloud storage using SQL. |
| [What is Auto Loader?](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/) | Ingest files from cloud storage incrementally as they arrive. |
| [Create or modify a table using file upload](https://learn.microsoft.com/en-us/azure/databricks/ingestion/create-or-modify-table) | Upload files and create tables from the Azure Databricks UI. |
| [Incrementally clone Parquet and Apache Iceberg tables to Delta Lake](https://learn.microsoft.com/en-us/azure/databricks/ingestion/data-migration/clone-parquet) | Incrementally clone Parquet or Apache Iceberg tables to Delta Lake. |
| [Convert to Delta Lake](https://learn.microsoft.com/en-us/azure/databricks/ingestion/data-migration/convert-to-delta) | One-time conversion of Parquet or Apache Iceberg tables to Delta Lake. |
| [Technology partners](<../../24_Technology_partners/integrations.md>) | Connect third-party partners and tools to your Azure Databricks lakehouse. |

For a full list of ingestion options, see [Ingest with SQL and Spark APIs](https://learn.microsoft.com/en-us/azure/databricks/ingestion/).
