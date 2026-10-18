---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/filestream_sql_server/02_Access_BLOB_Data_with_Transact_SQL"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/filestream-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# FILESTREAM (SQL Server) - Access BLOB Data with Transact-SQL and File System Streaming Access

[← When to Use FILESTREAM + FILESTREAM Storage](<01_When_to_Use_FILESTREAM_FILESTREAM.md>) · [Recommendations and guidelines for improving FILESTREAM performance →](<03_Recommendations_and_guidelines_for.md>) · section 2/4 of [FILESTREAM (SQL Server)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn about FILESTREAM, a SQL Server feature that stores data in the file system. Read about how it stores, secures, and provides access to data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/filestream-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/blob/filestream-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you store data in a FILESTREAM column, you can access the files by using Transact-SQL transactions or by using Win32 APIs.

### Transact-SQL Access

By using Transact-SQL, you can insert, update, and delete FILESTREAM data:

- You can use an insert operation to prepopulate a FILESTREAM field with a null value, empty value, or relatively short inline data. However, a large amount of data is more efficiently streamed into a file that uses Win32 interfaces.
- When you update a FILESTREAM field, you modify the underlying BLOB data in the file system. When a FILESTREAM field is set to `NULL`, the BLOB data associated with the field is deleted. You can't use a Transact-SQL chunked update, implemented as `UPDATE`.**Write(), to perform partial updates to the data.
- When you delete a row or delete or truncate a table that contains FILESTREAM data, you delete the underlying BLOB data in the file system.

### File System Streaming Access

The Win32 streaming support works in the context of a SQL Server transaction. Within a transaction, you can use FILESTREAM functions to obtain a logical UNC file system path of a file. You then use the OpenSqlFilestream API to obtain a file handle. This handle can then be used by Win32 file streaming interfaces, such as ReadFile() and WriteFile(), to access and update the file by way of the file system.

Because file operations are transactional, you can't delete or rename FILESTREAM files through the file system.

> **Warning**
> The FILESTREAM container is a folder managed by SQL Server. Don't add or remove files in the FILESTREAM folder manually or through other applications. If you do, this will result in backup and inconsistency errors. For more information, see [MSSQLSERVER_3056](https://learn.microsoft.com/en-us/sql/relational-databases/errors-events/mssqlserver-3056-database-engine-error), [MSSQLSERVER_7908](https://learn.microsoft.com/en-us/sql/relational-databases/errors-events/mssqlserver-7908-database-engine-error), and [MSSQLSERVER_7906](https://learn.microsoft.com/en-us/sql/relational-databases/errors-events/mssqlserver-7906-database-engine-error).

#### Statement model

The FILESTREAM file system access models a Transact-SQL statement by using file open and close. The statement starts when a file handle is opened and ends when the handle is closed. For example, when a write handle is closed, any possible `AFTER` trigger that is registered on the table, fires as if an `UPDATE` statement is completed.

#### Storage namespace

In FILESTREAM, the Database Engine controls the BLOB physical file system namespace. A new intrinsic function, [PathName](<../../../07_Monitoring_and_Troubleshooting/System_Objects_Reference/pathname_transact_sql.md>), provides the logical UNC path of the BLOB that corresponds to each FILESTREAM cell in the table. The application uses this logical path to obtain the Win32 handle and operate on the BLOB data by using regular Win32 file system interfaces. The function returns `NULL` if the value of the FILESTREAM column is `NULL`.

#### Transacted file system access

A new intrinsic function, [GET_FILESTREAM_TRANSACTION_CONTEXT](<../get_filestream_transaction_context_transact_s.md>), provides the token that represents the current transaction that the session is associated with. The transaction must have been started and not yet aborted or committed. By obtaining a token, the application binds the FILESTREAM file system streaming operations with a started transaction. The function returns `NULL` in case of no explicitly started transaction.

All file handles must be closed before the transaction commits or aborts. If a handle is left open beyond the transaction scope, additional reads against the handle cause a failure; additional writes against the handle succeed, but the actual data isn't be written to disk. Similarly, if the database or instance of the Database Engine shuts down, all open handles are invalidated.

#### Transactional durability

With FILESTREAM, upon transaction commit, the Database Engine ensures transaction durability for FILESTREAM BLOB data that is modified from the file system streaming access.

#### Isolation semantics

The isolation semantics are governed by Database Engine transaction isolation levels. Read-committed isolation level is supported for Transact-SQL and file system access. Repeatable read operations, serializable, and snapshot isolation levels are supported. Dirty read isn't supported.

The file system access open operations don't wait for any locks. Instead, the open operations fail immediately if they can't access the data because of transaction isolation. The streaming API calls fail with ERROR_SHARING_VIOLATION if the open operation can't continue because of isolation violation.

To allow for partial updates to be made, the application can issue a device FS control (FSCTL_SQL_FILESTREAM_FETCH_OLD_CONTENT) to fetch the old content into the file that the opened handle references. This triggers a server-side old content copy. For better application performance and to avoid running into potential time-outs when you work with very large files, we recommend that you use asynchronous I/O.

If the FSCTL is issued after the handle has been written to, the last write operation will persist, and prior writes that were made to the handle are lost.

#### File system APIs and supported isolation levels

When a file system API can't open a file because of an isolation violation, an ERROR_SHARING_VIOLATION exception is returned. This isolation violation occurs when two transactions try to access the same file. The outcome of the access operation depends on the mode the file was opened in and the version of SQL Server that the transaction is running on. The following table outlines the possible outcomes for two transactions that are accessing the same file.

| Transaction 1 | Transaction 2 | Outcome on SQL Server 2008 (10.0.x) | Outcome on SQL Server 2008 R2 (10.50.x) and later versions |
| --- | --- | --- | --- |
| Open for read. | Open for read. | Both succeed. | Both succeed. |
| Open for read. | Open for write. | Both succeed. Write operations under transaction 2 don't affect read operations performed in transaction 1. | Both succeed. Write operations under transaction 2 don't affect read operations performed in transaction 1. |
| Open for write. | Open for read. | Open for transaction 2 fails with an ERROR_SHARING_VIOLATION exception. | Both succeed. |
| Open for write. | Open for write. | Open for transaction 2 fails with an ERROR_SHARING_VIOLATION exception. | Open for transaction 2 fails with an ERROR_SHARING_VIOLATION exception. |
| Open for read. | Open for `SELECT`. | Both succeed. | Both succeed. |
| Open for read. | Open for `UPDATE` or `DELETE`. | Both succeed. Write operations under transaction 2 don't affect read operations performed in transaction 1. | Both succeed. Write operations under transaction 2 don't affect read operations performed in transaction 1. |
| Open for write. | open for `SELECT`. | Transaction 2 blocks until transaction 1 commits or ends the transaction, or the transaction lock times out. | Both succeed. |
| Open for write. | Open for `UPDATE` or `DELETE`. | Transaction 2 blocks until transaction 1 commits or ends the transaction, or the transaction lock times out. | Transaction 2 blocks until transaction 1 commits or ends the transaction, or the transaction lock times out. |
| Open for `SELECT`. | Open for read. | Both succeed. | Both succeed. |
| Open for `SELECT`. | Open for write. | Both succeed. Write operations under transaction 2 don't affect transaction 1. | Both succeed. Write operations under transaction 2 don't affect transaction 1. |
| Open for `UPDATE` or `DELETE`. | Open for read. | The open operation on transaction 2 fails with an ERROR_SHARING_VIOLATION exception. | Both succeed. |
| Open for `UPDATE` or `DELETE`. | Open for write. | The open operation on transaction 2 fails with an ERROR_SHARING_VIOLATION exception. | The open operation on transaction 2 fails with an ERROR_SHARING_VIOLATION exception. |
| Open for `SELECT` with repeatable read. | Open for read. | Both succeed. | Both succeed. |
| Open for `SELECT` with repeatable read. | Open for write. | The open operation on transaction 2 fails with an ERROR_SHARING_VIOLATION exception. | The open operation on transaction 2 fails with an ERROR_SHARING_VIOLATION exception. |

#### Write-through from remote clients

Remote file system access to FILESTREAM data is enabled over the Server Message Block (SMB) protocol. If the client is remote, no write operations are cached by the client side. The write operations will always be sent to the server. The data can be cached on the server side. We recommend that applications that are running on remote clients consolidate small write operations into larger size operations. The goal is to perform fewer writes.

Creating memory mapped views (memory mapped I/O) by using a FILESTREAM handle isn't supported. If memory mapping is used for FILESTREAM data, the Database Engine can't guarantee consistency and durability of the data or the integrity of the database.
