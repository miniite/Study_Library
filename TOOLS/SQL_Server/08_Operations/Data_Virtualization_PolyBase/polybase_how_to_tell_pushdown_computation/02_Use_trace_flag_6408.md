---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_how_to_tell_pushdown_computation/02_Use_trace_flag_6408"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-how-to-tell-pushdown-computation"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to tell if external pushdown occurred - Use trace flag 6408

[← Is my query benefitting from external pushdown?](<01_Is_my_query_benefitting_from_exter.md>) · [Use DMV →](<03_Use_DMV.md>) · section 2/3 of [How to tell if external pushdown occurred](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - If a PolyBase query is performing slowly, you should determine if pushdown of your PolyBase query is occurring. Queries benefit from PolyBase external pushdown.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-how-to-tell-pushdown-computation](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-how-to-tell-pushdown-computation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, the estimated execution plan doesn't expose the remote query plan. You only see the remote query operator object. For example, an estimated execution plan from SQL Server Management Studio (SSMS):

![Screenshot of an estimated execution plan in SSMS.](<../../../_media/1_exec_plan_without_t6408_ssms_2e73c1.png>)

Starting in SQL Server 2019 (15.x), you can enable a new trace flag 6408 globally using [DBCC TRACEON](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-traceon-transact-sql). For example:

```sql
DBCC TRACEON (6408, -1);
```

This trace flag works only with estimated execution plans and has no effect on actual execution plans. This trace flag exposes information about the Remote Query operator that shows what happens during the Remote Query phase.

[Execution plan overview](<../../../04_Query_Processing/Execution_Plans/execution_plans.md>) are read from right to left, as indicated by the direction of the arrows. If an operator is to the right of another operator, it's *before* it. If an operator is to the left of another operator, it's *after* it.

- In SSMS, highlight the query and select **Display Estimated Execution Plan** from the toolbar or use **Ctrl**+**L**.

Each of the following examples includes the output from SSMS.

### Pushdown of filter predicate (view with execution plan)

Consider the following query, which uses a filter predicate in the WHERE clause:

```sql
SELECT *
FROM [Person].[BusinessEntity] AS be
WHERE be.BusinessEntityID = 17907;
```

If the filter predicate is pushed down, the filter operator appears before the external operator in the execution plan. When the filter operator is before the external operator, the filtering happens before the query engine retrieves data from the external data source, which means the filter predicate is pushed down.

#### With pushdown of filter predicate (view with execution plan)

When you enable trace flag 6408, you see extra information in the estimated execution plan output.

In SSMS, the remote query plan appears as Query 2 (`sp_execute_memo_node_1`) in the estimated execution plan. It corresponds to the Remote Query operator in Query 1. For example:

![Screenshot of an execution plan with filter predicate pushdown from SSMS.](<../../../_media/3_exec_plan_with_t6408_filter_pushdown_s_c256eb.png>)

#### Without pushdown of filter predicate (view with execution plan)

If the filter predicate isn't pushed down, the filter operator appears after the external operator.

The estimated execution plan from SSMS:

![Screenshot of an execution plan without filter predicate pushdown from SSMS.](<../../../_media/5_exec_plan_with_t6408_no_filter_pushdow_a31581.png>)

### Pushdown of JOIN

Consider the following query that uses the `JOIN` operator for two external tables on the same external data source:

```sql
SELECT be.BusinessEntityID,
       bea.AddressID
FROM [Person].[BusinessEntity] AS be
     INNER JOIN [Person].[BusinessEntityAddress] AS bea
         ON be.BusinessEntityID = bea.BusinessEntityID;
```

If the query engine pushes the `JOIN` operation to the external data source, the Join operator appears before the external operator. In this example, both `[BusinessEntity]` and `[BusinessEntityAddress]` are external tables.

#### With pushdown of join (view with execution plan)

The estimated execution plan from SSMS:

![Screenshot of an execution plan with join pushdown from SSMS.](<../../../_media/7_exec_plan_with_t6408_join_pushdown_ssm_980b49.png>)

#### Without pushdown of join (view with execution plan)

If the query engine doesn't push the `JOIN` operation to the external data source, the Join operator appears after the external operator. In SSMS, the query plan for `sp_execute_memo_node` includes the external operator. This operator is part of the Remote Query operator in Query 1.

The estimated execution plan from SSMS:

![Screenshot of an execution plan without join pushdown from SSMS.](<../../../_media/9_exec_plan_with_t6408_no_join_pushdown_93a81e.png>)

### Pushdown of aggregation (view with execution plan)

Consider the following query, which uses an aggregate function:

```sql
SELECT SUM([Quantity]) AS Quant
FROM [AdventureWorks2022].[Production].[ProductInventory];
```

#### With pushdown of aggregation (view with execution plan)

If the aggregation is pushed down, the aggregation operator appears before the external operator. When the aggregation operator is before the external operator, the query performs the aggregation before selecting data from the external data source, which means the aggregation is pushed down.

The estimated execution plan from SSMS:

![Screenshot of an execution plan with aggregate pushdown from SSMS.](<../../../_media/11_exec_plan_with_t6408_aggregate_pushdo_1f6c8c.png>)

#### Without pushdown of aggregation (view with execution plan)

If the aggregation isn't pushed down, the aggregation operator is after the external operator.

The estimated execution plan from SSMS:

![Screenshot of an execution plan without aggregate pushdown from SSMS.](<../../../_media/13_exec_plan_with_t6408_no_aggregate_pus_4f0011.png>)

<a id="dmv"></a>
