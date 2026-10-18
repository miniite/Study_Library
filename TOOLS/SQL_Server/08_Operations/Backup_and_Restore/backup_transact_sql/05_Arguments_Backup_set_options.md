---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/backup_transact_sql/05_Arguments_Backup_set_options"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# BACKUP (Transact-SQL) - Arguments - Backup set options

[← Arguments - WITH options](<04_Arguments_WITH_options.md>) · [Arguments - Media set options →](<06_Arguments_Media_set_options.md>) · section 5/23 of [BACKUP (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/23)** - BACKUP (Transact-SQL) backs up a SQL database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These options operate on the backup set that is created by this backup operation.

> **Note**
> To specify a backup set for a restore operation, use the `FILE = <backup_set_file_number>` option. For more information about how to specify a backup set, see "Specifying a Backup Set" in [RESTORE Arguments](https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-arguments-transact-sql).

#### COPY_ONLY

Specifies that the backup is a *copy-only backup*, which doesn't affect the normal sequence of backups. A copy-only backup is created independently of your regularly scheduled, conventional backups. A copy-only backup doesn't affect your overall backup and restore procedures for the database.

Copy-only backups should be used in situations in which a backup is taken for a special purpose, such as backing up the log before an online file restore. Typically, a copy-only log backup is used once and then deleted.

- When used with `BACKUP DATABASE`, the `COPY_ONLY` option creates a full backup that can't serve as a differential base. The differential bitmap isn't updated, and differential backups behave as if the copy-only backup doesn't exist. Subsequent differential backups use the most recent conventional full backup as their base.

  > **Important**
  > If `DIFFERENTIAL` and `COPY_ONLY` are used together, `COPY_ONLY` is ignored, and a differential backup is created.

- When used with `BACKUP LOG`, the `COPY_ONLY` option creates a *copy-only log backup*, which doesn't truncate the transaction log. The copy-only log backup has no effect on the log chain, and other log backups behave as if the copy-only backup doesn't exist.

For more information, see [Copy-only backups](<../copy_only_backups_sql_server.md>).

<a id="compression"></a>

#### [ COMPRESSION [ ( ALGORITHM = { MS_XPRESS | ZSTD | accelerator_algorithm } [ , LEVEL = { LOW | MEDIUM | HIGH } ] ) ] | NO_COMPRESSION ]

Specifies whether [backup compression](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/backup-compression-sql-server) is performed on this backup, overriding the server-level default.

At installation, the default behavior is no backup compression. But this default can be changed by setting the [backup compression default](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/view-or-configure-the-backup-compression-default-server-configuration-option) server configuration option. For information about viewing the current value of this option, see [View or change server properties (SQL Server)](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/view-or-change-server-properties-sql-server).

For information about using backup compression with [Transparent data encryption (TDE)](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/transparent-data-encryption) enabled databases, see the [Remarks](#remarks) section.

The ZSTD compression algorithm is available starting with SQL Server 2025 (17.x).

- COMPRESSION

  Explicitly enables backup compression.

- NO_COMPRESSION

  Explicitly disables backup compression.

- LEVEL

  **Applies to:** SQL Server 2022 (16.x) and later versions.

  This is an optional parameter that specifies the compression level. Affects `ALGORITHM = MS_EXPRESS`, and, starting with SQL Server 2025 (17.x), `ALGORITHM = ZSTD`.

  Acceptable values are:

  - `LOW` (default)
  - `MEDIUM`
  - `HIGH`

- ALGORITHM

  **Applies to:** SQL Server 2022 (16.x) and later versions.

  `ZSTD` and `MS_EXPRESS` are software-level algorithms. `QAT_DEFLATE` is hardware-based algorithm requiring Intel&reg; QuickAssist Technology (QAT) for SQL Server. The default is `MS_XPRESS`.

  To use the ZSTD compression algorithm introduced in SQL Server 2025 (17.x):

  ```sql
  BACKUP DATABASE <database_name> TO DISK WITH COMPRESSION (ALGORITHM = ZSTD, LEVEL = MEDIUM)
  ```

  If you have configured [Integrated acceleration and offloading](https://learn.microsoft.com/en-us/sql/relational-databases/integrated-acceleration/overview), you can use an accelerator provided by the solution. For example, if you have configured [Configure integrated acceleration and offloading](https://learn.microsoft.com/en-us/sql/relational-databases/integrated-acceleration/use-integrated-acceleration-and-offloading), the following example completes the backup with the accelerator solution, with QATzip library using `QZ_DEFLATE` with the compression level 1.

  ```sql
  BACKUP DATABASE <database_name> TO DISK WITH COMPRESSION (ALGORITHM = QAT_DEFLATE)
  ```

  Sample behaviors:

  | Backup statement | Outcome |
  | --- | --- |
  | `BACKUP DATABASE *database_name* TO {DISK | TAPE | URL} WITH NO_COMPRESSION` | Backup without any compression |
  | `BACKUP DATABASE *database_name* TO {DISK | TAPE | URL} WITH COMPRESSION` | Backup with compression using the algorithm specified by the server option `backup compression algorithm` (default `MS_XPRESS`) |
  | `BACKUP DATABASE *database_name* TO {DISK | TAPE | URL} WITH COMPRESSION (ALGORITHM = MS_XPRESS)` | Backup with compression using `MS_XPRESS` algorithm |
  | `BACKUP DATABASE *database_name* TO {DISK | TAPE | URL} WITH COMPRESSION (ALGORITHM = ZSTD)` | Backup with compression using ZSTD algorithm. |
  | `BACKUP DATABASE *database_name* TO {DISK | TAPE | URL} WITH COMPRESSION (ALGORITHM = ZSTD, LEVEL = HIGH)` | Backup with compression using ZSTD algorithm with compression level `HIGH`. |

#### DESCRIPTION = { '*text*' | *@text_variable* }

Specifies the free-form text describing the backup set. The string can have a maximum of 255 characters.

#### NAME = { *backup_set_name* | *@backup_set_var* }

Specifies the name of the backup set. Names can have a maximum of 128 characters. If `NAME` isn't specified, it's blank.

#### { EXPIREDATE = '*date*' | RETAINDAYS = *days* }

Specifies when the backup set for this backup can be overwritten. If these options are both used, `RETAINDAYS` takes precedence over `EXPIREDATE`.

If neither option is specified, the expiration date is determined by the `media retention` configuration setting. For more information, see [Server configuration options](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/server-configuration-options-sql-server).

> **Important**
> These options only prevent SQL Server from overwriting a file. Tapes can be erased using other methods, and disk files can be deleted through the operating system. For more information about expiration verification, see `SKIP` and FORMAT in this article.

- `EXPIREDATE` = { '*date*' | *@date_var* }

  Specifies when the backup set expires and can be overwritten. If supplied as a variable (*@date_var*), this date must follow the configured system **datetime** format and be specified as one of the following:

  - A string constant (*@date_var*  =  date)
  - A variable of character string data type (except for the **ntext** or **text** data types)
  - A **smalldatetime**
  - A **datetime** variable

  For example:

  - `'Dec 31, 2020 11:59 PM'`
  - `'1/1/2021'`

  For information about how to specify **datetime** values, see [Date and time types](https://learn.microsoft.com/en-us/sql/t-sql/data-types/date-and-time-types).

  > **Note**
  > To ignore the expiration date, use the `SKIP` option.

- `RETAINDAYS` = { *days* | *@days_var* }

  Specifies the number of days that must elapse before this backup media set can be overwritten. If supplied as a variable (*@days_var*), it must be specified as an integer.

#### { METADATA_ONLY | SNAPSHOT }

**Applies to:** SQL Server 2022 (16.x) and later versions.

`METADATA_ONLY` and `SNAPSHOT` are synonyms.
