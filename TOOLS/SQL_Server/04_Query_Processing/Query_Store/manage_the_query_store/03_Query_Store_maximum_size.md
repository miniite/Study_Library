---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/manage_the_query_store/03_Query_Store_maximum_size"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/manage-the-query-store"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for managing the Query Store - Query Store maximum size

[← Custom capture policies](<02_Custom_capture_policies.md>) · [Data Flush Interval (minutes) →](<04_Data_Flush_Interval_minutes.md>) · section 3/7 of [Best practices for managing the Query Store](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn best practices for managing the SQL Server Query Store, including version specific details, managing custom capture policies, and other performance features.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/manage-the-query-store](https://learn.microsoft.com/en-us/sql/relational-databases/performance/manage-the-query-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The default maximum size value of the Query Store is 1000 MB, starting in SQL Server 2019 (15.x). In previous versions, the default was 100 MB. Increasing the maximum size limit of the Query Store is appropriate in a busy database with many unique query plans. Adjusting the capture policy (see previous section) is a more important consideration to limit the on-disk size of the Query Store and to prevent the Query Store from entering READ_ONLY mode. While Query Store collects queries, execution plans, and statistics, its size in the database grows until this limit is reached. When that happens, Query Store automatically changes the operation mode to READ_ONLY and stops collecting new data, which means that your performance analysis is no longer accurate.

- In SQL Server and Azure SQL Managed Instance, `MAX_STORAGE_SIZE_MB` limit isn't strictly enforced. 
- In Azure SQL Database, the maximum allowed `MAX_STORAGE_SIZE_MB` value is 10,240 MB. 

Storage size is checked only when Query Store writes data to disk. This interval is set by the `DATA_FLUSH_INTERVAL_SECONDS` option or the Management Studio Query Store dialog option **Data Flush Interval**. 

- The interval default value is 900 seconds (or 15 minutes).
- If the Query Store has breached the `MAX_STORAGE_SIZE_MB` limit between storage size checks, it transitions to read-only mode.
- If `SIZE_BASED_CLEANUP_MODE` is enabled, the cleanup mechanism to enforce the `MAX_STORAGE_SIZE_MB` limit is also triggered.
    - Once enough space has been cleared, the Query Store mode will automatically switch back to READ_WRITE mode.

For more information, see [ALTER DATABASE SET OPTION MAX_STORAGE_SIZE_MB](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options#max_storage_size_mb).
