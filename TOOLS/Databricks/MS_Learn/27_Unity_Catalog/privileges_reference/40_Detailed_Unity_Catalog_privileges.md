---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/40_Detailed_Unity_Catalog_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Detailed Unity Catalog privileges reference - MODIFY

[← Detailed Unity Catalog privileges reference - MANAGE ALLOWLIST](<39_Detailed_Unity_Catalog_privileges.md>) · [Detailed Unity Catalog privileges reference - MODIFY CLEAN ROOM →](<41_Detailed_Unity_Catalog_privileges.md>) · section 40/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 40/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Applicable object types: `EXTERNAL METADATA`, `TABLE`**
- **Applicable container objects: `SCHEMA`, `CATALOG`**

When applied to a [table](<../securable_objects/05_Table.md#table>), allows a user to insert, update, and delete data in the table. The user must also have `SELECT` on the table, `USE SCHEMA` on the parent schema, and `USE CATALOG` on the parent catalog.

Due to [privilege inheritance](<../permissions_concepts/_index.md>), you can grant `MODIFY` on a [schema](<../securable_objects/04_Schema.md#schema>) to automatically grant `MODIFY` on all current and future tables in the schema. Similarly, you can grant `MODIFY` on a [catalog](<../securable_objects/03_Catalog.md#catalog>) to automatically grant `MODIFY` on all current and future tables in the catalog.

When applied to an [external metadata](<../securable_objects/13_External_location.md#external-metadata>) object, allows a user to add lineage relationships to that object.

Note

`MODIFY` cannot be granted on a [foreign table](<../../21_Tables/foreign.md>) because foreign tables are read-only.
