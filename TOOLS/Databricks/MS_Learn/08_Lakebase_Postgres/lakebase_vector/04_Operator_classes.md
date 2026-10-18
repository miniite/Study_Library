---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/lakebase_vector/04_Operator_classes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-vector"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# lakebase_vector - Operator classes

[← Tune search accuracy](<03_Tune_search_accuracy.md>) · [overview ↑](<_index.md>) · section 4/4 of [lakebase_vector](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Reference for the lakebase\_vector extension: ANN vector search with the lakebase\_ann index type in Lakebase.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-vector](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-vector); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Distance metric | Operator class | Query operator |
| --- | --- | --- |
| L2 (Euclidean) | `vector_l2_ops` | `<->` |
| Negative inner product | `vector_ip_ops` | `<#>` |
| Cosine similarity | `vector_cosine_ops` | `<=>` |

Choose the operator class that matches how your embeddings were trained, and use the same metric for the index and the query:

- **`vector_cosine_ops`** (`<=>`) is cosine similarity. Use it for most text embeddings. This is the most common choice.
- **`vector_l2_ops`** (`<->`) is Euclidean (L2) distance. Use it when absolute spatial distance matters and vectors are not normalized.
- **`vector_ip_ops`** (`<#>`) is negative inner product. Use it when vectors are pre-normalized to unit length. For unit vectors, inner product equals cosine similarity and is typically faster.

## Index options reference

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `build_mode` | string | `'standard'` | Controls the accuracy/speed tradeoff. Use `'quality'` for better recall at the cost of a longer index build. `'fast'` remains supported for backward compatibility. |
| `lists` | string | `'auto'` | Sets the IVF partition layout. With `'auto'`, the extension chooses a value based on the statistics of the table and the configuration of the index. Set a single integer such as `'1000'` for a one-level index, or two ascending comma-separated integers such as `'100, 1000'` for a two-level index. |

## GUC reference

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `lakebase_ann.probes` | string | `'auto'` | Number of IVF partitions to scan at each level. Higher values improve recall at the cost of query speed. The shape must match the `lists` array from `lakebase_ann_index_info`. |
| `lakebase_ann.epsilon` | string | `'auto'` | Controls how many candidates are reranked using full-precision distances. Higher values rerank more candidates and take longer. |
| `lakebase_ann.prefilter` | enum | `off` | Evaluates non-vector filters before full-precision distance reranking. Valid values are `on` and `off`. Best for cheap filters that remove most candidate rows. |

## Utility functions

| Function | Returns | Description |
| --- | --- | --- |
| `lakebase_ann_prewarm(regclass, scope text DEFAULT 'search')` | void | Loads frequently accessed index data into memory. Valid `scope` values are `search` and `routing`. |
| `lakebase_ann_index_info(regclass)` | text | Returns index metadata as JSON text, including `version`, `lists`, `default_probes`, and `default_epsilon`. |

## Next steps

- [lakebase\_text](<../lakebase_text.md>)
- [Lakebase Search](<../lakebase_search/_index.md>)
