---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/14_Detailed_Unity_Catalog_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Detailed Unity Catalog privileges reference - CREATE EXTERNAL TABLE

[← Detailed Unity Catalog privileges reference - CREATE EXTERNAL METADATA](<13_Detailed_Unity_Catalog_privileges.md>) · [Detailed Unity Catalog privileges reference - CREATE EXTERNAL VOLUME →](<15_Detailed_Unity_Catalog_privileges.md>) · section 14/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Applicable object types: `EXTERNAL LOCATION`, `STORAGE CREDENTIAL`**

Allows a user to create external tables directly in your cloud tenant using an [external location](<../securable_objects/13_External_location.md#external-location>) or [storage credential](<../securable_objects/12_Storage_credential.md#storage-credential>). Databricks recommends granting this privilege on an external location rather than storage credential because it's scoped to a path, which allows more control over where users can create external tables in your cloud tenant.
