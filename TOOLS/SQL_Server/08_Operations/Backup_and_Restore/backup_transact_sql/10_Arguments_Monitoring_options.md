---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/backup_transact_sql/10_Arguments_Monitoring_options"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# BACKUP (Transact-SQL) - Arguments - Monitoring options

[← Arguments - Compatibility options](<09_Arguments_Compatibility_options.md>) · [Arguments - Tape options →](<11_Arguments_Tape_options.md>) · section 10/23 of [BACKUP (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/23)** - BACKUP (Transact-SQL) backs up a SQL database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### STATS [ = *percentage* ]

Displays a message each time another *percentage* completes, and is used to gauge progress. If *percentage* is omitted, SQL Server displays a message after each 10 percent is completed.

The `STATS` option reports the percentage complete as of the threshold for reporting the next interval. This is at approximately the specified percentage; for example, with `STATS = 10`, if the amount completed is 40 percent, the option might display 43 percent. For large backup sets, this isn't a problem, because the percentage complete moves very slowly between completed I/O calls.
