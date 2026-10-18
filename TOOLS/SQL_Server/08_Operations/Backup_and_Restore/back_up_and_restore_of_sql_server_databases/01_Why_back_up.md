---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/back_up_and_restore_of_sql_server_databases/01_Why_back_up"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-and-restore-of-sql-server-databases"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Back up and restore SQL Server databases - Why back up?

[← overview](<_index.md>) · [Glossary of backup terms →](<02_Glossary_of_backup_terms.md>) · section 1/11 of [Back up and restore SQL Server databases](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/11)** - This article describes the benefits of backing up SQL Server databases and introduces backup and restore strategies and security considerations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-and-restore-of-sql-server-databases](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-and-restore-of-sql-server-databases); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Backing up your SQL Server databases, running test restore procedures on your backups, and storing copies of backups in a safe, off-site location protects you from potentially catastrophic data loss. **Backing up is the only way to protect your data.**

  With valid backups of a database, you can recover your data from many failures, such as:

  - Media failure.

  - User errors, for example, dropping a table by mistake.

  - Hardware failures, for example, a damaged disk drive or permanent loss of a server.

  - Natural disasters. By using SQL Server Backup to Azure Blob Storage, you can create an off-site backup in a different region from your on-premises location, to use if a natural disaster affects your on-premises location.

- Additionally, backups of a database are useful for routine administrative purposes, such as copying a database from one server to another, setting up Always On availability groups or database mirroring, and archiving.
