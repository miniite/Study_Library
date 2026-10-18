---
id: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology/tune_nonclustered_missing_index_suggestions/02_View_missing_index_recommendations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/tune-nonclustered-missing-index-suggestions"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tune nonclustered indexes with missing index suggestions - View missing index recommendations

[← Limitations of the missing index feature](<01_Limitations_of_the_missing_index_f.md>) · [Persist missing indexes with Query Store →](<03_Persist_missing_indexes_with_Query.md>) · section 2/4 of [Tune nonclustered indexes with missing index suggestions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - How to use missing index suggestions to create and tune nonclustered indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/tune-nonclustered-missing-index-suggestions](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/tune-nonclustered-missing-index-suggestions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The missing indexes feature consists of two components:

- The `MissingIndexes` element in the XML of [execution plans](<../../../04_Query_Processing/Execution_Plans/execution_plans.md>). This allows you to correlate indexes that the query optimizer considers missing with the queries for which they are missing.
- A set of dynamic management views (DMVs) that can be queried to return information about missing indexes. This allows you to view all of the missing index recommendations for a database.

### View missing index suggestions in execution plans

[Execution plan overview](<../../../04_Query_Processing/Execution_Plans/execution_plans.md>) can be generated or obtained in multiple ways:

- When writing or tuning a query, you can use [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/ssms/sql-server-management-studio-ssms) to [display the estimated execution plan](<../../../04_Query_Processing/Execution_Plans/display_the_estimated_execution_plan.md>) without running the query, or execute the query and [display an actual execution plan](<../../../04_Query_Processing/Execution_Plans/display_an_actual_execution_plan.md>).
- [Monitor performance by using the Query Store](<../../../04_Query_Processing/Query_Store/monitoring_performance_by_using_the_query_sto/_index.md>), when enabled, collects execution plans.
- You can identify cached execution plans by querying DMVs such as [sys.dm_exec_text_query_plan](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-text-query-plan-transact-sql).

For example, you can use the following query to generate missing index requests against the [AdventureWorks sample databases](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure).

```sql
SELECT City, StateProvinceID, PostalCode
FROM Person.Address as a
JOIN Person.BusinessEntityAddress as ba on
    a.AddressID = ba.AddressID
JOIN Person.Person as  p on
    ba.BusinessEntityID = p.BusinessEntityID
WHERE p.FirstName like 'K%' and
    StateProvinceID = 9;
GO
```

To generate and view the missing index requests:

1. Open SSMS and connect a session to your copy of the [AdventureWorks sample databases](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure).
1. Paste the query into the session and [generate an estimated execution plan](<../../../04_Query_Processing/Execution_Plans/display_the_estimated_execution_plan.md>) in SSMS for the query by selecting the **Display Estimated Execution Plan** toolbar button.
   The execution plan will display in a pane in the current session. A green **Missing Index** statement will appear near the top of the graphic plan.

   ![Screenshot shows a query and a graphic execution plan. A missing index request appears at the top of the missing index request in green font.](<../../../_media/missing_index_graphic_execution_plan_ssm_57981e.png>)

   A single execution plan might contain multiple missing index requests, but only one missing index request can be displayed in the graphic execution plan. One option to view a full list of missing indexes for an execution plan is to view the execution plan XML.

1. Right-click on the execution plan and select **Show Execution Plan XML...** from the menu.

   ![Screenshot showing the menu that appears after right-clicking on an execution plan.](<../../../_media/missing_index_graphic_execution_plan_sho_188077.png>)

   The execution plan XML will open as a new tab inside SSMS.

   > **Note**
   > Only a single missing index suggestion will be shown in the **Missing Index Details...** menu option, even if multiple suggestions are present in the execution plan XML. The missing index suggestion displayed might not be the one with the highest estimated improvement for the query.

1. Display the **Find** dialog by using the **CTRL+f** shortcut.
1. Search for `MissingIndex`.

   ![Screenshot of the XML for an execution plan. The Find dialog has been opened, and the term MissingIndex has been searched for in the document.](<../../../_media/missing_index_node_in_execution_plan_xml_915f00.png>)

   In this example, there are two `MissingIndex` elements.

   - The first missing index suggests the query might use an index on the `Person.Address` table that supports an equality search on the `StateProvinceID` column, which includes two more columns, `City` and `PostalCode`'. At the time of optimization, the query optimizer believed that this index might reduce the [estimated cost](<../../../04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/_index.md>) of the query by 34.2737%.
   - The second missing index suggests the query might use an index on the `Person.Person` table that supports an inequality search on the FirstName column. At the time of optimization, the query optimizer believed that this index might reduce the [estimated cost](<../../../04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/_index.md>) of the query by 18.1102%.

Each disk-based nonclustered index in your database takes up space, adds overhead for inserts, updates, and deletes, and might require maintenance. For these reasons, it's a best practice to review all the missing index requests for a table and the existing indexes on a table before adding an index based on a query execution plan.

### View missing index suggestions in DMVs

You can retrieve information about missing indexes by querying the dynamic management objects listed in the following table.

| Dynamic management view | Information returned |
| --- | --- |
| [sys.dm_db_missing_index_group_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-missing-index-group-stats-transact-sql) | Returns summary information about missing index groups, for example, the performance improvements that could be gained by implementing a specific group of missing indexes. |
| [sys.dm_db_missing_index_groups](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-missing-index-groups-transact-sql) | Returns information about a specific group of missing indexes, such as the group identifier and the identifiers of all missing indexes that are contained in that group. |
| [sys.dm_db_missing_index_details](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-missing-index-details-transact-sql) | Returns detailed information about a missing index; for example, it returns the name and identifier of the table where the index is missing, and the columns and column types that should make up the missing index. |
| [sys.dm_db_missing_index_columns](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-missing-index-columns-transact-sql) | Returns information about the database table columns that are missing an index. |

The following query uses the missing index DMVs to generate `CREATE INDEX` statements. The index creation statements here are intended to assist you in crafting your own DDL after examining all of the requests for the table along with existing indexes on the table.

```sql
SELECT TOP 20
    CONVERT (varchar(30), getdate(), 126) AS runtime,
    CONVERT (decimal (28, 1),
        migs.avg_total_user_cost * migs.avg_user_impact * (migs.user_seeks + migs.user_scans)
        ) AS estimated_improvement,
    'CREATE INDEX missing_index_' +
        CONVERT (varchar, mig.index_group_handle) + '_' +
        CONVERT (varchar, mid.index_handle) + ' ON ' +
        mid.statement + ' (' + ISNULL (mid.equality_columns, '') +
        CASE
            WHEN mid.equality_columns IS NOT NULL
            AND mid.inequality_columns IS NOT NULL THEN ','
            ELSE ''
        END + ISNULL (mid.inequality_columns, '') + ')' +
        ISNULL (' INCLUDE (' + mid.included_columns + ')', '') AS create_index_statement
FROM sys.dm_db_missing_index_groups mig
JOIN sys.dm_db_missing_index_group_stats migs ON
    migs.group_handle = mig.index_group_handle
JOIN sys.dm_db_missing_index_details mid ON
    mig.index_handle = mid.index_handle
ORDER BY estimated_improvement DESC;
GO
```

This query orders the suggestions by a column named `estimated_improvement`. The estimated improvement is based on a combination of:

- The estimated query cost of queries associated with the missing index request.
- The estimated impact of adding the index. This is an estimate of how much the nonclustered index would reduce the query cost.
- The sum of executions of query operators (seeks and scans) that have been run for queries associated with the missing index request. As we discuss in [persist missing indexes with Query Store](#persist-missing-indexes-with-query-store), this information is periodically cleared.

> **Note**
> The [Index-Creation](https://github.com/microsoft/tigertoolbox/tree/master/Index-Creation) script in Microsoft's [Tiger Toolbox](https://github.com/microsoft/tigertoolbox) examines missing index DMVs and automatically removes any redundant suggested indexes, parses out low impact indexes, and generates index creation scripts for your review. As in the query above, it does `NOT` execute index creation commands. The [Index-Creation](https://github.com/microsoft/tigertoolbox/tree/master/Index-Creation) script is suitable for SQL Server and Azure SQL Managed Instance. For Azure SQL Database, consider implementing [automatic index tuning](https://learn.microsoft.com/en-us/azure/azure-sql/database/automatic-tuning-overview).

Review [Limitations of the missing index feature](#limitations-of-the-missing-index-feature) and how to [apply missing index suggestions](#apply-missing-index-suggestions) before creating indexes, and modify the index name to match the naming convention for your database.
