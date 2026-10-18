---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/sql_server_backup_to_url"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server backup to URL for Azure Blob Storage

**Learn page, split into 8 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the concepts, requirements, and components necessary for SQL Server to use the Azure Blob Storage as a backup destination.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This article introduces the concepts, requirements, and components necessary to use Azure Blob Storage as a backup destination. The backup and restore functionality are same or similar to when using `DISK` or `TAPE`, with a few differences. These differences and a few code examples are included in this article.

> **Tip**
> Starting with SQL Server 2025 (17.x), you can back up to URL with managed identity. Review [Back up to URL with managed identity (preview) - SQL Server enabled by Azure Arc](<../backup_to_url.md>).

## Sections (read in order)

1. [Overview](<01_Overview.md>)
2. [Azure immutable storage support](<02_Azure_immutable_storage_support.md>)
3. [Security for Azure Blob Storage](<03_Security_for_Azure_Blob_Storage.md>)
4. [Limitations of backup/restore to Azure Blob Storage](<04_Limitations_of_backup_restore_to_A.md>)
5. [Supported arguments and statements in Azure Blob Storage](<05_Supported_arguments_and_statements.md>)
6. [Back up with SSMS](<06_Back_up_with_SSMS.md>)
7. [Restore with SSMS](<07_Restore_with_SSMS.md>)
8. [Code examples](<08_Code_examples.md>)
