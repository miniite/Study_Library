---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/create_metastore/04_Step_3_Create_the_metastore_and_at"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/create-metastore"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a Unity Catalog metastore - Step 3: Create the metastore and attach a workspace

[← Step 2 (Optional): Create a managed identity to access the managed storage location](<03_Step_2_Optional_Create_a_managed_i.md>) · [overview ↑](<_index.md>) · section 4/4 of [Create a Unity Catalog metastore](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to create a Unity Catalog metastore for your Azure Databricks account and link it to workspaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/create-metastore](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/create-metastore); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Each Azure Databricks region requires its own Unity Catalog metastore.

You create a metastore for each region in which your organization operates. You can link each of these regional metastores to any number of workspaces in that region. Each linked workspace has the same view of the data in the metastore, and data access control can be managed across workspaces. You can access data in other metastores using [OpenSharing](<../../10_Data_sharing/opensharing/_index.md>).

If you chose to create metastore-level storage, the metastore will use the the storage container and Azure managed identity that you created in the previous steps.

To create a metastore:

1. If you chose to create metastore-level storage, make sure that you have the path to the storage container and the resource ID of the Azure Databricks access connector that you created in the previous task.
2. Log in to your workspace as an account admin.
3. Click your username in the top bar of the Azure Databricks workspace and select **Manage Account**.
4. Log in to the Azure Databricks account console.
5. Click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
6. Click **Create metastore**.
7. Enter the following:

   - **Name** for the metastore.
   - **Region** where the metastore will be deployed.

     This must be in the same region as the workspaces you want to use to access the data. If you chose to create a storage container for metastore-level storage, that region must also be the same.
   - **(Optional) ADLS Gen 2 path**: Enter the path to the storage container that you will use as root storage for the metastore.

     The `abfss://` prefix is added automatically.
   - **(Optional) Access Connector ID**: Enter the Azure Databricks access connector's resource ID in the format:

     ```
     /subscriptions/12f34567-8ace-9c10-111c-aea8eba12345/resourceGroups/<resource-group>/providers/Microsoft.Databricks/accessConnectors/<connector-name>
     ```
8. Click **Create**.
9. When prompted, select workspaces to link to the metastore.

   For details, see [Enable a workspace for Unity Catalog](<../enable_workspaces.md>).
10. Transfer the metastore admin role to a group.

    The user who creates a metastore is its owner, also called the metastore admin. The metastore admin can create top-level objects in the metastore such as catalogs and can manage access to tables and other objects. Databricks recommends that you reassign the metastore admin role to a group. See [Assign a metastore admin](<../admin_privileges/_index.md>).
11. Enable Azure Databricks management of uploads to managed volumes.

    Azure Databricks uses cross-origin resource sharing (CORS) to upload data to [managed volumes](<../../06_Data_guides/volumes/_index.md>) in Unity Catalog.

    1. Use the Azure portal to navigate to your storage account
    2. Select **Settings > Resource sharing (CORS)**
    3. Make sure the **Blob service** tab is selected. Edit the fields as follows:

       | Field | Value |
       | --- | --- |
       | Allowed origins | `https://*.azuredatabricks.net` |
       | Allowed methods | `PUT` |
       | Allowed headers | `x-ms-blob-type` |
       | Exposed headers | (leave blank) |
       | Max age | 1800 |
    4. Select **Save**.

## Next steps

- [Create catalogs](<../../06_Data_guides/create_catalog/_index.md>)
- [Create schemas](<../../06_Data_guides/create_schema.md>)
- [Azure Databricks tables](<../../21_Tables/tables.md>)
- [Manage Unity Catalog metastores](<../manage_metastore/_index.md>)
- [Learn more about Unity Catalog](<../unity_catalog.md>)
