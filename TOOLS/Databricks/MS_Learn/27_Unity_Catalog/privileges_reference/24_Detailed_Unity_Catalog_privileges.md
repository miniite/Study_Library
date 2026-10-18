---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/24_Detailed_Unity_Catalog_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Detailed Unity Catalog privileges reference - CREATE SCHEMA

[← Detailed Unity Catalog privileges reference - CREATE MODEL VERSION](<23_Detailed_Unity_Catalog_privileges.md>) · [Detailed Unity Catalog privileges reference - CREATE SECRET →](<25_Detailed_Unity_Catalog_privileges.md>) · section 24/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 24/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Applicable container objects: `CATALOG`**

Allows a user to create a [schema](<../securable_objects/04_Schema.md#schema>) in a [catalog](<../securable_objects/03_Catalog.md#catalog>) on which `CREATE SCHEMA` is granted. The user must also have the `USE CATALOG` privilege on the catalog.
