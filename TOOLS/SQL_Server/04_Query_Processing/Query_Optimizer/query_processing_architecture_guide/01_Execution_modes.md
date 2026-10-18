---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/01_Execution_modes"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query processing architecture guide - Execution modes

[← overview](<_index.md>) · [SQL statement processing →](<02_SQL_statement_processing.md>) · section 1/37 of [Query processing architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/37)** - How the SQL Server Database Engine processes queries and optimizes query reuse through execution plan caching.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The SQL Server Database Engine can process Transact-SQL (T-SQL) statements using two distinct processing modes:

- Row mode execution
- Batch mode execution

### Row mode execution

*Row mode execution* is a query processing method used with rowstore tables and indexes, where data is stored in row format. When a query is executed and accesses data in rowstore tables and indexes, the execution tree operators and child operators read each required row, across all the columns specified in the object schema. From each row that is read, the Database Engine then retrieves the columns that are required for the result set, as referenced by a `SELECT` statement, `JOIN` predicate, or filter predicate.

> **Note**
> Row mode execution is very efficient for OLTP scenarios, but it can be less efficient when scanning large amounts of data, for example in Data Warehousing scenarios.

### Batch mode execution

*Batch mode execution* is a query processing method that processes multiple rows together (hence the term *batch*). Each column within a batch is stored as a vector in a separate area of memory, so batch mode processing is vector-based. Batch mode processing also uses algorithms that are optimized for the advanced instruction sets and increased memory throughput in modern processors.

Batch mode execution was originally integrated and optimized around the columnstore storage format. Starting with SQL Server 2019 (15.x) and in Azure SQL Database, batch mode execution doesn't require columnstore indexes. For more information, see [Batch mode on rowstore](<../../Intelligent_Query_Processing/intelligent_query_processing_details/06_Batch_mode_on_rowstore.md#batch-mode-on-rowstore>).

Batch mode processing operates on compressed data when possible, and it eliminates the [exchange operator](<../../Execution_Plans/showplan_logical_and_physical_operators_refer/_index.md>) that row mode execution uses. The result is better parallelism and faster performance.

When a query runs in batch mode and accesses data in columnstore indexes, the execution tree operators and child operators read multiple rows together in column segments. The Database Engine reads only the columns required for the result, as referenced by a `SELECT` statement, `JOIN` predicate, or filter predicate. For more information about columnstore indexes, see [Columnstore Index Architecture](<../../../02_Indexing/Index_Design_Methodology/sql_server_index_design_guide/_index.md>).

> **Note**
> Batch mode execution is very efficient for data warehousing scenarios where it can read and aggregate large amounts of data.
