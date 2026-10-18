---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/enable_sql_server_managed_backup_to_microsoft"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/enable-sql-server-managed-backup-to-microsoft-azure"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable SQL Server managed backup to Azure

**Learn page, split into 2 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/enable-sql-server-managed-backup-to-microsoft-azure)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to enable SQL Server Managed Backup to Microsoft Azure at the database and instance level, and enable notifications and monitor backup activity.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/enable-sql-server-managed-backup-to-microsoft-azure](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/enable-sql-server-managed-backup-to-microsoft-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)
  This topic describes how to enable SQL Server managed backup to Microsoft Azure with default settings at both the database and instance level. It also describes how to enable email notifications and how to monitor backup activity.  
  
 This tutorial uses Azure PowerShell. Before starting the tutorial, [download and install Azure PowerShell](https://learn.microsoft.com/en-us/powershell/azure/).  
  
> **Important**
>  If you also want to enable advanced options or use a custom schedule, configure those settings first before enabling SQL Server managed backup to Microsoft Azure. For more information, see [ Configure advanced options for SQL Server managed backup to Microsoft Azure](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/configure-advanced-options-for-sql-server-managed-backup-to-microsoft-azure).

## Sections (read in order)

1. [Create the Azure Blob Storage container](<01_Create_the_Azure_Blob_Storage_cont.md>)
2. [Enable managed backup to Azure](<02_Enable_managed_backup_to_Azure.md>)
