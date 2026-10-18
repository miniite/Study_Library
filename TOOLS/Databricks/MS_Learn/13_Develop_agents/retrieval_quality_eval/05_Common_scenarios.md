---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/retrieval_quality_eval/05_Common_scenarios"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality-eval"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Evaluate AI Search retrieval quality - Common scenarios

[← Retrieval metrics](<04_Retrieval_metrics.md>) · [overview ↑](<_index.md>) · section 5/5 of [Evaluate AI Search retrieval quality](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Use built-in Databricks AI Search retrieval quality evaluation to generate test queries, compare ANN, hybrid, and full-text strategies, and score relevance with an LLM judge.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality-eval](https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality-eval); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table explains common evaluation result patterns, what they mean, and how to address them:

| Pattern | What it means | Suggested action |
| --- | --- | --- |
| Hybrid significantly better than ANN | Queries benefit from keyword matching. | Use hybrid search in production. |
| ANN approximately equal to hybrid | Keywords aren't adding value for your data. | Either strategy works. ANN is simpler. |
| Full-text significantly better than ANN | Embeddings may not capture your domain well. | Consider fine-tuning your embedding model or using full-text search. |
| Reranker improves metrics significantly | Cross-encoder provides meaningful quality lift. | Enable reranker if latency budget allows. |
| Wide confidence intervals | Not enough queries for reliable comparison. | Increase the number of evaluation queries. |
| All strategies score low | Data quality or relevance issues. | See [AI Search retrieval quality guide](<../retrieval_quality/_index.md>) for a step-by-step guide to improving retrieval quality. |
