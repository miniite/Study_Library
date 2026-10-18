---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/backup_transact_sql/11_Arguments_Tape_options"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# BACKUP (Transact-SQL) - Arguments - Tape options

[← Arguments - Monitoring options](<10_Arguments_Monitoring_options.md>) · [Arguments - Log-specific options →](<12_Arguments_Log_specific_options.md>) · section 11/23 of [BACKUP (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/23)** - BACKUP (Transact-SQL) backs up a SQL database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These options are used only for `TAPE` devices. If a nontape device is being used, these options are ignored.

#### { REWIND | NOREWIND }

- REWIND

  Specifies that SQL Server releases and rewinds the tape. `REWIND` is the default.

- NOREWIND

  Specifies that SQL Server keeps the tape open after the backup operation. You can use this option to help improve performance when performing multiple backup operations to a tape.

  `NOREWIND` implies `NOUNLOAD`, and these options are incompatible within a single `BACKUP` statement.

  > **Note**
  > If you use `NOREWIND`, the instance of SQL Server retains ownership of the tape drive until a `BACKUP` or `RESTORE` statement that is running in the same process uses either the `REWIND` or `UNLOAD` option, or the server instance is shut down. Keeping the tape open prevents other processes from accessing the tape. For information about how to display a list of open tapes and to close an open tape, see [Backup Devices (SQL Server)](<../backup_devices_sql_server/_index.md>).

#### { UNLOAD | NOUNLOAD }

> **Note**
> `UNLOAD` and `NOUNLOAD` are session settings that persist for the life of the session or until it's reset by specifying the alternative.

- UNLOAD

  Specifies that the tape is automatically rewound and unloaded when the backup is finished. `UNLOAD` is the default when a session begins.

- NOUNLOAD

  Specifies that after the `BACKUP` operation the tape remains loaded on the tape drive.

> **Note**
> For a backup to a tape backup device, the `BLOCKSIZE` option to affect the performance of the backup operation. This option typically affects performance only when writing to tape devices.
