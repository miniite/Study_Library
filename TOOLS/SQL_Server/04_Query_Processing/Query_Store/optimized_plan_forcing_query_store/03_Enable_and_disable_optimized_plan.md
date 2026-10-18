---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/optimized_plan_forcing_query_store/03_Enable_and_disable_optimized_plan"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-plan-forcing-query-store"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimized plan forcing with Query Store - Enable and disable optimized plan forcing

[← Considerations](<02_Considerations.md>) · [Examples →](<04_Examples.md>) · section 3/4 of [Optimized plan forcing with Query Store](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn about optimized plan forcing and optimization replay scripts in Query Store.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-plan-forcing-query-store](https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-plan-forcing-query-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can enable or disable optimized plan forcing for a database. When optimized plan forcing is enabled for a database, you can disable it for individual queries using the `DISABLE_OPTIMIZED_PLAN_FORCING` query hint. You can also disable optimized plan forcing for a query plan which is forced in Query Store.

### Enable or disable optimized plan forcing for a database

Optimized plan forcing is enabled by default for new databases created in SQL Server 2022 (16.x) and higher. The Query Store must be enabled for every database where optimized plan forcing is used. Upgraded instances with existing databases, or databases restored from a lower version of SQL Server, have optimized plan forcing enabled by default.

To enable optimized plan forcing at the database level, use the `ALTER DATABASE SCOPED CONFIGURATION SET OPTIMIZED_PLAN_FORCING = ON` database scoped configuration. You must enable Query Store if it isn't already enabled. Find example code in [Example A](#a-enable-query-store-and-optimized-plan-forcing-for-a-database), or learn more about Query Store in [Monitor performance by using the Query Store](<../monitoring_performance_by_using_the_query_sto/_index.md>).

To disable optimized plan forcing at the database level, use the `ALTER DATABASE SCOPED CONFIGURATION SET OPTIMIZED_PLAN_FORCING = OFF` database scoped configuration.

### Disable optimized plan forcing with a query hint

When the optimized plan forcing feature is enabled in a database, you can disable optimized plan forcing for an individual query by using the `DISABLE_OPTIMIZED_PLAN_FORCING` [query hint](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-query).

Find an example of applying this query hint in [Example E](#e-disable-optimized-plan-forcing-for-a-query).

### Force a plan with Query Store, but disable optimized plan forcing

The [sp_query_store_force_plan](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-query-store-force-plan-transact-sql) procedure includes a `disable_optimized_plan_forcing` parameter. In order to use this parameter, an extra parameter is required by the `sp_query_store_force_plan` stored procedure. The extra parameter is called `@replica_group_id`. By default, the primary `@replica_group_id` has a value of one (`1`) even in the case where there are no configured secondary replicas.

Find an example of applying the appropriate parameters to the `sp_query_store_force_plan` stored procedure in [Example C](#c-force-a-plan-and-disable-optimized-plan-forcing-in-query-store).

The `sys.query_store_plan` catalog view includes columns that indicate if the plan has an associated optimization replay script, and adds a new state to existing failure reason column specific to associated optimization replay script. Learn more in [sys.query_store_plan](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-query-store-plan-transact-sql).
