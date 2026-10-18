---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/retrieval_quality_eval/03_Relevance_scoring"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality-eval"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Evaluate AI Search retrieval quality - Relevance scoring

[← Results dashboard](<02_Results_dashboard.md>) · [Retrieval metrics →](<04_Retrieval_metrics.md>) · section 3/5 of [Evaluate AI Search retrieval quality](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Use built-in Databricks AI Search retrieval quality evaluation to generate test queries, compare ANN, hybrid, and full-text strategies, and score relevance with an LLM judge.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality-eval](https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality-eval); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Retrieval quality evaluation uses an LLM-as-judge to score each query and retrieved document pair on a 4-point graded relevance scale:

| Score | Label | Description | Example |
| --- | --- | --- | --- |
| 3 | Highly Relevant | Document directly answers the query or provides exactly the information sought | Query: "how do I calculate the area of a rectangle?" Document explains the length × width formula |
| 2 | Relevant | Document is related and provides useful information, but may not fully answer the query | Query: "where is the routing number on a check?" Document says "printed at the bottom of a check" (partially complete) |
| 1 | Partially Relevant | Document mentions the topic but doesn't provide useful information for the query | Query: "how to calculate area of a rectangle?" Document discusses area of rectangles in general terms only |
| 0 | Not Relevant | Document is unrelated to the query, or the document language doesn't match the query language | Query in English Document answers correctly but in French |

Compared to a binary relevant/not relevant scale, the graded scale captures important distinctions. For example, a document that directly answers a question (score 3) is meaningfully different from one that merely touches on the topic (score 1). This granularity flows through to the metrics, particularly DCG, which weights higher-quality results more heavily.

All metrics include 95% confidence intervals computed across per-query values, so you can assess whether differences between strategies are statistically meaningful.
