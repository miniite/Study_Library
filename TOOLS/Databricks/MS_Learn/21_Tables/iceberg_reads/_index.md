---
id: "TOOLS/Databricks/MS_Learn/21_Tables/iceberg_reads"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/delta/iceberg-reads"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read Delta Lake tables with Iceberg clients

**Learn page, split into 9 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/delta/iceberg-reads)

<!-- explainer:start -->
> **From Microsoft Learn** - Delta Lake tables on Azure Databricks can generate Iceberg metadata automatically, allowing Iceberg clients to read Delta Lake data without rewriting files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/delta/iceberg-reads](https://learn.microsoft.com/en-us/azure/databricks/delta/iceberg-reads); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Available in Databricks Runtime 14.3 LTS and above, Iceberg reads configure Delta Lake tables to automatically generate Iceberg metadata, so Iceberg clients can read Delta Lake data without rewriting files.

You can configure an external connection to have Unity Catalog act as an Iceberg catalog. See [Access Azure Databricks tables from Apache Iceberg clients](<../../06_Data_guides/iceberg/_index.md>).

## Sections (read in order)

1. [How Iceberg reads work](<01_How_Iceberg_reads_work.md>)
2. [Requirements](<02_Requirements.md>)
3. [Enable Iceberg reads](<03_Enable_Iceberg_reads.md>)
4. [Iceberg metadata generation](<04_Iceberg_metadata_generation.md>)
5. [Check Iceberg metadata generation status](<05_Check_Iceberg_metadata_generation.md>)
6. [Manually trigger Iceberg metadata conversion](<06_Manually_trigger_Iceberg_metadata.md>)
7. [Read Iceberg using a metadata JSON path](<07_Read_Iceberg_using_a_metadata_JSON.md>)
8. [VACUUM and Iceberg metadata cleanup](<08_VACUUM_and_Iceberg_metadata_cleanu.md>)
9. [Limitations](<09_Limitations.md>)
