---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/object_storage_lifecycle"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/object-storage-lifecycle"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Object storage lifecycle in Unity Catalog

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/object-storage-lifecycle)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn what happens to data and storage billing after deleting a Unity Catalog object, and how to recover deleted objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/object-storage-lifecycle](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/object-storage-lifecycle); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you delete a Unity Catalog [securable object](<../securable_objects/_index.md>) (via Catalog Explorer, SQL `DROP`, etc.), what happens depends on the object type and storage type. This page describes the data file lifecycle, storage billing, and recovery options after deletion.

## Sections (read in order)

1. [Storage type determines what happens to the data files](<01_Storage_type_determines_what_happe.md>)
2. [Lifecycle of managed data after a delete](<02_Lifecycle_of_managed_data_after_a.md>)
3. [Managed objects on Azure Databricks default storage versus customer-provided storage](<03_Managed_objects_on_Azure_Databrick.md>)
4. [Storage billing after a delete](<04_Storage_billing_after_a_delete.md>)
5. [Additional resources](<05_Additional_resources.md>)
