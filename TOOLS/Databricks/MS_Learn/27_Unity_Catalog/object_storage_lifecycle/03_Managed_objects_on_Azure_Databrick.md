---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/object_storage_lifecycle/03_Managed_objects_on_Azure_Databrick"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/object-storage-lifecycle"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Object storage lifecycle in Unity Catalog - Managed objects on Azure Databricks default storage versus customer-provided storage

[← Lifecycle of managed data after a delete](<02_Lifecycle_of_managed_data_after_a.md>) · [Storage billing after a delete →](<04_Storage_billing_after_a_delete.md>) · section 3/5 of [Object storage lifecycle in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn what happens to data and storage billing after deleting a Unity Catalog object, and how to recover deleted objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/object-storage-lifecycle](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/object-storage-lifecycle); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Managed objects can use two types of managed storage. The data lifecycle and Unity Catalog purge behavior are the same, but billing and post-purge file retention differ.

| Storage type | File purge |
| --- | --- |
| **Azure Databricks default storage** (managed by Azure Databricks on your behalf) | Unity Catalog permanently deletes the data files through an asynchronous purge process after the recovery window ends. |
| **Customer-provided managed storage** (a cloud storage location you configured on the metastore, catalog, or schema) | Unity Catalog permanently deletes the data files through an asynchronous purge process after the recovery window ends. Your cloud storage policies (object versioning, soft-delete, lifecycle rules) may retain files past this point. Your cloud provider bills you for the storage according to those policies. |

For more about Azure Databricks default storage, see [Default storage in Databricks](<../../25_Administration/default_storage.md>). To configure customer-provided managed storage, see [Specify a managed storage location in Unity Catalog](<../../06_Data_guides/managed_storage.md>).

## External tables and volumes

When you delete an external table or external volume, Unity Catalog removes the metadata from the metastore. The data files in your cloud storage are not deleted. Your cloud provider continues to bill you for the storage according to your bucket's policies.

To remove the files, delete them directly from cloud storage.

## Foreign and federated catalogs

A foreign catalog contains metadata that references an external data source. When you delete a foreign catalog, Unity Catalog removes the connection metadata. The data in the source system is unaffected. Azure Databricks does not bill you for storage in the source system; the source system's billing applies.
