---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/migration_sql_mi_prepare_log_replay_service/04_Grant_permissions_to_Azure_Blob_St"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-mi-prepare-log-replay-service"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Prepare environment for LRS migration - SQL Server migration in Azure Arc - Grant permissions to Azure Blob Storage

[← Create a storage account](<03_Create_a_storage_account.md>) · [Upload backups to your Blob Storage account →](<05_Upload_backups_to_your_Blob_Storag.md>) · section 4/6 of [Prepare environment for LRS migration - SQL Server migration in Azure Arc](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Prepare your SQL Server instance enabled by Azure Arc for migration to Azure SQL Managed Instance by using the Log Replay Service.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-mi-prepare-log-replay-service](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-mi-prepare-log-replay-service); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

SQL Server migration in Azure Arc with LRS uses a managed identity to authenticate to Azure Blob Storage.

You need to grant the following permissions:
- [Grant user access to the storage account](#grant-user-access-to-the-storage-account) where you plan to store backups during the migration process.
- [Grant user access to the resource group](#grant-user-access-to-the-resource-group) that contains the storage account.
- [Grant managed identity access to the storage account](#grant-managed-identity-access-to-the-storage-account) after your SQL managed instance is provisioned.

### Grant user access to the storage account

To access database backups during the migration process, assign the user who signs in to the Azure portal and performs the migration to the [Storage Blob Data Reader](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/storage#storage-blob-data-reader) role for the storage account that contains the backups.

To assign the role, follow these steps:
1. In the Azure portal, go to the resource group that contains your storage account.
1. Select **Access control (IAM)** from the resource menu.
1. Use **+ Add** to select **Add role assignment** and open the **Add role assignment** pane.
1. Search for and select the **Storage Blob Data Reader** role. Then, select **Next**.

   ![Screenshot of finding the Storage Blob Data Reader role on the IAM page for the storage account in the Azure portal.](<../../../_media/search_storage_blob_data_reader_d953cb.png>)

1. Use **+ Select members** to open the **Select members** pane, and search for the user account of the person performing the migration. If multiple people are migrating data, grant all of those users this access. Select the user account, and then use **Select** to save your selection. Check the option to assign access to **User, group, or service principal**.
1. Select **Review + assign** to go to the **Review + assign** tab, and then select **Review + assign** again to complete the role assignment.

### Grant user access to the resource group

To access database backups during the migration process, the user who signs in to the Azure portal and performs the migration needs to be assigned the **Reader** role on the resource group that contains the storage account.

To assign the role, follow these steps:
1. In the Azure portal, go to the resource group that contains your storage account.
1. Select **Access control (IAM)** from the resource menu.
1. Use **+ Add** to select **Add role assignment** and open the **Add role assignment** pane.
1. Search for and select the **Reader** role. Then, select **Next**.

   ![Screenshot of finding the Reader role on the IAM page for the resource group in the Azure portal.](<../../../_media/search_reader_role_3c31f4.png>)

1. Use **+ Select members** to open the **Select members** pane, and search for the user account of the person performing the migration. If multiple people are migrating data, grant all of those users this access. Select the user account, and then use **Select** to save your selection. Check the option to assign access to **User, group, or service principal** and then use **Next** to continue.
1. On the **Assignment type** tab, set the **Assignment type** to **Active** and the **Assignment duration** to **Permanent**:

   ![Screenshot of setting the Assignment type to Active and the Assignment duration to Permanent on the Assignment type tab in the Azure portal.](<../../../_media/reader_role_assignment_type_78940d.png>)

1. Select **Review + assign** to go to the **Review + assign** tab, and then select **Review + assign** again to complete the role assignment.

### Grant managed identity access to the storage account

After your SQL managed instance is provisioned, you need to assign the managed identity of your SQL managed instance the [Storage Blob Data Reader](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/storage#storage-blob-data-reader) role so that it can access your Azure Blob Storage account during the migration process.

First, you must determine what kind of managed identity your SQL managed instance uses. To do so, follow these steps:
1. Go to your [SQL managed instance](https://portal.azure.com/#view/HubsExtension/ServiceMenuBlade/~/SingleInstance/extension/SqlAzureExtension/menuId/AzureSqlHub/itemId/SingleInstance) in the Azure portal.
1. Under **Security**, select **Identity**.
   1. If under **User assigned managed identity**, you see *No user assigned managed identities found*, your SQL managed instance uses the default **system-assigned managed identity**.
   1. If you see an entry in the **Primary identity** field, then your SQL managed instance uses a custom **user assigned managed identity**. Make note of this identity to use in the step where you're selecting this managed identity when granting **Storage Blob Data Reader** access to the storage account.

To grant access to the storage account, follow these steps:
1. Go to the Azure Blob Storage account in the Azure portal that you intend to use for the migration.
1. Select **Access control (IAM)** from the resource menu.
1. Use **+ Add** to select **Add role assignment** and open the **Add role assignment** pane.
1. Search for and select the **Storage Blob Data Reader** role. Then, select **Next**.
1. Under **Assign access to** check the **Managed identity** option.
1. Use **Select members** to open the **Select members** pane.
1. If your SQL managed instance uses the default **system-assigned managed identity**:
   1. Under **Managed identity**, select **SQL managed instance**.
   1. Search and select the name of your SQL managed instance.
   1. Use **Select** to save your selection.
1. If your SQL managed instance uses a **user-assigned managed identity**:
   1. Under **Managed identity**, select **User assigned managed identity**.
   1. Search for the **Primary identity** name that you noted earlier from the **Identity** page of your [SQL managed instance](https://portal.azure.com/#view/HubsExtension/ServiceMenuBlade/~/SingleInstance/extension/SqlAzureExtension/menuId/AzureSqlHub/itemId/SingleInstance) and select it.
   1. Use **Select** to save your selection.
1. Select **Review + assign** to go to the **Review + assign** tab, and then select **Review + assign** again to complete the role assignment.

Once you've uploaded at least one full backup to this storage account, you can run the following command on your SQL managed instance to verify that it can access your Azure Blob Storage account:

```sql
RESTORE HEADERONLY
    FROM URL = 'https://<mystorageaccountname>.blob.core.windows.net/<containername>/full_0_0.bak';
```

## Configure source SQL Server database

Enable accelerated database recovery and Service Broker on your source SQL Server instance if you plan to use these features on the target SQL Managed Instance after migration, as these features can't be enabled after migration if they aren't already enabled on the source SQL Server instance.
