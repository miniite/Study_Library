---
id: "TOOLS/SQL_Server/02_Indexing/Index_DDL_Reference/create_index_transact_sql/09_ONLINE_option"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_DDL_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE INDEX (Transact-SQL) - ONLINE option

[← DROP_EXISTING clause](<08_DROP_EXISTING_clause.md>) · [Sequential keys →](<10_Sequential_keys.md>) · section 9/16 of [CREATE INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/16)** - The CREATE INDEX statement creates a relational index on a table or view.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following guidelines apply for performing index operations online:

- The underlying table can't be altered, truncated, or dropped while an online index operation is in process.
- Additional temporary disk space is required during the index operation.
- Online operations can be performed on partitioned indexes and indexes that contain persisted computed columns, or included columns.
- The `WAIT_AT_LOW_PRIORITY` argument option allows you to decide how the index operation proceeds when it waits for a `Sch-M` lock. For more information, see [WAIT_AT_LOW_PRIORITY](#wait-at-low-priority)

For more information, see [Perform index operations online](<../../Index_Maintenance/perform_index_operations_online.md>).

<a id="resumable-indexes"></a>

### Resumable index operations

**Applies to**: SQL Server 2019 (15.x) and later versions, Azure SQL Database, SQL database in Microsoft Fabric, and Azure SQL Managed Instance

You can make an online index create operation resumable. That means that the index build can be stopped and later restarted from the point where it stopped. To run an index build as resumable, specify the `RESUMABLE = ON` option.

The following guidelines apply to resumable index operations:

- To use the `RESUMABLE` option you must also use the `ONLINE` option.
- The `RESUMABLE` option isn't persisted in the metadata for a given index and applies only to the duration of the current DDL statement. Therefore, the `RESUMABLE = ON` clause must be specified explicitly to enable resumability.
- The `MAX_DURATION` option can be specified in two contexts:
  - `MAX_DURATION` for the `RESUMABLE` option specifies the time interval for an index being rebuilt. After this time elapses, and if the index rebuild is still running, it is paused. You decide when the rebuild for a paused index can be resumed. The **time** in minutes for `MAX_DURATION` must be greater than 0 minutes and less than or equal to one week (7 \* 24 \* 60 = 10080 minutes). A long pause in an index operation might noticeably affect the DML performance on a specific table as well as the database disk capacity since both the original index and the newly created index require disk space and need to be updated by DML operations. If `MAX_DURATION` option is omitted, the index operation continues until completion or until a failure occurs.
  - `MAX_DURATION` for the `WAIT_AT_LOW_PRIORITY` option specifies the time to wait using low priority locks if the index operation is blocked, before taking action. For more information, see [WAIT_AT_LOW_PRIORITY with online index operations](#wait-at-low-priority).
- To pause the index operation immediately, you can execute the `ALTER INDEX PAUSE` command, or execute the `KILL <session_id>` command.
- Re-executing the original `CREATE INDEX` statement with the same parameters resumes a paused index build operation. You can also resume a paused index build operation by executing the `ALTER INDEX RESUME` statement.
- The `ABORT` command kills the session that is running an index build and cancels the index operation. You cannot resume an index operation that has been aborted.

A resumable index operation runs until it completes, pauses, or fails. In case the operation pauses, an error is issued indicating that the operation was paused and that the index creation did not complete. In case the operation fails, an error is issued as well.

To see if an index operation is executed as a resumable operation and to check its current execution state, use the [sys.index_resumable_operations](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-index-resumable-operations) catalog view.

#### Resources

The following resources are required for resumable index operations:

- Additional space required to keep the index being built, including the time when build is paused.
- Additional log throughput during the sorting phase. The overall log space usage for resumable index is less compared to regular online index create and allows log truncation during this operation.
- DDL statements attempting to modify the table associated with the index being created while the index operation is paused aren't allowed.
- Ghost cleanup is blocked on the in-build index for the duration of the operation both while paused and while the operation is running.
- If the table contains LOB columns, a resumable clustered index build requires a schema modification (`Sch-M`) lock at the start of the operation.

#### Current functional limitations

Resumable index create operations have the following limitations:

- After a resumable online index create operation is paused, the initial value of `MAXDOP` can't be changed.
- The `SORT_IN_TEMPDB = ON` option isn't supported for resumable index operations.
- The DDL command with `RESUMABLE = ON` can't be executed inside an explicit transaction.
- You cannot create an index using a resumable index operation if the index contains:
  - A computed or `timestamp` (`rowversion`) column as a key column.
  - A computed or LOB column as an included column.
- Resumable index operations aren't supported for:
  - The `ALTER INDEX REBUILD ALL` command
  - The `ALTER TABLE REBUILD` command
  - Columnstore indexes
  - Filtered indexes
  - Disabled indexes

### <a name="wait-at-low-priority"></a> WAIT_AT_LOW_PRIORITY with online index operations

**Applies to**: SQL Server 2022 (16.x) and later versions, Azure SQL Database, SQL database in Microsoft Fabric, and Azure SQL Managed Instance

When you don't use the `WAIT_AT_LOW_PRIORITY` option, all active blocking transactions holding locks on the table or index must complete for the index create operation to start and to complete. When the online index operation starts and before it completes, it needs to acquire a shared (`S`) or a schema modification (`Sch-M`) lock on the table and hold it for a short time. Even though the lock is held for a short time only, it might significantly affect workload throughput, increase query latency, or cause execution timeouts.

To avoid these problems, the `WAIT_AT_LOW_PRIORITY` option allows you to manage the behavior of `S` or `Sch-M` locks required for an online index operation to start and complete, selecting from three options. In all cases, if during the wait time specified by `MAX_DURATION = n [minutes]` there is no blocking that involves the index operation, the index operation proceeds immediately.

`WAIT_AT_LOW_PRIORITY` makes the online index operation wait using low priority locks, allowing other operations using normal priority locks to proceed in the meantime. Omitting the `WAIT_AT_LOW_PRIORITY` option is equivalent to `WAIT_AT_LOW_PRIORITY (MAX_DURATION = 0 minutes, ABORT_AFTER_WAIT = NONE)`.

`MAX_DURATION` = *time* [`MINUTES`]

The wait time (an integer value specified in minutes) that the online index operation waits using low priority locks. If the operation is blocked for the `MAX_DURATION` time, the specified `ABORT_AFTER_WAIT` action is executed. `MAX_DURATION` time is always in minutes, and the word `MINUTES` can be omitted.

`ABORT_AFTER_WAIT` = [`NONE` | `SELF` | `BLOCKERS` ]

- `NONE`: Continue waiting for the lock with normal priority.
- `SELF`: Exit the online index operation currently being executed, without taking any action. The option `SELF` can't be used when `MAX_DURATION` is 0.
- `BLOCKERS`: Kill all user transactions that block the online index operation so that the operation can continue. The `BLOCKERS` option requires the principal executing the `CREATE INDEX` or `ALTER INDEX` statement to have the `ALTER ANY CONNECTION` permission.

You can use the following extended events to monitor index operations that wait for locks at low priority:

- `lock_request_priority_state`
- `process_killed_by_abort_blockers`
- `ddl_with_wait_at_low_priority`

## Row and page locks options

When `ALLOW_ROW_LOCKS = ON` and `ALLOW_PAGE_LOCK = ON`, row-, page-, and table-level locks are allowed when accessing the index. The Database Engine chooses the appropriate lock and can escalate the lock from a row or page lock to a table lock.

When `ALLOW_ROW_LOCKS = OFF` and `ALLOW_PAGE_LOCK = OFF`, only a table-level lock is allowed when accessing the index.

> **Warning**
> It is not recommended to disable row or page locks on an index. Concurrency-related problems might occur, and certain functionality might be unavailable. For example, an index can't be reorganized when `ALLOW_PAGE_LOCKS` is set to `OFF`.
