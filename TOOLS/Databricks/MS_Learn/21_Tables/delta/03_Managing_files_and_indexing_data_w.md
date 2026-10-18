---
id: "TOOLS/Databricks/MS_Learn/21_Tables/delta/03_Managing_files_and_indexing_data_w"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/delta/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Delta Lake in Azure Databricks? - Managing files and indexing data with Delta Lake

[← Updating and modifying Delta Lake tables](<02_Updating_and_modifying_Delta_Lake.md>) · [Delta Lake API documentation →](<04_Delta_Lake_API_documentation.md>) · section 3/4 of [What is Delta Lake in Azure Databricks?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Delta Lake is the default open-source storage format for all Azure Databricks tables, providing ACID transactions, scalable metadata handling, and unified support for batch and streaming workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/delta/](https://learn.microsoft.com/en-us/azure/databricks/delta/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks sets many default parameters for Delta Lake that impact the size of data files and number of table versions that are retained in history. Delta Lake uses a combination of metadata parsing and physical data layout to reduce the number of files scanned to fulfill any query.

| Feature | Description |
| --- | --- |
| [Use liquid clustering for tables](<../clustering/_index.md>) | Simplify data layout and optimize query performance without partitioning using liquid clustering. |
| [Data skipping](<../data_skipping.md>) | Skip irrelevant files at query time using column statistics, Z-order, and optimized data layout. |
| [Optimize data file layout](<../optimize.md>) | Compact small data files to improve query performance. |
| [Remove unused data files with vacuum](<../vacuum/_index.md>) | Remove stale data files to reduce storage costs. |
| [Automatic row deletion with auto time-to-live](<../auto_ttl/_index.md>) | Automatically delete rows from managed tables after a configurable time period. |
| [Control data file size](<../tune_file_size/_index.md>) | Control target file size manually or enable automatic file size tuning. |

## Configuring and reviewing Delta Lake settings

Azure Databricks stores all data and metadata for Delta Lake tables in cloud object storage. Many configurations can be set at either the table level or within the Spark session. You can review the details of the Delta Lake table to discover what options are configured.

| Feature | Description |
| --- | --- |
| [Review table details with describe detail](<../table_details.md>) | View table configurations and metadata using the `DESCRIBE DETAIL` command. |
| [Table properties reference](<../table_properties/_index.md>) | Reference list of table properties available for Delta Lake tables. |

## Data pipelines using Delta Lake and Lakeflow pipelines

Azure Databricks encourages users to leverage a [medallion architecture](<../../17_Architecture/medallion/_index.md>) to process data through a series of tables as data is cleaned and enriched. [Lakeflow pipelines](<../../07_Data_Engineering/ldp.md>) simplify ETL workloads through optimized execution and automated infrastructure deployment and scaling.

## Delta Lake feature compatibility

Not all Delta Lake features are in all versions of Databricks Runtime. For information about Delta Lake versioning, see [Delta Lake feature compatibility and protocols](<../feature_compatibility/_index.md>).
