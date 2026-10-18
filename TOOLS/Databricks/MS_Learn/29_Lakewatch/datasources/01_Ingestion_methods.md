---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/datasources/01_Ingestion_methods"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/datasources/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage datasources - Ingestion methods

[← overview](<_index.md>) · [Parsers →](<02_Parsers.md>) · section 1/4 of [Create and manage datasources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - A datasource is a configured pipeline that ingests raw security data and applies parsers to write schematized, governed tables. Create, configure, and manage datasources in the Lakewatch UI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/datasources/](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/datasources/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An ingestion method defines how a Lakewatch datasource pulls raw security data in, based on where that data lives. Each method has its own creation flow, but they all land in a raw layer that parsers then normalize.

Lakewatch offers three ingestion methods:

- [Cloud storage](<../cloud_storage/_index.md>): Ingest files from a supported object store (Amazon S3, Azure Data Lake Storage, or Google Cloud Storage) through a Unity Catalog volume or external location. Lakewatch reads the source with [Auto Loader](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/), picking up new files as they arrive.
- [Existing table](<../existing_table.md>): Ingest a Unity Catalog Delta table or view that already exists in your workspace. Lakewatch reads the source directly and runs the attached parsers over it, rather than copying the data.
- [API connectors](<../api_connectors.md>): Ingest security data from SaaS applications through managed connectors governed by Unity Catalog connections. All API connectors are paired with pre-built parsers.

Note

An ingestion method is for parsing and normalizing a source into Lakewatch parsed tables. If a Unity Catalog table is already query-ready, you don't need to ingest it: you can run [queries](<../queries.md>) and write [detection rules](<../write_detection_rules.md>) against it directly.
