---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/securable_objects/07_Volume"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog securable objects reference - Volume

[← View](<06_View.md>) · [Function →](<08_Function.md>) · section 7/15 of [Unity Catalog securable objects reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/15)** - Learn about securable objects in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Within a [schema](#schema), a **volume** is a securable object for unstructured data in cloud storage. Volumes can be managed (storage location determined by Unity Catalog) or external (you specify the storage path). Unlike tables and views, volumes do not support SQL query operations — they provide file-level read and write access to data in cloud storage. Following are the types of volumes in Azure Databricks:

- **Managed volumes** are volumes where the storage location path is determined by Unity Catalog. Importantly, the data itself still lives in your cloud account. Databricks recommends using managed volumes to have Unity Catalog automatically govern all data access.
- **External volumes** are volumes where you specify the storage location path. You can use external volumes if you require external system access outside of Azure Databricks, but be wary that external systems can bypass Unity Catalog governance.

The following table summarizes important details about volumes:

| Detail | Description |
| --- | --- |
| Usage privileges | To access files in a volume, a user must have `USE CATALOG` on the parent catalog and `USE SCHEMA` on the parent schema ([usage privileges](<../permissions_concepts/02_Privileges.md#usage-privileges>)), in addition to `READ VOLUME` or `WRITE VOLUME` on the volume. |
| Read and write access | Use `READ VOLUME` to grant the ability to read files and directories stored in a volume, and `WRITE VOLUME` to grant the ability to add, modify, or delete files. |
| Inheritance | `READ VOLUME` and `WRITE VOLUME` granted at the schema or catalog level apply to all current and future volumes in that schema or catalog. See [Privilege inheritance](<../permissions_concepts/_index.md>). |

For more information about volumes, see [What are Unity Catalog volumes?](<../../06_Data_guides/volumes/_index.md>).
