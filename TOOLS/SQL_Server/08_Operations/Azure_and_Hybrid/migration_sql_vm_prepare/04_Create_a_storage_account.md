---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/migration_sql_vm_prepare/04_Create_a_storage_account"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-vm-prepare"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Prepare environment for a SQL VM migration - SQL Server migration in Azure Arc - Create a storage account

[← Permissions](<03_Permissions.md>) · [Grant permissions to Azure Blob Storage →](<05_Grant_permissions_to_Azure_Blob_St.md>) · section 4/8 of [Prepare environment for a SQL VM migration - SQL Server migration in Azure Arc](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Prepare your SQL Server instance enabled by Azure Arc for migration to SQL Server on Azure VMs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-vm-prepare](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-vm-prepare); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You use an Azure Blob Storage account as intermediary storage for backup files between your SQL Server instance and your SQL Server on Azure VM. The storage account needs to be in the same Azure subscription and region as your SQL Server on Azure VM target.

To create a new storage account and a blob container inside the storage account:

1. [Create a storage account](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-create?tabs=azure-portal):
   1. Search for **Storage accounts** in the Azure portal, and select **Create**.
   1. On the **Basics** tab, select your subscription and resource group. The region should be the same as your SQL Server on Azure VM target.
   1. Leave **Preferred storage type** blank.
   1. Use default settings for the rest of the tabs, and select **Review + create**.
   1. After validation passes, select **Create**.
1. [Create a blob container](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-portal) inside the storage account.
   1. Go to your new storage account in the Azure portal.
   1. Under **Data storage**, select **Containers**.
   1. Use **Add container** to open the **New container** pane.
   1. Enter a name for your container, leave options at their defaults, and select **Create** to create your container.
1. (Optional) If your Azure Storage is behind a firewall, your Azure Blob storage requires [additional configuration](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/log-replay-service-migrate#configure-azure-storage-behind-a-firewall) after your SQL Server VM is provisioned. Configure delegation for the subnet with the name **VM**.
