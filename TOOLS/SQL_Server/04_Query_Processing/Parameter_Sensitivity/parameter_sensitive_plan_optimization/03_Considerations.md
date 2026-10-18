---
id: "TOOLS/SQL_Server/04_Query_Processing/Parameter_Sensitivity/parameter_sensitive_plan_optimization/03_Considerations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Parameter_Sensitivity"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/parameter-sensitive-plan-optimization"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Parameter Sensitive Plan optimization - Considerations

[← Remarks](<02_Remarks.md>) · [Known issues →](<04_Known_issues.md>) · section 3/5 of [Parameter Sensitive Plan optimization](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn about Parameter Sensitive Plan Optimization in the Query Store.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/parameter-sensitive-plan-optimization](https://learn.microsoft.com/en-us/sql/relational-databases/performance/parameter-sensitive-plan-optimization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- To enable PSP optimization, enable database compatibility level 160 for the database you're connected to when executing the query.

- For additional insights into the PSP optimization feature, we recommend that Query Store integration is enabled, by turning on the Query Store. The following example turns on the Query Store for a preexisting database called `MyNewDatabase`:

```sql
ALTER DATABASE [MyNewDatabase]
SET QUERY_STORE = ON (
    OPERATION_MODE = READ_WRITE,
    QUERY_CAPTURE_MODE = AUTO
);
```

> **Note**
> Starting with SQL Server 2022 (16.x), Query Store is now enabled by default for all newly created databases.

- To disable PSP optimization at the database level, use the `ALTER DATABASE SCOPED CONFIGURATION SET PARAMETER_SENSITIVE_PLAN_OPTIMIZATION = OFF` database scoped configuration.

- To disable PSP optimization at the query level, use the `DISABLE_PARAMETER_SENSITIVE_PLAN` query hint.

- If parameter sniffing is disabled by trace flag 4136, `PARAMETER_SNIFFING` database scoped configuration, or the `USE HINT('DISABLE_PARAMETER_SNIFFING')` query hint, PSP optimization is disabled for the associated workloads and execution contexts. For more information, see [Query hints](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-query) and [ALTER DATABASE SCOPED CONFIGURATION](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-scoped-configuration-transact-sql).

- The number of unique plan variants per dispatcher stored in the plan cache is limited to avoid cache bloating. The internal threshold isn't documented. Since each SQL batch has the potential of creating multiple plans, and each query variant plan has an independent entry in the plan cache, it's possible to reach the default maximum number of allowed plan entries. If the plan cache eviction rate is observably high, or the sizes of the `CACHESTORE_OBJCP` and `CACHESTORE_SQLCP` [cache stores](https://learn.microsoft.com/en-us/previous-versions/tn-archive/cc293624(v=technet.10)) are excessive, you should consider applying [trace flag 174](https://support.microsoft.com/help/3026083).

- The number of unique plan variants stored for a query in the Query Store store is limited by the `max_plans_per_query` configuration option. As query variants can have more than one plan, a total of 200 plans can be present per query within the Query Store. This number includes all query variant plans for all the dispatchers that belong to a parent query. Consider increasing the `max_plans_per_query` Query Store configuration option.

  - An example of how the number of unique plans can exceed the default Query Store `max_plans_per_query` limit would be a scenario in which you have the following behavior. Let's assume that you have query with a Query ID of 10, which has two dispatcher plans and each dispatcher plan has 20 query variants each (40 query variants in total). The total number of plans for Query ID 10 is 40 plans for the query variants and the two dispatcher plans. It's also possible that the parent query itself (Query ID 10) can have 5 regular (non-dispatcher) plans. This makes 47 plans (40 from query variants, 2 dispatcher, and 5 non-PSP related plans). Further, if each query variant also has an average of five plans, it's possible in this scenario to have more than 200 plans in the Query Store for a parent query. This would also depend upon heavy data skew in the dataset(s) that this example parent query might be referencing.

- For each query variant mapping to a given dispatcher:

  - The `query_plan_hash` is unique. This column is available in `sys.dm_exec_query_stats`, and other dynamic management views and catalog tables.
  - The `plan_handle` is unique. This column is available in `sys.dm_exec_query_stats`, `sys.dm_exec_sql_text`, `sys.dm_exec_cached_plans`, and in other Dynamic Management Views and Functions, and catalog tables.
  - The `query_hash` is common to other variants mapping to the same dispatcher, so it's possible to determine aggregate resource usage for queries that differ only by input parameter values. This column is available in `sys.dm_exec_query_stats`, `sys.query_store_query`, and other Dynamic Management Views and catalog tables.
  - The `sql_handle` is unique due to special PSP optimization identifiers being added to the query text during compilation. This column is available in `sys.dm_exec_query_stats`, `sys.dm_exec_sql_text`, `sys.dm_exec_cached_plans`, and in other Dynamic Management Views and Functions, and catalog tables. The same handle information is available in the Query Store as the `last_compile_batch_sql_handle` column in the `sys.query_store_query` catalog table.
  - The `query_id` is unique in the Query Store. This column is available in `sys.query_store_query`, and other Query Store catalog tables.

### Plan forcing in Query Store

Uses the same [sp_query_store_force_plan](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-query-store-force-plan-transact-sql) and [sp_query_store_unforce_plan](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-query-store-unforce-plan-transact-sql) stored procedures to operate on dispatcher or variant plans.

If a variant is forced, the parent dispatcher isn't forced.
If a dispatcher is forced, only variants from that dispatcher are considered eligible for use:

- Previously forced variants from other dispatchers become inactive but retain the *forced* status until their dispatcher is forced again
- Previously forced variants in the same dispatcher that had become inactive are forced again

### Query Store query hint behavior

- When a Query Store hint is added to a query variant (child query), the hint is applied in the same manner as a non-PSP query. Query variant hints do have higher precedence if a hint has also been applied to the parent query in Query Store.

- When a Query Store hint is added to the parent query and the child query (query variant) doesn't have an existing Query Store hint, the child query (query variant) inherits the hint from the parent query.

- If a Query Store query hint is removed from the parent query, the child queries (query variants) also have the hint removed.
- If a `RECOMPILE` hint is added to the parent query, the system will generate non-PSP plans after any existing query variant plans have been removed from the plan cache, as the PSP feature doesn't operate on queries that have a `RECOMPILE` hint.
- Query Store hint results can be observed using the Extended Events `query_store_hints_application_success` and `query_store_hints_application_failed` events. For the [sys.query_store_query_hints](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-query-store-query-hints-transact-sql#sysquery_store_query_hints-transact-sql) table, it contains information regarding the query hint that has been applied. If the hint has only been applied on a parent query, the system catalog contains the hint information for the parent query, but not for its child queries although the child queries inherit the parent query's' hint.

PSP with query hints and plan forcing behavior can be summarized in the following table:

| Query variant hint or plan | Parent has user-applied hint | Parent has feedback-applied hint | Parent has manually forced plan | Parent has APC <sup>1</sup> forced plan |
| --- | :---: | :---: | :---: | :---: |
| **Hint via user** | Query variant hint | Query variant hint | Query variant hint | N/A |
| **Hint via feedback** | Query variant hint | Query variant hint | Query variant hint | N/A |
| **Plan&nbsp;forced&nbsp;by&nbsp;user** | Query&nbsp;variant<br />forced&nbsp;plan | Query&nbsp;variant<br />forced&nbsp;plan | Query&nbsp;variant<br />forced&nbsp;plan | Query&nbsp;variant<br />forced&nbsp;plan |
| **Plan&nbsp;forced&nbsp;by&nbsp;APC** | Query&nbsp;variant<br />forced&nbsp;plan | Query&nbsp;variant<br />forced&nbsp;plan | Query&nbsp;variant<br />forced&nbsp;plan | Query&nbsp;variant<br />forced&nbsp;plan |
| **No&nbsp;hint&nbsp;or&nbsp;forced&nbsp;plan** | Parent&nbsp;user's&nbsp;hint | No hint | No action | No action |

<sup>1</sup> Automatic plan correction component of the automatic tuning feature

### Extended Events

- `parameter_sensitive_plan_optimization_skipped_reason`: Occurs when the parameter sensitive plan feature is skipped. Use this event to monitor the reason why PSP optimization is skipped.

  The following query shows all of the possible reasons why PSP was skipped:

  ```sql
  SELECT map_value
  FROM sys.dm_xe_map_values
  WHERE [name] = 'psp_skipped_reason_enum'
  ORDER BY map_key;
  ```

- `parameter_sensitive_plan_optimization`: Occurs when a query uses PSP optimization feature. Debug channel only. Some fields of interest might be:
  - ***is_query_variant***: describes if this is a dispatcher plan (parent) or a query variant plan (child)
  - ***predicate_count***: number of predicates selected by PSP
  - ***query_variant_id***: displays the query variant ID. A value of 0 means the object is a dispatcher plan (parent).

- `query_with_parameter_sensitivity`: This event when fired will display the number of predicates that the feature found interesting, more details in json format regarding the interesting predicates, as well as if PSPO is supported for the predicate or predicates.

- Example output from the `query_with_parameter_sensitivity` extended event

| Field | Value |
| --- | --- |
| interesting_predicate_count | 3 |
| interesting_predicate_details | {"Predicates":[{"ColumnId":7,"TableId":1221579390,"Skewness":475038.75},{"ColumnId":7,"TableId":1221579390,"Skewness":475038.75},{"ColumnId":7,"TableId":1221579390,"Skewness":475038.75}]} |
| psp_optimization_supported | True |
| query_type | 195 |

### SQL Server Audit behavior

PSP optimization provides audit data for the dispatcher plan statement, and any query variants associated with the dispatcher. The `additional_information` column within SQL Server Audit also provides the appropriate T-SQL stack information for query variants. Using the `MyNewDatabase` database as an example, if this database has a table called `T2` and a stored procedure with the name of `usp_test`, after the execution of the usp_test stored procedure, the audit log might contain the following entries:

| action_id | object_name | statement | additional_information |
| --- | --- | --- | --- |
| AUSC | | | `<action_info xmlns="http://schemas.microsoft.com/sqlserver/2008/sqlaudit_data"><session><![CDATA[Audit_Testing_Psp$A]]></session><action>event enabled</action><startup_type>manual</startup_type><object><![CDATA[audit_event]]></object></action_info>` |
| EX | usp_test | exec usp_test 300 | |
| SL | T2 | select * from dbo.t2 where ID=@id | `<tsql_stack><frame nest_level = '1' database_name = 'MyNewDatabase' schema_name = 'dbo' object_name = 'usp_test'/></tsql_stack>` |
| SL | T2 | select * from dbo.t2 where ID=@id option (PLAN PER VALUE(ObjectID = 933578364, QueryVariantID = 1, predicate_range([MyNewDatabase].[dbo].[T2].[ID] = @id, 100.0, 100000.0))) | `tsql_stack><frame nest_level = '1' database_name = 'MyNewDatabase' schema_name = 'dbo' object_name = 'usp_test'/></tsql_stack>` |
| EX | usp_test | exec usp_test 60000 | |
| SL | T2 | select * from dbo.t2 where ID=@id | `<tsql_stack><frame nest_level = '1' database_name = 'MyNewDatabase' schema_name = 'dbo' object_name = 'usp_test'/></tsql_stack>` |
| SL | T2 | select * from dbo.t2 where ID=@id option (PLAN PER VALUE(ObjectID = 933578364, QueryVariantID = 3, predicate_range([TestDB_FOR_PSP].[dbo].[T2].[ID] = @id, 100.0, 100000.0))) | `<tsql_stack><frame nest_level = '1' database_name = 'MyNewDatabase' schema_name = 'dbo' object_name = 'usp_test'/></tsql_stack>` |
