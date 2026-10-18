---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/tutorial_sql_server_backup_and_restore_to_azu"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-sql-server-backup-and-restore-to-azure-blob-storage-service"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: SQL backup and restore to Azure Blob Storage

**Learn page, split into 7 sections** · `quickstart` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-sql-server-backup-and-restore-to-azure-blob-storage-service)

<!-- explainer:start -->
> **From Microsoft Learn** - Quickstart: learn how to write backups to and restore from the Azure Blob Storage. Create an Azure Blob Storage container, write a backup, and then restore.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-sql-server-backup-and-restore-to-azure-blob-storage-service](https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-sql-server-backup-and-restore-to-azure-blob-storage-service); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) SQL Server 2016 (13.x) and later versions ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This quickstart helps you understand how to write backups to and restore from the Azure Blob Storage.  The article explains how to create an Azure Blob Storage container, write a backup to Azure Blob Storage, and then perform a restore.

> **Note**
> SQL Server 2012 SP1 CU2 introduced support for back up to Azure Blob storage. SQL Server 2014 and prior does not support the Shared Access Signature (SAS) that is described in this quickstart article.
>
> For SQL Server 2014 and prior, use [Tutorial: SQL Server 2014 Backup and Restore to Microsoft Azure Blob storage](https://learn.microsoft.com/en-us/previous-versions/sql/2014/relational-databases/backup-restore/sql-server-backup-to-url).
>

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Create Azure Blob Storage container](<02_Create_Azure_Blob_Storage_containe.md>)
3. [Create a test database](<03_Create_a_test_database.md>)
4. [Create credential](<04_Create_credential.md>)
5. [Back up database](<05_Back_up_database.md>)
6. [Delete database](<06_Delete_database.md>)
7. [Restore database](<07_Restore_database.md>)
