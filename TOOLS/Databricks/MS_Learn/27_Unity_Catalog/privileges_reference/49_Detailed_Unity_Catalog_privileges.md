---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/49_Detailed_Unity_Catalog_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Detailed Unity Catalog privileges reference - SELECT

[← Detailed Unity Catalog privileges reference - REFRESH](<48_Detailed_Unity_Catalog_privileges.md>) · [Detailed Unity Catalog privileges reference - UPDATE →](<50_Detailed_Unity_Catalog_privileges.md>) · section 49/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 49/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Applicable object types: `MATERIALIZED VIEW`, `SHARE`, `TABLE`, `VIEW`**
- **Applicable container objects: `SCHEMA`, `CATALOG`**

When applied to a [table](<../securable_objects/05_Table.md#table>), [view](<../securable_objects/06_View.md#view>), or materialized view, allows a user to select from the object. The user must also have `USE CATALOG` on the parent catalog and `USE SCHEMA` on the parent schema. When applied to a [share](<../securable_objects/15_Connection.md#share>), allows a [recipient](<../securable_objects/15_Connection.md#recipient>) to select from the share.

Due to [privilege inheritance](<../permissions_concepts/_index.md>), you can grant `SELECT` on a [schema](<../securable_objects/04_Schema.md#schema>) to automatically grant `SELECT` on all current and future tables and views in the schema. Similarly, you can grant `SELECT` on a [catalog](<../securable_objects/03_Catalog.md#catalog>) to automatically grant `SELECT` on all current and future tables and views in the catalog.
