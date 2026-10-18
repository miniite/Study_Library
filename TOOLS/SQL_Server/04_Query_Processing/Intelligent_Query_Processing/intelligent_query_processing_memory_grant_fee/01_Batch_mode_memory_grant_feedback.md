---
id: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing/intelligent_query_processing_memory_grant_fee/01_Batch_mode_memory_grant_feedback"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-memory-grant-feedback"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Memory grant feedback - Batch mode memory grant feedback

[← overview](<_index.md>) · [Row mode memory grant feedback →](<02_Row_mode_memory_grant_feedback.md>) · section 1/5 of [Memory grant feedback](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn about Memory grant feedback, part of the Intelligent Query Processing (IQP) feature set.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-memory-grant-feedback](https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-memory-grant-feedback); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to**: SQL Server 2017 (14.x) and later versions, Azure SQL Database, and Azure SQL Managed Instance (database compatibility level 140 and higher).

A query's execution plan includes the minimum required memory needed for execution and the ideal memory grant size to have all rows fit in memory. Performance suffers when memory grant sizes are incorrectly sized. Excessive grants result in wasted memory and reduced concurrency. Insufficient memory grants cause expensive spills to disk. By addressing repeating workloads, batch mode memory grant feedback recalculates the actual memory required for a query and then updates the grant value for the cached plan. When an identical query statement is executed, the query uses the revised memory grant size, reducing excessive memory grants that affect concurrency and fixing underestimated memory grants that cause expensive spills to disk.

The following graph shows one example of using batch mode adaptive memory grant feedback. For the first execution of the query, duration was **88 seconds** due to high spills:

```sql
DECLARE @EndTime AS DATETIME = '2016-09-22 00:00:00.000';
DECLARE @StartTime AS DATETIME = '2016-09-15 00:00:00.000';

SELECT TOP 10 hash_unique_bigint_id
FROM dbo.TelemetryDS
WHERE Timestamp BETWEEN @StartTime AND @EndTime
GROUP BY hash_unique_bigint_id
ORDER BY MAX(max_elapsed_time_microsec) DESC;
```

![Screenshot of Graph of granted versus spilled MBs of memory, indicating high spills.](<../../../_media/2_AQPGraphHighSpills_ea2531.png>)

With memory grant feedback enabled, for the second execution, duration is **1 second** (down from 88 seconds), spills are removed entirely, and the grant is higher:

![Screenshot of Graph of granted versus spilled MBs of memory, indicating no spills.](<../../../_media/3_AQPGraphNoSpills_52a1d6.png>)

### Memory grant feedback sizing

For an excessive memory grant condition, if the granted memory is more than two times the size of the actual used memory, memory grant feedback will recalculate the memory grant and update the cached plan. Plans with memory grants under 1 MB won't be recalculated for overages.

For an insufficiently sized memory grant condition that result in a spill to disk for batch mode operators, memory grant feedback will trigger a recalculation of the memory grant. Spill events are reported to memory grant feedback and can be surfaced via the `spilling_report_to_memory_grant_feedback` extended event. This event returns the node ID from the plan and spilled data size of that node.

The adjusted memory grant shows up in the actual (post-execution) plan via the `GrantedMemory` property.

You can see this property in the root operator of the graphical showplan or in the showplan XML output:

```xml
<MemoryGrantInfo SerialRequiredMemory="1024" SerialDesiredMemory="10336" RequiredMemory="1024" DesiredMemory="10336" RequestedMemory="10336" GrantWaitTime="0" GrantedMemory="10336" MaxUsedMemory="9920" MaxQueryMemory="725864" />
```

To have your workloads automatically eligible for this improvement, enable compatibility level 140 for the database.

Example:

```sql
ALTER DATABASE [WideWorldImportersDW]
SET COMPATIBILITY_LEVEL = 140;
```

### Memory grant feedback and parameter sensitive scenarios

Different parameter values might also require different query plans in order to remain optimal. This type of query is defined as "parameter-sensitive."

For parameter-sensitive plans, memory grant feedback will disable itself on a query if it has unstable memory requirements. The memory grant feedback feature is disabled after several repeated runs of the query and this can be observed by monitoring the `memory_grant_feedback_loop_disabled` extended event. This condition is mitigated with the [persistence and percentile mode for memory grant feedback](#percentile-and-persistence-mode-memory-grant-feedback) introduced in SQL Server 2022 (16.x). The persistence feature of memory grant feedback requires the Query Store to be enabled in the database and set to "read write" mode.

For more information about parameter sniffing and parameter sensitivity, see the [Query Processing Architecture Guide](<../../Query_Optimizer/query_processing_architecture_guide/_index.md>).

#### Memory grant feedback caching

Feedback can be stored in the cached plan for a single execution. It's the consecutive executions of that statement, however, that benefit from the memory grant feedback adjustments. This feature applies to repeated execution of statements. Memory grant feedback will change only the cached plan. Prior to SQL Server 2022 (16.x), changes weren't captured in the Query Store.

Feedback isn't persisted if the plan is evicted from cache. Feedback will also be lost if there's a failover. A statement using `OPTION (RECOMPILE)` creates a new plan and doesn't cache it. Since it isn't cached, no memory grant feedback is produced, and it isn't stored for that compilation and execution. However, if an equivalent statement (that is, with the same query hash) that **didn't** use `OPTION (RECOMPILE)` was cached and then re-executed, the second and later consecutive executions can benefit from memory grant feedback.

#### Track memory grant feedback activity

You can track memory grant feedback events using the `memory_grant_updated_by_feedback` extended event. This event tracks the current execution count history, the number of times the plan has been updated by memory grant feedback, the ideal additional memory grant before modification and the ideal additional memory grant after memory grant feedback has modified the cached plan.

#### Memory grant feedback, resource governor and query hints

The actual memory granted honors the query memory limit determined by the resource governor or query hint.

#### Disable batch mode memory grant feedback without changing the compatibility level

Memory grant feedback can be disabled at the database or statement scope while still maintaining database compatibility level 140 and higher. To disable batch mode memory grant feedback for all query executions originating from the database, execute the Transact-SQL statements below within the context of the applicable database.

- In SQL Server 2017 (14.x):

  ```sql
  ALTER DATABASE SCOPED CONFIGURATION
  SET DISABLE_BATCH_MODE_MEMORY_GRANT_FEEDBACK = ON;
  ```

- In SQL Server 2019 (15.x) and later versions, and in Azure SQL Database:

  ```sql
  ALTER DATABASE SCOPED CONFIGURATION
  SET BATCH_MODE_MEMORY_GRANT_FEEDBACK = OFF;
  ```

When enabled, this setting will appear as enabled in [sys.database_scoped_configurations](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-scoped-configurations-transact-sql).

To re-enable batch mode memory grant feedback for all query executions originating from the database, execute the Transact-SQL statements within the context of the applicable database.

- In SQL Server 2017 (14.x):

  ```sql
  ALTER DATABASE SCOPED CONFIGURATION
  SET DISABLE_BATCH_MODE_MEMORY_GRANT_FEEDBACK = OFF;
  ```

- In SQL Server 2019 (15.x) and later versions, and in Azure SQL Database:

  ```sql
  ALTER DATABASE SCOPED CONFIGURATION
  SET BATCH_MODE_MEMORY_GRANT_FEEDBACK = ON;
  ```

You can also disable batch mode memory grant feedback for a specific query by designating `DISABLE_BATCH_MODE_MEMORY_GRANT_FEEDBACK` as a [USE HINT query hint](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-query#use_hint). For example:

```sql
SELECT *
FROM Person.Address
WHERE City = 'SEATTLE'
      AND PostalCode = 98104
OPTION (USE HINT('DISABLE_BATCH_MODE_MEMORY_GRANT_FEEDBACK'));
```

A `USE HINT` query hint takes precedence over a [database scoped configuration](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-scoped-configuration-transact-sql) or trace flag setting.
