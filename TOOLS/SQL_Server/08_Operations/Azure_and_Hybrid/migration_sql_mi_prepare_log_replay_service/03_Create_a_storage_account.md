---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/migration_sql_mi_prepare_log_replay_service/03_Create_a_storage_account"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-mi-prepare-log-replay-service"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Prepare environment for LRS migration - SQL Server migration in Azure Arc - Create a storage account

[← Permissions](<02_Permissions.md>) · [Grant permissions to Azure Blob Storage →](<04_Grant_permissions_to_Azure_Blob_St.md>) · section 3/6 of [Prepare environment for LRS migration - SQL Server migration in Azure Arc](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Prepare your SQL Server instance enabled by Azure Arc for migration to Azure SQL Managed Instance by using the Log Replay Service.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-mi-prepare-log-replay-service](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-mi-prepare-log-replay-service); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You use an Azure Blob Storage account as intermediary storage for backup files between your SQL Server instance and your SQL Managed Instance deployment. The storage account needs to be in the same Azure subscription as your SQL Managed Instance target.

To create a new storage account and a blob container inside the storage account:

1. [Create a storage account](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-create?tabs=azure-portal):
   1. Search for **Storage accounts** in the Azure portal, and select **Create**.
   1. On the **Basics** tab, select your subscription and resource group. The region should be the same as your SQL Managed Instance target.
   1. Leave **Preferred storage type** blank.
   1. Use default settings for the rest of the tabs, and select **Review + create**.
   1. After validation passes, select **Create**.
1. [Create a blob container](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-portal) inside the storage account.
   1. Go to your new storage account in the Azure portal.
   1. Under **Data storage**, select **Containers**.
   1. Use **Add container** to open the **New container** pane.
   1. Enter a name for your container, leave options at their defaults, and select **Create** to create your container.
1. (Optional) If your Azure Storage is behind a firewall, your Azure Blob storage requires [additional configuration](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/log-replay-service-migrate#configure-azure-storage-behind-a-firewall) after your SQL managed instance is provisioned.
