---
id: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/23_Row_versioning_based_isolation_lev"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transaction locking and row versioning guide - Row versioning-based isolation levels in the Database Engine - Row versioning resource usage

[← Row versioning-based isolation levels in the Database Engine - Behavior in summary](<22_Row_versioning_based_isolation_lev.md>) · [Row versioning-based isolation levels in the Database Engine - Row versioning-based isolation level example →](<24_Row_versioning_based_isolation_lev.md>) · section 23/32 of [Transaction locking and row versioning guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 23/32)** - Transaction locking and row versioning guide
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The row versioning framework supports the following Database Engine features:

- Triggers
- Multiple Active Results Sets (MARS)
- Online indexing

The row versioning framework also supports the following row versioning-based transaction isolation levels:

- When the `READ_COMMITTED_SNAPSHOT` database option is set to `ON`, `READ_COMMITTED` transactions provide statement-level read consistency using row versioning.
- When the `ALLOW_SNAPSHOT_ISOLATION` database option is set to `ON`, `SNAPSHOT` transactions provide transaction-level read consistency using row versioning.

Row versioning-based isolation levels reduce the number of locks acquired by transaction by eliminating the use of shared locks on read operations. This increases system performance by reducing the resources used to manage locks. Performance is also increased by reducing the number of times a transaction is blocked by locks acquired by other transactions.

Row versioning-based isolation levels increase the resources needed by data modifications. Enabling these options causes all data modifications for the database to be versioned. A copy of the data before modification is stored in the version store even when there are no active transactions using row versioning-based isolation. The data after modification includes a pointer to the versioned data in the version store. For large objects, only part of the object that changed is stored in the version store.

#### Space used in tempdb

For each instance of the Database Engine, the version store must have enough space to hold the row versions. The database administrator must ensure that `tempdb` and other databases (if ADR is enabled) have ample space to support the version store. There are two types of version stores:

- The online index build version store is used for online index builds.
- The common version store is used for all other data modification operations.

Row versions must be stored for as long as an active transaction needs to access them. Periodically, a background thread removes row versions that are no longer needed and frees up space in the version store. A long-running transaction prevents space in the version store from being released if it meets any of the following conditions:

- It uses row versioning-based isolation.
- It uses triggers, MARS, or online index build operations.
- It generates row versions.

> **Note**
> When a trigger is invoked inside a transaction, the row versions created by the trigger are maintained until the end of the transaction, even though the row versions are no longer needed after the trigger completes. This also applies to `READ COMMITTED` transactions that use row versioning. With this type of transaction, a transactionally consistent view of the database is needed only for each statement in the transaction. This means that the row versions created for a statement in the transaction are no longer needed after the statement completes. However, row versions created by each statement in the transaction are maintained until the transaction completes.

If the version store is in `tempdb`, and `tempdb` runs out of space, the Database Engine forces the version stores to shrink. During the shrink process, the longest running transactions that haven't yet generated row versions are marked as victims. A message 3967 is generated in the error log for each victim transaction. If a transaction is marked as a victim, it can no longer read the row versions in the version store. When it attempts to read row versions, message 3966 is generated and the transaction is rolled back. If the shrinking process succeeds, space becomes available in `tempdb`. Otherwise, `tempdb` runs out of space and the following occurs:

- Write operations continue to execute but don't generate versions. An information message (3959) appears in the error log, but the transaction that writes data isn't affected.

- Transactions that attempt to access row versions that weren't generated because of a `tempdb` full rollback and terminate with an error 3958.

#### Space used in data rows

Each database row might use up to 14 bytes at the end of the row for row versioning information. The row versioning information contains the transaction sequence number of the transaction that committed the version and the pointer to the versioned row. These 14 bytes are added the first time the row is modified, or when a new row is inserted, under any of these conditions:

- `READ_COMMITTED_SNAPSHOT` or `ALLOW_SNAPSHOT_ISOLATION` options are set to `ON`.
- The table has a trigger.
- Multiple Active Results Sets (MARS) is being used.
- Online index build operations are currently running on the table.
- [Accelerated database recovery (ADR)](https://learn.microsoft.com/en-us/azure/azure-sql/accelerated-database-recovery) is enabled.

These 14 bytes are removed from the database row the first time the row is modified under all of these conditions:

- `READ_COMMITTED_SNAPSHOT` and `ALLOW_SNAPSHOT_ISOLATION` options are set to `OFF`.
- The trigger no longer exists on the table.
- MARS isn't being used.
- Online index build operations aren't currently running.
- [Accelerated database recovery (ADR)](https://learn.microsoft.com/en-us/azure/azure-sql/accelerated-database-recovery) is disabled.

If you use any of the row versioning features, you might need to allocate additional disk space for the database to accommodate the 14 bytes per database row. Adding the row versioning information can cause index page splits or the allocation of a new data page if there isn't enough space available on the current page. For example, if the average row length is 100 bytes, the additional 14 bytes cause an existing table to grow up to 14 percent.

Decreasing the [fill factor](<../../../01_Architecture_and_Storage/B-Tree_Structure/Page_Splits_and_Fill_Factor/specify_fill_factor_for_an_index.md>) might help to prevent or decrease fragmentation of index pages. To view current page density information for the data and indexes of a table or view, you can use [sys.dm_db_index_physical_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-index-physical-stats-transact-sql).

#### Space used by the persistent version store (PVS)

When ADR is enabled, row versions can be stored in persistent version store (PVS) in one of the following ways, depending on the size of the row prior to modification:

- If the size is small, the entire old row version is stored as a part of the modified row.
- If the size is intermediate, the difference between the old row version and the modified row is stored as a part of the modified row. The difference is constructed in a way that lets the database engine reconstruct the entire old row version if needed.
- If the size is large, the entire old row version is stored in a separate internal table.

The first two methods are called **in-row** version storage. The last method is called **off-row** version storage. When in-row versions are no longer needed, they're removed to free up space on pages. Similarly, pages in the internal table containing no longer needed off-row versions are removed by the version cleaner.

Storing row versions as part of the row optimizes data retrieval by transactions that need to read row versions. If a version is stored in-row, a separate read of an off-row PVS page isn't required.

The [sys.dm_db_index_physical_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-index-physical-stats-transact-sql) DMV provides the number and type of versions stored in-row and off-row for a partition of an index. The total size of version data stored in-row is reported in the `total_inrow_version_payload_size_in_bytes` column.

The size of the off-row version storage is reported in the `persistent_version_store_size_kb` column in the [sys.dm_tran_persistent_version_store_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-tran-persistent-version-store-stats) DMV.

#### Space used in large objects

The Database Engine supports several data types that can hold large strings up to 2 gigabytes (GB) in length, such as: `nvarchar(max)`, `varchar(max)`, `varbinary(max)`, `ntext`, `text`, and `image`. Large data stored using these data types are stored in a series of data fragments that are linked to the data row. Row versioning information is stored in each fragment used to store these large strings. Data fragments are stored in a set of pages dedicated to large objects in a table.

As new large values are added to a database, they're allocated using a maximum of 8040 bytes of data per fragment. Earlier versions of the Database Engine stored up to 8,080 bytes of `ntext`, `text`, or `image` data per fragment.

Existing `ntext`, `text`, and `image` large object (LOB) data isn't updated to make space for the row versioning information when a database is upgraded to SQL Server from an earlier version of SQL Server. However, the first time the LOB data is modified, it's dynamically upgraded to enable storage of versioning information. This happens even if row versions aren't generated. After the LOB data is upgraded, the maximum number of bytes stored per fragment is reduced from 8,080 bytes to 8,040 bytes. The upgrade process is equivalent to deleting the LOB value and reinserting the same value. The LOB data is upgraded even if only 1 byte is modified. This is a one-time operation for each `ntext`, `text`, or `image` column, but each operation might generate a large amount of page allocations and I/O activity depending upon the size of the LOB data. It might also generate a large amount of logging activity if the modification is fully logged. `WRITETEXT` and `UPDATETEXT` operations are minimally logged if the database recovery model isn't set to FULL.

Enough disk space should be allocated to accommodate this requirement.

<a id="monitoring-row-versioning-and-the-version-store"></a>

#### Monitor row versioning and the version store

For monitoring row versioning, version store, and snapshot isolation processes for performance and problems, the Database Engine provides tools in the form of Dynamic Management Views (DMVs) and performance counters.

##### DMVs

The following DMVs provide information about the current system state of `tempdb` and the version store, as well as transactions using row versioning.

- `sys.dm_db_file_space_usage`. Returns space usage information for each file in the database. For more information, see [sys.dm_db_file_space_usage (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-file-space-usage-transact-sql).

- `sys.dm_db_session_space_usage`. Returns page allocation and deallocation activity by session for the database. For more information, see [sys.dm_db_session_space_usage (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-session-space-usage-transact-sql).

- `sys.dm_db_task_space_usage`. Returns page allocation and deallocation activity by task for the database. For more information, see [sys.dm_db_task_space_usage (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-task-space-usage-transact-sql).

- `sys.dm_tran_top_version_generators`. Returns a virtual table for the objects producing the most versions in the version store. It groups the top 256 aggregated record lengths by database_id and rowset_id. Use this function to find the largest consumers of the version store. Applies to the version store in `tempdb` only. For more information, see [sys.dm_tran_top_version_generators (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-tran-top-version-generators-transact-sql).

- `sys.dm_tran_version_store`. Returns a virtual table that displays all version records in the common version store. Applies to the version store in `tempdb` only. For more information, see [sys.dm_tran_version_store (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-tran-version-store-transact-sql).

- `sys.dm_tran_version_store_space_usage`. Returns a virtual table that displays the total space in `tempdb` used by version store records for each database. Applies to the version store in `tempdb` only. For more information, see [sys.dm_tran_version_store_space_usage (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-tran-version-store-space-usage).

    > **Note**
    > Querying `sys.dm_tran_top_version_generators` and `sys.dm_tran_version_store` can be expensive, since both scan the entire version store, which could be large.
    > `sys.dm_tran_version_store_space_usage` is efficient and isn't expensive to run because it doesn't navigate through individual version store records, and instead returns aggregated version store space consumed in `tempdb` per database.

- `sys.dm_tran_active_snapshot_database_transactions`. Returns a virtual table for all active transactions in all databases within the SQL Server instance that use row versioning. System transactions don't appear in this DMV. For more information, see [sys.dm_tran_active_snapshot_database_transactions (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-tran-active-snapshot-database-transactions-transact-sql).

- `sys.dm_tran_transactions_snapshot`. Returns a virtual table that displays snapshots taken by each transaction. The snapshot contains the sequence number of the active transactions that use row versioning. For more information, see [sys.dm_tran_transactions_snapshot (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-tran-transactions-snapshot-transact-sql).

- `sys.dm_tran_current_transaction`. Returns a single row that displays row versioning-related state information of the transaction in the current session. For more information, see [sys.dm_tran_current_transaction (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-tran-current-transaction-transact-sql).

- `sys.dm_tran_current_snapshot`. Returns a virtual table that displays all active transactions at the time the current snapshot isolation transaction starts. If the current transaction is using snapshot isolation, this function returns no rows. The DMV `sys.dm_tran_current_snapshot` is similar to `sys.dm_tran_transactions_snapshot`, except that it returns only the active transactions for the current snapshot. For more information, see [sys.dm_tran_current_snapshot (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-tran-current-snapshot-transact-sql).

- `sys.dm_tran_persistent_version_store_stats`. Returns statistics for the persistent version store in each database used when accelerated database recovery is enabled. For more information, see [sys.dm_tran_persistent_version_store_stats (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-tran-persistent-version-store-stats).

##### Performance counters

The following performance counters monitor the version store in `tempdb`, as well as transactions using row versioning. The performance counters are contained in the `SQLServer:Transactions` performance object.

- **Free Space in tempdb (KB)**. Monitors the amount, in kilobytes (KB), of free space in the `tempdb` database. There must be enough free space in `tempdb` to handle the version store that supports snapshot isolation.

    The following formula provides a rough estimate of the size of the version store. For long-running transactions, it might be useful to monitor the generation and cleanup rate to estimate the maximum size of the version store.

    [size of common version store] = 2 * [version store data generated per minute] \* [longest running time (minutes) of the transaction]

    The longest running time of transactions shouldn't include online index builds. Because these operations might take a long time on very large tables, online index builds use a separate version store. The approximate size of the online index build version store equals the amount of data modified in the table, including all indexes, while the online index build is active.

- **Version Store Size (KB)**. Monitors the size in KB of all version stores in `tempdb`. This information helps determine the amount of space needed in the `tempdb` database for the version store. Monitoring this counter over a period of time provides a useful estimate of additional space needed for `tempdb`.

- **Version Generation rate (KB/s)**. Monitors the version generation rate in KB per second in all version stores in `tempdb`.

- **Version Cleanup rate (KB/s)**. Monitors the version cleanup rate in KB per second in all version stores in `tempdb`.

    > **Note**
    > Information from Version Generation rate (KB/s) and Version Cleanup rate (KB/s) can be used to predict `tempdb` space requirements.

- **Version Store unit count**. Monitors the count of version store units.

- **Version Store unit creation**. Monitors the total number of version store units created to store row versions since the instance was started.

- **Version Store unit truncation**. Monitors the total number of version store units truncated since the instance was started. A version store unit is truncated when SQL Server determines that none of the version rows stored in the version store unit are needed to run active transactions.

- **Update conflict ratio**. Monitors the ratio of update snapshot transactions that have update conflicts to the total number of update snapshot transactions.

- **Longest Transaction Running Time**. Monitors the longest running time in seconds of any transaction using row versioning. This can be used to determine if any transaction is running for an unexpected amount of time.

- **Transactions**. Monitors the total number of active transactions. This doesn't include system transactions.

- **Snapshot Transactions**. Monitors the total number of active snapshot transactions.

- **Update Snapshot Transactions**. Monitors the total number of active snapshot transactions that perform update operations.

- **NonSnapshot Version Transactions**. Monitors the total number of active nonsnapshot transactions that generate version records.

    > **Note**
    > The sum of Update Snapshot Transactions and NonSnapshot Version Transactions represents the total number of transactions that participate in version generation. The difference of Snapshot Transactions and Update Snapshot Transactions represents the number of read-only snapshot transactions.
