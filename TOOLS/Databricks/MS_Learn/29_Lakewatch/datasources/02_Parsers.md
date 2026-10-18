---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/datasources/02_Parsers"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/datasources/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage datasources - Parsers

[← Ingestion methods](<01_Ingestion_methods.md>) · [Manage existing datasources →](<03_Manage_existing_datasources.md>) · section 2/4 of [Create and manage datasources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - A datasource is a configured pipeline that ingests raw security data and applies parsers to write schematized, governed tables. Create, configure, and manage datasources in the Lakewatch UI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/datasources/](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/datasources/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Parsers schematize the ingested data into parsed tables. Each parser describes the output columns of a log source and writes a parsed table with the Lakewatch-managed `lw_id`, `lw_meta`, and [`lw_observables`](<../parser_reference/04_Observables.md#observables>) columns.

Select one or more parsers during the datasource creation flow. You can select a [built-in parser](<../supported_logs.md>) that matches your source, [customize a built-in parser](<../create_a_custom_parser.md>), or [create a new parser from scratch](<../create_a_custom_parser.md>).

When the datasource runs, each incoming event is matched against the attached parsers in the order they are declared and lands in the first parser it matches. An event matches when its required fields are present, its typed fields convert to the declared types, and all validators pass. For the matching rules and the full parser format, see [Parser reference](<../parser_reference/_index.md>).

Note

When you preview parsed output while creating a datasource, `lw_meta.datasource_name` appears as null. A datasource isn't named until you create it, so Lakewatch populates `datasource_name` only after the datasource is created and runs.

## Create a new datasource

Go to **Datasources** and click **Add datasource**. You'll see a picker that asks "What data do you want to onboard?". Select a built-in connector card for a SaaS source, or select **Custom datasource** and choose a **Source type**. The ingestion methods are:

- [Cloud storage](<../cloud_storage/_index.md>): files in Amazon S3, Azure Data Lake Storage, or Google Cloud Storage.
- [Existing table](<../existing_table.md>): a Unity Catalog Delta table or view already in your workspace.
- [API connectors](<../api_connectors.md>): SaaS applications, via managed connectors.
