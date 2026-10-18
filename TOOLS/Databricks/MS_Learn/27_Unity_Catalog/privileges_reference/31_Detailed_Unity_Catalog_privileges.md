---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/31_Detailed_Unity_Catalog_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Detailed Unity Catalog privileges reference - DELETE

[← Detailed Unity Catalog privileges reference - CREATE VOLUME](<30_Detailed_Unity_Catalog_privileges.md>) · [Detailed Unity Catalog privileges reference - EXECUTE →](<32_Detailed_Unity_Catalog_privileges.md>) · section 31/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 31/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

- **Applicable object types: `TABLE`**
- **Applicable container objects: `SCHEMA`, `CATALOG`**

Allows a user to delete existing data from a [table](<../securable_objects/05_Table.md#table>). `DELETE` is one of the fine-grained DML privileges, a least-privilege alternative to `MODIFY`. See [Fine-grained DML privileges](<../fine_grained_dml_privileges.md>).
