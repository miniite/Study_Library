---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/create_metastore/02_Step_1_Optional_Create_a_storage_c"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/create-metastore"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a Unity Catalog metastore - Step 1 (Optional): Create a storage container for metastore-level managed storage

[← Requirements](<01_Requirements.md>) · [Step 2 (Optional): Create a managed identity to access the managed storage location →](<03_Step_2_Optional_Create_a_managed_i.md>) · section 2/4 of [Create a Unity Catalog metastore](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to create a Unity Catalog metastore for your Azure Databricks account and link it to workspaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/create-metastore](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/create-metastore); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, which is optional, you create a storage account and container to store managed table and volume data at the metastore level. To determine whether you need metastore-level storage, see [Specify a managed storage location in Unity Catalog](<../../06_Data_guides/managed_storage.md>).

1. Create a storage account for Azure Data Lake Storage.

   This storage account will contain Unity Catalog managed tables and volumes. This must be an Azure Data Lake Storage account in the same region as your Azure Databricks workspaces. See [Create a storage account to use with Azure Data Lake Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/create-data-lake-storage-account).
2. Create a storage container that will hold your managed tables and volume data at the metastore level.

   You can create only one metastore per region. You must use the same region for your metastore and storage container.

   This metastore-level storage location can be overridden at the catalog and schema levels. See [Specify a managed storage location in Unity Catalog](<../../06_Data_guides/managed_storage.md>).

   Make a note of the ADLSv2 URI for the container, which is in the following format:

   ```
   abfss://<container-name>@<storage-account-name>.dfs.core.windows.net/<metastore-name>
   ```

   In the steps that follow, replace `<storage-container>` with this URI.
