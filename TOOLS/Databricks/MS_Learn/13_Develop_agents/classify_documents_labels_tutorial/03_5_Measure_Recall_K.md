---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/classify_documents_labels_tutorial/03_5_Measure_Recall_K"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/large-language-models/classify-documents-labels-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classify documents with 500+ labels - 5. Measure Recall@K

[← 4. Prepare a ground-truth evaluation set](<02_4_Prepare_a_ground_truth_evaluatio.md>) · [6. Measure end-to-end accuracy →](<04_6_Measure_end_to_end_accuracy.md>) · section 3/6 of [Classify documents with 500+ labels](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Classify documents across 500+ labels by embedding labels and documents, using cosine similarity to shortlist top-K candidates per document, and running ai\_classify on the reduced set.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/large-language-models/classify-documents-labels-tutorial](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/classify-documents-labels-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Recall@K checks whether the ground-truth label appears in the top-K embedding candidates. This is a **retrieval-only metric** — it does not call `ai_classify` and runs instantly.

If recall is low at a given K, `ai_classify` cannot possibly return the right answer because the correct label was excluded from the candidate set before classification even ran.

```python
assert EVAL_TABLE, "Set EVAL_TABLE in cell 4 before running K-tuning."

spark.sql(f"CREATE OR REPLACE TEMP VIEW eval_set AS SELECT * FROM {EVAL_TABLE}")

recall_results = []
for k in K_VALUES:
    row = spark.sql(f"""
        SELECT
          {k} AS k,
          count(*) AS eval_size,
          sum(CASE WHEN hit THEN 1 ELSE 0 END) AS hits,
          round(sum(CASE WHEN hit THEN 1 ELSE 0 END) / count(*), 4) AS recall_at_k
        FROM (
          SELECT
            e.id,
            array_contains(
              collect_list(l.{LABELS_KEY_COL}),
              e.ground_truth_label
            ) AS hit
          FROM eval_set e
          JOIN doc_embeddings d ON d.id = e.id
          INNER JOIN label_embeddings l
          APPROX NEAREST {k} BY SIMILARITY vector_cosine_similarity(d.embedding, l.embedding)
          GROUP BY e.id, e.ground_truth_label
        )
    """).first()
    recall_results.append(row.asDict())
    print(f"  K={k:>4d}  →  Recall@K = {row['recall_at_k']:.2%}  ({row['hits']}/{row['eval_size']})")

recall_df = spark.createDataFrame(recall_results)
recall_df.display()
```
