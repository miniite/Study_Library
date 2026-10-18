---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/lakebase_vector/02_Configure_the_index"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-vector"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# lakebase_vector - Configure the index

[← Install](<01_Install.md>) · [Tune search accuracy →](<03_Tune_search_accuracy.md>) · section 2/4 of [lakebase_vector](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Reference for the lakebase\_vector extension: ANN vector search with the lakebase\_ann index type in Lakebase.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-vector](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-vector); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Set `build_mode` at index creation to control the accuracy/speed tradeoff:

- `standard` (default): balances recall and index build time. Use for most workloads.
- `quality`: improves recall but takes longer to build.

```sql
CREATE INDEX ON items USING lakebase_ann (embedding vector_l2_ops)
WITH (build_mode = 'quality');
```

The `fast` build mode remains supported for backward compatibility.

By default, `lakebase_ann` chooses lists based on the statistics of the table and the configuration of the index. Set `lists` to control the partition layout explicitly:

```sql
CREATE INDEX ON items USING lakebase_ann (embedding vector_l2_ops)
WITH (lists = '1000');
```

### Index build time

Larger `shared_buffers` can significantly reduce index build time. Lakebase enables this optimization only on [larger fixed-size computes](<../manage_computes/_index.md>). Check the current value before optimizing an index build:

```sql
SHOW shared_buffers;
```

If `shared_buffers` is 1 GB or less, consider temporarily resizing to a larger fixed-size compute before starting the index build.

You can also speed up index creation by increasing the number of parallel workers.

The `max_parallel_maintenance_workers` configuration parameter sets the maximum number of parallel workers that can be started by a single utility command such as `CREATE INDEX`.

The `max_parallel_workers` configuration parameter sets the maximum number of workers that the compute can support for parallel operations. Values of `max_parallel_maintenance_workers` above this limit have no effect.

The `max_worker_processes` configuration parameter sets the maximum number of background processes that the compute can support. Lakebase manages this setting based on compute size. Values of `max_parallel_workers` above this limit have no effect.

```sql
SHOW max_worker_processes;
-- Set both values to the desired parallelism minus one.
SET max_parallel_workers = 15;
SET max_parallel_maintenance_workers = 15;
```

### Build indexes concurrently

`CREATE INDEX CONCURRENTLY` and `REINDEX INDEX CONCURRENTLY` allow reads and writes to continue while an index is built or rebuilt:

```sql
CREATE INDEX CONCURRENTLY items_embedding_idx_concurrent ON items
  USING lakebase_ann (embedding vector_l2_ops);

REINDEX INDEX CONCURRENTLY items_embedding_idx_concurrent;
```
