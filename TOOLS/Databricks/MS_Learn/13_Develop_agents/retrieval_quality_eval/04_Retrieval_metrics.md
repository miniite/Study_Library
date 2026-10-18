---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/retrieval_quality_eval/04_Retrieval_metrics"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality-eval"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Evaluate AI Search retrieval quality - Retrieval metrics

[← Relevance scoring](<03_Relevance_scoring.md>) · [Common scenarios →](<05_Common_scenarios.md>) · section 4/5 of [Evaluate AI Search retrieval quality](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Use built-in Databricks AI Search retrieval quality evaluation to generate test queries, compare ANN, hybrid, and full-text strategies, and score relevance with an LLM judge.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality-eval](https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality-eval); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

At the bottom of the dashboard, you can view a selected metric over time. Select the metric to display from the **Select Metric** drop-down menu.

![View metric over time.](<../../_media/select_metric_from_dropdown_eec65f_97de50.png>)

This section describes the available metrics.

### DCG@k: Discounted Cumulative Gain

DCG@10 captures both how relevant results are and where they appear in the ranking, using the full 0–3 relevance scale. Databricks recommends using DCG@10 as the primary metric for evaluating overall retrieval quality.

- **What it measures**: The total utility of the top-10 results, weighted by position. Higher-ranked results contribute more than lower-ranked ones.
- **How it works**: Each result contributes a gain of `2^relevance - 1`, weighted by a logarithmic discount based on its position. Using `2^relevance - 1` (rather than the raw relevance score) emphasizes highly relevant results: a score-3 result contributes 7, while a score-1 result contributes 1. The first result contributes its full gain, while lower-ranked results contribute progressively less.
- **Range**: 0 to the theoretical maximum shown in the following table. Higher is better.

Theoretical maximum DCG values, if every result scores 3:

| k | Theoretical Max DCG |
| --- | --- |
| 1 | 7.00 |
| 3 | 14.92 |
| 5 | 20.64 |
| 10 | 31.80 |
| 20 | 49.28 |

To put these numbers in perspective: if all 10 results have a relevance of 2 (on a scale of 0–3), DCG@10 is 13.63. In this scenario, a 1-point DCG@10 gain is a meaningful (+7% relative) improvement. You can think of it as roughly one result on the page getting noticeably better, weighted toward the top.

### NDCG@k: Normalized Discounted Cumulative Gain

- **What it measures**: How well results are ordered relative to the best possible ordering. NDCG normalizes DCG by dividing it by the ideal DCG (the DCG if results were sorted in descending order of relevance).
- **Range**: 0 to 1. A score of 1.0 means results are in perfect order.
- **When to use**: When you want to know if the system is ranking results correctly, independent of the total number of relevant documents available. See  [Why DCG@10 is the recommended primary metric](#why-dcg) for a detailed comparison.

### Recall@k

- **What it measures**: The fraction of known relevant documents that appear in the top-k results.
- **Range**: 0 to 1. A score of 1.0 means all known relevant documents were retrieved.
- **When to use**: When completeness is important, such as in RAG applications where missing a relevant document means the LLM generates an incomplete answer.

### Precision@k

- **What it measures**: The fraction of top-k results that are relevant (relevance score >= 2).
- **Range**: 0 to 1. A score of 1.0 means every result in the top k is relevant.
- **When to use**: When result quality matters more than completeness, such as in search interfaces where irrelevant results might negatively affect user trust.

### Average relevance score

- **What it measures**: The mean LLM-judged relevance score across all query and result pairs.
- **Range**: 0 to 3. Higher is better.
- **When to use**: As a quick quality snapshot.

### Relevance distribution

- **What it measures**: The percentage of results in each relevance category:
  - **Highly Relevant %**: Results scoring 3 (direct answers).
  - **Relevant+ %**: Results scoring 2 or higher (useful).
  - **Not Relevant %**: Results scoring 0 or 1 (not useful).
- **When to use**: To understand the shape of quality distribution. Two strategies can have the same average score but very different distributions. For example, a bimodal distribution (many 3s and many 0s) might suggest that a query pattern isn't being retrieved well and needs attention.

### MRR: Mean Reciprocal Rank

- **What it measures**: How quickly users find the first relevant result. MRR is the average of 1/rank across queries, where rank is the position of the first relevant result (score >= 2).
- **Range**: 0 to 1. A score of 1.0 means the first result is always relevant.
- **When to use**: When the top result matters most, such as in question-answering systems.

### MAP@k: Mean Average Precision

- **What it measures**: The quality of ranking across all relevant results, not just the first one. MAP computes precision at each relevant result's position, then averages.
- **Range**: 0 to 1. Higher values indicate relevant documents are consistently ranked near the top.
- **When to use**: When you need a single number that captures overall ranking quality across all relevant documents.

### Why DCG@10 is the recommended primary metric

DCG@10 provides the most complete picture of retrieval quality for most applications:

- **Graded relevance captures nuance**: Binary metrics like precision treat all relevant documents equally. A document that perfectly answers the query (score 3) counts the same as one that vaguely mentions the topic (score 1). DCG uses the full 0–3 relevance scale, so a result scored 3 contributes significantly more than a result scored 1.
- **Position matters**: Users look at top results first. DCG applies a logarithmic discount, so that results at position 1 count much more than results at position 10. The first result contributes its full relevance score, while the 10th result's contribution is divided by log₂(11) ≈ 3.46.
- **Absolute utility reveals what normalized metrics miss**: Consider the example shown in the following table. Both result sets achieve a perfect NDCG of 1.00 because each has results in ideal descending order. However, Result Set B delivers nearly twice the total value (DCG 8.02 vs 4.26) because every result is useful. NDCG cannot distinguish between "perfect ranking of 2 good results among 3 irrelevant ones" and "perfect ranking of 5 good results." DCG answers the question: "How much useful information did the user actually get?"

For more information about DCG and NDCG, see [Discounted cumulative gain](https://en.wikipedia.org/wiki/Discounted_cumulative_gain).

| Results | Position 1 | Position 2 | Position 3 | Position 4 | Position 5 | NDCG@5 | DCG@5 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Result set A | 3 | 2 | 0 | 0 | 0 | 1.00 | 4.26 |
| Result set B | 3 | 3 | 3 | 2 | 2 | 1.00 | 8.02 |

No single metric tells the whole story. Use the full metrics suite for a complete picture and select the metric that best matches your application's quality requirements.
