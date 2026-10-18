---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/lakebase_search/02_How_it_works"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-search"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase Search - How it works

[← Vector, keyword, and hybrid search](<01_Vector_keyword_and_hybrid_search.md>) · [Serve lakehouse data for search →](<03_Serve_lakehouse_data_for_search.md>) · section 2/5 of [Lakebase Search](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Enable Lakebase Search to use lakebase\_vector and lakebase\_text for hybrid vector and keyword search in Lakebase.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-search](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-search); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Under the hood, Lakebase Search is built on three Postgres extensions:

- **lakebase\_vector** adds approximate nearest-neighbor (ANN) vector search via the `lakebase_ann` index type. It is a drop-in companion to [pgvector](https://github.com/pgvector/pgvector): the same vector types, distance operators, and query syntax work without modification. Internally, it uses IVF partitioning with RaBitQ quantization, which supports indexes over 1 billion vectors on a single index and builds up to 50-100x faster than HNSW. Indexes are storage-backed and survive [scale-to-zero](<../scale_to_zero.md>) without warmup.
- **lakebase\_text** adds BM25 full-text search via the `lakebase_bm25` index type. It is compatible with PostgreSQL's standard `tsvector` types and query operators. BM25 ranking accounts for term frequency, document length, and corpus-wide statistics simultaneously. Top-K pushdown (Block-Max WAND) retrieves only the K most relevant results from the index instead of scoring every match.
- **lakebase\_tokenizer** adds configurable whole-word tokenization and Chinese, Japanese, and Korean (CJK) morphological analysis through PostgreSQL's text-search dictionary interface. It produces standard PostgreSQL `tsvector` values that work with GIN indexes and `lakebase_bm25` indexes. See [lakebase\_tokenizer](<../lakebase_tokenizer/_index.md>) for supported options and configuration.
