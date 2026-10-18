---
id: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/27_Customize_locking_and_row_versioni"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transaction locking and row versioning guide - Customize locking and row versioning

[← Row versioning-based isolation levels in the Database Engine - Use row versioning-based isolation levels](<26_Row_versioning_based_isolation_lev.md>) · [Advanced transaction information - Outer and inner transactions →](<28_Advanced_transaction_information_O.md>) · section 27/32 of [Transaction locking and row versioning guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 27/32)** - Transaction locking and row versioning guide
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When an instance of the Database Engine can't grant a lock to a transaction because another transaction already owns a conflicting lock on the resource, the first transaction becomes blocked waiting for the existing lock to be released. 

By default, there's no timeout period for lock waits, therefore a transaction could potentially get blocked indefinitely. You can configure some parts of the locking behavior.

> **Note**
> Use the `sys.dm_os_waiting_tasks` dynamic management view to determine whether a task is being blocked and what is blocking it. For more information and examples, see [Understand and resolve SQL Server blocking problems](https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/performance/understand-resolve-blocking).

<a id="customizing-the-lock-time-out"></a>

### Customize the lock time-out

The `LOCK_TIMEOUT` setting allows an application to set a maximum time that a statement waits on a blocked resource. When a statement has waited longer than the `LOCK_TIMEOUT` setting, the blocked statement is canceled automatically, and error message 1222 (`Lock request time-out period exceeded`) is returned. Any transaction containing the statement, however, isn't rolled back. Therefore, the application must have an error handler that can trap error message 1222. If an application doesn't trap the error, the application can proceed unaware that an individual statement within a transaction has been canceled but the transaction remains active. Errors can occur because statements later in the transaction might depend on the statement that was never executed.

Implementing an error handler that traps error message 1222 allows an application to handle the timeout situation and take remedial action, such as: automatically resubmitting the statement that was blocked or rolling back the entire transaction.

> **Important**
> Applications that use explicit transactions and require the transaction to terminate upon receiving error 1222 must explicitly roll back the transaction as part of error handling. Without this, other statements can unintentionally execute on the same session while the transaction remains active, leading to unbounded transaction log growth and data loss if the transaction is rolled back later.

To determine the current `LOCK_TIMEOUT` setting, execute the `@@LOCK_TIMEOUT` function:

```sql
SELECT @@LOCK_TIMEOUT;
GO
```

<a id="customizing-transaction-isolation-level"></a>

### Customize transaction isolation level

`READ COMMITTED` is the default isolation level for the Database Engine. If an application must operate at a different isolation level, it can use the following methods to set the isolation level:

- Run the [SET TRANSACTION ISOLATION LEVEL](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-transaction-isolation-level-transact-sql) statement.
- ADO.NET applications that use the `Microsoft.Data.SqlClient` or `System.Data.SqlClient` namespace can specify an `IsolationLevel` option by using the `SqlConnection.BeginTransaction` method.
- Applications that use ADO can set the `Autocommit Isolation Levels` property.
- When starting a transaction, applications using OLE DB can call `ITransactionLocal::StartTransaction` with `isoLevel` set to the desired transaction isolation level. When specifying the isolation level in autocommit mode, applications that use OLE DB can set the `DBPROPSET_SESSION` property `DBPROP_SESS_AUTOCOMMITISOLEVELS` to the desired transaction isolation level.
- Applications that use ODBC can set the `SQL_COPT_SS_TXN_ISOLATION` attribute by using `SQLSetConnectAttr`.

When the isolation level is specified, the locking behavior for all queries and data manipulation language (DML) statements in the session operates at that isolation level. The isolation level remains in effect until the session terminates or until the isolation level is set to another level.

The following example sets the `SERIALIZABLE` isolation level:

```sql
USE AdventureWorks2022;
GO
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
GO
BEGIN TRANSACTION;

SELECT BusinessEntityID
FROM HumanResources.Employee;

COMMIT;
GO
```

The isolation level can be overridden for individual query or DML statements, if necessary, by specifying a table-level hint. Specifying a table-level hint doesn't affect other statements in the session.

To determine the transaction isolation level currently set, use the `DBCC USEROPTIONS` statement as shown in the following example. The result set might vary from the result set on your system.

```sql
USE AdventureWorks2022;
GO
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
GO
DBCC USEROPTIONS;
GO
```

Here's the result set.

```
Set Option                   Value
---------------------------- -------------------------------------------
textsize                     2147483647
language                     us_english
dateformat                   mdy
datefirst                    7
...                          ...
Isolation level              repeatable read

(14 row(s) affected)

DBCC execution completed. If DBCC printed error messages, contact your system administrator.
```

### Locking hints

Locking hints can be specified for individual table references in the `SELECT`, `INSERT`, `UPDATE`, `DELETE` and `MERGE` statements. The hints specify the type of locking or row versioning the instance of the Database Engine uses for the table data. Table-level locking hints can be used when a finer control of the types of locks acquired on an object is required. These locking hints override the current transaction isolation level for the session.

> **Note**
> Locking hints aren't recommended for use when optimized locking is enabled. While table and query hints are honored, they reduce the benefit of optimized locking. For more information, see [Avoid locking hints with optimized locking](<../../Optimized_Locking/optimized_locking/08_Best_practices_with_optimized_lock.md#avoid-locking-hints>).

For more information about the specific locking hints and their behaviors, see [Table Hints (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-table).

> **Note**
> We recommend that table-level locking hints be used to change the default locking behavior only when necessary. Forcing a locking level can adversely affect concurrency.

The Database Engine might have to acquire locks when reading metadata, even when processing a statement with a locking hint that prevents requests for shared locks when reading data. For example, a `SELECT` statement running under the `READ UNCOMMITTED` isolation level or using the `NOLOCK` hint doesn't acquire share locks when reading data, but might sometime request locks when reading a system catalog view. This means it's possible for a `SELECT` statement to be blocked when a concurrent transaction is modifying the metadata of the table.

As shown in the following example, if the transaction isolation level is set to `SERIALIZABLE`, and the table-level locking hint `NOLOCK` is used with the `SELECT` statement, key-range locks typically used to maintain `SERIALIZABLE` transactions aren't acquired.

```sql
USE AdventureWorks2022;
GO
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
GO
BEGIN TRANSACTION;
GO
SELECT JobTitle
FROM HumanResources.Employee WITH (NOLOCK);
GO

-- Get information about the locks held by
-- the transaction.
SELECT resource_type,
       resource_subtype,
       request_mode
FROM sys.dm_tran_locks
WHERE request_session_id = @@SPID;

-- End the transaction.
ROLLBACK;
GO
```

The only lock acquired that references `HumanResources.Employee` is a schema stability (`Sch-S`) lock. In this case, serializability is no longer guaranteed.

The `LOCK_ESCALATION` option of `ALTER TABLE` avoids table locks during lock escalation, and enables HoBT (partition) locks on partitioned tables. This option isn't a locking hint, and can be used to reduce [lock escalation](#lock-escalation). For more information, see [ALTER TABLE (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-table-transact-sql).

### Customize locking for an index

The Database Engine uses a dynamic locking strategy that automatically chooses the best locking granularity for queries in most cases. We recommend that you don't override the default locking levels, unless table or index access patterns are well understood and consistent, and there's a resource contention problem to solve. Overriding a locking level can significantly impede concurrent access to a table or index. For example, specifying only table-level locks on a large table that users access heavily can cause bottlenecks because users must wait for the table-level lock to be released before accessing the table.

There are a few cases where disallowing page or row locking can be beneficial, if the access patterns are well understood and consistent. For example, a database application uses a lookup table that is updated weekly in a batch process. Concurrent readers access the table with a shared (`S`) lock and the weekly batch update accesses the table with an exclusive (`X`) lock. Turning off page and row locking on the table reduces the locking overhead throughout the week by allowing readers to concurrently access the table through shared table locks. When the batch job runs, it can complete the update efficiently because it obtains an exclusive table lock.

Turning off page and row locking might or might not be acceptable because the weekly batch update blocks the concurrent readers from accessing the table while the update runs. If the batch job only changes a few rows or pages, you can change the locking level to allow row or page level locking, which will enable other sessions to read from the table without blocking. If the batch job has a large number of updates, obtaining an exclusive lock on the table might be the best way to ensure the batch job runs efficiently.

In some workloads, a type of deadlock might occur when two concurrent operations acquire row locks on the same table and then block each other because they both need to lock the page. Disallowing row locks forces one of the operations to wait, avoiding the deadlock. For more about deadlocks, see the [Deadlocks guide](<../../Deadlocks/sql_server_deadlocks_guide/_index.md>).

The granularity of locking used on an index can be set using the `CREATE INDEX` and `ALTER INDEX` statements. In addition, the `CREATE TABLE` and `ALTER TABLE` statements can be used to set locking granularity on `PRIMARY KEY` and `UNIQUE` constraints. For backward compatibility, the `sp_indexoption` system stored procedure can also set the granularity. To display the current locking option for a given index, use the `INDEXPROPERTY` function. Page-level locks, row-level locks, or both page-level and row-level locks can be disallowed for a given index.

| Disallowed locks | Index accessed by |
| --- | --- |
| Page level | Row-level and table-level locks |
| Row level | Page-level and table-level locks |
| Page level and row level | Table-level locks |

<a id="Advanced"></a>
