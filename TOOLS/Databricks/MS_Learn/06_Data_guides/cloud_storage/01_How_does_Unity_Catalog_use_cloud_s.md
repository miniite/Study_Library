---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/cloud_storage/01_How_does_Unity_Catalog_use_cloud_s"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to cloud object storage using Unity Catalog - How does Unity Catalog use cloud storage?

[← overview](<_index.md>) · [Cloud storage options supported by Unity Catalog →](<02_Cloud_storage_options_supported_by.md>) · section 1/4 of [Connect to cloud object storage using Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how Unity Catalog uses cloud object storage and how to access cloud storage from Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks recommends using Unity Catalog to manage access to all data that you have stored in cloud object storage. Unity Catalog provides a suite of tools to configure secure connections to cloud object storage. These connections provide access to complete the following actions:

- Ingest raw data into a lakehouse.
- Create and read *managed tables* and *managed volumes* of unstructured data in Unity Catalog-managed cloud storage.
- Register or create *external tables* containing tabular data and *external volumes* containing unstructured data in cloud storage that is managed using your cloud provider.
- Read and write unstructured data (Unity Catalog *volumes*).

To be more specific, Unity Catalog uses cloud storage in two primary ways:

- Default (or “managed”) storage locations for managed tables and managed volumes (unstructured, non-tabular data) that you create in Databricks. These managed storage locations can be defined at the metastore, catalog, or schema level. You create managed storage locations in your cloud provider, but their lifecycle is fully managed by Unity Catalog.
- Storage locations where external tables and volumes are stored. These are tables and volumes whose access from Azure Databricks is managed by Unity Catalog, but whose data lifecycle and file layout are managed using your cloud provider and other data platforms. Typically you use external tables to register large amounts of your existing data in Azure Databricks, or if you also require write access to the data using tools outside of Azure Databricks.

For more information about managed vs external tables and volumes, see [Azure Databricks tables](<../../21_Tables/tables.md>) and [What are Unity Catalog volumes?](<../volumes/_index.md>).

Warning

**Do not give non-Unity Catalog identities storage-level access to Unity Catalog managed tables or volumes. This compromises data security and governance.**

Granting users, service principals, or managed identities direct access to Azure Data Lake Storage containers that contain data governed by Unity Catalog *bypasses* Unity Catalog. This exposes data to over-permissioning, exfiltration, and unauthorized access, while complicating auditing and increasing management overhead.

Direct storage access is not supported for Unity Catalog managed tables.
