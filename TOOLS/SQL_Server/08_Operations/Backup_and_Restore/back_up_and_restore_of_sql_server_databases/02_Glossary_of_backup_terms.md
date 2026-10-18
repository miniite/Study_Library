---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/back_up_and_restore_of_sql_server_databases/02_Glossary_of_backup_terms"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-and-restore-of-sql-server-databases"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Back up and restore SQL Server databases - Glossary of backup terms

[← Why back up?](<01_Why_back_up.md>) · [Backup and restore strategies →](<03_Backup_and_restore_strategies.md>) · section 2/11 of [Back up and restore SQL Server databases](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/11)** - This article describes the benefits of backing up SQL Server databases and introduces backup and restore strategies and security considerations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-and-restore-of-sql-server-databases](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-and-restore-of-sql-server-databases); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Term | Definition |
| --- | --- |
| **back up** *[verb]* | The process of creating a **backup** *[noun]* by copying data records from a SQL Server database or log records from its transaction log. |
| **backup** *[noun]* | A copy of data that you can use to restore and recover the data after a failure. Backups of a database can also be used to restore a copy the database to a new location. |
| **backup device** | A disk or tape device to which SQL Server backups are written and from which they can be restored. SQL Server backups can also be written to an Azure Blob Storage, and **URL** format is used to specify the destination and the name of the backup file. For more information, see [SQL Server backup and restore with Azure Blob Storage](<../sql_server_backup_and_restore_with_microsoft.md>). |
| **backup media** | One or more tapes or disk files to which one or more backups have been written. |
| **data backup** | A backup of data in a complete database (a database backup), a partial database (a partial backup), or a set of data files or filegroups (a file backup). |
| **database backup** | A backup of a database. Full database backups represent the whole database at the time the backup finished. Differential database backups contain only changes made to the database since its most recent full database backup. |
| **differential backup** | A data backup that is based on the latest full backup of a complete or partial database or a set of data files or filegroups (the differential base) and that contains only the data that has changed since that base. |
| **full backup** | A data backup that contains all the data in a specific database or set of filegroups or files, and also enough log to allow for recovering that data. |
| **log backup** | A backup of transaction logs that includes all log records that weren't backed up in a previous log backup (full recovery model). |
| **recover** | To return a database to a stable and consistent state. |
| **recovery** | A phase of database startup or of a restore with recovery that brings the database into a transaction-consistent state. |
| **recovery model** | A database property that controls transaction log maintenance on a database. There are three recovery models: basic, full, and bulk-logged. A database's recovery model determines its backup and restore requirements. |
| **restore** | A multiphase process that copies all the data and log pages from a specified SQL Server backup to a specified database, and then rolls forward all the transactions that are logged in the backup by applying logged changes to bring the data forward in time. |
