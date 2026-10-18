---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/manage_the_query_store"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/manage-the-query-store"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for managing the Query Store

**Learn page, split into 7 sections** · `best-practice` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/manage-the-query-store)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn best practices for managing the SQL Server Query Store, including version specific details, managing custom capture policies, and other performance features.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/manage-the-query-store](https://learn.microsoft.com/en-us/sql/relational-databases/performance/manage-the-query-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This article outlines the management of the SQL Server Query Store and the surrounding features.

- For more information on configuring and administering with the Query Store, see [Monitoring performance by using the Query Store](<../monitoring_performance_by_using_the_query_sto/_index.md>).

> **Note**
> In SQL Server 2022 (16.x), Query Store is now enabled by default for all newly created SQL Server databases to help better track performance history, troubleshoot query plan–related issues, and enable new query processor capabilities.

### <a id="QueryStoreOptions"></a> Query Store defaults in Azure SQL Database

This section describes optimal configuration defaults in Azure SQL Database that are designed to ensure reliable operation of the Query Store and dependent features. Default configuration is optimized for continuous data collection, that is minimal time spent in OFF/READ_ONLY states. For more information about all available Query Store options, see [ALTER DATABASE SET options (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options#query_store_option-).

| Configuration | Description | Default | Comment |
| --- | --- | --- | --- |
| MAX_STORAGE_SIZE_MB |Specifies the limit for the data space that Query Store can take inside the customer database |100 prior to SQL Server 2019 (15.x)<br />1000 starting with SQL Server 2019 (15.x) |Enforced for new databases |
| INTERVAL_LENGTH_MINUTES |Defines size of time window during which collected runtime statistics for query plans are aggregated and persisted. Every active query plan has at most one row for a period of time defined with this configuration |60 |Enforced for new databases |
| STALE_QUERY_THRESHOLD_DAYS |Time-based cleanup policy that controls the retention period of persisted runtime statistics and inactive queries |30 |Enforced for new databases and databases with previous default (367) |
| SIZE_BASED_CLEANUP_MODE |Specifies whether automatic data cleanup takes place when Query Store data size approaches the limit |AUTO |Enforced for all databases |
| QUERY_CAPTURE_MODE |Specifies whether all queries or only a subset of queries are tracked |AUTO |Enforced for all databases |
| DATA_FLUSH_INTERVAL_SECONDS |Specifies maximum period during which captured runtime statistics are kept in memory, before flushing to disk |900 |Enforced for new databases |

> **Important**
> These defaults are automatically applied in the final stage of Query Store activation in an Azure SQL Database. After it's enabled, Azure SQL Database won't change configuration values that are set by customers, unless they negatively affect primary workload or reliable operations of the Query Store.

> **Note**
> Query Store cannot be disabled in Azure SQL Database single database and Elastic Pool. Executing `ALTER DATABASE [database] SET QUERY_STORE = OFF` will return the warning `'QUERY_STORE=OFF' is not supported in this version of SQL Server.`

If you want to stay with your custom settings, use [ALTER DATABASE with Query Store options](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options#query-store) to revert configuration to the previous state. Check out [Best Practices with the Query Store](<../best_practice_with_the_query_store/_index.md>) in order to learn how to choose optimal configuration parameters.

> **Note**
  > Many `ALTER DATABASE` operations invalidate the plan cache for the affected database, including changes to database options, collation, compatibility level, database-scoped configurations, and filegroup properties. After the operation clears the plan cache, subsequent query executions require recompilation, which might affect system performance.

## Sections (read in order)

1. [Set the optimal Query Store Capture Mode](<01_Set_the_optimal_Query_Store_Captur.md>)
2. [Custom capture policies](<02_Custom_capture_policies.md>)
3. [Query Store maximum size](<03_Query_Store_maximum_size.md>)
4. [Data Flush Interval (minutes)](<04_Data_Flush_Interval_minutes.md>)
5. [Modify Query Store defaults](<05_Modify_Query_Store_defaults.md>)
6. [Query Store maintenance](<06_Query_Store_maintenance.md>)
7. [Related content](<07_Related_content.md>)
