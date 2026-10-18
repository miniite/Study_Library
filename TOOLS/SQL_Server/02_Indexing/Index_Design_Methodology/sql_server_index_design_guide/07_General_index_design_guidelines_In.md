---
id: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology/sql_server_index_design_guide/07_General_index_design_guidelines_In"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Index architecture and design guide - General index design guidelines - Index sort order design guidelines

[← General index design guidelines - Index placement on filegroups or partitions schemes](<06_General_index_design_guidelines_In.md>) · [Clustered index design guidelines →](<08_Clustered_index_design_guidelines.md>) · section 7/16 of [Index architecture and design guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/16)** - Learn about designing efficient indexes in SQL Server and Azure SQL to achieve good database and application performance. Read about index architecture and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When defining indexes, consider whether each index key column should be stored in ascending or descending order. Ascending is the default. The syntax of the `CREATE INDEX`, `CREATE TABLE`, and `ALTER TABLE` statements supports the keywords `ASC` (ascending) and `DESC` (descending) on individual columns in indexes and constraints.

Specifying the order in which key values are stored in an index is useful when queries referencing the table have `ORDER BY` clauses that specify different directions for the key column or columns in that index. In these cases, the index can remove the need for a **Sort** [operator](<../../../04_Query_Processing/Execution_Plans/showplan_logical_and_physical_operators_refer/_index.md>) in the query plan.

For example, the buyers in the Adventure Works Cycles purchasing department have to evaluate the quality of products they purchase from vendors. The buyers are most interested in finding products sent by vendors with a high rejection rate.

As shown in the following query against the [AdventureWorks sample database](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure), retrieving the data to meet this criteria requires the `RejectedQty` column in the `Purchasing.PurchaseOrderDetail` table to be sorted in descending order (large to small) and the `ProductID` column to be sorted in ascending order (small to large).

```sql
SELECT RejectedQty,
       ((RejectedQty / OrderQty) * 100) AS RejectionRate,
       ProductID,
       DueDate
FROM Purchasing.PurchaseOrderDetail
ORDER BY RejectedQty DESC, ProductID ASC;
```

The following [execution plan](<../../../04_Query_Processing/Execution_Plans/display_an_actual_execution_plan.md>) for this query shows that the query optimizer used a **Sort** operator to return the result set in the order specified by the `ORDER BY` clause.

![Diagram of an execution plan for this query showing that the query optimizer used a SORT operator to return the result set in the order specified by the ORDER BY clause.](<../../../_media/index_sort_part_1_3db980.png>)

If a disk-based rowstore index is created with key columns that match those in the `ORDER BY` clause in the query, the **Sort** operator in the query plan is eliminated, making query plan more efficient.

```sql
CREATE NONCLUSTERED INDEX IX_PurchaseOrderDetail_RejectedQty
ON Purchasing.PurchaseOrderDetail
    (RejectedQty DESC, ProductID ASC, DueDate, OrderQty);
```

After the query is executed again, the following execution plan shows that the **Sort** operator is no longer present and the newly created nonclustered index is used.

![Diagram of an execution plan showing that the SORT operator has been eliminated and the newly created nonclustered index is used.](<../../../_media/index_sort_part_2_0f4325.png>)

The Database Engine can scan an index in either direction. An index defined as `RejectedQty DESC, ProductID ASC` can still be used for a query in which the sort directions of the columns in the `ORDER BY` clause are reversed. For example, a query with the `ORDER BY` clause `ORDER BY RejectedQty ASC, ProductID DESC` can use the same index.

Sort order can be specified only for the key columns in index. The [sys.index_columns](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-index-columns-transact-sql) catalog view reports whether an index column is stored in ascending or descending order.

<a id="Clustered"></a>
