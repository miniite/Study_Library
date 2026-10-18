---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/storage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/storage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 5: Design storage architecture

**Learn page, split into 7 sections** · `best-practice` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/storage)

<!-- explainer:start -->
> **From Microsoft Learn** - Design storage architecture for Azure Databricks workspaces and Unity Catalog, including workspace storage, Unity Catalog storage, and encryption strategies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/storage](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this phase, you design storage infrastructure for Azure Databricks workspaces and Unity Catalog.

To process data on Azure Databricks, cloud storage must be configured. There are two kinds of storage within Azure Databricks:

- **Azure Databricks-managed storage** (default storage): Storage in the Azure Databricks-owned cloud account. Used by serverless workspaces for workspace root storage and optionally for Unity Catalog catalogs.
- **Customer-managed storage**: Storage in the customer's cloud account. Used by classic workspaces for workspace storage and Unity Catalog storage.

Both storage types use the same underlying cloud services.

## Sections (read in order)

1. [Design workspace storage architecture](<01_Design_workspace_storage_architect.md>)
2. [Design Unity Catalog storage architecture](<02_Design_Unity_Catalog_storage_archi.md>)
3. [Design access and authentication strategy](<03_Design_access_and_authentication_s.md>)
4. [Design encryption strategy](<04_Design_encryption_strategy.md>)
5. [Hub-and-spoke storage design](<05_Hub_and_spoke_storage_design.md>)
6. [Storage architecture recommendations](<06_Storage_architecture_recommendatio.md>)
7. [Phase 5 outcomes](<07_Phase_5_outcomes.md>)
