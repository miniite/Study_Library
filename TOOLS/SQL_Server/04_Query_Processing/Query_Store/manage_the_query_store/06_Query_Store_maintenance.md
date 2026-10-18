---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/manage_the_query_store/06_Query_Store_maintenance"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/manage-the-query-store"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for managing the Query Store - Query Store maintenance

[← Modify Query Store defaults](<05_Modify_Query_Store_defaults.md>) · [Related content →](<07_Related_content.md>) · section 6/7 of [Best practices for managing the Query Store](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Learn best practices for managing the SQL Server Query Store, including version specific details, managing custom capture policies, and other performance features.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/manage-the-query-store](https://learn.microsoft.com/en-us/sql/relational-databases/performance/manage-the-query-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section provides some guidelines on managing Query Store feature itself.

#### Query Store state

Query Store stores its data inside the user database and that is why it has size limit (configured with `MAX_STORAGE_SIZE_MB`). If data in Query Store hits that limit Query Store will automatically change state from read-write to read-only and stop collecting new data.

Query [sys.database_query_store_options](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-query-store-options-transact-sql) to determine if Query Store is currently active, and whether it is currently collects runtime stats or not.

```sql
SELECT actual_state, actual_state_desc, readonly_reason,
    current_storage_size_mb, max_storage_size_mb
FROM sys.database_query_store_options;
```

Query Store status is determined by the `actual_state` column. If it's different than the desired status, the `readonly_reason` column can give you more information. When Query Store size exceeds the quota, the feature will switch to read_only mode and provide a reason. For information on reasons, see [sys.database_query_store_options](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-query-store-options-transact-sql).

#### Get Query Store options

To find out detailed information about Query Store status, execute following in a user database.

```sql
SELECT * FROM sys.database_query_store_options;
```

#### Set the Query Store interval

You can override interval for aggregating query runtime statistics (default is 60 minutes). New value for interval is exposed through `sys.database_query_store_options` view.

```sql
ALTER DATABASE <database_name>
SET QUERY_STORE (INTERVAL_LENGTH_MINUTES = 15);
```

Arbitrary values are not allowed for `INTERVAL_LENGTH_MINUTES`. Use one of the following intervals: 1, 5, 10, 15, 30, 60, or 1440 minutes.

> **Note**
> For Azure Synapse Analytics, customizing Query Store configuration options, as demonstrated in this section, is not supported.

#### Query Store space usage

To check current the Query Store size and limit execute the following statement in the user database.

```sql
SELECT current_storage_size_mb, max_storage_size_mb
FROM sys.database_query_store_options;
```

If the Query Store storage is full use the following statement to extend the storage.

```sql
ALTER DATABASE <database_name>
SET QUERY_STORE (MAX_STORAGE_SIZE_MB = <new_size>);
```

#### Set Query Store options

You can set multiple Query Store options at once with a single ALTER DATABASE statement.

```sql
ALTER DATABASE <database name>
SET QUERY_STORE (
    OPERATION_MODE = READ_WRITE,
    CLEANUP_POLICY = (STALE_QUERY_THRESHOLD_DAYS = 30),
    DATA_FLUSH_INTERVAL_SECONDS = 3000,
    MAX_STORAGE_SIZE_MB = 500,
    INTERVAL_LENGTH_MINUTES = 15,
    SIZE_BASED_CLEANUP_MODE = AUTO,
    QUERY_CAPTURE_MODE = AUTO,
    MAX_PLANS_PER_QUERY = 1000,
    WAIT_STATS_CAPTURE_MODE = ON
);
```

For the full list of configuration options, see [ALTER DATABASE SET Options (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options).

#### Clean up the space

Query Store internal tables are created in the PRIMARY filegroup during database creation and that configuration cannot be changed later. If you are running out of space, you might want to clear older Query Store data by using the following statement.

```sql
ALTER DATABASE <db_name> SET QUERY_STORE CLEAR;
```

Alternatively, you might want to clear up only ad hoc query data, since it is less relevant for query optimizations and plan analysis but takes up just as much space.

In Azure Synapse Analytics, clearing the Query Store is not available. Data is automatically retained for the past seven days.

#### Delete ad hoc queries

This purges ad hoc and internal queries from the Query Store so that the Query Store does not run out of space and remove queries we really need to track.

```sql
SET NOCOUNT ON
-- This purges adhoc and internal queries from
-- the Query Store in the current database
-- so that the Query Store does not run out of space
-- and remove queries we really need to track

DECLARE @id int;
DECLARE adhoc_queries_cursor CURSOR
FOR
    SELECT q.query_id
    FROM sys.query_store_query_text AS qt
    JOIN sys.query_store_query AS q
    ON q.query_text_id = qt.query_text_id
    JOIN sys.query_store_plan AS p
    ON p.query_id = q.query_id
    JOIN sys.query_store_runtime_stats AS rs
    ON rs.plan_id = p.plan_id
    WHERE q.is_internal_query = 1  -- is it an internal query then we dont care to keep track of it
       OR q.object_id = 0 -- if it does not have a valid object_id then it is an adhoc query and we don't care about keeping track of it
    GROUP BY q.query_id
    HAVING MAX(rs.last_execution_time) < DATEADD (minute, -5, GETUTCDATE())  -- if it has been more than 5 minutes since the adhoc query ran
    ORDER BY q.query_id;
OPEN adhoc_queries_cursor ;
FETCH NEXT FROM adhoc_queries_cursor INTO @id;
WHILE @@fetch_status = 0
BEGIN
    PRINT 'EXEC sp_query_store_remove_query ' + str(@id);
    EXEC sp_query_store_remove_query @id;
    FETCH NEXT FROM adhoc_queries_cursor INTO @id;
END
CLOSE adhoc_queries_cursor;
DEALLOCATE adhoc_queries_cursor;
```

You can define your own procedure with different logic for clearing up data you no longer want.

The previous example uses the `sp_query_store_remove_query` extended stored procedure for removing unnecessary data. You can also:

- Use `sp_query_store_reset_exec_stats` to clear runtime statistics for a given plan.
- Use `sp_query_store_remove_plan` to remove a single plan.
