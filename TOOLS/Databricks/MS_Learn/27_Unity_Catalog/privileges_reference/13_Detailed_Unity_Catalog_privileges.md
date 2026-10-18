---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/13_Detailed_Unity_Catalog_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Detailed Unity Catalog privileges reference - CREATE EXTERNAL METADATA

[← Detailed Unity Catalog privileges reference - CREATE EXTERNAL LOCATION](<12_Detailed_Unity_Catalog_privileges.md>) · [Detailed Unity Catalog privileges reference - CREATE EXTERNAL TABLE →](<14_Detailed_Unity_Catalog_privileges.md>) · section 13/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Applicable container objects: Unity Catalog metastore**

Allows a user to create an [external metadata](<../securable_objects/13_External_location.md#external-metadata>) object for use in custom lineage. To add lineage relationships to the external metadata object, the user must have the `MODIFY` privilege on the external metadata object, along with privileges on the Unity Catalog object that they are specifying the relationship with.
