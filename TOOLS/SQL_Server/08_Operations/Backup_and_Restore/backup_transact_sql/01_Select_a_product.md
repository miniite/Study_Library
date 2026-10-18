---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/backup_transact_sql/01_Select_a_product"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# BACKUP (Transact-SQL) - Select a product

[← overview](<_index.md>) · [Syntax →](<02_Syntax.md>) · section 1/23 of [BACKUP (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/23)** - BACKUP (Transact-SQL) backs up a SQL database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In the following row, select the product name you're interested in, and only that product's information is displayed.

For more information about the syntax conventions, see [Transact-SQL syntax conventions](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/transact-sql-syntax-conventions-transact-sql).

    :::column:::
        ***\* SQL Server \**** &nbsp;
    :::column-end:::
    :::column:::
        [SQL Managed Instance](<_index.md>)
    :::column-end:::

&nbsp;

## SQL Server

Backs up a complete SQL Server database to create a database backup, or one or more files or filegroups of the database to create a file backup (`BACKUP DATABASE`). Also, under the full recovery model or bulk-logged recovery model, backs up the transaction log of the database to create a log backup (`BACKUP LOG`).
