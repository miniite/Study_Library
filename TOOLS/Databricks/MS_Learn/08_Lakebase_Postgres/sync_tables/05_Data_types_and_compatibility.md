---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/sync_tables/05_Data_types_and_compatibility"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/sync-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serve lakehouse data with synced tables - Data types and compatibility

[← Check sync status](<04_Check_sync_status.md>) · [Capacity planning →](<06_Capacity_planning.md>) · section 5/8 of [Serve lakehouse data with synced tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Serve lakehouse data through Lakebase for operational analytics and real-time applications
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/sync-tables](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/sync-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unity Catalog data types are mapped to Postgres types when creating synced tables. Complex types (ARRAY, MAP, STRUCT) are stored as JSONB in Postgres.

| Source column type | Postgres column type |
| --- | --- |
| BIGINT | BIGINT |
| BINARY | BYTEA |
| BOOLEAN | BOOLEAN |
| DATE | DATE |
| DECIMAL(p,s) | NUMERIC |
| DOUBLE | DOUBLE PRECISION |
| FLOAT | REAL |
| INT | INTEGER |
| INTERVAL | INTERVAL |
| SMALLINT | SMALLINT |
| STRING | TEXT |
| TIMESTAMP | TIMESTAMP WITH TIME ZONE |
| TIMESTAMP\_NTZ | TIMESTAMP WITHOUT TIME ZONE |
| TINYINT | SMALLINT |
| ARRAY<elementType> | JSONB |
| MAP<keyType,valueType> | JSONB |
| STRUCT<fieldName:fieldType[, ...]> | JSONB |

Note

GEOGRAPHY, GEOMETRY, VARIANT, and OBJECT types are not supported.

### Custom type mappings

When you create a synced table, you can override the default Delta-to-Postgres type mapping for specific columns with `type_overrides`.

Note

The `vector` and `halfvec` types require a vector extension in the destination database. Creating the synced table does not install extensions, so install one before you create the synced table. Use [lakebase\_vector](<../lakebase_vector/01_Install.md#install>), which adds ANN vector search through Lakebase Search and installs [pgvector](https://github.com/pgvector/pgvector) as a dependency:

```sql
CREATE EXTENSION IF NOT EXISTS lakebase_vector CASCADE;
```

To use the `vector` and `halfvec` types without Lakebase Search, install pgvector on its own with `CREATE EXTENSION IF NOT EXISTS vector;`. The `varchar` type requires no extension.

| Source column type | Postgres type | Size | Definition (`pg_type`) | Example use case |
| --- | --- | --- | --- | --- |
| `ARRAY<FLOAT>`, `ARRAY<DOUBLE>` | `vector(n)` | Embedding dimension | `PG_SPECIFIC_TYPE_VECTOR` | Store embeddings as a `vector` instead of `JSONB`, ready for similarity search with [lakebase\_vector](<../lakebase_vector/_index.md>) |
| `ARRAY<FLOAT>`, `ARRAY<DOUBLE>` | `halfvec(n)` | Embedding dimension | `PG_SPECIFIC_TYPE_HALFVEC` | Half-precision embeddings at roughly half the storage of `vector` |
| `STRING` | `varchar(n)` | Maximum length | `PG_SPECIFIC_TYPE_VARCHAR` | Map to a length-bounded `varchar` instead of the default `TEXT` |

Note

`size` is required for every type in this table. Valid ranges are:

- `vector` and `halfvec`: 1 to 16,000, the number of embedding dimensions.
- `varchar`: 1 to 10,485,760, the maximum character length.

Custom type mappings are configurable through the API, CLI, and Databricks SDKs when you create a synced table.

For a source table `main.docs.chunks(id BIGINT, title STRING, embedding ARRAY<FLOAT>)`, the following maps `title` to `varchar(256)` and `embedding` to `vector(1024)` in Postgres:

```bash
databricks postgres create-synced-table main.docs.chunks_pg \
  --json '{
    "spec": {
      "source_table_full_name": "main.docs.chunks",
      "branch": "projects/my-project/branches/production",
      "primary_key_columns": ["id"],
      "scheduling_policy": "SNAPSHOT",
      "postgres_database": "mydb",
      "create_database_objects_if_missing": true,
      "type_overrides": [
        { "column_name": "title", "pg_type": "PG_SPECIFIC_TYPE_VARCHAR", "size": 256 },
        { "column_name": "embedding", "pg_type": "PG_SPECIFIC_TYPE_VECTOR", "size": 1024 }
      ]
    }
  }'
```

Without the override, `title` would be `TEXT` and `embedding` would be `JSONB`.

### Handle invalid characters

Certain characters like null bytes (0x00) are allowed in Unity Catalog STRING, ARRAY, MAP, or STRUCT columns but not supported in Postgres TEXT or JSONB columns. This can cause sync failures with errors like:

```
ERROR: invalid byte sequence for encoding "UTF8": 0x00
ERROR: unsupported Unicode escape sequence DETAIL: \u0000 cannot be converted to text
```

- The first error occurs when a null byte appears in a top-level string column, which maps directly to Postgres `TEXT`.
- The second error occurs when a null byte appears in a string nested inside a complex type (`STRUCT`, `ARRAY`, or `MAP`), which is serialized as `JSONB`. During serialization, all strings are cast to Postgres `TEXT`, where `\u0000` is disallowed.

**Solutions:**

- **Sanitize string fields**: Remove unsupported characters before syncing. For null bytes in STRING columns:

  ```sql
  SELECT REPLACE(column_name, CAST(CHAR(0) AS STRING), '') AS cleaned_column FROM your_table
  ```
- **Convert to BINARY**: For STRING columns where preserving raw bytes is necessary, convert to BINARY type.
