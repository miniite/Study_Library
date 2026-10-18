---
id: "TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_vector_index_transact_sql/08_Examples"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Special_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-vector-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE VECTOR INDEX (Transact-SQL) - Examples

[← Data quality and maintenance guidance for vector indexes](<07_Data_quality_and_maintenance_guida.md>) · [overview ↑](<_index.md>) · section 8/8 of [CREATE VECTOR INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - CREATE VECTOR INDEX creates an index on vector data to allow approximate nearest neighbor search.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-vector-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-vector-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Download and import the [Wikipedia article with vector embeddings](https://github.com/Azure-Samples/azure-sql-db-openai?tab=readme-ov-file#download-and-import-the-wikipedia-article-with-vector-embeddings) sample.

These examples assume a table named `wikipedia_articles` with a column `title_vector` of type `vector` that stores the title embeddings of Wikipedia articles. The `title_vector` uses an embedding model like *text-embedding-ada-002* or *text-embedding-3-small*, which returns vectors with 1,536 dimensions.

For more examples, including end-to-end solutions, see the [Azure SQL Database Vector Search Samples GitHub repo](https://github.com/Azure-Samples/azure-sql-db-vector-search).

### Example 1

The following example creates a vector index on the `title_vector` column using the `cosine` metric.

```sql
CREATE VECTOR INDEX vec_idx
    ON [dbo].[wikipedia_articles] ([title_vector])
        WITH (METRIC = 'COSINE', TYPE = 'DISKANN');
```

### Example 2

The following example creates a vector index on the `title_vector` column using the (negative) `dot` product metric. It limits the parallelism to 8 and stores the vector in the `SECONDARY` filegroup.

```sql
CREATE VECTOR INDEX vec_idx
    ON [dbo].[wikipedia_articles] ([title_vector])
        WITH (METRIC = 'DOT', TYPE = 'DISKANN', MAXDOP = 8)
    ON [SECONDARY];
```

### Example 3

This example uses `CREATE VECTOR INDEX` and the related `VECTOR_SEARCH` function. The embeddings are mocked. In a real-world scenario, generate embeddings by using an embedding model and [AI_GENERATE_EMBEDDINGS](https://learn.microsoft.com/en-us/sql/t-sql/functions/ai-generate-embeddings-transact-sql), or use an external library such as [OpenAI SDK](https://github.com/openai/openai-dotnet?tab=readme-ov-file#how-to-generate-text-embeddings).

> **Note**
> Latest version vector indexes require at least 100 rows of data before you can create the index. This example inserts 100 rows to meet this requirement. For more information, see [Minimum data requirements](#minimum-data-requirements).

The following code block demonstrates `CREATE VECTOR INDEX` with mock embeddings:

1. Enable the preview feature (required for SQL Server 2025 only; not needed for Azure SQL Database or SQL database in Fabric).
1. Create a sample table `dbo.Articles` with a column `embedding` with data type **vector(5)**.
1. Insert 100 rows of sample data with mock embedding data.
1. Create a vector index on `dbo.Articles.embedding`.
1. Demonstrate the vector similarity search with the `VECTOR_SEARCH` function.

```sql
-- Step 0: Enable Preview Feature (SQL Server 2025 only)
ALTER DATABASE SCOPED CONFIGURATION
SET PREVIEW_FEATURES = ON;
GO

-- Step 1: Create a sample table with a VECTOR(5) column
CREATE TABLE dbo.Articles
(
    id INT PRIMARY KEY,
    title NVARCHAR(100),
    content NVARCHAR(MAX),
    embedding VECTOR(5) -- mocked embeddings
);
GO

-- Step 2: Insert sample data (100 rows required for latest version indexes)
INSERT INTO Articles (id, title, content, embedding)
SELECT
    value AS id,
    'Article ' || [value],
    'Content for article ' || [value],
    CAST(JSON_ARRAY(
        CAST(value * 0.01 AS FLOAT),
        CAST(value * 0.02 AS FLOAT),
        CAST(value * 0.03 AS FLOAT),
        CAST(value * 0.04 AS FLOAT),
        CAST(value * 0.05 AS FLOAT)
    ) AS VECTOR(5))
FROM GENERATE_SERIES(1, 100);
GO

-- Step 3: Create a vector index on the embedding column
CREATE VECTOR INDEX vec_idx ON Articles(embedding)
WITH (METRIC = 'cosine', TYPE = 'diskann');
GO

-- Step 4: Perform a vector similarity search
DECLARE @qv VECTOR(5) = '[0.3, 0.3, 0.3, 0.3, 0.3]';
SELECT TOP(3) WITH APPROXIMATE
    t.id,
    t.title,
    t.content,
    s.distance
FROM
    VECTOR_SEARCH(
        TABLE = Articles AS t,
        COLUMN = embedding,
        SIMILAR_TO = @qv,
        METRIC = 'cosine'
    ) AS s
ORDER BY s.distance, t.title;
```

The syntax for querying depends on the vector index version:

| Vector index version | Syntax example |
| -------------------- | -------------- |
| Latest version | Use `SELECT TOP (N) WITH APPROXIMATE` without `TOP_N` parameter |
| Earlier versions (deprecated) | Use `TOP_N` parameter in `VECTOR_SEARCH` function |

**For earlier version indexes (deprecated syntax):**

```sql
DECLARE @qv VECTOR(5) = '[0.3, 0.3, 0.3, 0.3, 0.3]';
SELECT TOP(3)
    t.id,
    t.title,
    t.content,
    s.distance
FROM
    VECTOR_SEARCH(
        TABLE = Articles AS t,
        COLUMN = embedding,
        SIMILAR_TO = @qv,
        METRIC = 'cosine',
        TOP_N = 3
    ) AS s
ORDER BY s.distance, t.title;
```

### Example 4: Working with DML operations

The following examples demonstrate DML operations on a table with a vector index created by using the latest version.

#### Delete rows

Deleting rows removes them from both the table and vector search results.

```sql
DELETE FROM dbo.wikipedia_articles
WHERE id = 12345;
```

After the delete operation finishes, the removed row no longer appears in vector search queries.

#### Insert new rows

You can insert new rows with embeddings, and they become immediately searchable without rebuilding the index.

```sql
INSERT INTO dbo.wikipedia_articles (id, title, title_vector)
VALUES (
    99999,
    N'Quantum Computing Basics',
    AI_GENERATE_EMBEDDINGS(N'Quantum Computing Basics' USE MODEL Ada2Embeddings)
);
```

Newly inserted embeddings are automatically incorporated into the vector index and can be returned by subsequent vector search queries.

#### Update existing rows

Updating vector or non-vector columns is fully supported.

```sql
DECLARE @new_embedding VECTOR(1536);
SET @new_embedding = AI_GENERATE_EMBEDDINGS(N'Updated article title' USE MODEL Ada2Embeddings);

UPDATE dbo.wikipedia_articles
SET title_vector = @new_embedding,
    title = N'Updated article title'
WHERE id = 50000;
```

If you update a vector column, the index updates accordingly so future vector searches use the new embedding.

#### Use MERGE for complex operations

The `MERGE` statement allows you to perform insert, update, and delete operations in a single statement.

```sql
MERGE INTO dbo.wikipedia_articles AS target
USING (
    SELECT 
        id,
        title,
        AI_GENERATE_EMBEDDINGS(title USE MODEL Ada2Embeddings) AS title_vector
    FROM dbo.staging_articles
) AS source
ON target.id = source.id
WHEN MATCHED THEN
    UPDATE SET 
        title = source.title,
        title_vector = source.title_vector
WHEN NOT MATCHED BY TARGET THEN
    INSERT (id, title, title_vector)
    VALUES (source.id, source.title, source.title_vector)
WHEN NOT MATCHED BY SOURCE AND target.id > 100000 THEN
    DELETE;
```

The vector index automatically updates to reflect all changes made by the `MERGE` statement.

## Related content

- [Vector search and vector indexes in the SQL Database Engine](https://learn.microsoft.com/en-us/sql/sql-server/ai/vectors)
- [Vector data type](https://learn.microsoft.com/en-us/sql/t-sql/data-types/vector-data-type)
- [VECTOR_SEARCH (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/functions/vector-search-transact-sql)
- [sys.vector_indexes (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-vector-indexes-transact-sql)
- [sys.dm_db_vector_indexes (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-vector-indexes-transact-sql)
- [Azure SQL Database Vector Search Samples](https://github.com/Azure-Samples/azure-sql-db-vector-search)
