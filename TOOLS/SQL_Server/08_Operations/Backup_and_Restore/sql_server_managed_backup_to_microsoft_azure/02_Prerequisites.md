---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/sql_server_managed_backup_to_microsoft_azure/02_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-managed-backup-to-microsoft-azure"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server managed backup to Microsoft Azure - Prerequisites

[← Benefits](<01_Benefits.md>) · [Components →](<03_Components.md>) · section 2/6 of [SQL Server managed backup to Microsoft Azure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - SQL Server Managed Backup to Microsoft Azure manages and automates SQL Server backups to Microsoft Azure Blob storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-managed-backup-to-microsoft-azure](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-managed-backup-to-microsoft-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Microsoft Azure Storage is used by SQL Server managed backup to Microsoft Azure to store the backup files. The following prerequisites are required:

| Prerequisite | Description |
| --- | --- |
| **Microsoft Azure Account** | You can get started with Azure with a [free trial](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn) before exploring [purchase options](https://azure.microsoft.com/pricing/purchase-options/). |
| **Azure Storage account** | The backups are stored in Azure Blob Storage associated with an Azure storage account. For step-by-step instructions to create a storage account, see [Create a storage account](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-create). |
| **Blob container** | Blobs are organized in containers. You specify the target container for the backup files. You can create a container in the [Azure Management Portal](https://portal.azure.com/), or you use the `New-AzureStorageContainer`[Azure PowerShell](https://learn.microsoft.com/en-us/powershell/azure/) command. |
| **Shared access signature (SAS)** | Access to the target container is controlled by a Shared Access Signature (SAS). For an overview of SAS, see [Grant limited access to Azure Storage resources using shared access signatures (SAS)](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview). You can create a SAS token in code or with the `New-AzureStorageContainerSASToken` PowerShell command. For a PowerShell script that simplifies this process, see [Simplifying creation of SQL Credentials with Shared Access Signature ( SAS ) tokens on Azure Storage with PowerShell](https://learn.microsoft.com/en-us/archive/blogs/sqlcat/simplifying-creation-of-sql-credentials-with-shared-access-signature-sas-tokens-on-azure-storage-with-powershell). The SAS token can be stored in a **SQL Credential** for use with SQL Server managed backup to Microsoft Azure. |
| **SQL Server Agent** | SQL Server Agent must be running for SQL Server managed backup to Microsoft Azure to work. Consider setting the startup option to automatic. |
| **Readable AG secondary** | If you're offloading your managed backups to a secondary replica of an Always On availability group, the secondary replica must be set to **Readable** for managed backups to succeed. |
