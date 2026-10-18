---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/lakebase_vector/03_Tune_search_accuracy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-vector"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# lakebase_vector - Tune search accuracy

[← Configure the index](<02_Configure_the_index.md>) · [Operator classes →](<04_Operator_classes.md>) · section 3/4 of [lakebase_vector](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Reference for the lakebase\_vector extension: ANN vector search with the lakebase\_ann index type in Lakebase.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-vector](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-vector); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before tuning, call `lakebase_ann_index_info(index_name)` to get the index's `lists`, `default_probes`, and `default_epsilon` values.

Use `lakebase_ann.probes` at query time to control how many IVF partitions are searched. Higher values improve recall at the cost of query speed. The default is `'auto'`. Test different values to meet your recall target.

The shape of `probes` must match the shape of `lists`. Call `lakebase_ann_index_info` to find your `lists` array, then set one value for a one-level index or two comma-separated values for a two-level index:

| `lists` from index info | `probes` to set |
| --- | --- |
| `[]` (empty) | `''` |
| `[222]` | `'22'` |
| `[3333, 33333]` | `'33, 333'` |

Note

On a small dataset, `lakebase_ann` uses exact (flat) search instead of IVF partitioning, and `lakebase_ann_index_info` returns empty `lists` and `default_probes`. In this case, leave `probes` set to `''`. When `lists` is not empty, a `probes` value whose shape does not match `lists` causes an error.

```sql
-- Check your index's lists array first
SELECT lakebase_ann_index_info('items_embedding_idx');

-- Then set probes to match the shape of lists.
-- One-level index (single-value lists): set one value.
SET lakebase_ann.probes TO '10';

-- Two-level index: set two ascending comma-separated values, for example '10, 20'.
-- Flat index (empty lists): leave probes set to ''.

SELECT * FROM items ORDER BY embedding <-> '[3,1,2]' LIMIT 10;
```

`lakebase_ann.epsilon` controls how many candidates are reranked using full-precision distances. Higher values rerank more candidates and take longer. The default value of `'auto'` works well for most workloads. During flat search on a small dataset, `epsilon` still controls full-precision reranking.

### Prefilter

By default, Postgres applies non-vector filter conditions after the ANN index returns candidate rows. Enable `lakebase_ann.prefilter` to evaluate those conditions before full-precision distance reranking:

```sql
SET lakebase_ann.prefilter TO on;

SELECT * FROM items
WHERE id % 100 = 0
ORDER BY embedding <-> '[3,1,2]'
LIMIT 10;
```

Prefiltering works best when the filter is cheap to evaluate and removes most rows. Leave it off for filters that match many rows or require expensive calculations, since evaluating the filter inside the index can add overhead.

## Prewarm an index

Use `lakebase_ann_prewarm` after a compute starts to load the frequently accessed parts of an index into memory. The `scope` argument accepts the following values:

- `search` (default): Prewarms the full hot portion used for search.
- `routing`: Prewarms only the routing structures. This option is faster and provides a better cost-performance tradeoff for large indexes.

```sql
-- Prewarm the full search scope
SELECT lakebase_ann_prewarm('items_embedding_idx');

-- Prewarm only routing structures
SELECT lakebase_ann_prewarm('items_embedding_idx', scope => 'routing');
```
