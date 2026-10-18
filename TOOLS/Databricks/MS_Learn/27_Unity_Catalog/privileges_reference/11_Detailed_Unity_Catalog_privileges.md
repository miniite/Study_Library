---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/11_Detailed_Unity_Catalog_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Detailed Unity Catalog privileges reference - CREATE CONNECTION

[← Detailed Unity Catalog privileges reference - CREATE CLEAN ROOM](<10_Detailed_Unity_Catalog_privileges.md>) · [Detailed Unity Catalog privileges reference - CREATE EXTERNAL LOCATION →](<12_Detailed_Unity_Catalog_privileges.md>) · section 11/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Applicable object types: `SERVICE CREDENTIAL`**
- **Applicable container objects: Unity Catalog metastore**

Allows a user to create a [connection](<../securable_objects/15_Connection.md#connection>) to an external database in a Lakehouse Federation scenario. To use a service credential to create a connection, the user must have this privilege on both the [metastore](<../securable_objects/02_Metastore.md#metastore>) and the [service credential](<../securable_objects/14_Service_credential.md#service-credential>).
