---
id: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Cardinality_Estimator/cardinality_estimation_sql_server/05_How_to_activate_the_best_query_pla"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Cardinality_Estimator"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/cardinality-estimation-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Cardinality Estimation (SQL Server) - How to activate the best query plan

[← Steps to assess the CE version](<04_Steps_to_assess_the_CE_version.md>) · [Constant folding and expression evaluation during Cardinality Estimation →](<06_Constant_folding_and_expression_ev.md>) · section 5/8 of [Cardinality Estimation (SQL Server)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - The SQL Server Query Optimizer selects query plans that have the lowest estimated processing cost, which it determines based on rows processed and a cost model.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/cardinality-estimation-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/performance/cardinality-estimation-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Suppose that with CE 120 or above, a less efficient query plan is generated for your query. Here are some options you have to activate the better plan, ordered from the largest scope to the smallest:

- You could set the database compatibility level to a value lower than the latest available, for your whole database.

  - For example, setting the compatibility level 110 or lower activates CE 70, but it makes all queries subject to the previous CE model.

  - Further, setting a lower compatibility level also misses a number of improvements in the query optimizer for latest versions, and affects all queries against the database.

- You could use `LEGACY_CARDINALITY_ESTIMATION` database scoped configuration option, to have the whole database use the older CE, while retaining other improvements in the query optimizer.

- You could use `LEGACY_CARDINALITY_ESTIMATION` query hint, to have a single query use the older CE, while retaining other improvements in the query optimizer.

- You could enforce the `LEGACY_CARDINALITY_ESTIMATION` via the Query Store hint feature, to have a single query use the older CE without changing the query.

- Force a different plan with Query Store.

### Database compatibility level

You can ensure your database is at a particular level by using the following Transact-SQL code for [ALTER DATABASE (Transact-SQL) compatibility level](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-compatibility-level).

> **Important**
> The database engine version numbers for SQL Server and Azure SQL Database aren't comparable with each other, and rather are internal build numbers for these separate products. The database engine for Azure SQL Server is based on the same code base as the SQL Server database engine. Most importantly, the database engine in Azure SQL Database always has the newest SQL database engine bits. Version 12 of Azure SQL Database is newer than version 15 of SQL Server.
> As of **November 2019**, in Azure SQL Database, the default compatibility level is 150 for newly created databases. Microsoft doesn't update Database Compatibility Level for existing databases. It's up to customers to do at their own discretion.

```sql
SELECT ServerProperty('ProductVersion');
GO

SELECT d.name, d.compatibility_level
FROM sys.databases AS d
WHERE d.name = 'yourDatabase';
GO
```

For pre-existing databases running at lower compatibility levels, as long as the application doesn't need to use enhancements that are only available in a higher database compatibility level, it's a valid approach to maintain the previous database compatibility level. For new development work, or when an existing application requires use of new features such as [Intelligent query processing in SQL databases](<../../../04_Query_Processing/Intelligent_Query_Processing/intelligent_query_processing/_index.md>), as well as some new Transact-SQL, plan to upgrade the database compatibility level to the latest available. For more information, see [Compatibility levels and Database Engine upgrades](https://learn.microsoft.com/en-us/sql/database-engine/install-windows/compatibility-certification#compatibility-levels-and-database-engine-upgrades).

> **Caution**
> Before changing database compatibility level, review [ALTER DATABASE (Transact-SQL) compatibility level](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-compatibility-level).

```sql
ALTER DATABASE <yourDatabase>
SET COMPATIBILITY_LEVEL = 150;
GO
```

For a SQL Server database set at compatibility level 120 or above, activation of the [trace flag 9481](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-traceon-trace-flags-transact-sql) forces the system to use the CE version 70.

### Legacy cardinality estimator

For a SQL Server database set at compatibility level 120 and above, the legacy cardinality estimator (CE version 70) can be activated at the database level by using the [ALTER DATABASE SCOPED CONFIGURATION](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-scoped-configuration-transact-sql).

```sql
ALTER DATABASE SCOPED CONFIGURATION
SET LEGACY_CARDINALITY_ESTIMATION = ON;
GO

SELECT name, value
FROM sys.database_scoped_configurations
WHERE name = 'LEGACY_CARDINALITY_ESTIMATION';
GO
```

### Modify query to use hint

Starting with SQL Server 2016 (13.x) SP1, modify the query to use the [Query Hint](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-query#use_hint) `USE HINT ('FORCE_LEGACY_CARDINALITY_ESTIMATION')`.

```sql
SELECT CustomerId, OrderAddedDate
FROM OrderTable
WHERE OrderAddedDate >= '2016-05-01'
OPTION (USE HINT ('FORCE_LEGACY_CARDINALITY_ESTIMATION'));
```

### Set a Query Store hint

Queries can be forced to use the legacy cardinality estimator *without modifying the query*, using [Query Store hints](<../../../04_Query_Processing/Query_Store/query_store_hints/_index.md>).

1. Identify the query in the [sys.query_store_query_text](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-query-store-query-text-transact-sql) and [sys.query_store_query](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-query-store-query-transact-sql) Query Store catalog views. For example, search for an executed query by text fragment:

   ```sql
   SELECT q.query_id, qt.query_sql_text
   FROM sys.query_store_query_text qt
   INNER JOIN sys.query_store_query q ON
   qt.query_text_id = q.query_text_id
   WHERE query_sql_text like N'%ORDER BY ListingPrice DESC%'
   AND query_sql_text not like N'%query_store%';
   ```

1. The following example applies a Query Store hint to force the legacy cardinality estimator on `query_id` 39, without modifying the query:

   ```sql
   EXEC sys.sp_query_store_set_hints @query_id= 39, @query_hints = N'OPTION(USE HINT(''FORCE_LEGACY_CARDINALITY_ESTIMATION''))';
   ```

  > **Note**
  > For more information, see [Query Store hints](<../../../04_Query_Processing/Query_Store/query_store_hints/_index.md>) (Preview). Currently, this feature is available only in Azure SQL Database.

### How to force a particular query plan

For the finest control, you could *force* the system to use the plan that was generated with CE 70 during your testing. After you *pin* your preferred plan, you can set your whole database to use the latest compatibility level and CE. The option is elaborated next.

The Query Store gives you different ways that you can force the system to use a particular query plan:

- Execute `sys.sp_query_store_force_plan`.

- In SQL Server Management Studio (SSMS), expand your **Query Store** node, right-click **Top Resource Consuming Nodes**, and then select **View Top Resource Consuming Nodes**. The display shows buttons labeled **Force Plan** and **Unforce Plan**.

For more information about the Query Store, see [Monitor performance by using the Query Store](<../../../04_Query_Processing/Query_Store/monitoring_performance_by_using_the_query_sto/_index.md>).
