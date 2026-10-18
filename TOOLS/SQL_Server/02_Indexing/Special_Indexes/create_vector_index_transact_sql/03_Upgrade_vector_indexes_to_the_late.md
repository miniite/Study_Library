---
id: "TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_vector_index_transact_sql/03_Upgrade_vector_indexes_to_the_late"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Special_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-vector-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE VECTOR INDEX (Transact-SQL) - Upgrade vector indexes to the latest version

[← Arguments](<02_Arguments.md>) · [Limitations and considerations →](<04_Limitations_and_considerations.md>) · section 3/8 of [CREATE VECTOR INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - CREATE VECTOR INDEX creates an index on vector data to allow approximate nearest neighbor search.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-vector-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-vector-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Important**
> **Deprecation notice**: The current release supports vector indexes created by using an earlier data structure, but a future version will retire that support. To ensure future compatibility and access to the latest vector search capabilities, migrate existing vector indexes by using the following steps.

Newly created vector indexes automatically use the latest data structure, which provides:

- **[Full DML support](#dml-support)**: Removes the previous limitation that made vector-indexed tables read-only after index creation. You can now perform `INSERT`, `UPDATE`, `DELETE`, and `MERGE` operations while maintaining vector index functionality with automatic, real-time index maintenance.
- **[Iterative filtering](https://learn.microsoft.com/en-us/sql/t-sql/functions/vector-search-transact-sql#iterative-filtering-behavior)**: Applies predicates in the `WHERE` clause during the vector search process, not after retrieval.
- **Optimizer-driven**: The query optimizer automatically determines whether to use the DiskANN index or kNN search based on query characteristics.
- **Advanced quantization**: Integrates vector quantization techniques to provide better storage efficiency and faster query performance. These optimizations are transparent to users.

For details about [earlier vector index version limitations](#earlier-vector-index-version-limitations), see the Limitations and considerations section.

### Migrating from earlier vector index versions

To enable the latest capabilities, you must drop and recreate vector indexes that use an earlier version. This section explains how to identify, migrate, and verify vector index versions.

#### Step 1: Identify existing vector indexes

Use the following query to identify vector indexes that require migration:

```sql
SELECT
    i.name AS index_name,
    t.name AS table_name,
    JSON_VALUE(v.build_parameters, '$.Version') AS index_version,
    CASE
        WHEN JSON_VALUE(v.build_parameters, '$.Version') >= '3'
            THEN 'Uses latest version (no migration required)'
        WHEN JSON_VALUE(v.build_parameters, '$.Version') < '3'
            THEN 'Created using an earlier version (migration recommended)'
        ELSE 'Unknown format'
    END AS migration_status
FROM sys.vector_indexes AS v
    INNER JOIN sys.indexes AS i
        ON v.object_id = i.object_id
        AND v.index_id = i.index_id
    INNER JOIN sys.tables AS t
        ON v.object_id = t.object_id
ORDER BY t.name, i.name;
```

##### How to interpret the results

**Uses latest version**

- Already supports iterative filtering, full DML support, optimizer-driven execution, and improved quantization.
- No migration required.

**Created using an earlier version**

- Uses legacy post-filter behavior.
- Doesn't support the latest vector search capabilities.
- Migration is strongly recommended to ensure future compatibility.

#### Step 2: Drop and recreate the vector index

You can't upgrade vector indexes that use an earlier format in place. To enable the latest DiskANN capabilities, drop and recreate the index.

> **Warning**
> **Service impact**: Dropping a vector index immediately disables approximate vector search on the affected table until the index is recreated. Plan migrations during maintenance windows for production systems.

##### Drop the existing index

```sql
DROP INDEX vec_idx ON dbo.wikipedia_articles;
```

##### Recreate the index

```sql
CREATE VECTOR INDEX vec_idx
    ON dbo.wikipedia_articles (title_vector)
    WITH (
        TYPE = 'DISKANN',
        METRIC = 'COSINE'
    );
```

> **Note**
> Vector indexes created by using the current `CREATE VECTOR INDEX` statement automatically use the latest DiskANN format. No additional options or flags are required.

#### Step 3: Verify the index version

After you recreate the index, verify that it's using the latest version:

```sql
SELECT
    i.name AS index_name,
    t.name AS table_name,
    JSON_VALUE(v.build_parameters, '$.Version') AS index_version
FROM sys.vector_indexes AS v
    INNER JOIN sys.indexes AS i
        ON v.object_id = i.object_id
        AND v.index_id = i.index_id
    INNER JOIN sys.tables AS t
        ON v.object_id = t.object_id
WHERE i.name = 'vec_idx';
```

The `index_version` column should display `3` for the latest version.

#### Error behavior with version incompatibility

If you attempt to use the `TOP_N` parameter in `VECTOR_SEARCH` with a latest version vector index, SQL Server returns the following error:

```output
Msg 42274, Level 16, State 1
Vector search with version 3 index does not support explicit TOP_N parameter.
```

To resolve this error, remove the `TOP_N` parameter from `VECTOR_SEARCH` and use the `SELECT TOP (N) WITH APPROXIMATE` syntax instead. For detailed information, see [Error using legacy syntax](https://learn.microsoft.com/en-us/sql/t-sql/functions/vector-search-transact-sql#error-using-legacy-syntax).
