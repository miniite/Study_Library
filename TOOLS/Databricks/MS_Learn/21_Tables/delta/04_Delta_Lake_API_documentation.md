---
id: "TOOLS/Databricks/MS_Learn/21_Tables/delta/04_Delta_Lake_API_documentation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/delta/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Delta Lake in Azure Databricks? - Delta Lake API documentation

[← Managing files and indexing data with Delta Lake](<03_Managing_files_and_indexing_data_w.md>) · [overview ↑](<_index.md>) · section 4/4 of [What is Delta Lake in Azure Databricks?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Delta Lake is the default open-source storage format for all Azure Databricks tables, providing ACID transactions, scalable metadata handling, and unified support for batch and streaming workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/delta/](https://learn.microsoft.com/en-us/azure/databricks/delta/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For most read and write operations on Delta Lake tables, you can use [Spark SQL](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/) or Apache Spark [DataFrame](<../../22_Apache_Spark/dataframes/_index.md>) APIs.

For Delta Lake-specific SQL statements, see [Delta Lake statements](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/#delta-lake-statements).

Azure Databricks ensures binary compatibility with Delta Lake APIs in Databricks Runtime. To view the Delta Lake API version packaged in each Databricks Runtime version, see the **System environment** section on the relevant article in the [Databricks Runtime release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/). For documentation on Delta Lake APIs for Python, Scala, and Java, see the [OSS Delta Lake documentation](https://docs.delta.io/latest/delta-apidoc.html#delta-spark).
