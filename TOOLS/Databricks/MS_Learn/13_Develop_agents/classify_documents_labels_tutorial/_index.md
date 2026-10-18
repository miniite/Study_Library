---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/classify_documents_labels_tutorial"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/large-language-models/classify-documents-labels-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classify documents with 500+ labels

**Learn page, split into 6 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/classify-documents-labels-tutorial)

<!-- explainer:start -->
> **From Microsoft Learn** - Classify documents across 500+ labels by embedding labels and documents, using cosine similarity to shortlist top-K candidates per document, and running ai\_classify on the reduced set.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/large-language-models/classify-documents-labels-tutorial](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/classify-documents-labels-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

`ai_classify` accepts up to 500 labels per call. For larger taxonomies, pre-filter labels per document using embedding similarity, then call `ai_classify` on the shortlist of top-K candidates. This tutorial shows you how to find the optimal K — the smallest number of candidates that preserves accuracy.

Note

`NEAREST BY` requires [Databricks Runtime 18](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/18#unified-format) or above, or Serverless. Databricks Runtime 18 is newer than Databricks Runtime 18.0, 18.1, and 18.2.

[Open notebook version of this page](https://docs.databricks.com/notebooks/source/machine-learning/large-language-models/classify-documents-labels.html)

## Sections (read in order)

1. [Requirements + 0. Configuration](<01_Requirements_0_Configuration.md>)
2. [4. Prepare a ground-truth evaluation set](<02_4_Prepare_a_ground_truth_evaluatio.md>)
3. [5. Measure Recall@K](<03_5_Measure_Recall_K.md>)
4. [6. Measure end-to-end accuracy](<04_6_Measure_end_to_end_accuracy.md>)
5. [7. Compare results and pick K](<05_7_Compare_results_and_pick_K.md>)
6. [8. Run full classification with chosen K](<06_8_Run_full_classification_with_cho.md>)
