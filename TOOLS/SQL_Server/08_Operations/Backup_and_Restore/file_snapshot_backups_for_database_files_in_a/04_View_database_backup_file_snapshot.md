---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/file_snapshot_backups_for_database_files_in_a/04_View_database_backup_file_snapshot"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/file-snapshot-backups-for-database-files-in-azure"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# File-snapshot backups for database files in Azure - View database backup file snapshots

[← Delete a database file-snapshot backup set](<03_Delete_a_database_file_snapshot_ba.md>) · [Delete an individual database backup file snapshot →](<05_Delete_an_individual_database_back.md>) · section 4/5 of [File-snapshot backups for database files in Azure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - SQL Server file-snapshot backup uses Azure snapshots to speed up backups and restores of database files stored in Azure Blob Storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/file-snapshot-backups-for-database-files-in-azure](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/file-snapshot-backups-for-database-files-in-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To list the file snapshots of the base blob for each database file, use the `sys.fn_db_backup_file_snapshots` system function. You can find backup file snapshots that remain when something other than `sys.sp_delete_backup` deletes the backup file for a file-snapshot backup set. To see which file snapshots belong to an intact backup set, use `RESTORE FILELISTONLY` to list the file snapshots that each backup file references. For more information, see [sys.fn_db_backup_file_snapshots](<../../../07_Monitoring_and_Troubleshooting/System_Objects_Reference/sys_fn_db_backup_file_snapshots_transact_sql.md>) and [RESTORE Statements - FILELISTONLY](https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-filelistonly-transact-sql).

The following example lists every backup file snapshot for a database.

```sql
--Either specify the database name or set the database context
USE AdventureWorks2025;

SELECT *
FROM sys.fn_db_backup_file_snapshots(NULL);
GO

SELECT *
FROM sys.fn_db_backup_file_snapshots('AdventureWorks2025');
GO
```
