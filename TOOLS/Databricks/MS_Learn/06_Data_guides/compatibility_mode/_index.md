---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/compatibility_mode"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/external-access/compatibility-mode"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compatibility Mode

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/external-access/compatibility-mode)

<!-- explainer:start -->
> **From Microsoft Learn** - Use Compatibility Mode to read Unity Catalog managed tables, streaming tables, and materialized views from external Delta and Iceberg clients while maintaining optimal performance on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/external-access/compatibility-mode](https://learn.microsoft.com/en-us/azure/databricks/external-access/compatibility-mode); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Using Compatibility Mode, you can read Unity Catalog managed tables, materialized views, and streaming tables from external systems while maintaining optimal performance on Azure Databricks. This feature automatically generates read-only versions of your tables that can be accessed by any Delta Lake or Iceberg client.

## Sections (read in order)

1. [Overview](<01_Overview.md>)
2. [Prerequisites](<02_Prerequisites.md>)
3. [Enable Compatibility Mode on tables](<03_Enable_Compatibility_Mode_on_table.md>)
4. [Monitor data and metadata generation status](<04_Monitor_data_and_metadata_generati.md>)
5. [Read compatibility versions from external clients](<05_Read_compatibility_versions_from_e.md>)
6. [Reading compatibility versions from Iceberg REST catalog](<06_Reading_compatibility_versions_fro.md>)
