---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/classify_documents_labels_tutorial/06_8_Run_full_classification_with_cho"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/large-language-models/classify-documents-labels-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classify documents with 500+ labels - 8. Run full classification with chosen K

[← 7. Compare results and pick K](<05_7_Compare_results_and_pick_K.md>) · [overview ↑](<_index.md>) · section 6/6 of [Classify documents with 500+ labels](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Classify documents across 500+ labels by embedding labels and documents, using cosine similarity to shortlist top-K candidates per document, and running ai\_classify on the reduced set.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/large-language-models/classify-documents-labels-tutorial](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/classify-documents-labels-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Apply the selected K to your entire document table.

```python
spark.sql(f"""
CREATE TABLE IF NOT EXISTS top_labels_per_doc AS
SELECT
  d.id,
  {top_k_labels_json('l')} AS labels
FROM doc_embeddings d
INNER JOIN label_embeddings l
APPROX NEAREST {CHOSEN_K} BY SIMILARITY vector_cosine_similarity(d.embedding, l.embedding)
GROUP BY d.id
""")

print(f"Built top-{CHOSEN_K} label sets for all documents")
```

```python
result_df = spark.sql(f"""
SELECT
  c.{DOCS_TEXT_COL},
  cast(ai_classify(c.{DOCS_TEXT_COL}, t.labels, map('version', '2.0')) as string) AS classification
FROM {DOCS_TABLE} c
JOIN top_labels_per_doc t ON t.id = {doc_id_expr.replace(DOCS_TEXT_COL, f'c.{DOCS_TEXT_COL}')}
""")

result_df.display()

# Optionally save results
# result_df.write.mode("overwrite").saveAsTable("my_catalog.my_schema.classification_results")
```
