---
id: "TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_vector_index_transact_sql/05_DML_support"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Special_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-vector-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE VECTOR INDEX (Transact-SQL) - DML support

[← Limitations and considerations](<04_Limitations_and_considerations.md>) · [Combining vector indexes with traditional indexes →](<06_Combining_vector_indexes_with_trad.md>) · section 5/8 of [CREATE VECTOR INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - CREATE VECTOR INDEX creates an index on vector data to allow approximate nearest neighbor search.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-vector-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-vector-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you create a DiskANN vector index by using the latest version, the table is no longer read-only. You can modify data by using standard data manipulation language (DML) operations, and the changes automatically appear in vector search results.

This capability makes vector search suitable for live, transactional workloads where data changes over time.

### Behavior notes

- DML operations don't require dropping or rebuilding the vector index.
- Changes are visible to vector search queries after the transaction commits.
- For large-scale data replacement (for example, deleting most rows and inserting an entirely new set of embeddings), consider dropping and recreating the vector index after the data load to ensure optimal search quality.

> **Note**
> DML support is only available with vector indexes created by using the latest version. Earlier versions require tables to be read-only or use the `ALLOW_STALE_VECTOR_INDEX` database scoped configuration.

### Monitoring vector index maintenance

Vector indexes perform background maintenance to incorporate DML changes. Use the [sys.dm_db_vector_indexes](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-vector-indexes-transact-sql) dynamic management view to monitor index health and maintenance task status.
