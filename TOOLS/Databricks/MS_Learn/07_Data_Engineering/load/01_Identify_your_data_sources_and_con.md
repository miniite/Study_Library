---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/load/01_Identify_your_data_sources_and_con"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/load"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Load data in pipelines - Identify your data sources and connection path

[← overview](<_index.md>) · [Choose a file format and storage layer →](<02_Choose_a_file_format_and_storage_l.md>) · section 1/9 of [Load data in pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Load data into Lakeflow pipelines from cloud object storage, message buses, databases, and custom Python sources, using Auto Loader and streaming tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/load](https://learn.microsoft.com/en-us/azure/databricks/ldp/load); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you write pipeline code, inventory every place data comes from. For each source, note how it exposes its data (files, a database, a software as a service (SaaS) system, an API, or a stream), how often it changes, and what credentials and network access it needs. The connection method often determines whether a source is naturally batch or streaming, so getting this right early avoids rework later.

Bucket each source into one of the following connection paths. The following table lists the preferred mechanism for each pipeline source:

| Source | Connection path |
| --- | --- |
| Files landing in cloud object storage (S3, Azure Data Lake Storage, GCS) | The most common starting point. Use Auto Loader (`cloudFiles` format), which handles incremental discovery, schema inference, and schema evolution. See [Load files from cloud object storage](#load-from-cloud). |
| Databases and SaaS applications (Salesforce, SQL Server, PostgreSQL, Workday) | Use a Lakeflow Connect managed connector where one exists for your source. Managed connectors are configuration-driven and handle authentication and incremental or CDC extraction for you. See [Lakeflow Connect connector concepts](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/). If no managed connector exists for your source, ingest it directly or land its responses as files first. See [Ingest data from an API in pipelines](<../api_ingestion/_index.md>). |
| Message buses (Kafka, Kinesis, Azure Event Hubs, Pub/Sub) | Read directly as a Structured Streaming source because these are native streaming sources. See [Load data from a message bus](#load-from-message-bus). |
| Other Delta tables or Unity Catalog assets, including tables produced by other pipelines or jobs | Reference them directly and let Unity Catalog governance and lineage handle discovery and access. See [Load from an existing table](#load-from-existing-table). |
| Small or static reference data (lookup files, rarely-changing CSVs) | Load as a batch source in a materialized view. There's no benefit to streaming something that barely changes. See [Load small or static datasets from cloud object storage](#load-small-or-static-datasets). |
| An arbitrary HTTP or REST API with no managed connector | Pull from the API in the pipeline or land its responses as files first. See [Ingest data from an API in pipelines](<../api_ingestion/_index.md>). |

For each source, confirm the following before you build:

- **Identity**: What the pipeline runs as. Pipelines can run as a service principal, so set this up first to avoid depending on a personal account.
- **Network path**: What connectivity the source needs, such as a storage credential, an external location, or Lakeflow Connect managed connectivity.
- **Change semantics**: How the source signals updates and deletes, if at all. This determines whether you need CDC or can treat the source as append-only.
