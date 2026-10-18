---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_how_to_tell_pushdown_computation/03_Use_DMV"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-how-to-tell-pushdown-computation"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to tell if external pushdown occurred - Use DMV

[← Use trace flag 6408](<02_Use_trace_flag_6408.md>) · [overview ↑](<_index.md>) · section 3/3 of [How to tell if external pushdown occurred](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - If a PolyBase query is performing slowly, you should determine if pushdown of your PolyBase query is occurring. Queries benefit from PolyBase external pushdown.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-how-to-tell-pushdown-computation](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-how-to-tell-pushdown-computation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In SQL Server 2019 (15.x) and later versions, the `read_command` column of [sys.dm_exec_external_work](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-external-work-transact-sql) DMV shows the query that you send to the external data source. You can determine if pushdown is happening, but it doesn't expose the execution plan. You don't need trace flag 6408 to view the remote query.

> **Note**
> For Hadoop and Azure storage, the `read_command` always returns `NULL`.

Run the following query and use the `start_time`/`end_time` and `read_command` values to identify the query you're investigating:

```sql
SELECT execution_id,
       start_time,
       end_time,
       read_command
FROM sys.dm_exec_external_work
ORDER BY execution_id DESC;
```

> **Note**
> One limitation of the [sys.dm_exec_external_work](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-external-work-transact-sql) method is that the `read_command` field in the DMV is limited to 4,000 characters. If the query is long enough, the `read_command` might be truncated before you see the `WHERE`, `JOIN`, or aggregation function in the `read_command`.

### Pushdown of filter predicate (view with DMV)

Consider the query used in the previous filter predicate example:

```sql
SELECT *
FROM [Person].[BusinessEntity] AS be
WHERE be.BusinessEntityID = 17907;
```

#### With pushdown of filter (view with DMV)

You can check the `read_command` in the DMV to see if pushdown of the filter predicate is happening. You see a similar example to the following query:

```sql
SELECT [T1_1].[BusinessEntityID] AS [BusinessEntityID],
       [T1_1].[rowguid] AS [rowguid],
       [T1_1].[ModifiedDate] AS [ModifiedDate]
FROM (SELECT [T2_1].[BusinessEntityID] AS [BusinessEntityID],
             [T2_1].[rowguid] AS [rowguid],
             [T2_1].[ModifiedDate] AS [ModifiedDate]
      FROM [AdventureWorks2022].[Person].[BusinessEntity] AS T2_1
      WHERE ([T2_1].[BusinessEntityID] = CAST ((17907) AS INT))) AS T1_1;
```

The command sent to the external data source includes the `WHERE` clause, which means the filter predicate is evaluated at the external data source. Filtering on the dataset happens at the external data source, and PolyBase retrieves only the filtered dataset.

#### Without pushdown of filter (view with DMV)

If pushdown isn't happening, you see something like:

```sql
SELECT "BusinessEntityID",
       "rowguid",
       "ModifiedDate"
FROM "AdventureWorks2022"."Person"."BusinessEntity";
```

The command sent to the external data source doesn't include a `WHERE` clause, so the filter predicate isn't pushed down. Filtering on the entire dataset happens on the SQL Server side, after PolyBase retrieves the dataset.

### Pushdown of JOIN (view with DMV)

Consider the query used in the previous `JOIN` example:

```sql
SELECT be.BusinessEntityID,
       bea.AddressID
FROM [Person].[BusinessEntity] AS be
     INNER JOIN [Person].[BusinessEntityAddress] AS bea
         ON be.BusinessEntityID = bea.BusinessEntityID;
```

#### With pushdown of join (view with DMV)

If you push the `JOIN` down to the external data source, you see something like:

```sql
SELECT [T1_1].[BusinessEntityID] AS [BusinessEntityID],
       [T1_1].[AddressID] AS [AddressID]
FROM (SELECT [T2_2].[BusinessEntityID] AS [BusinessEntityID],
             [T2_1].[AddressID] AS [AddressID]
      FROM [AdventureWorks2022].[Person].[BusinessEntityAddress] AS T2_1
           INNER JOIN [AdventureWorks2022].[Person].[BusinessEntity] AS T2_2
               ON ([T2_1].[BusinessEntityID] = [T2_2].[BusinessEntityID])) AS T1_1;
```

The command you send to the external data source includes the `JOIN` clause, so the `JOIN` is pushed down. The external data source handles the join on the dataset, and PolyBase retrieves only the dataset that matches the join condition.

#### Without pushdown of join (view with DMV)

If the pushdown of the join isn't occurring, you see two different queries executed against the external data source:

```sql
SELECT [T1_1].[BusinessEntityID] AS [BusinessEntityID],
       [T1_1].[AddressID] AS [AddressID]
FROM [AdventureWorks2022].[Person].[BusinessEntityAddress] AS T1_1;
SELECT [T1_1].[BusinessEntityID] AS [BusinessEntityID]
FROM [AdventureWorks2022].[Person].[BusinessEntity] AS T1_1;
```

The SQL Server side handles joining the two datasets after PolyBase retrieves both datasets.

### Pushdown of aggregation (view with DMV)

Consider the following query, which uses an aggregate function:

```sql
SELECT SUM([Quantity]) AS Quant
FROM [AdventureWorks2022].[Production].[ProductInventory];
```

#### With pushdown of aggregation (view with DMV)

If pushdown of the aggregation is happening, you see the aggregation function in the `read_command`. For example:

```sql
SELECT [T1_1].[col] AS [col]
FROM (SELECT SUM([T2_1].[Quantity]) AS [col]
      FROM [AdventureWorks2022].[Production].[ProductInventory] AS T2_1) AS T1_1;
```

The aggregation function is in the command sent to the external data source, so the aggregation is pushed down. The aggregation happens at the external data source, and PolyBase retrieves only the aggregated dataset.

#### Without pushdown of aggregation (view with DMV)

If pushdown of the aggregation isn't happening, you don't see the aggregation function in the `read_command`. For example:

```sql
SELECT "Quantity"
FROM "AdventureWorks2022"."Production"."ProductInventory";
```

PolyBase retrieves the unaggregated dataset, and SQL Server performs the aggregation.

## Related content

- [Monitor and troubleshoot PolyBase](<../polybase_troubleshooting/_index.md>)
- [PolyBase errors and possible solutions](<../polybase_errors_and_possible_solutions.md>)
