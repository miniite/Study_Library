---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/classify_documents_labels_tutorial/01_Requirements_0_Configuration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/large-language-models/classify-documents-labels-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classify documents with 500+ labels - Requirements + 0. Configuration

[← overview](<_index.md>) · [4. Prepare a ground-truth evaluation set →](<02_4_Prepare_a_ground_truth_evaluatio.md>) · section 1/6 of [Classify documents with 500+ labels](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Classify documents across 500+ labels by embedding labels and documents, using cosine similarity to shortlist top-K candidates per document, and running ai\_classify on the reduced set.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/large-language-models/classify-documents-labels-tutorial](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/classify-documents-labels-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- A Unity Catalog-enabled workspace with access to `ai_classify` ([see availability](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support)).
- Databricks Runtime 18+ or Serverless (required for `NEAREST BY`).
- A Delta table of documents to classify.
- A Delta table of labels with a key column and an optional description column.
- A small evaluation set with ground-truth labels, or the ability to create one (Option B in step 4).

Set your table names, column names, and embedding model. The helper function `top_k_labels_json` builds the JSON expression passed to `ai_classify` for each document's top-K candidates.

```python
# -- Your tables --
DOCS_TABLE = "path.to.your_docs_table"                   # table of documents to classify
DOCS_TEXT_COL = "document"                              # column with text to classify
DOCS_ID_COL = None                                      # unique ID column; set to None to auto-generate via md5

LABELS_TABLE = "path.to.your_labels_table"               # table of labels
LABELS_KEY_COL = "label"                                # column with label value
LABELS_DESC_COL = "description"                         # description column; set to None if labels have no descriptions

# -- Embedding model --
EMBEDDING_MODEL = "databricks-qwen3-embedding-0-6b"     # compact model, good default for English text

# -- K values to sweep --
K_VALUES = [10, 20, 50, 100, 200, 500]

# -- Eval set size (if you need to create one) --
EVAL_SAMPLE_SIZE = 100                                   # docs to sample for manual labeling
```

```python
doc_id_expr = DOCS_ID_COL if DOCS_ID_COL else f"md5({DOCS_TEXT_COL})"
label_embed_text = (
    f"concat({LABELS_KEY_COL}, ': ', {LABELS_DESC_COL})"
    if LABELS_DESC_COL
    else LABELS_KEY_COL
)
def top_k_labels_json(prefix=""):
    """Build a JSON expression for collected labels from NEAREST BY results."""
    col_prefix = f"{prefix}." if prefix else ""
    if LABELS_DESC_COL:
        return f"to_json(map_from_entries(collect_list(struct({col_prefix}{LABELS_KEY_COL}, {col_prefix}{LABELS_DESC_COL}))))"
    else:
        return f"to_json(collect_list({col_prefix}{LABELS_KEY_COL}))"

print(f"Docs table:    {DOCS_TABLE} (text: {DOCS_TEXT_COL}, id: {doc_id_expr})")
print(f"Labels table:  {LABELS_TABLE} (key: {LABELS_KEY_COL}, desc: {LABELS_DESC_COL})")
print(f"Embed text:    {label_embed_text}")
print(f"K sweep:       {K_VALUES}")
```

## 1. Embed the labels

Run this once. Re-run only when the taxonomy changes.

```python
spark.sql(f"""
CREATE OR REPLACE TABLE label_embeddings AS
SELECT
  {LABELS_KEY_COL},
  {f'{LABELS_DESC_COL},' if LABELS_DESC_COL else ''}
  cast(
    ai_query('{EMBEDDING_MODEL}', {label_embed_text}) AS ARRAY<FLOAT>
  ) AS embedding
FROM {LABELS_TABLE}
""")

label_count = spark.sql("SELECT count(*) AS n FROM label_embeddings").first()["n"]
print(f"Embedded {label_count} labels")
```

## 2. Embed the documents

```python
spark.sql(f"""
CREATE OR REPLACE TABLE doc_embeddings AS
SELECT
  {doc_id_expr} AS id,
  {DOCS_TEXT_COL} AS doc_text,
  cast(
    ai_query('{EMBEDDING_MODEL}', {DOCS_TEXT_COL}) AS ARRAY<FLOAT>
  ) AS embedding
FROM {DOCS_TABLE}
""")

doc_count = spark.sql("SELECT count(*) AS n FROM doc_embeddings").first()["n"]
print(f"Embedded {doc_count} documents")
```

## 3. Retrieve top-K labels using NEAREST BY

`NEAREST BY` performs an approximate nearest-neighbor join directly — no intermediate N×M table needed. For each document, it returns the K most similar labels in one pass.

```python
# Preview: top-5 nearest labels for a sample of documents
preview_df = spark.sql(f"""
SELECT
  d.id,
  l.{LABELS_KEY_COL}
  {f', l.{LABELS_DESC_COL}' if LABELS_DESC_COL else ''}
FROM doc_embeddings d
INNER JOIN label_embeddings l
APPROX NEAREST 5 BY SIMILARITY vector_cosine_similarity(d.embedding, l.embedding)
LIMIT 20
""")
preview_df.display()
```
