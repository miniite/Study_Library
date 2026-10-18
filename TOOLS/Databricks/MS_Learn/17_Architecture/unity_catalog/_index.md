---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/unity_catalog"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 3: Design Unity Catalog architecture

**Learn page, split into 9 sections** · `best-practice` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/unity-catalog)

<!-- explainer:start -->
> **From Microsoft Learn** - Design Unity Catalog architecture to support data governance, access control, and data organization for your Azure Databricks deployment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this phase, you design Unity Catalog infrastructure to support data governance, access control, and data organization.

Unity Catalog is enabled automatically on workspaces in Azure Databricks accounts created after November 9, 2023. For these accounts, a metastore is automatically created and assigned to workspaces.

For comprehensive Unity Catalog guidance including implementation steps and advanced features, see [What is Unity Catalog?](<../../27_Unity_Catalog/unity_catalog.md>).

## Sections (read in order)

1. [Choose a governance operational model](<01_Choose_a_governance_operational_mo.md>)
2. [Design metastore architecture](<02_Design_metastore_architecture.md>)
3. [Design catalog structure](<03_Design_catalog_structure.md>)
4. [Design storage credential strategy](<04_Design_storage_credential_strategy.md>)
5. [Design external location strategy](<05_Design_external_location_strategy.md>)
6. [Design permission model](<06_Design_permission_model.md>)
7. [Hub-and-spoke design pattern](<07_Hub_and_spoke_design_pattern.md>)
8. [Unity Catalog architecture recommendations](<08_Unity_Catalog_architecture_recomme.md>)
9. [Phase 3 outcomes](<09_Phase_3_outcomes.md>)
