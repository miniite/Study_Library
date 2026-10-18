---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/backup_transact_sql/07_Arguments_Data_transfer_options"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# BACKUP (Transact-SQL) - Arguments - Data transfer options

[← Arguments - Media set options](<06_Arguments_Media_set_options.md>) · [Arguments - Error management options →](<08_Arguments_Error_management_options.md>) · section 7/23 of [BACKUP (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/23)** - BACKUP (Transact-SQL) backs up a SQL database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### BUFFERCOUNT = { *buffercount* | *@buffercount_variable* }

Specifies the total number of I/O buffers to be used for the backup operation. You can specify any positive integer; however, large numbers of buffers might cause "out of memory" errors because of inadequate virtual address space in the Sqlservr.exe process.

The total space used by the buffers is determined by: `BUFFERCOUNT * MAXTRANSFERSIZE`.

Increasing `BUFFERCOUNT` can significantly reduce backup time at the cost of higher memory usage.

> **Note**
> For important information about using the `BUFFERCOUNT` option, see the [Incorrect BufferCount data transfer option can lead to OOM condition](https://learn.microsoft.com/en-us/archive/blogs/sqlserverfaq/incorrect-buffercount-data-transfer-option-can-lead-to-oom-condition) blog.

#### MAXTRANSFERSIZE = { *maxtransfersize* | *@maxtransfersize_variable* }

Specifies the largest unit of transfer in bytes to be used between SQL Server and the backup media. The possible values are multiples of 65536 bytes (64 KB) ranging up to 4,194,304 bytes (4 MB). In a specific case of backup to URL to S3-compatible object storage, `MAXTRANSFERSIZE` is 10 MB. For more information, see [Remarks](#remarks).

When creating backups by using the SQL Writer Service, if the database has configured [FILESTREAM (SQL Server)](<../../FILESTREAM_FileTable_and_BLOB/filestream_sql_server/_index.md>), or includes [memory optimized filegroups](<../../../01_Architecture_and_Storage/In-Memory_OLTP/the_memory_optimized_filegroup.md>), then the `MAXTRANSFERSIZE` at the time of a restore should be greater than or equal to the `MAXTRANSFERSIZE` that was used when the backup was created.

| Command | SQL Server 2022 and later versions |
|:--|:--|:--|:--|
| BACKUP TO URL - Azure | Default 1 MB, Max 20 MB | 
| BACKUP TO URL - S3 | Default 10 MB, Max 20 MB | 
| BACKUP TO DISK | Default is 1 MB, Max 4 MB |
| BACKUP TO TAPE/VDI | Default 64 KB, Max 4 MB |

For [Transparent data encryption (TDE)](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/transparent-data-encryption) enabled databases with a single data file, the default `MAXTRANSFERSIZE` is 65536 (64 KB). For non-TDE encrypted databases, the default `MAXTRANSFERSIZE` is 1048576 (1 MB) when using backup to `DISK`, and 65536 (64 KB) when using VDI or `TAPE`. For more information about using backup compression with TDE encrypted databases, see the [Remarks](#remarks) section.
