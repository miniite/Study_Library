---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/manage_metastore/02_Add_managed_storage_to_an_existing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-metastore"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage Unity Catalog metastores - Add managed storage to an existing metastore

[← Enable a metastore to be automatically assigned to new workspaces](<01_Enable_a_metastore_to_be_automatic.md>) · [Remove metastore-level storage →](<03_Remove_metastore_level_storage.md>) · section 2/4 of [Manage Unity Catalog metastores](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to update, delete, and manage the behavior of Unity Catalog metastores in your Azure Databricks account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-metastore](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-metastore); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Metastore-level managed storage is optional, and it is not included for metastores that were created automatically. You might want to add metastore-level storage to your metastore if you prefer a data isolation model that stores data centrally for multiple workspaces. You need metastore-level storage if you are a Azure Databricks partner who uses personal staging locations.

See also [Specify a managed storage location in Unity Catalog](<../../06_Data_guides/managed_storage.md>).

### Requirements

- You must have at least one workspace attached to the Unity Catalog metastore.
- Azure Databricks permissions required:
  - To create an external location, you must have the `CREATE EXTERNAL LOCATION` and `CREATE STORAGE CREDENTIAL` privileges.
  - To add the storage location to the metastore definition, you must be an account admin. For instructions on enabling the account admin role in your account, see [Establish your first account admin](<../../25_Administration/admin_concepts/_index.md>).
- Azure tenant permissions required:
  - Permission to create a storage account to use with Azure Data Lake Storage. This storage account must have a hierarchical namespace. See [Create a storage account to use with Azure Data Lake Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/create-data-lake-storage-account).
  - Permission to create a new resource to hold a system-assigned managed identity. This requires that you be a Contributor or Owner of a resource group in any subscription in the tenant.

### Step 1: Create the storage location

Follow the instructions in [Step 1 (Optional): Create a storage container for metastore-level managed storage](<../create_metastore/_index.md>) and [Step 2 (Optional): Create a managed identity to access the managed storage location](<../create_metastore/_index.md>) to create a storage container in Azure Data Lake Storage and an Azure Databricks access connector that holds a managed identity that has access to the storage container.

### Step 2: Create an external location in Unity Catalog

In this step, you create an external location in Unity Catalog that references the ADLS Gen 2 path that you just created.

1. Create a storage credential.

   The storage credential will represent the Azure managed identity that you created in [Step 1: Create the storage location](#create-storage).

   Follow the instructions in [Create a storage credential that accesses ADLS Gen2](<../../06_Data_guides/external_locations_adls/_index.md>).
2. Create an external location that references the storage credential that you created in the previous step and the ADLS Gen 2 storage container that you created in [Step 1: Create the storage location](#create-storage).

   Follow the instructions in [Create an external location for an ADLS Gen2 container](<../../06_Data_guides/external_locations_adls/_index.md>).
3. Grant yourself the `CREATE MANAGED STORAGE` privilege on the external location.

   1. Click the external location name to open the details pane.
   2. On the **Permissions** tab, click **Grant**.
   3. On the **Grant on `<external location>`** dialog, select yourself in the **Principals** field and select `CREATE MANAGED STORAGE`.
   4. Click **Grant**.

### Step 3: Add the storage location to the metastore

After you have created an external location that represents the metastore storage bucket, you can add it to the metastore.

1. As an account admin, log in to the [account console](https://accounts.azuredatabricks.net).
2. Click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
3. Click the metastore name.
4. Confirm that you are the **Metastore Admin**.

   If you are not, click **Edit** and assign yourself as the metastore admin. You can unassign yourself when you are done with this procedure.
5. On the **Configuration** tab, next to **ADLS Gen 2 path**, click **Set**.
6. On the **Set metastore root** dialog, enter the ADLS Gen 2 path that you used to create the external location, and click **Update**.

   You cannot modify this path once you set it, but you can remove it and add a new path if necessary.
