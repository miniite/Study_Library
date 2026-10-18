---
id: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology/sql_server_index_design_guide/10_Unique_index_design_guidelines"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Index architecture and design guide - Unique index design guidelines

[← Nonclustered index design guidelines](<09_Nonclustered_index_design_guidelin.md>) · [Filtered index design guidelines →](<11_Filtered_index_design_guidelines.md>) · section 10/16 of [Index architecture and design guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/16)** - Learn about designing efficient indexes in SQL Server and Azure SQL to achieve good database and application performance. Read about index architecture and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A unique index guarantees that the index key contains no duplicate values. Creating a unique index is only possible when uniqueness is a characteristic of the data itself. For example, if you want to make sure that the values in the `NationalIDNumber` column in the `HumanResources.Employee` table are unique, when the primary key is `EmployeeID`, create a `UNIQUE` constraint on the `NationalIDNumber` column. The constraint rejects any attempt to introduce rows with duplicate national ID numbers.

With multicolumn unique indexes, the index guarantees that each combination of values in the index key is unique. For example, if a unique index is created on a combination of `LastName`, `FirstName`, and `MiddleName` columns, no two rows in the table could have the same values for these columns.

Both clustered and nonclustered indexes can be unique. You can create a unique clustered index and multiple unique nonclustered indexes on the same table.

The benefits of unique indexes include:

- Business rules that require data uniqueness are enforced.
- Additional information helpful to the query optimizer is provided.

Creating a `PRIMARY KEY` or `UNIQUE` constraint automatically creates a unique index on the specified columns. There are no significant differences between creating a `UNIQUE` constraint and creating a unique index independent of a constraint. Data validation occurs in the same manner and the query optimizer doesn't differentiate between a unique index created by a constraint or manually created. However, you should create a `UNIQUE` or `PRIMARY KEY` constraint on the column when the enforcement of business rules is the goal. By doing this, the objective of the index is clear.

### Unique index considerations

- A unique index, `UNIQUE` constraint, or `PRIMARY KEY` constraint can't be created if duplicate key values exist in the data.

- If the data is unique and you want uniqueness enforced, creating a unique index instead of a nonunique index on the same combination of columns provides additional information for the query optimizer that can produce more efficient execution plans. Creating a `UNIQUE` constraint or a unique index is recommended in this case.

- A unique nonclustered index can contain included nonkey columns. For more information, see [Use included columns in nonclustered indexes](#use-included-columns-in-nonclustered-indexes).

- Unlike a `PRIMARY KEY` constraint, a `UNIQUE` constraint or a unique index can be created with a nullable column in the index key. For the purposes of uniqueness enforcement, two NULLs are considered equal. For example, this means that in a single-column unique index, the column can be NULL for one row in the table only.

<a id="Filtered"></a>
