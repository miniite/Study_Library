---
id: "TOOLS/Databricks/MS_Learn/21_Tables/delta/02_Updating_and_modifying_Delta_Lake"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/delta/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Delta Lake in Azure Databricks? - Updating and modifying Delta Lake tables

[← Getting started with Delta Lake + Converting and ingesting data to Delta Lake](<01_Getting_started_with_Delta_Lake_Co.md>) · [Managing files and indexing data with Delta Lake →](<03_Managing_files_and_indexing_data_w.md>) · section 2/4 of [What is Delta Lake in Azure Databricks?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Delta Lake is the default open-source storage format for all Azure Databricks tables, providing ACID transactions, scalable metadata handling, and unified support for batch and streaming workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/delta/](https://learn.microsoft.com/en-us/azure/databricks/delta/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Atomic transactions with Delta Lake allow you to use many options for updating data and metadata. To avoid corrupting your tables, Databricks recommends that you avoid interacting directly with data and transaction log files in Delta Lake file directories.

| Operation | Description |
| --- | --- |
| [Upsert into a Delta Lake table using merge](<../../07_Data_Engineering/merge/_index.md>) | Upsert data into a Delta Lake table using the merge operation. |
| [Selectively overwrite data with Delta Lake](<../../07_Data_Engineering/selective_overwrite/_index.md>) | Overwrite subsets of data based on filters and partitions. |
| [Update table schemas with schema evolution](<../update_schema/_index.md>) | Manually or automatically update your table schema without rewriting data. |
| [Rename and drop columns with Delta Lake column mapping](<../column_mapping.md>) | Rename or delete columns without rewriting data. |

## Incremental and streaming workloads on Delta Lake

Delta Lake is optimized for Structured Streaming on Azure Databricks. [Lakeflow pipelines](<../../07_Data_Engineering/ldp.md>) extend built-in capabilities with simplified infrastructure deployment, enhanced scaling, and managed data dependencies.

| Feature | Description |
| --- | --- |
| [Delta Lake table streaming reads and writes](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/delta-lake) | Use Delta Lake tables as sources and sinks for Structured Streaming with `readStream` and `writeStream`. |
| [Use change data feed on Azure Databricks](<../change_data_feed/_index.md>) | Track row-level changes between versions of a Delta Lake or Apache Iceberg v3 table. |

## Querying previous versions of a table

Each write to a Delta Lake table creates a new table version. You can use the transaction log to review modifications to your table and query previous table versions. See [Work with table history](<../history/_index.md>).

## Delta Lake schema enhancements

Delta Lake validates schema on write, ensuring that all data written to a table matches the requirements you've set.

| Feature | Description |
| --- | --- |
| [Schema enforcement](<../schema_enforcement.md>) | Validate data quality by enforcing schema on write. |
| [Constraints on Azure Databricks](<../constraints.md>) | Apply enforced integrity constraints and informational primary key, foreign key, and unique constraints. |
| [Delta Lake generated columns](<../generated_columns/_index.md>) | Automatically generate column values using user-specified functions. |
| [Enrich tables with custom metadata](<../custom_metadata.md>) | Add comments and custom metadata to tables and columns to enrich data discovery. |
