---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/filetable_compatibility_with_other_sql_server/01_Always_On_availability_groups_and"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/filetable-compatibility-with-other-sql-server-features"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# FileTable compatibility with other SQL Server features - Always On availability groups and FileTables

[← overview](<_index.md>) · [Triggers and FileTables →](<02_Triggers_and_FileTables.md>) · section 1/4 of [FileTable compatibility with other SQL Server features](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Find out how FileTables work with other SQL Server features. Read about which features SQL Server supports with FileTables and which constraints it enforces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/filetable-compatibility-with-other-sql-server-features](https://learn.microsoft.com/en-us/sql/relational-databases/blob/filetable-compatibility-with-other-sql-server-features); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When the database that contains FILESTREAM or FileTable data belongs to an Always On availability group:

- FileTable functionality is partially supported by Always On availability groups. After a failover, FileTable data is accessible on the primary replica, but FileTable data isn't accessible on readable secondary replicas.

  > **Note**
  > After a failover all FILESTREAM functionality is supported. FILESTREAM data is accessible on both readable secondary replicas and on the new primary.

- The FILESTREAM and FileTable functions accept or return virtual network names (VNNs) instead of computer names. For more information about these functions, see [FILESTREAM and FileTable Functions (Transact-SQL)](<../../../07_Monitoring_and_Troubleshooting/System_Objects_Reference/filestream_and_filetable_functions_transact_s.md>).

- All access to FILESTREAM or FileTable data through the file system APIs should use VNNs instead of computer names. For more information, see [Use FILESTREAM and FileTable with Always On availability groups](<../../High_Availability/filestream_and_filetable_with_always_on_avail.md>).

## Partition and FileTables

Partitioning isn't supported on FileTables. With the support for multiple FILESTREAM file groups, pure scale-up issues can be handled without having to resort to partitioning  in most scenarios (unlike SQL Server 2008 FILESTREAM).

## Replication and FileTables

Replication and related features (including transactional replication, merge replication, change data capture, and change tracking) aren't supported with FileTables.

## Transaction semantics and FileTables

#### Windows applications

Windows applications don't understand database transactions, so Windows write operations don't provide the ACID properties of a database transaction. Therefore transactional rollbacks and recovery aren't possible with Windows update operations.

#### Transact-SQL applications

For Transact-SQL applications working on the FILESTREAM (file_stream) column in a FileTable, the isolation semantics are the same as with FILESTREAM data type in a regular user table.

## Query notifications and FileTables

The query can't contain reference to the FILESTREAM column in the FileTable, in the WHERE clause or any other part of the query.

## SELECT INTO and FileTables

SELECT INTO statements from a FileTable don't propagate the FileTable semantics on the created destination table (just like FILESTREAM columns in a regular table). All the destination table columns behave just like normal columns. They don't have any FileTable semantics associated with them.
