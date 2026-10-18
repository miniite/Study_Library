---
id: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/18_Lock_partitioning"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transaction locking and row versioning guide - Lock partitioning

[← Dynamic locking](<17_Dynamic_locking.md>) · [Row versioning-based isolation levels in the Database Engine →](<19_Row_versioning_based_isolation_lev.md>) · section 18/32 of [Transaction locking and row versioning guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 18/32)** - Transaction locking and row versioning guide
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For large computer systems, locks on frequently referenced objects can become a performance bottleneck as acquiring and releasing locks place contention on internal synchronization resources. Lock partitioning enhances locking performance by splitting a single lock resource into multiple lock resources. Only object locks can be partitioned. Object locks that have a subtype aren't partitioned. For more information, see [sys.dm_tran_locks (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-tran-locks-transact-sql).

<a id="understanding-lock-partitioning"></a>

### Understand lock partitioning

Locking tasks access internal resources, two of which are optimized by lock partitioning:

- **Spinlock**

  Spinlocks provide internal access synchronization for a lock resource, such as a row or a table.

  Without lock partitioning, one spinlock manages all lock requests for a single lock resource. On systems that experience a large volume of activity, contention can occur as lock requests wait for the spinlock to become available. In this situation, acquiring locks can become a bottleneck and can negatively affect performance.

  To reduce contention on a single lock resource, lock partitioning splits a single lock resource into multiple lock resources to distribute the load across multiple spinlocks.

- **Memory**

  Memory is used to store the lock resource structures.

  Once the spinlock is acquired, lock structures are stored in memory and then accessed and possibly modified. Distributing lock access across multiple memory resources, each specific to a CPU, helps eliminate the overhead of memory block transfer between CPUs, which improves performance.

<a id="implementing-and-monitoring-lock-partitioning"></a>

### Implement and monitor lock partitioning

Lock partitioning is enabled automatically on the Database Engine instances with a larger number of logical CPUs. When lock partitioning is enabled, an informational message is recorded in the SQL Server error log.

When acquiring locks on a partitioned resource:

- Only `NL`, `Sch-S`, `IS`, `IU`, and `IX` lock modes are acquired on a single partition.

- Shared (`S`), exclusive (`X`), and other locks in modes other than `NL`, `Sch-S`, `IS`, `IU`, and `IX` must be acquired on all partitions starting with partition ID 0 and following in partition ID order. These locks on a partitioned resource use more memory than locks in the same mode on a nonpartitioned resource since each partition is effectively a separate lock. The memory increase is determined by the number of partitions. The Database Engine lock performance counters display information about memory used by partitioned and nonpartitioned locks.

A transaction is assigned to a lock partition when the transaction starts. For the transaction, all lock requests that can be partitioned use the partition assigned to that transaction. By this method, access to lock resources of the same object by different transactions is distributed across different partitions.

The `resource_lock_partition` column in the `sys.dm_tran_locks` Dynamic Management View provides the lock partition ID for a lock partitioned resource. For more information, see [sys.dm_tran_locks (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-tran-locks-transact-sql).

Because more lock resources are acquired with lock partitioning, the likelihood of [deadlocks](<../../Deadlocks/sql_server_deadlocks_guide/_index.md>) might increase when this feature is enabled and a resource, such as a database or a table, is accessed by multiple concurrent sessions. An increase in the number of deadlocks due to lock partitioning is not common. As with all deadlocks, applications should follow best practices for deadlock detection and resolution. For more information, see [Handle deadlocks](<../../Deadlocks/sql_server_deadlocks_guide/08_Handle_deadlocks.md#handle-deadlocks>).

<a id="working-with-lock-partitioning"></a>

### Work with lock partitioning

The following code examples illustrate lock partitioning. In the examples, two transactions are executed in two different sessions in order to show lock partitioning behavior on a computer system with 16 CPUs.

These Transact-SQL statements create test objects that are used in the examples that follow.

```sql
-- Create a test table.
CREATE TABLE TestTable
(
col1 int
);
GO

-- Create a clustered index on the table.
CREATE CLUSTERED INDEX ci_TestTable ON TestTable (col1);
GO

-- Populate the table.
INSERT INTO TestTable
VALUES (1);
GO
```

#### Example A

Session 1:

A `SELECT` statement is executed under a transaction. Because of the `HOLDLOCK` lock hint, this statement acquires and retains an Intent shared (`IS`) lock on the table (for this illustration, row and page locks are ignored). The `IS` lock is acquired only on the partition assigned to the transaction. For this example, it's assumed that the `IS` lock is acquired on partition ID 7.

```sql
-- Start a transaction.
BEGIN TRANSACTION;

-- This SELECT statement will acquire an IS lock on the table.
SELECT col1
FROM TestTable
WITH (HOLDLOCK);
```

Session 2:

A transaction is started, and the `SELECT` statement running under this transaction acquires and retains a shared (`S`) lock on the table. The `S` lock is acquired on all partitions, which results in multiple table locks, one for each partition. For example, on a 16-CPU system, 16 `S` locks will be issued across lock partition IDs 0-15. Because the `S` lock is compatible with the `IS` lock being held on partition ID 7 by the transaction in session 1, there's no blocking between transactions.

```sql
BEGIN TRANSACTION;

SELECT col1
FROM TestTable
WITH (TABLOCK, HOLDLOCK);
```

Session 1:

The following `SELECT` statement is executed under the transaction that is still active under session 1. Because of the exclusive (`X`) table lock hint, the transaction attempts to acquire an `X` lock on the table. However, the `S` lock that's being held by the transaction in session 2 blocks the `X` lock at partition ID 0.

```sql
SELECT col1
FROM TestTable
WITH (TABLOCKX);
```

#### Example B

Session 1:

A `SELECT` statement is executed under a transaction. Because of the `HOLDLOCK` lock hint, this statement acquires and retains an Intent shared (`IS`) lock on the table (for this illustration, row and page locks are ignored). The `IS` lock is acquired only on the partition assigned to the transaction. For this example, it's assumed that the `IS` lock is acquired on partition ID 6.

```sql
-- Start a transaction.
BEGIN TRANSACTION;

-- This SELECT statement will acquire an IS lock on the table.
SELECT col1
FROM TestTable
WITH (HOLDLOCK);
```

Session 2:

A `SELECT` statement is executed under a transaction. Because of the `TABLOCKX` lock hint, the transaction tries to acquire an exclusive (`X`) lock on the table. Remember that the `X` lock must be acquired on all partitions starting with partition ID 0. The `X` lock is acquired on all partitions IDs 0-5 but is blocked by the `IS` lock that is acquired on partition ID 6.

On partition IDs 7-15 that the `X` lock hasn't yet reached, other transactions can continue to acquire locks.

```sql
BEGIN TRANSACTION;

SELECT col1
FROM TestTable
WITH (TABLOCKX, HOLDLOCK);
```

<a id="Row_versioning"></a>
