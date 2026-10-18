---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/cloud_storage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/ingestion-methods/cloud-storage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Cloud storage

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/ingestion-methods/cloud-storage)

<!-- explainer:start -->
> **From Microsoft Learn** - Ingest files from Amazon S3, Azure Data Lake Storage, or Google Cloud Storage into a Lakewatch datasource using Auto Loader.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/ingestion-methods/cloud-storage](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/ingestion-methods/cloud-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Lakewatch is in [Private Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To request access, reach out to your Azure Databricks account team.

Use the **Cloud storage** ingestion method to ingest files from a supported cloud object store. Lakewatch reads the source with [Auto Loader](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/).

This page teaches you how to create a cloud storage datasource. For managing a datasource after it exists, see [Create and manage datasources](<../datasources/_index.md>).

Lakewatch ingests from Azure Data Lake Storage through a Unity Catalog volume or external location.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Prepare your data for ingestion](<02_Prepare_your_data_for_ingestion.md>)
3. [Create the datasource](<03_Create_the_datasource.md>)
4. [Attach parsers and create the datasource](<04_Attach_parsers_and_create_the_data.md>)
