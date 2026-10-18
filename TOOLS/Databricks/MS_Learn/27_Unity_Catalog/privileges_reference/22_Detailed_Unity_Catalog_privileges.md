---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/22_Detailed_Unity_Catalog_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Detailed Unity Catalog privileges reference - CREATE MODEL

[← Detailed Unity Catalog privileges reference - CREATE MATERIALIZED VIEW](<21_Detailed_Unity_Catalog_privileges.md>) · [Detailed Unity Catalog privileges reference - CREATE MODEL VERSION →](<23_Detailed_Unity_Catalog_privileges.md>) · section 22/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 22/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Applicable container objects: `SCHEMA`, `CATALOG`**

Allows a user to create an MLflow registered [model](<../securable_objects/08_Function.md#model>) (which is a type of [function](<../securable_objects/08_Function.md#function>)) in a [schema](<../securable_objects/04_Schema.md#schema>) on which `CREATE MODEL` is granted. Following the principle of least privilege, Databricks recommends granting `CREATE MODEL` at the schema level. You can also grant `CREATE MODEL` on a [catalog](<../securable_objects/03_Catalog.md#catalog>) to allow a user to create registered models in any existing or future schema in the catalog.

The user must also have the `USE CATALOG` privilege on the catalog and `USE SCHEMA` on the schema where the model is created.
