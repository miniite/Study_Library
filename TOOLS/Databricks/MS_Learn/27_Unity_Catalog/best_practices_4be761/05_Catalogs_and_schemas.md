---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/best_practices_4be761/05_Catalogs_and_schemas"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog best practices - Catalogs and schemas

[← Metastores](<04_Metastores.md>) · [Managed storage →](<06_Managed_storage.md>) · section 5/11 of [Unity Catalog best practices](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/11)** - Learn best practices for setting up data governance and data isolation in Azure Databricks using Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Catalogs are the primary unit of data isolation in the typical Unity Catalog data governance model. Schemas add an additional layer of organization.

Best practices for catalog and schema usage:

- Organize data and AI objects into catalogs and schemas that reflect organizational divisions and projects. Often, this means that catalogs correspond to an environment scope, team, business unit, or some combination of these. This makes it easier to use the privilege hierarchy to manage access effectively.
- When work environments and data both have the same isolation requirements, you can bind a catalog to a specific workspace. When that is required, create catalogs that can be scoped to a limited set of workspaces.
- Always assign ownership of production catalogs and schemas to groups, not individual users.
- Grant `USE CATALOG` and `USE SCHEMA` only to users who should be able to see or query the data contained in them.

For more advice about granting privileges on catalogs and schemas, see [Privilege assignment](#privileges).
