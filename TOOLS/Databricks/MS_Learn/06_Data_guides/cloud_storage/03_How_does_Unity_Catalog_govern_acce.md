---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/cloud_storage/03_How_does_Unity_Catalog_govern_acce"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to cloud object storage using Unity Catalog - How does Unity Catalog govern access to cloud storage?

[← Cloud storage options supported by Unity Catalog](<02_Cloud_storage_options_supported_by.md>) · [Best practices for Azure cloud storage with Unity Catalog →](<04_Best_practices_for_Azure_cloud_sto.md>) · section 3/4 of [Connect to cloud object storage using Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how Unity Catalog uses cloud object storage and how to access cloud storage from Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To manage access to the underlying cloud storage that holds tables and volumes, Unity Catalog uses a securable object called an *external location*, which defines a path to a cloud storage location and the credentials required to access that location. Those credentials are, in turn, defined in a Unity Catalog securable object called a *storage credential*. By granting and revoking access to external location securables in Unity Catalog, you control access to the data in the cloud storage location. By granting and revoking access to storage credential securables in Unity Catalog, you control the ability to create external location objects.

### Overview of storage credentials

A *storage credential* represents an authentication and authorization mechanism for accessing data stored on your cloud tenant. For example, a storage credential is associated with an [Azure managed identity](<../azure_managed_identities/_index.md>) or service principal for Azure Data Lake Storage containers, or with an R2 API token for Cloudflare R2 buckets.

Privileges granted in Unity Catalog control which users and groups can use the credential to define [external locations](#external-locations). Permission to create and use storage credentials should be granted only to users who need to create external location objects.

### Overview of external locations

An *external location* combines a cloud storage path with a [storage credential](#storage-credentials) that authorizes access to the specified path. Multiple external locations can use the same storage credential. External locations can reference storage paths in any of the supported [cloud storage options](#storage-options).

The diagram below shows how external locations reference storage credentials and cloud storage locations.

![Relationship between storage credentials, external locations, and cloud storage](<../../_media/external_locations_overview_7aab58_06f65d.png>)

In this diagram:

- Each external location references a storage credential and a cloud storage location.
- Multiple external locations can reference the same storage credential. **Storage credential 1** grants access to everything under the path `bucket/tables/*`, so both **External location A** and **External location B** reference it.

External locations are used in Unity Catalog both for external data assets, like *external tables* and *external volumes*, and for managed data assets, like *managed tables* and *managed volumes*. For more information about the difference between external and managed data assets in Unity Catalog, see [Azure Databricks tables](<../../21_Tables/tables.md>) and [What are Unity Catalog volumes?](<../volumes/_index.md>).

Privileges granted in Unity Catalog control which users and groups can access the cloud storage path defined by the external location. Permission to create and use external locations should be granted only to users who need to create external tables, external volumes, or managed storage locations.

To learn about best practices for using external locations, see  [External locations](<../../27_Unity_Catalog/best_practices_4be761/_index.md>).

### Using external locations when you create external tables and volumes

External tables and external volumes registered in Unity Catalog are essentially pointers to data in cloud storage that you manage outside of Azure Databricks. When you create an external table or external volume in Unity Catalog, you must reference a cloud storage path that is included in an external location object that you have been granted adequate privileges on. For more information about the difference between external and managed data assets in Unity Catalog, see [Azure Databricks tables](<../../21_Tables/tables.md>) and [What are Unity Catalog volumes?](<../volumes/_index.md>). For privileges, see [Grant permissions on an external location](<../manage_external_locations/_index.md>).

### Using external locations when you create managed storage

Managed tables and managed volumes are fully managed by Unity Catalog. They are stored by default in a *managed storage location*, which can be defined at the metastore, catalog, or schema level. When you assign a managed storage location to a metastore, catalog, or schema, you must reference an external location object, and you must have adequate privileges to use it. See [Specify a managed storage location in Unity Catalog](<../managed_storage.md>) and [Unity Catalog best practices](<../../27_Unity_Catalog/best_practices_4be761/_index.md>).

### Path-based access to data in cloud storage

Although Unity Catalog supports path-based access to external tables and external volumes using cloud storage URIs, Databricks recommends that users read and write all Unity Catalog tables using table names and access data in volumes using `/Volumes` paths. *Volumes* are the securable object that most Azure Databricks users should use to interact directly with non-tabular data in cloud object storage. See [What are Unity Catalog volumes?](<../volumes/_index.md>).

Warning

If you update external table metadata using a non-Databricks client or using path-based access from within Databricks, that metadata does not automatically sync state with Unity Catalog. Databricks recommends against such metadata updates, but if you do perform one, you must run `MSCK REPAIR TABLE <table-name> SYNC METADATA` to bring the schema in Unity Catalog up to date. See [REPAIR TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-repair-table).

## Workflow for managing access to cloud storage in Unity Catalog

To manage access to cloud storage using Unity Catalog, you do the following:

1. Create a storage credential object that contains a long-term cloud credential, such as an [Azure managed identity](<../azure_managed_identities/_index.md>) or service principal, with access to the cloud storage path.
2. Create an external location object that references the storage path and the storage credential object.
3. Reference a path that is included in the external location when you create external tables, external volumes, or default managed storage locations. This can be the exact path defined in the external location or a subpath.
