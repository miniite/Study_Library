---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/lakebase_search/01_Vector_keyword_and_hybrid_search"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-search"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase Search - Vector, keyword, and hybrid search

[← overview](<_index.md>) · [How it works →](<02_How_it_works.md>) · section 1/5 of [Lakebase Search](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Enable Lakebase Search to use lakebase\_vector and lakebase\_text for hybrid vector and keyword search in Lakebase.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-search](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-search); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakebase Search provides two complementary search methods. Use either on its own, or combine them for hybrid search:

- **Vector (semantic) search** finds rows whose meaning is closest to your query, even when they share no words. You query with an embedding (a numeric vector produced by a model), and the index returns the nearest vectors by distance. Use it for natural-language questions, recommendations, and retrieval-augmented generation (RAG). Powered by `lakebase_vector`.
- **Keyword (full-text) search** ranks rows by how well they match the exact terms in your query, using BM25 relevance scoring. Use it for names, codes, and exact-term lookups where wording matters. Powered by `lakebase_text`.
- **Hybrid search** runs both searches and combines the results into one ranked list, so you get semantically similar and exact-term matches together. Use it when queries mix intent with specific terms, the most common case in real-world search.

![Keyword versus vector search for the query "fast sports car." Keyword search (lakebase_text) matches only documents containing the typed words and misses synonyms like "quick automobile" and "Ferrari 488 supercar." Vector search (lakebase_vector) places the query and documents in the same embedding space and returns the nearest neighbors by meaning, including those synonyms.](<../../_media/lakebase_search_keyword_vs_vector_cc639c_475504.png>)
