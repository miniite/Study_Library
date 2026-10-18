---
id: "TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_vector_index_transact_sql/04_Limitations_and_considerations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Special_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-vector-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE VECTOR INDEX (Transact-SQL) - Limitations and considerations

[← Upgrade vector indexes to the latest version](<03_Upgrade_vector_indexes_to_the_late.md>) · [DML support →](<05_DML_support.md>) · section 4/8 of [CREATE VECTOR INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - CREATE VECTOR INDEX creates an index on vector data to allow approximate nearest neighbor search.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-vector-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-vector-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Earlier vector index version limitations

Earlier vector index versions have the following limitations. To check your index version, see [Verify the index version](#step-3-verify-the-index-version).

- **[Post-filtering only](https://learn.microsoft.com/en-us/sql/t-sql/functions/vector-search-transact-sql#iterative-filtering-behavior)**: Predicates apply only after vector retrieval, not during the search process. This behavior can result in fewer rows returned than expected when you apply filters.

- **Read-only tables**: Tables with vector indexes are read-only. You can't perform DML operations (`INSERT`, `UPDATE`, `DELETE`, `MERGE`) after creating the vector index. Use the `ALLOW_STALE_VECTOR_INDEX` database scoped configuration to enable DML operations if you can tolerate stale search results.

- **Manual TOP_N tuning**: You must manually adjust the `TOP_N` parameter in `VECTOR_SEARCH` to compensate for post-filtering. You often need oversized values to get the desired number of results.

- The table must have a primary key clustered index on an **int** column.

### Current limitations (applies to the latest version too)

The current preview has the following limitations:

- You can't partition vector indexes.

- Vector indexes aren't replicated to subscribers.

- You can't truncate tables with vector indexes by using `TRUNCATE TABLE`. To remove all data, drop the vector index first, truncate the table, repopulate with at least 100 rows, then recreate the index. For more information, see [TRUNCATE TABLE restrictions](https://learn.microsoft.com/en-us/sql/t-sql/functions/vector-search-transact-sql#truncate-table-restrictions).

- Vector indexes can't be deployed with DacPac. You can deploy databases that contain vector indexes with BACPAC starting with [DacFx version 170.5.96](https://www.nuget.org/packages/Microsoft.SqlServer.DacFx/170.5.96). Vector indexes are created after the table data is loaded, and the indexed table must contain at least 100 rows with non-`NULL` vector values.

  During a schema-only DACPAC deployment, the deployment can succeed without creating the vector index if the target table contains fewer than 100 rows with non-`NULL` vector values. DacFx doesn't automatically create the skipped index when rows are added later. After loading at least 100 qualifying rows, create the vector index by using a post-deployment script, publishing the DACPAC again, or running `CREATE VECTOR INDEX`.

  After an import or deployment, verify that the vector index was created by querying `sys.vector_indexes`.

  As a workaround before DacFx version 170.5.96, drop vector indexes before exporting the database, and recreate the indexes after import.

### Minimum data requirements

Vector indexes require a minimum number of rows with non-`NULL` vector values before you can create the index.

- **Minimum row count**: The table must have at least 100 rows with non-`NULL` vector values.
- **Error behavior**: If you try to create a vector index on a table with fewer than 100 rows, the operation fails and returns error Msg 42266.

**Example error:**

```
Msg 42266, Level 16, State 1
Cannot create a vector index. The table contains only 8 rows with non-null vectors, 
but at least 100 are required for vector index creation.
```

**Best practice**: Populate the table with at least 100 rows before creating the vector index. For development and testing scenarios where you need fewer rows, `VECTOR_SEARCH` works without an index by using a brute-force scan approach. However, this method degrades performance with larger datasets.
