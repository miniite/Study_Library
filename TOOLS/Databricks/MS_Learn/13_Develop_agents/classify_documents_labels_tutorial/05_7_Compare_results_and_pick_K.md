---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/classify_documents_labels_tutorial/05_7_Compare_results_and_pick_K"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/large-language-models/classify-documents-labels-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classify documents with 500+ labels - 7. Compare results and pick K

[← 6. Measure end-to-end accuracy](<04_6_Measure_end_to_end_accuracy.md>) · [8. Run full classification with chosen K →](<06_8_Run_full_classification_with_cho.md>) · section 5/6 of [Classify documents with 500+ labels](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Classify documents across 500+ labels by embedding labels and documents, using cosine similarity to shortlist top-K candidates per document, and running ai\_classify on the reduced set.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/large-language-models/classify-documents-labels-tutorial](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/classify-documents-labels-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The chart below shows Recall@K and end-to-end accuracy side by side. Pick the **smallest K where accuracy stops improving** — larger K means slower classification with no quality gain.

```python
import pandas as pd
import matplotlib.pyplot as plt

recall_pd = pd.DataFrame(recall_results)
accuracy_pd = pd.DataFrame(accuracy_results)
combined = recall_pd.merge(accuracy_pd, on="k", suffixes=("_recall", "_acc"))

fig, ax = plt.subplots(figsize=(10, 5))
ax.plot(combined["k"], combined["recall_at_k"], "o-", label="Recall@K", linewidth=2)
ax.plot(combined["k"], combined["accuracy"], "s--", label="End-to-end accuracy", linewidth=2)
ax.set_xlabel("K (candidate labels per document)")
ax.set_ylabel("Score")
ax.set_title("K-Tuning: Recall@K vs End-to-End Accuracy")
ax.set_ylim(0, 1.05)
ax.set_xticks(combined["k"])
ax.legend()
ax.grid(True, alpha=0.3)
plt.tight_layout()
plt.show()

print("\nFull results:")
print(combined[["k", "recall_at_k", "accuracy"]].to_string(index=False))
```

```python
# Pick your K based on the chart above
CHOSEN_K = 50  # <-- edit this

chosen_row = combined[combined["k"] == CHOSEN_K].iloc[0]
print(f"Chosen K = {CHOSEN_K}")
print(f"  Recall@K:           {chosen_row['recall_at_k']:.2%}")
print(f"  End-to-end accuracy: {chosen_row['accuracy']:.2%}")
```
