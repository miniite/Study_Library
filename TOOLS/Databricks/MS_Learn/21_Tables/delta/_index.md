---
id: "TOOLS/Databricks/MS_Learn/21_Tables/delta"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/delta/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Delta Lake in Azure Databricks?

**Learn page, split into 4 sections** · `overview` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/delta/)

<!-- explainer:start -->
> **From Microsoft Learn** - Delta Lake is the default open-source storage format for all Azure Databricks tables, providing ACID transactions, scalable metadata handling, and unified support for batch and streaming workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/delta/](https://learn.microsoft.com/en-us/azure/databricks/delta/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Delta Lake is the optimized storage layer that provides the foundation for tables in a lakehouse on Databricks. Delta Lake is [open source software](https://delta.io) that extends Parquet data files with a file-based transaction log for [ACID transactions](<../../17_Architecture/acid.md>) and scalable metadata handling. Delta Lake is fully compatible with Apache Spark APIs, and was developed for tight integration with Structured Streaming, allowing you to easily use a single copy of data for both batch and streaming operations and providing incremental processing at scale.

Delta Lake is the default format for all operations on Azure Databricks. Unless otherwise specified, all tables on Azure Databricks are Delta Lake tables. Databricks originally developed the Delta Lake protocol and continues to actively contribute to the open source project. Many of the optimizations and products in the Databricks platform build upon the guarantees provided by Apache Spark and Delta Lake. For information on optimizations on Azure Databricks, see [Optimization recommendations on Azure Databricks](<../optimizations.md>).

For reference information on Delta Lake SQL commands, see [Delta Lake statements](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/#delta-lake-statements).

The Delta Lake transaction log has a well-defined open protocol that can be used by any system to read the log. See [Delta Transaction Log Protocol](https://github.com/delta-io/delta/blob/master/PROTOCOL.md).

## Sections (read in order)

1. [Getting started with Delta Lake + Converting and ingesting data to Delta Lake](<01_Getting_started_with_Delta_Lake_Co.md>)
2. [Updating and modifying Delta Lake tables](<02_Updating_and_modifying_Delta_Lake.md>)
3. [Managing files and indexing data with Delta Lake](<03_Managing_files_and_indexing_data_w.md>)
4. [Delta Lake API documentation](<04_Delta_Lake_API_documentation.md>)
