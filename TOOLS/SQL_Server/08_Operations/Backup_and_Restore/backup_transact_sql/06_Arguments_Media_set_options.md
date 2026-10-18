---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/backup_transact_sql/06_Arguments_Media_set_options"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# BACKUP (Transact-SQL) - Arguments - Media set options

[← Arguments - Backup set options](<05_Arguments_Backup_set_options.md>) · [Arguments - Data transfer options →](<07_Arguments_Data_transfer_options.md>) · section 6/23 of [BACKUP (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/23)** - BACKUP (Transact-SQL) backs up a SQL database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These options operate on the media set as a whole.

#### { NOINIT | INIT }

Controls whether the backup operation appends to or overwrites the existing backup sets on the backup media. The default is to append to the most recent backup set on the media (`NOINIT`).

> **Note**
> For information about the interactions between { `NOINIT` | `INIT` } and { `NOSKIP` | `SKIP` }, see [Remarks](#remarks) later in this article.

- NOINIT

  Indicates that the backup set is appended to the specified media set, preserving existing backup sets. If a media password is defined for the media set, the password must be supplied. `NOINIT` is the default.

  For more information, see [Media sets, media families, and backup sets (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/media-sets-media-families-and-backup-sets-sql-server).

- INIT

  Specifies that all backup sets should be overwritten, but preserves the media header. If `INIT` is specified, any existing backup set on that device is overwritten, if conditions permit. By default, `BACKUP` checks for the following conditions and doesn't overwrite the backup media if either condition exists:

  - Any backup set hasn't yet expired. For more information, see the `EXPIREDATE` and `RETAINDAYS` options.
  - The backup set name given in the `BACKUP` statement, if provided, doesn't match the name on the backup media. For more information, see the `NAME` option, earlier in this section.

  To override these checks, use the `SKIP` option.

  For more information, see [Media sets, media families, and backup sets (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/media-sets-media-families-and-backup-sets-sql-server).

#### { NOSKIP | SKIP }

Controls whether a backup operation checks the expiration date and time of the backup sets on the media before overwriting them.

> **Note**
> For information about the interactions between { `NOINIT` | `INIT` } and { `NOSKIP` | `SKIP` }, see [Remarks](#remarks) later in this article.

- NOSKIP

  Instructs the `BACKUP` statement to check the expiration date of all backup sets on the media before allowing them to be overwritten. This is the default behavior.

- SKIP

  Disables the checking of backup set expiration and name that is usually performed by the `BACKUP` statement to prevent overwrites of backup sets. For information about the interactions between { `INIT` | `NOINIT` } and { `NOSKIP` | `SKIP` }, see [Remarks](#remarks) later in this article.

  To view the expiration dates of backup sets, query the `expiration_date` column of the [backupset](https://learn.microsoft.com/en-us/sql/relational-databases/system-tables/backupset-transact-sql) history table.

#### { NOFORMAT | FORMAT }

Specifies whether the media header should be written on the volumes used for this backup operation, overwriting any existing media header and backup sets.

- NOFORMAT

  Specifies that the backup operation preserves the existing media header and backup sets on the media volumes used for this backup operation. This is the default behavior.

- FORMAT

  Specifies that a new media set be created. FORMAT causes the backup operation to write a new media header on all media volumes used for the backup operation. The existing contents of the volume become invalid, because any existing media header and backup sets are overwritten.

  > **Important**
  > Use `FORMAT` carefully. Formatting any volume of a media set renders the entire media set unusable. For example, if you initialize a single tape belonging to an existing striped media set, the entire media set is rendered useless.

  Specifying FORMAT implies `SKIP`; `SKIP` doesn't need to be explicitly stated.

#### MEDIADESCRIPTION = { *text* | *@text_variable* }

Specifies the free-form text description, maximum of 255 characters, of the media set.

#### MEDIANAME = { *media_name* | *@media_name_variable* }

Specifies the media name for the entire backup media set. The media name must be no longer than 128 characters. If `MEDIANAME` is specified, it must match the previously specified media name already existing on the backup volumes. If it isn't specified, or if the `SKIP` option is specified, there's no verification check of the media name.

#### BLOCKSIZE = { *blocksize* | *@blocksize_variable* }

Specifies the physical block size, in bytes. The supported sizes are 512, 1024, 2048, 4096, 8192, 16384, 32768, and 65536 (64 KB) bytes. The default is 65536 for tape devices and 512 otherwise. Typically, this option is unnecessary because `BACKUP` automatically selects a block size that is appropriate to the device. Explicitly stating a block size overrides the automatic selection of block size.

If you're taking a backup that you plan to copy onto and restore from a CD-ROM, specify `BLOCKSIZE = 2048`.

> **Note**
> This option typically affects performance only when writing to tape devices.
