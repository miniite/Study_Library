---
id: "TOOLS/SQL_Server/02_Indexing/Nonclustered_Indexes/Filtered_Indexes/create_filtered_indexes/02_Limitations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Nonclustered_Indexes/Filtered_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/create-filtered-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create filtered indexes - Limitations

[← Design considerations](<01_Design_considerations.md>) · [Create a filtered index with SSMS →](<03_Create_a_filtered_index_with_SSMS.md>) · section 2/4 of [Create filtered indexes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - A filtered index is an optimized disk-based rowstore nonclustered index especially suited to cover queries that select from a well-defined subset of data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/create-filtered-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/create-filtered-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- You can't create a filtered index on a view. However, the query optimizer can benefit from a filtered index defined on a table that is referenced in a view. The query optimizer considers a filtered index for a query that selects from a view if the query results will be correct.

- You can't create a filtered index on a table when the column accessed in the filter expression is of a CLR data type.

- Filtered indexes have the following advantages over indexed views:

  - Reduced index maintenance costs. For example, the query processor uses fewer CPU resources to update a filtered index than an indexed view.

  - Improved plan quality. For example, during query compilation, the query optimizer considers using a filtered index in more situations than the equivalent indexed view.

  - Online index rebuilds. You can rebuild filtered indexes while they are available for queries. Online index rebuilds aren't supported for indexed views. For more information, see the `REBUILD` option for [ALTER INDEX (Transact-SQL)](<../../../Index_DDL_Reference/alter_index_transact_sql/_index.md>).

  - Non-unique indexes. Filtered indexes can be non-unique, whereas indexed views must be unique.

- Filtered indexes are defined on one table and only support simple [comparison operators](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/comparison-operators-transact-sql). If you need a filter expression that references multiple tables or has complex logic, you should create a view. Filtered indexes don't support `LIKE` operators.

- A column in the filtered index expression doesn't need to be a key or included column in the filtered index definition if the filtered index expression is equivalent to the query predicate and the query doesn't return the column in the filtered index expression with the query results.

- A column in the filtered index expression should be a key or included column in the filtered index definition if the query predicate uses the column in a comparison that isn't equivalent to the filtered index expression.

- A column in the filtered index expression should be a key or included column in the filtered index definition if the column is in the query result set.

- The clustered index key of the table doesn't need to be a key or included column in the filtered index definition. The clustered index key is automatically included in all nonclustered indexes, including filtered indexes. Learn more in the [index architecture and design guide](<../../../Index_Design_Methodology/sql_server_index_design_guide/09_Nonclustered_index_design_guidelin.md#nonclustered-index-architecture>).

- If the comparison operator specified in the filtered index expression of the filtered index results in an implicit or explicit data conversion, an error will occur if the conversion occurs on the left side of a comparison operator. A solution is to write the filtered index expression with the data conversion operator (`CAST` or `CONVERT`) on the right side of the comparison operator.

- Review the required `SET` options for filtered index creation in [CREATE INDEX (Transact-SQL)](<../../../Index_DDL_Reference/create_index_transact_sql/_index.md>) syntax

- Filters can't be applied to primary key or unique constraints, but can be applied to indexes with the `UNIQUE` property.

- You can create a filtered index and reference a computed column in the key or includes, but you can't reference a computed column in the filter definition.

## Permissions

Requires ALTER permission on the table or view. The user must be a member of the **sysadmin** fixed server role or the **db_ddladmin** and **db_owner** fixed database roles. To modify the filtered index expression, use `CREATE INDEX WITH DROP_EXISTING`.

<a id="SSMSProcedure"></a>
