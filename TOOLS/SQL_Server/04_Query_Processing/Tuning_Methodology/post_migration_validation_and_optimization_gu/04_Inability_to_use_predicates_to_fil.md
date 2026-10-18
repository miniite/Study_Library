---
id: "TOOLS/SQL_Server/04_Query_Processing/Tuning_Methodology/post_migration_validation_and_optimization_gu/04_Inability_to_use_predicates_to_fil"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Tuning_Methodology"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/post-migration-validation-and-optimization-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Post-migration validation and optimization guide - Inability to use predicates to filter data

[← Missing indexes](<03_Missing_indexes.md>) · [Use of table valued functions (multi-statement vs inline) →](<05_Use_of_table_valued_functions_mult.md>) · section 4/6 of [Post-migration validation and optimization guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn about the post-migration validation and optimization steps in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/post-migration-validation-and-optimization-guide](https://learn.microsoft.com/en-us/sql/relational-databases/post-migration-validation-and-optimization-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** Foreign platform (such as Oracle, DB2, MySQL, and Sybase) and SQL Server to SQL Server migration.

> **Note**
> For SQL Server to SQL Server migrations, if this issue existed in the source SQL Server, migrating to a newer version of SQL Server as-is doesn't address this scenario.

SQL Server Query Optimizer can only account for information that is known at compile time. If a workload relies on predicates that can only be known at execution time, then the potential for a poor plan choice increases. For a better-quality plan, predicates must be *SARGable*.

> **Note**
> The term *SARGable* in relational databases refers to a **S**earch **ARG**ument**able** predicate that can use an index to speed up the execution of the query. For more information, see [SQL Server and Azure SQL index architecture and design guide](<../../../02_Indexing/Index_Design_Methodology/sql_server_index_design_guide/_index.md>).

Some examples of non-*SARGable* predicates:

- Implicit data conversions, like **varchar** to **nvarchar**, or **int** to **varchar**. Look for runtime `CONVERT_IMPLICIT` warnings in the Actual Execution Plans. Converting from one type to another can also cause a loss of precision.

- Complex undetermined expressions such as `WHERE UnitPrice + 1 < 3.975`, but not `WHERE UnitPrice < 320 * 200 * 32`.

- Expressions using functions, such as `WHERE ABS(ProductID) = 771` or `WHERE UPPER(LastName) = 'Smith'`

- Strings with a leading wildcard character, such as `WHERE LastName LIKE '%Smith'`, but not `WHERE LastName LIKE 'Smith%'`.

### Steps to resolve

1. Always declare variables/parameters as the intended target [Data types](https://learn.microsoft.com/en-us/sql/t-sql/data-types/data-types-transact-sql).

   This might involve comparing any user-defined code construct that is stored in the database (such as stored procedures, user-defined functions, or views) with system tables that hold information on data types used in underlying tables (such as [sys.columns](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-columns-transact-sql)).

1. If unable to traverse all code to the previous point, then for the same purpose, change the data type on the table to match any variable/parameter declaration.

1. Reason out the usefulness of the following constructs:

   - Functions being used as predicates;
   - Wildcard searches;
   - Complex expressions based on columnar data - evaluate the need to instead create persisted computed columns, which can be indexed;

> **Note**
> All of these steps can be done programmatically.

<a id="TableValuedFunctions"></a>
