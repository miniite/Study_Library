---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/lakebase_vector/01_Install"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-vector"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# lakebase_vector - Install

[← overview](<_index.md>) · [Configure the index →](<02_Configure_the_index.md>) · section 1/4 of [lakebase_vector](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Reference for the lakebase\_vector extension: ANN vector search with the lakebase\_ann index type in Lakebase.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-vector](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-vector); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

First, [enable Lakebase Search](<../lakebase_search/03_Serve_lakehouse_data_for_search.md#enable-lakebase-search>) in your project settings. Then install the extension:

```sql
CREATE EXTENSION IF NOT EXISTS lakebase_vector CASCADE;
```

The `CASCADE` keyword automatically installs `pgvector` as a dependency.

### Upgrade the extension and indexes

A new Lakebase Search release can add features, fixes, and performance improvements. Although Lakebase Search is released as part of Lakebase updates, it does not upgrade everything automatically. In `lakebase_vector`, two things upgrade separately and carry version numbers that are unrelated to each other:

- **The extension version** is the version of the SQL objects that `CREATE EXTENSION lakebase_vector` creates, including its data types, functions, operators, and the `lakebase_ann` index access method. This version is reported by `SELECT installed_version FROM pg_available_extensions WHERE name = 'lakebase_vector'`. `ALTER EXTENSION lakebase_vector UPDATE` updates this version.
- **The index storage format** is the on-disk layout of a `lakebase_ann` index. The extension may introduce updated index storage formats in an update, unlocking more features and delivering better performance. All newly created indexes automatically use the latest storage format, while existing indexes can be upgraded to the new format using `REINDEX INDEX CONCURRENTLY` after a newer storage format is available.

Upgrading is not urgent. The extension is compatible with SQL objects and index storage formats from older versions, but staying current keeps you on the supported, best-performing path and avoids a larger migration later, so upgrade when convenient rather than deferring indefinitely.

Note

The latest available extension version is reported by `SELECT default_version FROM pg_available_extensions WHERE name = 'lakebase_vector'`.

The latest storage format version is `_2`. The following query finds all indexes that use an older storage format. You can then rebuild them to the latest storage format with `REINDEX INDEX` or `REINDEX INDEX CONCURRENTLY`:

```sql
SELECT oid::regclass AS index, lakebase_ann_index_info(oid::regclass)::json ->> 'version' AS storage_format_version
FROM pg_class
WHERE relam = (SELECT oid FROM pg_am WHERE amname = 'lakebase_ann') AND relkind = 'i';
```

Note

`REINDEX INDEX CONCURRENTLY` allows reads and writes to continue, but it takes longer.

## Quick start

```sql
-- Create a table with a vector column
CREATE TABLE items (id BIGSERIAL PRIMARY KEY, embedding VECTOR(3));

-- Insert sample data
INSERT INTO items (embedding)
SELECT ARRAY[random(), random(), random()]::real[]
FROM generate_series(1, 1000);

-- Create a lakebase_ann index
CREATE INDEX items_embedding_idx ON items
  USING lakebase_ann (embedding vector_l2_ops);

-- Query using standard pgvector distance operators
SELECT * FROM items ORDER BY embedding <-> '[3,1,2]' LIMIT 5;
```

## Populate from synced tables

If you're loading embeddings from Unity Catalog rather than inserting them directly, [synced tables](<../sync_tables/_index.md>) can map a lakehouse embedding column straight to a Postgres `vector` column during sync, instead of the default `JSONB` mapping. See [Custom type mapping for Lakebase Search](<../sync_tables/_index.md>).
