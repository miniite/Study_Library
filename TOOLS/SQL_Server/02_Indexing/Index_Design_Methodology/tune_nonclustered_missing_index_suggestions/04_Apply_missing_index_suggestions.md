---
id: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology/tune_nonclustered_missing_index_suggestions/04_Apply_missing_index_suggestions"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/tune-nonclustered-missing-index-suggestions"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tune nonclustered indexes with missing index suggestions - Apply missing index suggestions

[← Persist missing indexes with Query Store](<03_Persist_missing_indexes_with_Query.md>) · [overview ↑](<_index.md>) · section 4/4 of [Tune nonclustered indexes with missing index suggestions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - How to use missing index suggestions to create and tune nonclustered indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/tune-nonclustered-missing-index-suggestions](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/tune-nonclustered-missing-index-suggestions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To effectively use missing index suggestions, follow [nonclustered index design guidelines](<../sql_server_index_design_guide/_index.md>). When tuning nonclustered indexes with missing index suggestions, review the base table structure, carefully combine indexes, consider key column order, and review included column suggestions.

### Review the base table structure

Before creating nonclustered indexes on a table based on missing index suggestions, review the table's [clustered index](<../sql_server_index_design_guide/_index.md>).

One way to check for a clustered index is by using the [sp_helpindex](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-helpindex-transact-sql) system stored procedure. For example, we can view a summary of the indexes on the `Person.Address` table by executing the following statement:

```sql
exec sp_helpindex 'Person.Address';
GO
```

Review the `index_description` column. A table can have only one clustered index. If a clustered index has been implemented for the table, the `index_description` will contain the word 'clustered'.

![Screenshot of the sp_helpindex being run against the `Person.Address` table in the AdventureWorks database. The table returns four indexes. The fourth index has an index_description that shows that it's a clustered, unique primary key.](<../../../_media/sp_helpindex_ba68fd.png>)

If no clustered index is present, the table is a [heap](<../../../01_Architecture_and_Storage/Heaps_and_Forwarded_Records/heaps_tables_without_clustered_indexes/_index.md>). In this case, review if the table was intentionally created as a heap to solve a specific performance problem. Most tables benefit from clustered indexes: often, tables are implemented as heaps by accident. Consider implementing a clustered index based on the [clustered index design guidelines](<../sql_server_index_design_guide/_index.md>).

### Review missing indexes and existing indexes for overlap

Missing indexes might offer similar variations of nonclustered indexes on the same table and column(s) across queries. Missing indexes might also be similar to existing indexes on a table. For optimal performance, it's best to examine missing indexes and existing indexes for overlap and avoid creating duplicate indexes.

#### Script out existing indexes on a table

One way to examine the definition of existing indexes on a table is to script out the indexes with Object Explorer Details:

1. Connect **Object Explorer** to your instance or database.
1. Expand the node for the database in question in **Object Explorer**.
1. Expand the **Tables** folder.
1. Expand the table for which you would like to script out indexes.
1. Select the **Indexes** folder.
1. If the Object Explorer Details pane isn't already open, on the **View** menu, select **Object Explorer Details** or press **F7**.
1. Select all indexes listed on the Object Explorer Details pane with the shortcut **CTRL+a**.
1. Right-click anywhere in the selected region and select the menu option **Script index as**, then `CREATE` To** and **New Query Editor Window**.

![Screenshot of scripting out all indexes on a table using the Object Explorer Details pane in SSMS.](<../../../_media/object_explorer_details_script_all_index_035143.png>)

#### Review indexes and combine where possible

Review the missing index recommendations for a table as a group, along with the definitions of existing indexes on the table. Remember that when defining indexes, generally equality columns should be put before the inequality columns, and together they should form the key of the index. To determine an effective order for the equality columns, order them based on their selectivity: list the most selective columns first (leftmost in the column list). Unique columns are most selective, while columns with many repeating values are less selective.

Included columns should be added to the `CREATE INDEX` statement using the `INCLUDE` clause. The order of included columns doesn't affect query performance. Therefore, when combining indexes, included columns might be combined without worrying about order. Learn more in [included columns guidelines](<../sql_server_index_design_guide/09_Nonclustered_index_design_guidelin.md#use-included-columns-in-nonclustered-indexes>).

For example, you might have a table, `Person.Address`, with an existing index on the key column `StateProvinceID`. You might see missing index recommendations for the `Person.Address` table for the following columns:

- EQUALITY filters for `StateProvinceID` and `City`
- EQUALITY filters for `StateProvinceID` and `City`, `INCLUDE` `PostalCode`

Modifying the existing index to match the second recommendation, an index with keys on `StateProvinceID` and `City` including `PostalCode`, would likely satisfy the queries that generated both index suggestions.

Tradeoffs are common in index tuning. It's likely that for many datasets, the `City` column is more selective than the `StateProvinceID` column. However, if our existing index on `StateProvinceID` is heavily used, and other requests largely search on both `StateProvinceID` and `City`, it's lower overhead for the database in general to have a single index with both columns in the key, leading on `StateProvinceID`, although it isn't the most selective column.

Indexes might be modified in multiple ways:

- You can use the [CREATE INDEX Statement with the DROP_EXISTING clause](<../../Index_DDL_Reference/create_index_transact_sql/_index.md>). You might wish to [rename the indexes](<../../Index_Maintenance/rename_indexes.md>) following the modification so that the name still accurately describes the index definition, depending on your naming convention.
- You can use the [DROP INDEX (Transact-SQL)](<../../Index_DDL_Reference/drop_index_transact_sql/_index.md>) statement followed by a [CREATE INDEX Statement](https://learn.microsoft.com/en-us/previous-versions/sql/odbc/microsoft/create-index-statement).

The order of index keys matters when combining the index suggestions: `City` as a leading column is different from `StateProvinceID` as a leading column. Learn more in [nonclustered index design guidelines](<../sql_server_index_design_guide/_index.md>).

When creating indexes, consider using [online index operations](<../../Index_Maintenance/guidelines_for_online_index_operations/_index.md>) when they are available.

While indexes can dramatically improve query performance in some cases, indexes also have overhead and management costs. Review [general index design guidelines](<../sql_server_index_design_guide/_index.md>) to help assess the benefit of indexes before creating them.

## Verify if your index change is successful

It's important to confirm if your index changes have been successful: is the query optimizer using your indexes?

One way to validate your index changes is to use [Query Store](#persist-missing-indexes-with-query-store) to identify queries with missing index requests. Note the query_id for the queries. Use the Tracked Queries view in Query Store to check if execution plans have changed for a query and if the optimizer is using your new or modified index. Learn more about Tracked Queries in [start with query performance troubleshooting](<../../../04_Query_Processing/Query_Store/best_practice_with_the_query_store/02_Start_with_query_performance_troub.md#start-with-query-performance-troubleshooting>).

## Related content

- [Index architecture and design guide](<../sql_server_index_design_guide/_index.md>)
- [sys.dm_db_missing_index_details (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-missing-index-details-transact-sql)
- [Monitor performance by using the Query Store](<../../../04_Query_Processing/Query_Store/monitoring_performance_by_using_the_query_sto/_index.md>)
