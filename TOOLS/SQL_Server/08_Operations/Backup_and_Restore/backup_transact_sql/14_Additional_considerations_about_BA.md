---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/backup_transact_sql/14_Additional_considerations_about_BA"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# BACKUP (Transact-SQL) - Additional considerations about BACKUP options

[← About working with SQL Server backups](<13_About_working_with_SQL_Server_back.md>) · [Remarks →](<15_Remarks.md>) · section 14/23 of [BACKUP (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/23)** - BACKUP (Transact-SQL) backs up a SQL database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

<a id="Interactions_SKIP_etc"></a>

### Interaction of SKIP, NOSKIP, INIT, and NOINIT

This table describes interactions between the { `NOINIT` | `INIT` } and { `NOSKIP` | `SKIP` } options.

> **Note**
> If the tape media is empty or the disk backup file doesn't exist, all these interactions write a media header and proceed. If the media isn't empty and lacks a valid media header, these operations give feedback stating that this isn't valid MTF media, and they terminate the backup operation.

| Skip option | `NOINIT` | `INIT` |
| --- | --- | --- |
| `NOSKIP` | If the volume contains a valid media header, verifies that the media name matches the given `MEDIANAME`, if any. If it matches, appends the backup set, preserving all existing backup sets.<br />If the volume doesn't contain a valid media header, an error occurs. | If the volume contains a valid media header, performs the following checks:<br /><ul><li>If `MEDIANAME` was specified, verifies that the given media name matches the media header's media name. <sup>1</sup> </li><li>Verifies that there are no unexpired backup sets already on the media. If there are, terminates the backup.</li></ul><br />If these checks pass, overwrites any backup sets on the media, preserving only the media header.<br />If the volume doesn't contain a valid media header, generates one with using specified `MEDIANAME` and `MEDIADESCRIPTION`, if any. |
| `SKIP` | If the volume contains a valid media header, appends the backup set, preserving all existing backup sets. | If the volume contains a valid <sup>2</sup> media header, overwrites any backup sets on the media, preserving only the media header.<br />If the media is empty, generates a media header using the specified `MEDIANAME` and `MEDIADESCRIPTION`, if any. |

<sup>1</sup> The user must belong to the appropriate fixed database or server roles to perform a backup operation.

<sup>2</sup> Validity includes the MTF version number and other header information. If the version specified is unsupported or an unexpected value, an error occurs.

## Compatibility

> **Caution**
> Backups that are created by more recent version of SQL Server can't be restored in earlier versions of SQL Server.

`BACKUP` supports the `RESTART` option to provide backward compatibility with earlier versions of SQL Server. But `RESTART` has no effect.
