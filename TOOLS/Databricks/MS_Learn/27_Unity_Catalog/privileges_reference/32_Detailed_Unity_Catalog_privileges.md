---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/32_Detailed_Unity_Catalog_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Detailed Unity Catalog privileges reference - EXECUTE

[← Detailed Unity Catalog privileges reference - DELETE](<31_Detailed_Unity_Catalog_privileges.md>) · [Detailed Unity Catalog privileges reference - EXECUTE CLEAN ROOM TASK →](<33_Detailed_Unity_Catalog_privileges.md>) · section 32/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 32/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Applicable object types: `FUNCTION`**
- **Applicable container objects: `SCHEMA`, `CATALOG`**

Allows a user to invoke a [function](<../securable_objects/08_Function.md#function>) or load a registered [model](<../securable_objects/08_Function.md#model>) for inference. For functions, `EXECUTE` also grants the ability to view the function definition and metadata. For registered models, `EXECUTE` also grants the ability to view metadata for all model versions and download model files.

Following the principle of least privilege, Databricks recommends granting `EXECUTE` on individual functions. You can also grant `EXECUTE` on a [schema](<../securable_objects/04_Schema.md#schema>) or [catalog](<../securable_objects/03_Catalog.md#catalog>) to allow a user to execute all current and future functions within that schema or catalog.

The user must also have `USE CATALOG` on the parent catalog and `USE SCHEMA` on the parent schema.
