---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/01_Securable_objects_in_Unity_Catalog"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Securable objects in Unity Catalog

[← overview](<_index.md>) · [What privileges apply to each securable object? →](<02_What_privileges_apply_to_each_secu.md>) · section 1/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A securable object is an object defined in the Unity Catalog [metastore](<../securable_objects/02_Metastore.md#metastore>) on which privileges can be granted to a principal (user, service principal, or group). Securable objects in Unity Catalog are hierarchical, from the [metastore](<../securable_objects/02_Metastore.md#metastore>) at the top, through [catalogs](<../securable_objects/03_Catalog.md#catalog>) and [schemas](<../securable_objects/04_Schema.md#schema>), down to the data objects they contain ([tables](<../securable_objects/05_Table.md#table>), [views](<../securable_objects/06_View.md#view>), [volumes](<../securable_objects/07_Volume.md#volume>), [functions](<../securable_objects/08_Function.md#function>), and [models](<../securable_objects/08_Function.md#model>)). Additional securable objects govern access to external storage, external services, and OpenSharing.

![Unity Catalog object hierarchy](<../../_media/object_hierarchy_446fae_e5164d.png>)

For detailed descriptions of each securable object type, see [Unity Catalog securable objects reference](<../securable_objects/_index.md>).
