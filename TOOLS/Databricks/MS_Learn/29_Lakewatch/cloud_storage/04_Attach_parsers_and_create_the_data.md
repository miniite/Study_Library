---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/cloud_storage/04_Attach_parsers_and_create_the_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/ingestion-methods/cloud-storage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Cloud storage - Attach parsers and create the datasource

[← Create the datasource](<03_Create_the_datasource.md>) · [overview ↑](<_index.md>) · section 4/4 of [Cloud storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Ingest files from Amazon S3, Azure Data Lake Storage, or Google Cloud Storage into a Lakewatch datasource using Auto Loader.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/ingestion-methods/cloud-storage](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/ingestion-methods/cloud-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

On the same creation form, scroll to the **Parsers** section:

1. **Attach parsers.** Attach one or more parsers to schematize the data: a built-in parser that matches your source or one you authored. If your source delivers enveloped records, also set the **Unwrapping** option, described in [Unwrap enveloped records](#unwrap-enveloped-records). For how parser matching works and the columns parsers produce, see [Attach parsers](<../datasources/02_Parsers.md#parsers>).
2. **Create the datasource.** Click **Create datasource**. The datasource starts running immediately on its processing schedule; to stop it, [delete the datasource](<../datasources/03_Manage_existing_datasources.md#manage-existing-datasources>).

You can edit the datasource's other settings (processing schedule, compute, and annotations) any time on its **Overview** tab after creation. See [Configure datasource settings](<../datasources/04_Edit_datasource_settings.md#edit-datasource-settings>).

### Unwrap enveloped records

Some sources deliver several events inside a container rather than one record per line. When the sampled data is a JSON array of events, or events wrapped in an AWS CloudWatch Logs delivery envelope, Lakewatch can unwrap the container so that each event becomes its own row. In the parser step, use the **Unwrapping** option (the default is **No unwrapping**) to match how your records are wrapped. Only the record shapes surfaced during setup are supported. Unwrapping is available for cloud storage datasources but not for the [Existing table](<../existing_table.md>) method, which ingests a Unity Catalog table as it is.

- **JSON array:** Enter the **JSON array key**: the root-level key containing the array of events (for example, `Records`). Nested paths aren't supported.
- **AWS CloudWatch Logs:** Turn on **Retain CloudWatch Logs headers** to keep the original CloudWatch Logs envelope metadata on each unwrapped event. It's off by default.
