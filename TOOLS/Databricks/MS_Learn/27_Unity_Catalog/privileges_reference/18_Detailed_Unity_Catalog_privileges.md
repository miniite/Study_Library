---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/18_Detailed_Unity_Catalog_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Detailed Unity Catalog privileges reference - CREATE FOREIGN SECURABLE

[← Detailed Unity Catalog privileges reference - CREATE FOREIGN CATALOG](<17_Detailed_Unity_Catalog_privileges.md>) · [Detailed Unity Catalog privileges reference - CREATE FUNCTION →](<19_Detailed_Unity_Catalog_privileges.md>) · section 18/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 18/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Applicable object types: `EXTERNAL LOCATION`**

Allows a user who is creating a foreign catalog to specify [authorized paths](<../../06_Data_guides/hms_federation_concepts/_index.md>) that are covered by the [external location](<../securable_objects/13_External_location.md#external-location>).

The user must also have `CREATE CATALOG` on the [metastore](<../securable_objects/02_Metastore.md#metastore>) and `CREATE FOREIGN CATALOG` on the [connection](<../securable_objects/15_Connection.md#connection>).
