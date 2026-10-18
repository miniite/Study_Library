---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/palantir_foundry"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/palantir-foundry"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Palantir Foundry catalog federation

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query-federation/palantir-foundry)

<!-- explainer:start -->
> **From Microsoft Learn** - Palantir Foundry catalog federation lets Unity Catalog govern Palantir Foundry Iceberg tables and query them directly from cloud storage on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/palantir-foundry](https://learn.microsoft.com/en-us/azure/databricks/query-federation/palantir-foundry); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Palantir Foundry catalog federation lets Unity Catalog read Palantir Foundry Iceberg tables directly from cloud storage.

With catalog federation, Unity Catalog accesses the Palantir Foundry Iceberg tables in cloud storage and the query runs entirely on Azure Databricks compute. Data teams can discover, govern, and query Palantir Foundry data from Azure Databricks without building ETL pipelines. Data access is read-only.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Step 1: Create a connection](<02_Step_1_Create_a_connection.md>)
3. [Step 2: Create a foreign catalog](<03_Step_2_Create_a_foreign_catalog.md>)
4. [Root folder and namespace mapping](<04_Root_folder_and_namespace_mapping.md>)
5. [Limitations](<05_Limitations.md>)
