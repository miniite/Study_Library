---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/52_Detailed_Unity_Catalog_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Detailed Unity Catalog privileges reference - USE CONNECTION

[← Detailed Unity Catalog privileges reference - USE CATALOG](<51_Detailed_Unity_Catalog_privileges.md>) · [Detailed Unity Catalog privileges reference - USE SCHEMA →](<53_Detailed_Unity_Catalog_privileges.md>) · section 52/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 52/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Applicable object types: `CONNECTION`**

Allows a user to list and view details about [connections](<../securable_objects/15_Connection.md#connection>) to external databases in a [Lakehouse Federation](<../../06_Data_guides/query_federation.md>) scenario. `USE CONNECTION` is also required to use the [`remote_query` function](<../../06_Data_guides/remote_queries/_index.md>) to run SQL queries directly on external databases.
