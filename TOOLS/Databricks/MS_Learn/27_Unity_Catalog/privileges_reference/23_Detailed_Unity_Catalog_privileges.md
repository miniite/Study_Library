---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/23_Detailed_Unity_Catalog_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Detailed Unity Catalog privileges reference - CREATE MODEL VERSION

[← Detailed Unity Catalog privileges reference - CREATE MODEL](<22_Detailed_Unity_Catalog_privileges.md>) · [Detailed Unity Catalog privileges reference - CREATE SCHEMA →](<24_Detailed_Unity_Catalog_privileges.md>) · section 23/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 23/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Applicable object types: `MODEL`**

Allows a user to register a new version of an MLflow registered [model](<../securable_objects/08_Function.md#model>) (which is a type of [function](<../securable_objects/08_Function.md#function>)). Does not grant permission to execute, modify, or add tags to a model version.

The user must also have the `USE CATALOG` privilege on the parent catalog and `USE SCHEMA` on the parent schema.
