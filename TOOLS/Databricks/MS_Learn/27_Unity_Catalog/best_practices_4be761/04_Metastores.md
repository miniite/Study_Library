---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/best_practices_4be761/04_Metastores"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog best practices - Metastores

[← Privilege assignment](<03_Privilege_assignment.md>) · [Catalogs and schemas →](<05_Catalogs_and_schemas.md>) · section 4/11 of [Unity Catalog best practices](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/11)** - Learn best practices for setting up data governance and data isolation in Azure Databricks using Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following are rules and best practices for creating and managing metastores:

- You can have only one metastore per region. All workspaces in that region share that metastore. To share data between regions, see [Cross-region and cross-platform sharing](#x-region).
- Metastores provide regional isolation but are not intended as default units of data isolation. Data isolation typically begins at the catalog level. However, if you prefer a more centralized governance model, you can create metastore-level managed storage. For recommendations, see [Managed storage](#storage).
- The metastore admin role is optional. For recommendations about whether to assign an optional metastore admin, see [Admin roles and powerful privileges](#admin).

Important

Do not register frequently accessed tables as external tables in more than one metastore. If you do, changes to the schema, table properties, comments, and other metadata that occur as a result of writes to metastore A will not register at all with metastore B. You can also cause consistency issues with the Azure Databricks commit service.
