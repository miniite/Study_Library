---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/restore_statements_transact_sql/09_Revert_a_database_to_a_database_sn"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# RESTORE Statements (Transact-SQL) - Revert a database to a database snapshot

[← REPLACE option impact](<08_REPLACE_option_impact.md>) · [Security →](<10_Security.md>) · section 9/16 of [RESTORE Statements (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/16)** - RESTORE Statements restore SQL database backups taken using the BACKUP command.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A *revert database operation* (specified using the DATABASE_SNAPSHOT option) takes a full source database back in time by reverting it to the time of a database snapshot, that is, overwriting the source database with data from the point in time maintained in the specified database snapshot. Only the snapshot to which you are reverting can currently exist. The revert operation then rebuilds the log (therefore, you cannot later roll forward a reverted database to the point of user error).

Data loss is confined to updates to the database since the snapshot's creation. The metadata of a reverted database is the same as the metadata at the time of snapshot creation. However, reverting to a snapshot drops all the full-text catalogs.

Reverting from a database snapshot is not intended for media recovery. Unlike a regular backup set, the database snapshot is an incomplete copy of the database files. If either the database or the database snapshot is corrupted, reverting from a snapshot is likely to be impossible. Furthermore, even when possible, reverting in the event of corruption is unlikely to correct the problem.

### Restrictions on reverting

Reverting is unsupported under the following conditions:

- The source database contains any read-only or compressed filegroups.
- Any files are offline that were online when the snapshot was created.
- More than one snapshot of the database currently exists.

For more information, see [Revert a Database to a Database Snapshot](https://learn.microsoft.com/en-us/sql/relational-databases/databases/revert-a-database-to-a-database-snapshot).
