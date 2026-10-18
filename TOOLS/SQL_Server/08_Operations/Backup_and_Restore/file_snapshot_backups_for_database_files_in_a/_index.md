---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/file_snapshot_backups_for_database_files_in_a"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/file-snapshot-backups-for-database-files-in-azure"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# File-snapshot backups for database files in Azure

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/file-snapshot-backups-for-database-files-in-azure)

<!-- explainer:start -->
> **From Microsoft Learn** - SQL Server file-snapshot backup uses Azure snapshots to speed up backups and restores of database files stored in Azure Blob Storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/file-snapshot-backups-for-database-files-in-azure](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/file-snapshot-backups-for-database-files-in-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

SQL Server file-snapshot backup uses Azure snapshots to provide nearly instantaneous backups (and faster restores) of database files stored in Azure Blob Storage. Use file-snapshot backups to simplify your backup and restore policies.

For more information about storing database files in Azure Blob Storage, see [SQL Server data files in Microsoft Azure](<../../Azure_and_Hybrid/sql_server_data_files_in_microsoft_azure/_index.md>).

![Diagram explaining the snapshot backup architecture.](<../../../_media/snapshot_backup_4707d4.png>)

Already have an Azure account? Visit [SQL Server on Azure Virtual Machines](https://azure.microsoft.com/services/virtual-machines/sql-server/) to create a virtual machine that has SQL Server preinstalled.

## Sections (read in order)

1. [Use Azure snapshots to back up database files stored in Azure](<01_Use_Azure_snapshots_to_back_up_dat.md>)
2. [Back up the database and log using a file-snapshot backup](<02_Back_up_the_database_and_log_using.md>)
3. [Delete a database file-snapshot backup set](<03_Delete_a_database_file_snapshot_ba.md>)
4. [View database backup file snapshots](<04_View_database_backup_file_snapshot.md>)
5. [Delete an individual database backup file snapshot](<05_Delete_an_individual_database_back.md>)
