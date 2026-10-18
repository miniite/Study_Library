---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/sql_server_managed_backup_to_microsoft_azure"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-managed-backup-to-microsoft-azure"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server managed backup to Microsoft Azure

**Learn page, split into 6 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-managed-backup-to-microsoft-azure)

<!-- explainer:start -->
> **From Microsoft Learn** - SQL Server Managed Backup to Microsoft Azure manages and automates SQL Server backups to Microsoft Azure Blob storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-managed-backup-to-microsoft-azure](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-managed-backup-to-microsoft-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) on Windows

SQL Server managed backup to Microsoft Azure manages and automates SQL Server backups to Microsoft Azure Blob storage. You can choose to allow SQL Server to determine the backup schedule based on the transaction workload of your database, or use advanced options to define a schedule. The retention settings determine how long the backups are stored in Azure Blob storage. SQL Server managed backup to Microsoft Azure supports point in time restore for the retention time period specified.

> **Note**
> In SQL Server 2016 (13.x), the procedures and underlying behavior of SQL Server managed backup to Microsoft Azure have changed. For more information, see [Migrate managed backup settings](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/migrate-sql-server-2014-managed-backup-settings-to-sql-server-2016).

SQL Server managed backup to Microsoft Azure is recommended for SQL Server instances running on Microsoft Azure virtual machines.

## Sections (read in order)

1. [Benefits](<01_Benefits.md>)
2. [Prerequisites](<02_Prerequisites.md>)
3. [Components](<03_Components.md>)
4. [Backup strategy](<04_Backup_strategy.md>)
5. [Supportability](<05_Supportability.md>)
6. [Related content](<06_Related_content.md>)
