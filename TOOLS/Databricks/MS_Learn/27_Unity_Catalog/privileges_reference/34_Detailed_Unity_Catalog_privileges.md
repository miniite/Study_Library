---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/34_Detailed_Unity_Catalog_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Detailed Unity Catalog privileges reference - EXTERNAL USE LOCATION

[← Detailed Unity Catalog privileges reference - EXECUTE CLEAN ROOM TASK](<33_Detailed_Unity_Catalog_privileges.md>) · [Detailed Unity Catalog privileges reference - EXTERNAL USE SCHEMA →](<35_Detailed_Unity_Catalog_privileges.md>) · section 34/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 34/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Applicable object types: `EXTERNAL LOCATION`**

Allows a user to obtain a temporary credential to access an [external location](<../securable_objects/13_External_location.md#external-location>) from an external processing engine using the Unity Catalog open APIs or Apache Spark.

To avoid accidental data exfiltration, `ALL PRIVILEGES` does not include the `EXTERNAL USE LOCATION` privilege, and external location owners do not have this privilege by default. This means that only users with the `MANAGE` privilege on the external location can grant this privilege.

See [Enable external data access to Unity Catalog](<../../06_Data_guides/admin.md>).
