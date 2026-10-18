---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/compatibility_mode/02_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/external-access/compatibility-mode"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compatibility Mode - Prerequisites

[← Overview](<01_Overview.md>) · [Enable Compatibility Mode on tables →](<03_Enable_Compatibility_Mode_on_table.md>) · section 2/6 of [Compatibility Mode](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Use Compatibility Mode to read Unity Catalog managed tables, streaming tables, and materialized views from external Delta and Iceberg clients while maintaining optimal performance on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/external-access/compatibility-mode](https://learn.microsoft.com/en-us/azure/databricks/external-access/compatibility-mode); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To enable Compatibility Mode on a table, you must be using Unity Catalog. Only Unity Catalog streaming tables, Unity Catalog materialized views, and Unity Catalog managed tables are supported. Unity Catalog external tables are not supported.

In addition, verify that you have an [external location](<../cloud_storage/_index.md>) registered in Unity Catalog with proper settings and permissions:

- The target location must exist in your storage account and be empty.
- The target location or any one of its parent folders must be registered as an external location in Unity Catalog.
- You must have `CREATE EXTERNAL TABLE` privilege for the external location.
- The target location and any parent or child folders must not have been used as a Compatibility Mode location for another table within the last 7 days.
