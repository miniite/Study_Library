---
id: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/15_Lock_escalation_with_optimized_loc"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transaction locking and row versioning guide - Lock escalation with optimized locking - Reduce locking and lock escalation

[← Lock escalation with optimized locking - Lock escalation with mixed lock types](<14_Lock_escalation_with_optimized_loc.md>) · [Lock escalation with optimized locking - Monitor lock escalation →](<16_Lock_escalation_with_optimized_loc.md>) · section 15/32 of [Transaction locking and row versioning guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 15/32)** - Transaction locking and row versioning guide
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In most cases, the Database Engine delivers the best performance when operating with its default settings for locking and lock escalation.

- Take advantage of [optimized locking](<../../Optimized_Locking/optimized_locking/_index.md>).

  - [Optimized locking](<../../Optimized_Locking/optimized_locking/_index.md>) offers an improved transaction locking mechanism that reduces lock memory consumption and blocking for concurrent transactions. Lock escalation is far less likely to ever occur when optimized locking is enabled.
  - Avoid using [table hints with optimized locking](<../../Optimized_Locking/optimized_locking/08_Best_practices_with_optimized_lock.md#avoid-locking-hints>). Table hints might reduce the effectiveness of optimized locking.
  - Enable the [READ_COMMITTED_SNAPSHOT](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options#read_committed_snapshot--on--off-) option for the database for the most benefit from optimized locking. This is the default in Azure SQL Database.
  - Optimized locking requires [accelerated database recovery (ADR)](https://learn.microsoft.com/en-us/azure/azure-sql/accelerated-database-recovery) to be enabled on the database.

If an instance of the Database Engine generates a lot of locks and is seeing frequent lock escalations, consider reducing the amount of locking with the following strategies:

- Use an isolation level that doesn't generate shared locks for read operations:

  - `READ COMMITTED` isolation level when the `READ_COMMITTED_SNAPSHOT` database option is `ON`.
  - `SNAPSHOT` isolation level.
  - `READ UNCOMMITTED` isolation level. This can only be used for systems that can operate with dirty reads.

- Use the `PAGLOCK` or `TABLOCK` table hints to have the Database Engine use page, heap, or index locks instead of low-level locks. Using this option, however, increases the problems of users blocking other users attempting to access the same data and shouldn't be used in systems with more than a few concurrent users.

- If optimized locking isn't available, for partitioned tables, use the `LOCK_ESCALATION` option of [ALTER TABLE](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-table-transact-sql) to escalate locks to the partition instead of the table, or to disable lock escalation for a table.

- Break up large batch operations into several smaller operations. For example, suppose you ran the following query to remove several hundred thousand old rows from an audit table, and then you found that it caused a lock escalation that blocked other users:

    ```sql
    DELETE FROM LogMessages
    WHERE LogDate < '2024-09-26'
    ```

    By removing these rows a few hundred at a time, you can dramatically reduce the number of locks that accumulate per transaction and prevent lock escalation. For example:

    ```sql
    DECLARE @DeletedRows int;

    WHILE @DeletedRows IS NULL OR @DeletedRows > 0
    BEGIN
        DELETE TOP (500)
        FROM LogMessages
        WHERE LogDate < '2024-09-26'

        SELECT @DeletedRows = @@ROWCOUNT;
    END;
    ```

- Reduce a query lock footprint by making the query as efficient as possible. Large scans or large numbers of key lookups might increase the chance of lock escalation; additionally, that increases the chance of deadlocks, and generally adversely affects concurrency and performance. After you find the query that causes lock escalation, look for opportunities to create new indexes or to add columns to an existing index to remove full index or table scans and to maximize the efficiency of index seeks. Consider using the [Database Engine Tuning Advisor](<../../../04_Query_Processing/Database_Engine_Tuning_Advisor/start_and_use_the_database_engine_tuning_advi/_index.md>) to perform an automatic index analysis on the query. For more information, see [Tutorial: Database Engine Tuning Advisor](https://learn.microsoft.com/en-us/sql/tools/dta/tutorial-database-engine-tuning-advisor).
    One goal of this optimization is to make index seeks return as few rows as possible to minimize the cost of key lookups (maximize the selectivity of the index for the particular query). If the Database Engine estimates that a key lookup logical operator might return many rows, it might use a prefetch optimization to perform the lookup. If the Database Engine does use prefetch for a lookup, it must increase the transaction isolation level of a portion of the query to `REPEATABLE READ`. This means that what might look similar to a `SELECT` statement at a `READ COMMITTED` isolation level might acquire many thousands of key locks (on both the clustered index and one nonclustered index), which can cause such a query to exceed the lock escalation thresholds. This is especially important if you find that the escalated lock is a shared table lock, which, however, isn't commonly seen at the default `READ COMMITTED` isolation level.

    If a key lookup with the prefetch optimization is causing lock escalation, consider adding additional columns to the nonclustered index that appears in the Index Seek or the Index Scan logical operator below the key lookup logical operator in the query plan. It might be possible to create a covering index (an index that includes all columns in a table that were used in the query), or at least an index that covers the columns that were used for join criteria or in the `WHERE` clause if including everything in the `SELECT` column list is impractical.
    A Nested Loop join might also use the prefetch optimization, and this causes the same locking behavior.

- Lock escalation can't occur if a different SPID is currently holding an incompatible table lock. Lock escalation always escalates to a table lock, and never to page locks. Additionally, if a lock escalation attempt fails because another SPID holds an incompatible table lock, the query that attempted escalation doesn't block while waiting for a table lock. Instead, it continues to acquire locks at its original, more granular level (row, key, or page), periodically making additional escalation attempts. Therefore, one method to prevent lock escalation on a particular table is to acquire and hold a lock on a different connection that isn't compatible with the escalated lock type. An intent exclusive (`IX`) lock at the table level doesn't lock any rows or pages, but it's still not compatible with an escalated shared (`S`) or exclusive (`X`) table lock. For example, assume that you must run a batch job that modifies a large number of rows in the `mytable` table and that has caused blocking that occurs because of lock escalation. If this job always completes in less than an hour, you might create a Transact-SQL job that contains the following code, and schedule the new job to start several minutes before the batch job's start time:

    ```sql
    BEGIN TRAN;

    SELECT *
    FROM mytable WITH (UPDLOCK, HOLDLOCK)
    WHERE 1 = 0;

    WAITFOR DELAY '1:00:00';

    COMMIT TRAN;
    ```

    This query acquires and holds an `IX` lock on `mytable` for one hour, which prevents lock escalation on the table during that time. This batch doesn't modify any data or block other queries (unless the other query forces a table lock with the `TABLOCK` hint or if an administrator has disabled page or row locks on an index on `mytable`).

- You can also use trace flags 1211 and 1224 to disable all or some lock escalations. However, these [trace flags](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-traceon-trace-flags-transact-sql) disable all lock escalation globally for the entire Database Engine instance. Lock escalation serves a useful purpose in the Database Engine by maximizing the efficiency of queries that are otherwise slowed down by the overhead of acquiring and releasing several thousands of locks. Lock escalation also helps minimize the required memory to keep track of locks. The memory that the Database Engine can dynamically allocate for lock structures is finite, so if you disable lock escalation and the lock memory grows large enough, attempts to allocate additional locks for any query might fail and the following error occurs: `Error: 1204, Severity: 19, State: 1 The SQL Server cannot obtain a LOCK resource at this time. Rerun your statement when there are fewer active users or ask the system administrator to check the SQL Server lock and memory configuration.`

    > **Note**
    > When the [MSSQLSERVER_1204](https://learn.microsoft.com/en-us/sql/relational-databases/errors-events/mssqlserver-1204-database-engine-error) error occurs, it stops the processing of the current statement and causes a rollback of the active transaction. The rollback itself might block users or lead to a long database recovery time if you restart the database service.

    > **Note**
    > Using a lock hint such as `ROWLOCK` only alters the initial lock acquisition. Lock hints don't prevent lock escalation.

Starting with SQL Server 2008 (10.0.x), the behavior of lock escalation has changed with the introduction of the `LOCK_ESCALATION` table option. For more information, see the `LOCK_ESCALATION` option of [ALTER TABLE](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-table-transact-sql).

<a id="monitor-for-lock-escalation"></a>
