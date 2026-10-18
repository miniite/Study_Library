---
id: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration/create_database_transact_sql/03_Arguments"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE DATABASE - Arguments

[← Syntax](<02_Syntax.md>) · [Remarks →](<04_Remarks.md>) · section 3/20 of [CREATE DATABASE](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/20)** - Create database syntax for SQL Server and all SQL Database Engine platforms.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### *database_name*

The name of the new database. Database names must be unique within an instance of SQL Server and comply with the rules for [identifiers](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-identifiers).

*database_name* can be a maximum of 128 characters, unless a logical name isn't specified for the log file. If a logical log file name isn't specified, SQL Server generates the *logical_file_name* and the *os_file_name* for the log by appending a suffix to *database_name*. This limits *database_name* to 123 characters so that the generated logical file name is no more than 128 characters.

If data file name isn't specified, SQL Server uses *database_name* as both the *logical_file_name* and as the *os_file_name*. The default path is obtained from the registry. The default path can be changed in the **Server Properties (Database Settings Page)** in Management Studio. Changing the default path requires restarting SQL Server.

#### CONTAINMENT = { NONE | PARTIAL }

**Applies to**: SQL Server 2012 (11.x) and later versions

Specifies the containment status of the database.

- `NONE` = non-contained database.
- `PARTIAL` = partially contained database.

#### ON

Specifies that the disk files used to store the data sections of the database, data files, are explicitly defined. `ON` is required when followed by a comma-separated list of `<filespec>` items that define the data files for the primary filegroup. The list of files in the primary filegroup can be followed by an optional, comma-separated list of `<filegroup>` items that define user filegroups and their files.

#### PRIMARY

Specifies that the associated `<filespec>` list defines the primary file. The first file specified in the `<filespec>` entry in the primary filegroup becomes the primary file. A database can have only one primary file. For more information, see [Database files and filegroups](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-files-and-filegroups).

If `PRIMARY` isn't specified, the first file listed in the `CREATE DATABASE` statement becomes the primary file.

#### LOG ON

Specifies that the disk files used to store the database log, log files, are explicitly defined. `LOG ON` is followed by a comma-separated list of `<filespec>` items that define the log files. If `LOG ON` isn't specified, one log file is automatically created, which has a size that is 25 percent of the sum of the sizes of all the data files for the database, or 512 KB, whichever is larger. This file is placed in the default log-file location. For information about this location, see [View or change the default locations for data and log files](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/view-or-change-the-default-locations-for-data-and-log-files).

`LOG ON` can't be specified on a database snapshot.

#### COLLATE *collation_name*

Specifies the default collation for the database. Collation name can be either a Windows collation name or a SQL collation name. If not specified, the database is assigned the default collation of the instance of SQL Server. A collation name can't be specified on a database snapshot.

A collation name can't be specified with the `FOR ATTACH` or `FOR ATTACH_REBUILD_LOG` clauses. For information about how to change the collation of an attached database, see [Set or change the database collation](https://learn.microsoft.com/en-us/sql/relational-databases/collations/set-or-change-the-database-collation).

For more information about the Windows and SQL collation names, see [COLLATE](https://learn.microsoft.com/en-us/sql/t-sql/statements/collations).

> **Note**
> Contained databases are collated differently than non-contained databases. For more information, see [Contained database collations](https://learn.microsoft.com/en-us/sql/relational-databases/databases/contained-database-collations).

#### WITH \<option>

#### <filestream_option>

- NON_TRANSACTED_ACCESS = { OFF | READ_ONLY | FULL }

  **Applies to**: SQL Server 2012 (11.x) and later versions

  Specifies the level of non-transactional FILESTREAM access to the database.

  | Value | Description |
  | --- | --- |
  | `OFF` | Non-transactional access is disabled. |
  | `READONLY` | FILESTREAM data in this database can be read by non-transactional processes. |
  | `FULL` | Full non-transactional access to FILESTREAM FileTables is enabled. |

- DIRECTORY_NAME = \<directory_name>

  **Applies to**: SQL Server 2012 (11.x) and later versions

  A windows-compatible directory name. This name should be unique among all the Database_Directory names in the SQL Server instance. Uniqueness comparison is case-insensitive, regardless of SQL Server collation settings. This option should be set before you create a FileTable in this database.

  The following options are allowable only when `CONTAINMENT` has been set to `PARTIAL`. If `CONTAINMENT` is set to `NONE`, errors occur.

#### DEFAULT_FULLTEXT_LANGUAGE = \<lcid> | \<language name> | \<language alias>

**Applies to**: SQL Server 2012 (11.x) and later versions

See [Server configuration: default full-text language](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-the-default-full-text-language-server-configuration-option) for a full description of this option.

#### DEFAULT_LANGUAGE = \<lcid> | \<language name> | \<language alias>

**Applies to**: SQL Server 2012 (11.x) and later versions

See [Server configuration: default language](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-the-default-language-server-configuration-option) for a full description of this option.

#### NESTED_TRIGGERS = { OFF | ON }

**Applies to**: SQL Server 2012 (11.x) and later versions

See [Server configuration: nested triggers](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-the-nested-triggers-server-configuration-option) for a full description of this option.

#### TRANSFORM_NOISE_WORDS = { OFF | ON }

**Applies to**: SQL Server 2012 (11.x) and later versions

See [Server configuration: transform noise words](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/transform-noise-words-server-configuration-option) for a full description of this option.

#### TWO_DIGIT_YEAR_CUTOFF = { 2049 | <any year between 1753 and 9999> }

Four digits representing a year. 2049 is the default value. See [Server configuration: two digit year cutoff](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-the-two-digit-year-cutoff-server-configuration-option) for a full description of this option.

#### DB_CHAINING { OFF | ON }

When `ON` is specified, the database can be the source or target of a cross-database ownership chain.

When `OFF`, the database can't participate in cross-database ownership chaining. The default is `OFF`.

> **Important**
> The instance of SQL Server recognizes this setting when the cross database ownership chaining server option is 0 (`OFF`). When cross-database ownership chaining is 1 (`ON`), all user databases can participate in cross-database ownership chains, regardless of the value of this option. This option is set by using [sp_configure](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-configure-transact-sql).

#### TRUSTWORTHY { OFF | ON }

When `ON` is specified, database modules (for example, views, user-defined functions, or stored procedures) that use an impersonation context can access resources outside the database.

When `OFF`, database modules in an impersonation context can't access resources outside the database. The default is `OFF`.

`TRUSTWORTHY` is set to `OFF` whenever the database is attached.

#### PERSISTENT_LOG_BUFFER = ON ( DIRECTORY_NAME = '*directory_name*' )

**Applies to**: SQL Server 2017 (14.x) and later versions

When this option is specified, the transaction log buffer is created on a volume that is located on a disk device backed by Storage Class Memory (NVDIMM-N nonvolatile storage), also known as a persistent log buffer. For more information, see [Transaction Commit latency acceleration using Storage Class Memory](https://learn.microsoft.com/en-us/archive/blogs/sqlserverstorageengine/transaction-commit-latency-acceleration-using-storage-class-memory-in-windows-server-2016sql-server-2016-sp1) and [Add persistent log buffer to a database](https://learn.microsoft.com/en-us/sql/relational-databases/databases/add-persisted-log-buffer).

#### LEDGER = { ON | OFF }

When set to `ON`, it creates a ledger database, in which the integrity of all user data is protected. Only ledger tables can be created in a ledger database. The default is `OFF`. The value of the `LEDGER` option can't be changed once the database is created. For more information, see [Configure a ledger database](https://learn.microsoft.com/en-us/sql/relational-databases/security/ledger/ledger-how-to-configure-ledger-database).

#### CREATE DATABASE ... FOR ATTACH [ WITH \<attach_database_option> ]

Specifies that the database is created by [attaching](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-detach-and-attach-sql-server) an existing set of operating system files. There must be a `<filespec>` entry that specifies the primary file. The only other `<filespec>` entries required are those for any files that have a different path from when the database was first created or last attached. A `<filespec>` entry must be specified for these files.

`FOR ATTACH` requires:

- All data files (MDF and NDF) must be available.
- If multiple log files exist, they must all be available.

If a read/write database has a single log file that is currently unavailable, and if the database was shut down with no users or open transactions before the `ATTACH` operation, `FOR ATTACH` automatically rebuilds the log file and updates the primary file. In contrast, for a read-only database, the log can't be rebuilt because the primary file can't be updated. Therefore, when you attach a read-only database with a log that is unavailable, you must provide the log files, or the files in the `FOR ATTACH` clause.

> **Note**
> A database created by a more recent version of SQL Server can't be attached in earlier versions.

In SQL Server, any full-text files that are part of the database that is being attached are attached with the database. To specify a new path of the full-text catalog, specify the new location without the full-text operating system file name. For more information, see [Examples](#examples).

Attaching a database that contains a FILESTREAM option of "Directory name" prompts SQL Server to verify that the `Database_Directory` name is unique. If it's not, the `ATTACH` operation fails with the error, `FILESTREAM Database_Directory name is not unique in this SQL Server instance`. To avoid this error, the optional parameter, *directory_name*, should be passed in to this operation.

`FOR ATTACH` can't be specified on a database snapshot.

`FOR ATTACH` can specify the `RESTRICTED_USER` option. `RESTRICTED_USER` allows for only members of the **db_owner** fixed database role and **dbcreator** and **sysadmin** fixed server roles to connect to the database, but doesn't limit their number. Attempts by unqualified users are refused.

#### \<service_broker_option>

If the database uses Service Broker, use the `WITH <service_broker_option>` in your `FOR ATTACH` clause:

Controls Service Broker message delivery and the Service Broker identifier for the database. Service Broker options can only be specified when the `FOR ATTACH` clause is used.

#### ENABLE_BROKER

Specifies that Service Broker is enabled for the specified database. That is, message delivery is started, and `is_broker_enabled` is set to true in the `sys.databases` catalog view. The database retains the existing Service Broker identifier.

#### NEW_BROKER

Creates a new `service_broker_guid` value in both `sys.databases` and the restored database. Ends all conversation endpoints with cleanup. The broker is enabled, but no message is sent to the remote conversation endpoints. Any route that references the old Service Broker identifier must be re-created with the new identifier.

#### ERROR_BROKER_CONVERSATIONS

Ends all conversations with an error stating that the database is attached or restored. The broker is disabled until this operation is completed and then enabled. The database retains the existing Service Broker identifier.

When you attach a replicated database that was copied instead of being detached, consider:

- If you attach the database to the same server instance and version as the original database, no additional steps are required.
- If you attach the database to the same server instance but with an upgraded version, you must execute [sp_vupgrade_replication](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-vupgrade-replication-transact-sql) to upgrade replication after the attach operation is complete.
- If you attach the database to a different server instance, regardless of version, you must execute [sp_removedbreplication](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-removedbreplication-transact-sql) to remove replication after the attach operation is complete.

> **Note**
> Attach works with the **vardecimal** storage format, but the SQL Server Database Engine must be upgraded to at least SQL Server 2005 (9.x) SP2. You can't attach a database using **vardecimal** storage format to an earlier version of SQL Server. For more information about the **vardecimal** storage format, see [Data compression](https://learn.microsoft.com/en-us/sql/relational-databases/data-compression/data-compression).

When a database is first attached or restored to a new instance of SQL Server, a copy of the database master key (encrypted by the service master key) isn't yet stored in the server. You must use the `OPEN MASTER KEY` statement to decrypt the database master key (DMK). Once the DMK has been decrypted, you have the option of enabling automatic decryption in the future by using the `ALTER MASTER KEY REGENERATE` statement to provision the server with a copy of the DMK, encrypted with the service master key (SMK). When a database has been upgraded from an earlier version, the DMK should be regenerated to use the newer AES algorithm. For more information about regenerating the DMK, see [ALTER MASTER KEY](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-master-key-transact-sql). The time required to regenerate the DMK key to upgrade to AES depends upon the number of objects protected by the DMK. Regenerating the DMK key to upgrade to AES is only necessary once, and has no effect on future regenerations as part of a key rotation strategy. For information about how to upgrade a database by using attach, see [Upgrade a database using detach and attach](https://learn.microsoft.com/en-us/sql/relational-databases/databases/upgrade-a-database-using-detach-and-attach-transact-sql).

> **Important**
> We recommend that you don't attach databases from unknown or untrusted sources. Such databases could contain malicious code that might execute unintended Transact-SQL code or cause errors by modifying the schema or the physical database structure. Before you use a database from an unknown or untrusted source, run [DBCC CHECKDB](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-checkdb-transact-sql) on the database on a nonproduction server, and also examine the code, such as stored procedures or other user-defined code, in the database.

> **Note**
> The `TRUSTWORTHY` and `DB_CHAINING` options have no effect when attaching a database.

#### FOR ATTACH_REBUILD_LOG

Specifies that the database is created by attaching an existing set of operating system files. This option is limited to read/write databases. There must be a `<filespec>` entry specifying the primary file. If one or more transaction log files are missing, the log file is rebuilt. The ATTACH_REBUILD_LOG automatically creates a new, 1-MB log file. This file is placed in the default log-file location. For information about this location, see [View or change the default locations for data and log files](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/view-or-change-the-default-locations-for-data-and-log-files).

> **Note**
> If the log files are available, the Database Engine uses those files instead of rebuilding the log files.

`FOR ATTACH_REBUILD_LOG` requires the following conditions:

- A clean shutdown of the database.
- All data files (MDF and NDF) must be available.

> **Important**
> This operation breaks the log backup chain. We recommend that you take a full database backup immediately after the operation is completed. For more information, see [BACKUP](<../../Backup_and_Restore/backup_transact_sql/_index.md>).

Typically, `FOR ATTACH_REBUILD_LOG` is used when you copy a read/write database with a large log to another server where the copy will be used mostly, or only, for read operations, and therefore requires less log space than the original database.

`FOR ATTACH_REBUILD_LOG` can't be specified on a database snapshot.

For more information about attaching and detaching databases, see [Database detach and attach (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-detach-and-attach-sql-server).

#### \<filespec>

Controls the file properties.

#### NAME *logical_file_name*

Specifies the logical name for the file. `NAME` is required when `FILENAME` is specified, except when specifying one of the `FOR ATTACH` clauses. A `FILESTREAM` filegroup can't be named `PRIMARY`.

- *logical_file_name*

  The logical name used in SQL Server when referencing the file. *Logical_file_name* must be unique in the database and comply with the rules for [identifiers](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-identifiers). The name can be a character or Unicode constant, or a regular or delimited identifier.

#### FILENAME { '*os_file_name*' | '*filestream_path*' }

Specifies the operating system (physical) file name.

- *os_file_name*

  The path and file name used by the operating system when you create the file. The file must reside on one of the following devices: the local server on which SQL Server is installed, a Storage Area Network [SAN], or an iSCSI-based network. The specified path must exist before executing the `CREATE DATABASE` statement. For more information, see [Database Files and Filegroups](#database-files-and-filegroups) later in this article.

  `SIZE`, `MAXSIZE`, and `FILEGROWTH` parameters can be set when a UNC path is specified for the file.

  If the file is on a raw partition, *os_file_name* must specify only the drive letter of an existing raw partition. Only one data file can be created on each raw partition.

  > **Note**
  > Raw partitions aren't supported in SQL Server 2014 (12.x) and later versions.

  Data files shouldn't be put on compressed file systems unless the files are read-only secondary files, or the database is read-only. Log files should never be put on compressed file systems.

- *filestream_path*

  For a FILESTREAM filegroup, `FILENAME` refers to a path where FILESTREAM data will be stored. The path up to the last folder must exist, and the last folder must not exist. For example, if you specify the path `C:\MyFiles\MyFilestreamData`, `C:\MyFiles` must exist before you run `ALTER DATABASE`, but the `MyFilestreamData` folder must not exist.

  The filegroup and file (`<filespec>`) must be created in the same statement.

  The `SIZE` and `FILEGROWTH` properties don't apply to a FILESTREAM filegroup.

#### SIZE *size*

Specifies the size of the file.

`SIZE` can't be specified when the *os_file_name* is specified as a UNC path. `SIZE` doesn't apply to a FILESTREAM filegroup.

- *size*

  The initial size of the file.

  When *size* isn't supplied for the primary file, the Database Engine uses the size of the primary file in the `model` database. The default size of the `model` database is 8 MB (beginning with SQL Server 2016 (13.x)) or 1 MB (for earlier versions). When a secondary data file or log file is specified, but *size* isn't specified for the file, the Database Engine makes the file 8 MB (beginning with SQL Server 2016 (13.x)) or 1 MB (for earlier versions). The size specified for the primary file must be at least as large as the primary file of the `model` database.

  The kilobyte (KB), megabyte (MB), gigabyte (GB), or terabyte (TB) suffixes can be used. The default is MB. Specify a whole number. Don't include a decimal. *size* is an integer value. For values greater than 2,147,483,647, use larger units.

#### MAXSIZE *max_size*

Specifies the maximum size to which the file can grow. `MAXSIZE` can't be specified when the *os_file_name* is specified as a UNC path.

- *max_size*

  The maximum file size. The KB, MB, GB, and TB suffixes can be used. The default is MB. Specify a whole number. Don't include a decimal. If *max_size* isn't specified, the file grows until the disk is full. *Max_size* is an integer value. For values greater than 2147483647, use larger units.

- UNLIMITED

  Specifies that the file grows until the disk is full. In SQL Server, a log file specified with unlimited growth has a maximum size of 2 TB, and a data file has a maximum size of 16 TB.

  > **Note**
  > There's no maximum size when this option is specified for a FILESTREAM container. It continues to grow until the disk is full.

#### FILEGROWTH *growth_increment*

Specifies the automatic growth increment of the file. The `FILEGROWTH` setting for a file can't exceed the `MAXSIZE` setting. `FILEGROWTH` can't be specified when the *os_file_name* is specified as a UNC path. `FILEGROWTH` doesn't apply to a FILESTREAM filegroup.

- *growth_increment*

  The amount of space added to the file every time that new space is required.

  The value can be specified in `KB`, `MB`, `GB`, `TB`, or percent (`%`). If a number is specified without a `KB`, `MB`, or `%` suffix, the default is `MB`. When `%` is specified, the growth increment size is the specified percentage of the size of the file at the time the increment occurs. The size specified is rounded to the nearest 64 KB, and the minimum value is 64 KB.

  A value of 0 indicates that automatic growth is off and no additional space is allowed.

  If `FILEGROWTH` isn't specified, the default values are:

  | Version | Default values |
  | --- | --- |
  | Beginning SQL Server 2016 (13.x) | Data 64 MB. Log files 64 MB. |
  | Beginning SQL Server 2005 (9.x) | Data 1 MB. Log files 10%. |
  | Before SQL Server 2005 (9.x) | Data 10%. Log files 10%. |

#### \<filegroup>

Controls the filegroup properties. Filegroup can't be specified on a database snapshot.

#### FILEGROUP *filegroup_name*

The logical name of the filegroup.

- *filegroup_name*

  *filegroup_name* must be unique in the database and can't be the system-provided names `PRIMARY` and `PRIMARY_LOG`. The name can be a character or Unicode constant, or a regular or delimited identifier. The name must comply with the rules for [identifiers](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-identifiers).

- CONTAINS FILESTREAM

  Specifies that the filegroup stores FILESTREAM binary large objects (BLOBs) in the file system.

- DEFAULT

  Specifies the named filegroup is the default filegroup in the database.

- CONTAINS MEMORY_OPTIMIZED_DATA

  **Applies to**: SQL Server 2014 (12.x) and later versions

  Specifies that the filegroup stores memory_optimized data in the file system. For more information, see [In-Memory OLTP overview and usage scenarios](<../../../01_Architecture_and_Storage/In-Memory_OLTP/overview_and_usage_scenarios/_index.md>). Only one `MEMORY_OPTIMIZED_DATA` filegroup is allowed per database. For code samples that create a filegroup to store memory-optimized data, see [Creating a Memory-Optimized Table and a Natively Compiled Stored Procedure](<../../../01_Architecture_and_Storage/In-Memory_OLTP/creating_a_memory_optimized_table_and_a_nativ/_index.md>).

#### *database_snapshot_name*

The name of the new database snapshot. Database snapshot names must be unique within an instance of SQL Server and comply with the rules for identifiers. *database_snapshot_name* can be a maximum of 128 characters.

#### ON ( NAME = *logical_file_name*, FILENAME = '*os_file_name*') [ ,... *n* ]

For creating a database snapshot, specifies a list of files in the source database. For the snapshot to work, all the data files must be specified individually. However, log files aren't allowed for database snapshots. FILESTREAM filegroups aren't supported by database snapshots. If a FILESTREAM data file is included in a `CREATE DATABASE ON` clause, the statement fails and an error is raised.

For descriptions of `NAME` and `FILENAME` and their values, see the descriptions of the equivalent `<filespec>` values.

> **Note**
> When you create a database snapshot, the other `<filespec>` options and the keyword `PRIMARY` are disallowed.

#### AS SNAPSHOT OF *source_database_name*

Specifies that the database being created is a database snapshot of the source database specified by *source_database_name*. The snapshot and source database must be on the same instance.

In SQL Server 2017 (14.x) and earlier versions, the source database for a database snapshot couldn't contain a `MEMORY_OPTIMIZED_DATA` filegroup. Support for in-memory database snapshots was added in SQL Server 2019 (15.x).

For more information, see [Database Snapshots](#database-snapshots).
