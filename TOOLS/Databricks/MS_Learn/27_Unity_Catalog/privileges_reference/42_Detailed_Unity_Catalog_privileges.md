---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/42_Detailed_Unity_Catalog_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Detailed Unity Catalog privileges reference - READ FEATURE

[← Detailed Unity Catalog privileges reference - MODIFY CLEAN ROOM](<41_Detailed_Unity_Catalog_privileges.md>) · [Detailed Unity Catalog privileges reference - READ FILES →](<43_Detailed_Unity_Catalog_privileges.md>) · section 42/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 42/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Applicable object types: `FEATURE`**
- **Applicable container objects: `SCHEMA`, `CATALOG`**

Allows a user to read a [feature](<../securable_objects/11_Feature.md#feature>)'s metadata. This privilege does not grant access to feature data in source or materialized output tables. To read that data for model inference or training, the user must also have [`SELECT`](#select) on the applicable tables. The user must also have `USE CATALOG` on the parent catalog and `USE SCHEMA` on the parent schema.

Due to [privilege inheritance](<../permissions_concepts/_index.md>), you can grant `READ FEATURE` on a [schema](<../securable_objects/04_Schema.md#schema>) to automatically grant `READ FEATURE` on all current and future features in the schema. Similarly, you can grant `READ FEATURE` on a [catalog](<../securable_objects/03_Catalog.md#catalog>) to automatically grant `READ FEATURE` on all current and future features in the catalog.
