---
id: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology/sql_server_index_design_guide/04_General_index_design_guidelines_Co"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Index architecture and design guide - General index design guidelines - Column considerations

[← General index design guidelines - Query considerations](<03_General_index_design_guidelines_Qu.md>) · [General index design guidelines - Index characteristics →](<05_General_index_design_guidelines_In.md>) · section 4/16 of [Index architecture and design guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/16)** - Learn about designing efficient indexes in SQL Server and Azure SQL to achieve good database and application performance. Read about index architecture and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you design an index consider the following column guidelines:

- Keep the length of the index key short, particularly for clustered indexes.

- Columns that are of the **ntext**, **text**, **image**, **varchar(max)**, **nvarchar(max)**, **varbinary(max)**, **json**, and **vector** data types can't be specified as index key columns. However, columns with these data types can be added to a nonclustered index as nonkey (included) index columns. For more information, see the section [Use included columns in nonclustered indexes](#use-included-columns-in-nonclustered-indexes) in this guide.

- Examine column uniqueness. A unique index instead of a nonunique index on the same key columns provides additional information for the query optimizer that makes the index more useful. For more information, see [Unique index design guidelines](#unique-index-design-guidelines) in this guide.

- Examine data distribution in the column. Creating an index on a column with many rows but few distinct values might not improve query performance even if the index is used by the query optimizer. As an analogy, a physical telephone directory sorted alphabetically on family name doesn't expedite locating a person if all people in the city are named Smith or Jones. For more information about data distribution, see [Statistics](<../../../03_Statistics_and_Cardinality/Statistics_Objects/statistics/_index.md>).

- Consider using filtered indexes on columns that have well-defined subsets, for example columns with many NULLs, columns with categories of values, and columns with distinct ranges of values. A well-designed filtered index can improve query performance, reduce index update costs, and reduce storage costs by storing a small subset of all rows in the table if that subset is relevant for many queries.

- Consider the order of the index key columns if the key contains multiple columns. The column that is used in the query predicate in an equality (`=`), inequality (`>`,`>=`,`<`,`<=`), or `BETWEEN` expression, or participates in a join, should be placed first. Additional columns should be ordered based on their level of distinctness, that is, from the most distinct to the least distinct.

  For example, if the index is defined as `LastName`, `FirstName`, the index is useful when the query predicate in the `WHERE` clause is `WHERE LastName = 'Smith'` or `WHERE LastName = Smith AND FirstName LIKE 'J%'`. However, the query optimizer wouldn't use the index for a query that searched only on `WHERE FirstName = 'Jane'`, or the index wouldn't improve the performance of such a query.

- Consider indexing computed columns if they are included in query predicates. For more information, see [Indexes on computed columns](<../indexes_on_computed_columns.md>).
