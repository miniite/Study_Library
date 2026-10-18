---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/09_Detailed_Unity_Catalog_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Detailed Unity Catalog privileges reference - CREATE CATALOG

[← Detailed Unity Catalog privileges reference - BROWSE](<08_Detailed_Unity_Catalog_privileges.md>) · [Detailed Unity Catalog privileges reference - CREATE CLEAN ROOM →](<10_Detailed_Unity_Catalog_privileges.md>) · section 9/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Applicable container objects: Unity Catalog metastore**

Allows a user to create a [catalog](<../securable_objects/03_Catalog.md#catalog>) in a Unity Catalog [metastore](<../securable_objects/02_Metastore.md#metastore>). To create a foreign catalog, you must also have the [CREATE FOREIGN CATALOG](#foreign-catalog) privilege on the [connection](<../securable_objects/15_Connection.md#connection>) that contains the foreign catalog or on the [metastore](<../securable_objects/02_Metastore.md#metastore>).
