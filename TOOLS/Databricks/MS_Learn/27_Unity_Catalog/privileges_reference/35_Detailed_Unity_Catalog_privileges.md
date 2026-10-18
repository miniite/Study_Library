---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/35_Detailed_Unity_Catalog_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Detailed Unity Catalog privileges reference - EXTERNAL USE SCHEMA

[← Detailed Unity Catalog privileges reference - EXTERNAL USE LOCATION](<34_Detailed_Unity_Catalog_privileges.md>) · [Detailed Unity Catalog privileges reference - INSERT →](<36_Detailed_Unity_Catalog_privileges.md>) · section 35/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 35/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

- **Applicable container objects: `SCHEMA`**

Allows a user to be granted a temporary credential to access Unity Catalog tables from an external processing engine using the Unity Catalog open APIs or Iceberg REST APIs.

To avoid accidental data exfiltration, `ALL PRIVILEGES` does not include the `EXTERNAL USE SCHEMA` privilege, and schema owners do not have this privilege by default. Only the [catalog](<../securable_objects/03_Catalog.md#catalog>) owner can grant this privilege.

See [Enable external data access to Unity Catalog](<../../06_Data_guides/admin.md>).
