---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/load/02_Choose_a_file_format_and_storage_l"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/load"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Load data in pipelines - Choose a file format and storage layer

[← Identify your data sources and connection path](<01_Identify_your_data_sources_and_con.md>) · [Load from an existing table →](<03_Load_from_an_existing_table.md>) · section 2/9 of [Load data in pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Load data into Lakeflow pipelines from cloud object storage, message buses, databases, and custom Python sources, using Auto Loader and streaming tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/load](https://learn.microsoft.com/en-us/azure/databricks/ldp/load); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Pipelines make most of this decision for you. Every streaming table and materialized view a pipeline creates is stored as a Delta table by default, which gives you ACID transactions, schema enforcement and evolution, time travel, and Unity Catalog governance and lineage on every dataset. You don't choose the format for pipeline outputs. Your real decisions are at the two edges of the pipeline:

- **Raw input format**: Whatever the source produces, such as CSV, JSON, or Parquet. Auto Loader and `read_files()` support these directly. Specify the format with `cloudFiles.format` in Python or the `format =>` argument in SQL. If you control the source, prefer Parquet or Avro, because they carry schema and compress better, which speeds up ingestion and schema inference. Pipelines handle any of these formats, so don't let format constrain your source choice.
- **Raw storage location**: For files, land data in a Unity Catalog volume rather than an ungoverned bucket path, so lineage and access control extend back to the landing zone. See [What are Unity Catalog volumes?](<../../06_Data_guides/volumes/_index.md>).

For the tables a pipeline produces, your remaining choices are the target catalog and schema, which set the governance boundary and discoverability, and the physical layout of large tables. Use `CLUSTER BY` (liquid clustering) to keep query performance good as tables grow without hand-tuning partitions. See [Use liquid clustering for tables](<../../21_Tables/clustering/_index.md>).
