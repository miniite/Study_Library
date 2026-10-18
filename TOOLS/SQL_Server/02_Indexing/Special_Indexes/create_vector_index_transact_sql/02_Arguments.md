---
id: "TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_vector_index_transact_sql/02_Arguments"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Special_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-vector-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE VECTOR INDEX (Transact-SQL) - Arguments

[← Feature availability](<01_Feature_availability.md>) · [Upgrade vector indexes to the latest version →](<03_Upgrade_vector_indexes_to_the_late.md>) · section 2/8 of [CREATE VECTOR INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - CREATE VECTOR INDEX creates an index on vector data to allow approximate nearest neighbor search.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-vector-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-vector-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### *index_name*

The name of the index. Index names must be unique within a table but don't have to be unique within a database. Index names must follow the rules of [identifiers](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-identifiers).

### *object*

Table on which the index is created. It must be a base table. Views, temporary tables, both local and global, aren't supported.

### *vector_column*

Column to use to create the vector index. It must be of **vector** type.

### METRIC

A string with the name of the distance metric to use to calculate the distance between the two given vectors. The following distance metrics are supported:

- `cosine` - Cosine distance
- `euclidean` - Euclidean distance
- `dot` - (Negative) Dot product

### TYPE

The type of [ANN algorithm](https://learn.microsoft.com/en-us/sql/sql-server/ai/vectors#approximate-vector-index-and-vector-search-approximate-nearest-neighbors) used to build the index. Only `DiskANN` is currently supported. DiskANN is the default value.

### MAXDOP

Overrides the **max degree of parallelism** configuration option for the index operation. For more information, see [Server configuration: max degree of parallelism](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-the-max-degree-of-parallelism-server-configuration-option). Use `MAXDOP` to limit the degree of parallelism and the resulting resource consumption for an index build operation.

*max_degree_of_parallelism* can be:

- `1`

   Suppresses parallel plan generation.

- \>`1`

   Restricts the maximum degree of parallelism used in a parallel index operation to the specified number or less based on the current system workload.

- `0` (default)

   Uses the degree of parallelism specified at the server, database, or workload group level, unless reduced based on the current system workload.

   For more information, see [Configure parallel index operations](<../../Index_Maintenance/configure_parallel_index_operations.md>).

   Parallel index operations aren't available in every edition of SQL Server. For a list of features supported by the editions in SQL Server, see [Editions and supported features of SQL Server 2025](https://learn.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-2025).
