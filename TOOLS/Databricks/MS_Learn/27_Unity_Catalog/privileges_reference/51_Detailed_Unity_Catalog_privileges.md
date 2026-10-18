---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/51_Detailed_Unity_Catalog_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Detailed Unity Catalog privileges reference - USE CATALOG

[← Detailed Unity Catalog privileges reference - UPDATE](<50_Detailed_Unity_Catalog_privileges.md>) · [Detailed Unity Catalog privileges reference - USE CONNECTION →](<52_Detailed_Unity_Catalog_privileges.md>) · section 51/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 51/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Applicable container objects: `CATALOG`**

`USE CATALOG` is a [usage privilege](<../permissions_concepts/02_Privileges.md#usage-privileges>). Generally, users need this privilege to interact with any object within the [catalog](<../securable_objects/03_Catalog.md#catalog>). `USE CATALOG` does not grant access to the catalog itself or to any specific objects within it.

For example, to read from a table, a user needs `SELECT` on the table, `USE CATALOG` on the parent catalog, and `USE SCHEMA` on the parent schema.

`USE CATALOG` also provides an important access control boundary for catalog owners. Even if a table owner grants `SELECT` on a table to another user, that user cannot access the table unless they also have `USE CATALOG` on the parent catalog. Because only catalog owners or users with `MANAGE` on the catalog can grant `USE CATALOG`, catalog owners retain control over which users can access their objects, regardless of what individual table or schema owners grant.

`USE CATALOG` is not required to discover or read object metadata if the user has the [`BROWSE`](#browse) privilege on that catalog.
