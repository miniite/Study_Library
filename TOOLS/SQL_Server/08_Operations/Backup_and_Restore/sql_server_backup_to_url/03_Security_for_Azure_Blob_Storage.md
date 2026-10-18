---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/sql_server_backup_to_url/03_Security_for_Azure_Blob_Storage"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server backup to URL for Azure Blob Storage - Security for Azure Blob Storage

[← Azure immutable storage support](<02_Azure_immutable_storage_support.md>) · [Limitations of backup/restore to Azure Blob Storage →](<04_Limitations_of_backup_restore_to_A.md>) · section 3/8 of [SQL Server backup to URL for Azure Blob Storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Learn about the concepts, requirements, and components necessary for SQL Server to use the Azure Blob Storage as a backup destination.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following are security considerations and requirements when backing up to or restoring from Azure Blob Storage.

- When creating a container for Azure Blob Storage, we recommend that you set the access to **private**. Setting the access to private restricts the access to users or accounts able to provide the necessary information to authenticate to the Azure account.

  > **Important**
  > SQL Server requires that either an Azure account name and access key authentication, or a Shared Access Signature and access token, are stored in a SQL Server Credential. This information is used to authenticate to the Azure account when performing backup or restore operations.

  > **Warning**
  > Azure Storage supports [disabling](https://learn.microsoft.com/en-us/azure/storage/common/shared-key-authorization-prevent) Shared Key authorization for a storage account. If Shared Key authorization is disabled, SQL Server Backup To URL won't work.

- The user account that is used to issue `BACKUP` or `RESTORE` commands should be in the **db_backup operator** database role with **Alter any credential** permissions.

<a id="limitations"></a>
