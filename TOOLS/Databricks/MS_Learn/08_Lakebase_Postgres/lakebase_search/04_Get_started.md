---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/lakebase_search/04_Get_started"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-search"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase Search - Get started

[← Serve lakehouse data for search](<03_Serve_lakehouse_data_for_search.md>) · [Combine results with hybrid search →](<05_Combine_results_with_hybrid_search.md>) · section 4/5 of [Lakebase Search](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Enable Lakebase Search to use lakebase\_vector and lakebase\_text for hybrid vector and keyword search in Lakebase.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-search](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-search); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example creates a `documents` table with both a vector column and a full-text search column, then runs vector and keyword queries:

Note

These examples use small literal vectors like `'[0.1, 0.2, 0.3]'` for illustration. In a real application, generate embeddings externally with an embedding model, then store the result in the `VECTOR` column. On Databricks, you can [query an embedding model](<../../12_Unity_Gateway/query_embedding_models.md>) using Model Serving, for example, with `ai_query` in a notebook or Databricks SQL, and then insert the resulting vectors into Lakebase. The `VECTOR(n)` column and index must use the same dimension `n` as your model's output (commonly 384 to 1536).

```sql
-- Create a table with a vector column and a tsvector column
CREATE TABLE documents (
  id        SERIAL PRIMARY KEY,
  title     TEXT NOT NULL,
  body      TEXT NOT NULL,
  embedding VECTOR(3),
  body_tsv  TSVECTOR
);

-- Create a vector search index
CREATE INDEX documents_embedding_idx ON documents
  USING lakebase_ann (embedding vector_cosine_ops);

-- Insert sample data and populate the tsvector column
INSERT INTO documents (title, body, embedding, body_tsv) VALUES
  ('Postgres overview', 'Postgres is an open-source relational database.', '[0.1, 0.2, 0.3]', to_tsvector('english', 'Postgres is an open-source relational database.')),
  ('Vector search guide', 'Vector search finds semantically similar results.', '[0.4, 0.5, 0.6]', to_tsvector('english', 'Vector search finds semantically similar results.')),
  ('Full-text search', 'BM25 ranking improves keyword search relevance.', '[0.7, 0.8, 0.9]', to_tsvector('english', 'BM25 ranking improves keyword search relevance.'));

-- Build the BM25 index after inserting data
-- BM25 computes corpus statistics at build time, not incrementally
CREATE INDEX documents_body_bm25 ON documents USING lakebase_bm25 (body_tsv);

-- Vector similarity search
SELECT id, title
FROM documents
ORDER BY embedding <=> '[0.1, 0.2, 0.3]'
LIMIT 5;

-- BM25 keyword search (lower score = more relevant)
SELECT id, title,
  body_tsv <@> to_bm25query(to_tsvector('english', 'database'), 'documents_body_bm25') AS score
FROM documents
ORDER BY score
LIMIT 5;
```
