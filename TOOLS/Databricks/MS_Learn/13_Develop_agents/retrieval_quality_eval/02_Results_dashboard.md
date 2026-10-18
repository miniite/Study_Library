---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/retrieval_quality_eval/02_Results_dashboard"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality-eval"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Evaluate AI Search retrieval quality - Results dashboard

[← Requirements + How AI Search retrieval quality evaluation works](<01_Requirements_How_AI_Search_retriev.md>) · [Relevance scoring →](<03_Relevance_scoring.md>) · section 2/5 of [Evaluate AI Search retrieval quality](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Use built-in Databricks AI Search retrieval quality evaluation to generate test queries, compare ANN, hybrid, and full-text strategies, and score relevance with an LLM judge.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality-eval](https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality-eval); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The dashboard presents the results of the evaluation runs. Use the **Select Run** drop-down menu to select the run to display.

![Example results dashboard.](<../../_media/retrieval_quality_dashboard_a5dc00_e4ef60.png>)

At the top of the dashboard are 3 summary indicators: the best DCG@10 score across all query types, the recommended query type that achieved it, and the number of queries evaluated.

See [Why Databricks recommends DCG@10](#why-dcg).

Below the summary indicators, the dashboard shows a bar chart that compares DCG@10 scores for each query type, with and without using the reranker. Next to the bar chart are two tables showing DCG@10 and average relevance for each query type, with and without the reranker.

Following that is a line chart showing how average relevance changes across result positions for each query type.

The dashboard also presents the highest and lowest performing queries by average relevance score, a table comparing base and reranker performance for each query type, a table of failed queries (queries where the top-1 result was scored 0 (irrelevant)), and a line chart that shows a selected metric across evaluation runs over time, by query metric.
