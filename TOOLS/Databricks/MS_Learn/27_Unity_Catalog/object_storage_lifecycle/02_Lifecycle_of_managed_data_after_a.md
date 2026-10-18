---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/object_storage_lifecycle/02_Lifecycle_of_managed_data_after_a"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/object-storage-lifecycle"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Object storage lifecycle in Unity Catalog - Lifecycle of managed data after a delete

[← Storage type determines what happens to the data files](<01_Storage_type_determines_what_happe.md>) · [Managed objects on Azure Databricks default storage versus customer-provided storage →](<03_Managed_objects_on_Azure_Databrick.md>) · section 2/5 of [Object storage lifecycle in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn what happens to data and storage billing after deleting a Unity Catalog object, and how to recover deleted objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/object-storage-lifecycle](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/object-storage-lifecycle); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Deleting a managed table or volume does not immediately delete the data files from cloud storage. Data files are retained during a recovery window and permanently deleted afterward.

### Phase 1: Recovery window

For 7 days after the delete, Unity Catalog retains the soft-deleted data so that you can recover the object. During this window:

- Use the [UNDROP](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-undrop-table) SQL command to recover tables, materialized views, and streaming tables.
- Unity Catalog retains the dropped object's metadata, and storage billing continues.

### Phase 2: Purge

When the 7-day recovery window ends, the object can no longer be recovered. An asynchronous purge process then permanently deletes the data files. For storage billing details in each phase, see [Storage billing after a delete](#billing).

Note

The purge does not run immediately when the recovery window ends. It can delete the data files at any point from 7 days up to about 30 days after the delete. If you track when cloud storage capacity is reclaimed, allow up to 30 days after the delete.
