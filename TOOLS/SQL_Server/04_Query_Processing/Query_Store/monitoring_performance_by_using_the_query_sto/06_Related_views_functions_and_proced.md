---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/monitoring_performance_by_using_the_query_sto/06_Related_views_functions_and_proced"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor performance by using the Query Store - Related views, functions, and procedures

[← Find waiting queries](<05_Find_waiting_queries.md>) · [Related content →](<07_Related_content.md>) · section 6/7 of [Monitor performance by using the Query Store](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Query Store provides insight on query plan choice and performance for SQL Server, Azure SQL Database, Azure SQL Managed Instance, and Azure Synapse Analytics. Query Store captures history of queries, plans, and runtime statistics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store](https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

View and manage Query Store through Management Studio or by using the following views and procedures.

### Query Store functions

Functions help operations with the Query Store.

    :::column:::
        [sys.fn_stmt_sql_handle_from_sql_stmt](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-stmt-sql-handle-from-sql-stmt-transact-sql)
    :::column-end:::

### Query Store catalog views

Catalog views present information about the Query Store.

    :::column:::
        [sys.database_query_store_options](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-query-store-options-transact-sql)
    :::column-end:::
    :::column:::
        [sys.query_context_settings](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-query-context-settings-transact-sql)
    :::column-end:::
    :::column:::
        [sys.query_store_plan](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-query-store-plan-transact-sql)
    :::column-end:::
    :::column:::
        [sys.query_store_query](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-query-store-query-transact-sql)
    :::column-end:::
    :::column:::
        [sys.query_store_query_text](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-query-store-query-text-transact-sql)
    :::column-end:::
    :::column:::
        [sys.query_store_runtime_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-query-store-runtime-stats-transact-sql)
    :::column-end:::
    :::column:::
        [sys.query_store_wait_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-query-store-wait-stats-transact-sql)
    :::column-end:::
    :::column:::
        [sys.query_store_runtime_stats_interval](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-query-store-runtime-stats-interval-transact-sql)
    :::column-end:::
    :::column:::
        [sys.database_query_store_internal_state](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-query-store-internal-state-transact-sql)
    :::column-end:::
    :::column:::
    :::column-end:::

### Query Store stored procedures

Stored procedures configure the Query Store.

    :::column:::
        [sp_query_store_flush_db](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-query-store-flush-db-transact-sql)
    :::column-end:::
    :::column:::
        [sp_query_store_reset_exec_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-query-store-reset-exec-stats-transact-sql)
    :::column-end:::
    :::column:::
        [sp_query_store_force_plan](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-query-store-force-plan-transact-sql)
    :::column-end:::
    :::column:::
        [sp_query_store_unforce_plan](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-query-store-unforce-plan-transact-sql)
    :::column-end:::
    :::column:::
        [sp_query_store_remove_plan](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-query-store-remove-plan-transact-sql)
    :::column-end:::
    :::column:::
        [sp_query_store_remove_query](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-query-store-remove-query-transact-sql)
    :::column-end:::
    :::column:::
        [sp_query_store_clear_message_queues](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-query-store-clear-message-queues-transact-sql)
    :::column-end:::
    :::column:::
        `sp_query_store_consistency_check` (Transact-SQL)<sup>1</sup>
    :::column-end:::

<sup>1</sup> In extreme scenarios Query Store can enter an ERROR state because of internal errors. Starting with SQL Server 2017 (14.x), if this happens, Query Store can be recovered by executing the `sp_query_store_consistency_check` stored procedure in the affected database. See [sys.database_query_store_options](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-query-store-options-transact-sql) for more details described in the `actual_state_desc` column description.

<a id="Scenarios"></a>
<a id="OptionMgmt"></a>

## Query Store maintenance

Best practices and recommendations for maintenance and management of the Query Store have been expanded in this article: [Best practices for managing the Query Store](<../manage_the_query_store/_index.md>).

<a id="Performance"></a>

## Performance auditing and troubleshooting

For more information about diving into performance tuning with Query Store, see [Tune performance with the Query Store](<../tune_performance_with_the_query_store.md>).

Other performance topics:
- [Query Store Usage Scenarios](<../query_store_usage_scenarios/_index.md>)
