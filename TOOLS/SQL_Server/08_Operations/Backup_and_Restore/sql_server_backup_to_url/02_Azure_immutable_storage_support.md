---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/sql_server_backup_to_url/02_Azure_immutable_storage_support"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server backup to URL for Azure Blob Storage - Azure immutable storage support

[← Overview](<01_Overview.md>) · [Security for Azure Blob Storage →](<03_Security_for_Azure_Blob_Storage.md>) · section 2/8 of [SQL Server backup to URL for Azure Blob Storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Learn about the concepts, requirements, and components necessary for SQL Server to use the Azure Blob Storage as a backup destination.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

SQL Server 2025 (17.x) introduces support for [Azure immutable storage](https://learn.microsoft.com/en-us/azure/storage/blobs/immutable-storage-overview), which protects against ransomware attacks. Files written to immutable storage can't be modified or deleted, as defined by immutability.

Typically, SQL Server backups are created in two steps. Initially, the `.bak` backup file is created with zeroes, and then the file is updated with data. Since file modification on immutable storage isn't allowed once the file is written and committed, the backup process now skips the initial step to create the backup file with zeroes. Instead, the entire backup is created in one step when written to block blobs.

Azure storage provides two types of immutability, container level and version level. Currently, only container level immutable storage is supported.

To use immutable storage with SQL Server 2025 (17.x) backup to URL, follow these steps:

1. Configure [immutability for your Azure storage container](https://learn.microsoft.com/en-us/azure/storage/blobs/immutable-policy-configure-container-scope).
1. Issue the [BACKUP](<../backup_transact_sql/_index.md>) to back up your database to the Azure storage container. If you use the `WITH FORMAT` option on immutable storage, and a backup already exists with the same name, you get an error and the backup fails.

   ```sql
   BACKUP DATABASE [<Database>] TO URL = '<url>';
   ```
