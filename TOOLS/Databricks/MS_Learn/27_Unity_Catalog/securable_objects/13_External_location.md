---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/securable_objects/13_External_location"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog securable objects reference - External location

[← Storage credential](<12_Storage_credential.md>) · [Service credential →](<14_Service_credential.md>) · section 13/15 of [Unity Catalog securable objects reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/15)** - Learn about securable objects in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Within a [metastore](#metastore), an **external location** is a securable object that pairs a [storage credential](#storage-credential) with a cloud storage path. It governs access to a specific path in cloud storage.

To create an external location, a user needs the `CREATE EXTERNAL LOCATION` privilege on the Unity Catalog metastore.

After creating an external location, users need the `READ FILES` privilege to read files directly from the storage path, and the `WRITE FILES` privilege to write files. However, Databricks recommends managing cloud storage access through [volumes](#volume) and the `READ VOLUME` and `WRITE VOLUME` privileges rather than granting `READ FILES` and `WRITE FILES` directly on external locations.

For more information about external locations, see [Overview of external locations](<../../06_Data_guides/cloud_storage/_index.md>).

## External metadata

Within a [metastore](#metastore), an **external metadata** object is a securable object used to define custom data lineage relationships for systems that operate outside of Unity Catalog's native lineage tracking.

To create an external metadata object, a user needs the `CREATE EXTERNAL METADATA` privilege on the Unity Catalog metastore. To add or modify lineage relationships on the object, the user needs `MODIFY` on the external metadata object, plus the appropriate privileges on any Unity Catalog objects referenced in the relationship.

For more information about external metadata, see [Lineage in Unity Catalog](<../data_lineage/_index.md>).
