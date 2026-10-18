---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/object_storage_lifecycle/01_Storage_type_determines_what_happe"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/object-storage-lifecycle"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Object storage lifecycle in Unity Catalog - Storage type determines what happens to the data files

[← overview](<_index.md>) · [Lifecycle of managed data after a delete →](<02_Lifecycle_of_managed_data_after_a.md>) · section 1/5 of [Object storage lifecycle in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn what happens to data and storage billing after deleting a Unity Catalog object, and how to recover deleted objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/object-storage-lifecycle](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/object-storage-lifecycle); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For tables and volumes, what happens to the underlying data files depends on whether the asset is managed or external. For more about this distinction, see [Managed versus external assets in Unity Catalog](<../managed_versus_external.md>).

- **Managed tables and volumes**: Unity Catalog controls the storage location and data file lifecycle. Data files live in the managed storage location defined at the metastore, catalog, or schema level. When you delete a managed table or volume, Unity Catalog deletes the underlying data files through a multi-phase lifecycle. Managed storage locations come in two flavors:

  - **Azure Databricks default storage**: Object storage that Azure Databricks provisions and manages in your Azure Databricks account.
  - **Customer-provided managed storage**: A cloud storage location in your cloud account, configured at the metastore, catalog, or schema level, that Azure Databricks writes and manages data to.

  Both flavors share the same data file lifecycle, but billing and post-deletion file retention differ. See [Managed objects on Azure Databricks default storage versus customer-provided storage](#default-storage-vs-customer-storage).
- **External tables and volumes**: You control the storage location and lifecycle. When you delete an external table or volume, Unity Catalog removes the metadata from the metastore, but the data files remain in your cloud storage location.
- **Foreign and federated catalogs**: Data lives in another data source (such as a federated database through Lakehouse Federation, or a Hive metastore through Hive metastore federation). Unity Catalog holds only the connection metadata. When you delete a foreign catalog, Unity Catalog removes the connection metadata. Data in the source system is unaffected.

For other securable objects (catalogs, schemas, views, functions, models), deletion removes metadata only — there are no associated data files for Unity Catalog to manage. Dropping a catalog or schema with `CASCADE` removes the contained tables and volumes, each according to its own managed-or-external behavior above.

## Recover a deleted object

How you recover a deleted object depends on the object type.

| Object type | Recovery |
| --- | --- |
| Tables, materialized views, streaming tables | Use [UNDROP](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-undrop-table) within 7 days of the delete. Materialized views and streaming tables must have been created from an ETL pipeline and that pipeline must still exist. |
| Catalogs, schemas, volumes, views, functions, models | Cannot be recovered after delete. |

Warning

Recovery is time-limited and best-effort. Delete an object only after you confirm you no longer need the data. Use the `RESTRICT` option (the default) on `DROP CATALOG` and `DROP SCHEMA` to prevent accidental recursive deletion of non-empty objects.
