---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/restore_statements_transact_sql/14_Arguments"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# RESTORE Statements (Transact-SQL) - Arguments

[← Azure SQL Managed Instance](<13_Azure_SQL_Managed_Instance.md>) · [Remarks →](<15_Remarks.md>) · section 14/16 of [RESTORE Statements (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/16)** - RESTORE Statements restore SQL database backups taken using the BACKUP command.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### DATABASE

Specifies the target database.

#### FROM URL

Specifies one or more backup devices placed on URLs that will be used for the restore operation. The URL format is used for restoring backups from the Microsoft Azure storage service.

> **Important**
> In order to restore from multiple devices when restoring from URL, you must use Shared Access Signature (SAS) tokens. For examples creating a Shared Access Signature, see [SQL Server Backup to URL](<../sql_server_backup_to_url/_index.md>) and [Simplifying creation of SQL Credentials with Shared Access Signature (SAS) tokens on Azure Storage with Powershell](https://learn.microsoft.com/en-us/archive/blogs/sqlcat/simplifying-creation-of-sql-credentials-with-shared-access-signature-sas-tokens-on-azure-storage-with-powershell).

*n*
Is a placeholder that indicates that up to 64 backup devices may be specified in a comma-separated list.
