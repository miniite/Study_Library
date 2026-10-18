---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/43_Detailed_Unity_Catalog_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Detailed Unity Catalog privileges reference - READ FILES

[← Detailed Unity Catalog privileges reference - READ FEATURE](<42_Detailed_Unity_Catalog_privileges.md>) · [Detailed Unity Catalog privileges reference - READ METADATA →](<44_Detailed_Unity_Catalog_privileges.md>) · section 43/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 43/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Applicable object types: `EXTERNAL LOCATION`**

Allows a user to read files directly from cloud object storage configured as an [external location](<../securable_objects/13_External_location.md#external-location>). Databricks recommends against reading files directly from cloud object storage. Instead, manage read access to data in cloud object storage using [volumes](<../securable_objects/07_Volume.md#volume>) and the `READ VOLUME` privilege. See  [External locations](<../best_practices_4be761/_index.md>).

`READ FILES` is also required for write operations on external locations. Any principal that has the `WRITE FILES` privilege only on an external location receives a `PERMISSION_DENIED` error when attempting to write files. See [WRITE FILES](#write-files).
