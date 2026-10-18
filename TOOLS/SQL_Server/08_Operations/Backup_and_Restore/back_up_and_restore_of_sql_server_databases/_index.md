---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/back_up_and_restore_of_sql_server_databases"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-and-restore-of-sql-server-databases"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Back up and restore SQL Server databases

**Learn page, split into 11 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-and-restore-of-sql-server-databases)

<!-- explainer:start -->
> **From Microsoft Learn** - This article describes the benefits of backing up SQL Server databases and introduces backup and restore strategies and security considerations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-and-restore-of-sql-server-databases](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-and-restore-of-sql-server-databases); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This article describes the benefits of backing up SQL Server databases, introduces basic backup and restore terms, and covers backup and restore strategies and security considerations for SQL Server.

> **Note**
> This article introduces SQL Server backups. For specific steps to back up SQL Server databases, see [Creating backups](#creating-backups).

The SQL Server backup and restore component provides an essential safeguard for critical data stored in your SQL Server databases. To minimize the risk of catastrophic data loss, back up your databases regularly to preserve modifications to your data. A well-planned backup and restore strategy helps protect databases against data loss caused by many types of failure. Test your strategy by restoring a set of backups and then recovering your database, so you're ready to respond to a disaster.

In addition to local storage, SQL Server also supports backup to and restore from Azure Blob Storage. For more information, see [SQL Server backup and restore with Azure Blob Storage](<../sql_server_backup_and_restore_with_microsoft.md>). For database files stored using Azure Blob Storage, SQL Server 2016 (13.x) provides the option to use Azure snapshots for nearly instantaneous backups and faster restores. For more information, see [File-snapshot backups for database files in Azure](<../file_snapshot_backups_for_database_files_in_a/_index.md>). Azure also offers an enterprise-class backup solution for SQL Server running in Azure VMs. A fully managed backup solution, it supports Always On availability groups, long-term retention, point-in-time recovery, and central management and monitoring. For more information, see [About SQL Server backup on Azure VMs](https://learn.microsoft.com/en-us/azure/backup/backup-azure-sql-database).

## Sections (read in order)

1. [Why back up?](<01_Why_back_up.md>)
2. [Glossary of backup terms](<02_Glossary_of_backup_terms.md>)
3. [Backup and restore strategies](<03_Backup_and_restore_strategies.md>)
4. [Best practice recommendations](<04_Best_practice_recommendations.md>)
5. [Security risk of restoring backups from untrusted sources](<05_Security_risk_of_restoring_backups.md>)
6. [Monitor progress with XEvent](<06_Monitor_progress_with_XEvent.md>)
7. [Work with backup devices and backup media](<07_Work_with_backup_devices_and_backu.md>)
8. [Create backups](<08_Create_backups.md>)
9. [Restore data backups](<09_Restore_data_backups.md>)
10. [Restore transaction logs (full recovery model)](<10_Restore_transaction_logs_full_reco.md>)
11. [Related content](<11_Related_content.md>)
