---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/56_Detailed_Unity_Catalog_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Detailed Unity Catalog privileges reference - WRITE VOLUME

[← Detailed Unity Catalog privileges reference - WRITE SECRET](<55_Detailed_Unity_Catalog_privileges.md>) · [Privileges that apply only to OpenSharing or Databricks Marketplace →](<57_Privileges_that_apply_only_to_Open.md>) · section 56/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 56/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Applicable object types: `VOLUME`**
- **Applicable container objects: `SCHEMA`, `CATALOG`**

Allows a user to add, remove, or modify files and directories stored inside a [volume](<../securable_objects/07_Volume.md#volume>). The user must also have `USE CATALOG` on the parent catalog and `USE SCHEMA` on the parent schema.

Due to [privilege inheritance](<../permissions_concepts/_index.md>), you can grant `WRITE VOLUME` on a [schema](<../securable_objects/04_Schema.md#schema>) to automatically grant `WRITE VOLUME` on all current and future volumes in the schema. Similarly, you can grant `WRITE VOLUME` on a [catalog](<../securable_objects/03_Catalog.md#catalog>) to automatically grant `WRITE VOLUME` on all current and future volumes in the catalog.
