---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/lakebase_search/05_Combine_results_with_hybrid_search"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-search"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase Search - Combine results with hybrid search

[← Get started](<04_Get_started.md>) · [overview ↑](<_index.md>) · section 5/5 of [Lakebase Search](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Enable Lakebase Search to use lakebase\_vector and lakebase\_text for hybrid vector and keyword search in Lakebase.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-search](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-search); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following hybrid search example reuses the `documents` table and indexes from [Get started](#get-started). It retrieves the top candidates from each search independently, then combines them into a single ranking using Reciprocal Rank Fusion (RRF): results that rank well in either or both searches score higher.

```sql
WITH vector_ranked AS (
  SELECT id, RANK() OVER (ORDER BY dist) AS rank
  FROM (
    SELECT id, embedding <=> '[0.1, 0.2, 0.3]' AS dist
    FROM documents
    ORDER BY dist
    LIMIT 40
  ) v
),
keyword_ranked AS (
  SELECT id, RANK() OVER (ORDER BY score) AS rank
  FROM (
    SELECT id, body_tsv <@> to_bm25query(to_tsvector('english', 'database'), 'documents_body_bm25') AS score
    FROM documents
    ORDER BY score
    LIMIT 40
  ) k
)
SELECT d.id, d.title,
  COALESCE(1.0 / (60 + v.rank), 0) + COALESCE(1.0 / (60 + k.rank), 0) AS rrf_score
FROM documents d
LEFT JOIN vector_ranked v ON d.id = v.id
LEFT JOIN keyword_ranked k ON d.id = k.id
WHERE v.id IS NOT NULL OR k.id IS NOT NULL
ORDER BY rrf_score DESC, d.id
LIMIT 10;
```

Each CTE retrieves its own top 40 candidates. `RANK()` assigns the same rank to tied scores. The constant `60` dampens the influence of low-ranked results, and `d.id` breaks ties for stable pagination. Tune the per-list `LIMIT` and the RRF constant for your data. Other fusion methods, such as weighted scoring, are also valid.

## Extensions

| Extension | Purpose | Index type |
| --- | --- | --- |
| [lakebase\_vector](<../lakebase_vector/_index.md>) | ANN vector search, pgvector-compatible | `lakebase_ann` |
| [lakebase\_text](<../lakebase_text.md>) | BM25 full-text search, FTS-compatible | `lakebase_bm25` |
| [lakebase\_tokenizer](<../lakebase_tokenizer/_index.md>) | Configurable tokenization | Not applicable |
