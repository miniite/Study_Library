---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/55_Detailed_Unity_Catalog_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Detailed Unity Catalog privileges reference - WRITE SECRET

[← Detailed Unity Catalog privileges reference - WRITE FILES](<54_Detailed_Unity_Catalog_privileges.md>) · [Detailed Unity Catalog privileges reference - WRITE VOLUME →](<56_Detailed_Unity_Catalog_privileges.md>) · section 55/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 55/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Applicable object types: `SECRET`**
- **Applicable container objects: `SCHEMA`, `CATALOG`**

Allows a user to update a secret value. The user must also have `USE SCHEMA` on the parent schema and `USE CATALOG` on the parent catalog.

Due to [privilege inheritance](<../permissions_concepts/_index.md>), you can grant `WRITE SECRET` on a [schema](<../securable_objects/04_Schema.md#schema>) or [catalog](<../securable_objects/03_Catalog.md#catalog>) to automatically grant it on all current and future secrets in the schema or catalog. For more information about secrets, see [Secrets in Unity Catalog](<../../26_Security_compliance/unity_catalog_secrets/_index.md>).
