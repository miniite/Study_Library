---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/54_Detailed_Unity_Catalog_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Detailed Unity Catalog privileges reference - WRITE FILES

[← Detailed Unity Catalog privileges reference - USE SCHEMA](<53_Detailed_Unity_Catalog_privileges.md>) · [Detailed Unity Catalog privileges reference - WRITE SECRET →](<55_Detailed_Unity_Catalog_privileges.md>) · section 54/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 54/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Applicable object types: `EXTERNAL LOCATION`**

Allows a user to write files directly to cloud object storage configured as an [external location](<../securable_objects/13_External_location.md#external-location>). Databricks recommends against writing files directly to cloud object storage. Instead, manage write access to data in cloud object storage using [volumes](<../securable_objects/07_Volume.md#volume>) and the `WRITE VOLUME` privilege. For more guidance, see  [Managed and external volumes](<../best_practices_4be761/_index.md>).

Note

`WRITE FILES` requires `READ FILES` to also be granted on the same external location. Write operations on cloud object storage involve metadata checks and path validation that require read access.
