---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/20_Detailed_Unity_Catalog_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Detailed Unity Catalog privileges reference - CREATE MANAGED STORAGE

[← Detailed Unity Catalog privileges reference - CREATE FUNCTION](<19_Detailed_Unity_Catalog_privileges.md>) · [Detailed Unity Catalog privileges reference - CREATE MATERIALIZED VIEW →](<21_Detailed_Unity_Catalog_privileges.md>) · section 20/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 20/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Applicable object types: `EXTERNAL LOCATION`**

Allows a user to configure a custom managed storage location within an [external location](<../securable_objects/13_External_location.md#external-location>) when creating a [catalog](<../securable_objects/03_Catalog.md#catalog>) or [schema](<../securable_objects/04_Schema.md#schema>). When used during catalog creation, the specified location becomes the default managed storage for all schemas in that catalog (overriding the [metastore](<../securable_objects/02_Metastore.md#metastore>) default). When used during schema creation, the specified location applies to that schema only (overriding any catalog-level default).
