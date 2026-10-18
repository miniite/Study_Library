---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/object_storage_lifecycle/04_Storage_billing_after_a_delete"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/object-storage-lifecycle"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Object storage lifecycle in Unity Catalog - Storage billing after a delete

[← Managed objects on Azure Databricks default storage versus customer-provided storage](<03_Managed_objects_on_Azure_Databrick.md>) · [Additional resources →](<05_Additional_resources.md>) · section 4/5 of [Object storage lifecycle in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn what happens to data and storage billing after deleting a Unity Catalog object, and how to recover deleted objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/object-storage-lifecycle](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/object-storage-lifecycle); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table summarizes how Azure Databricks and your cloud provider bill for storage in each phase. Azure Databricks only bills for storage on Azure Databricks default storage, and only during the recovery window — storage billing stops once the 7-day recovery window passes. For customer-provided managed storage and external storage, your cloud provider bills you directly.

| Storage type | Recovery window | Phase 2 purge | After purge |
| --- | --- | --- | --- |
| Managed on Azure Databricks default storage | Azure Databricks billed | Not customer-billable (billing stops once the recovery window passes) | Not applicable |
| Managed on customer-provided storage | Cloud provider billed | Cloud provider billed | Cloud provider billed (governed by your bucket's policies) |
| External tables and volumes | Cloud provider billed (files are not deleted) | Cloud provider billed | Cloud provider billed |
| Foreign and federated catalogs | Not applicable | Not applicable | Not applicable |

After deleting a managed object on customer-provided storage, you might still see storage charges from your cloud provider. To reduce these charges, check your bucket's object versioning, soft-delete, and lifecycle policies.

## Delete an object from Catalog Explorer

You can delete Unity Catalog objects from Catalog Explorer in the workspace UI. The data lifecycle described in this article applies whether you delete an object from Catalog Explorer or run a SQL `DROP` statement.

- Delete a catalog: see [Delete a catalog](<../../06_Data_guides/manage_catalog.md#delete>).
- Delete a schema: see [Manage schemas](<../../06_Data_guides/manage_schema.md>).
- Delete a volume: see [Drop a volume](<../../06_Data_guides/utility_commands.md#drop-a-volume>).

## What happens when you delete a workspace

By default, deleting a workspace does not automatically delete the workspace's default Unity Catalog catalog. If the catalog is retained, its managed tables and volumes remain, and storage billing continues until the catalog is dropped.

Azure Databricks offers a force-delete option that removes the workspace catalog and its data as part of workspace deletion. See [Force delete the workspace catalog](<../../25_Administration/delete_workspace.md#force-delete>). If the workspace catalog is not force-deleted, it is retained after workspace deletion and must be dropped manually.

For details about workspace deletion, see [Delete a workspace](<../../25_Administration/delete_workspace.md>).
