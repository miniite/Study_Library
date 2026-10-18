---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/retrieval_quality_eval/01_Requirements_How_AI_Search_retriev"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality-eval"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Evaluate AI Search retrieval quality - Requirements + How AI Search retrieval quality evaluation works

[← overview](<_index.md>) · [Results dashboard →](<02_Results_dashboard.md>) · section 1/5 of [Evaluate AI Search retrieval quality](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Use built-in Databricks AI Search retrieval quality evaluation to generate test queries, compare ANN, hybrid, and full-text strategies, and score relevance with an LLM judge.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality-eval](https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality-eval); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

A managed Delta Sync AI Search index. See [Create AI Search endpoints and indexes](<../create_ai_search/_index.md>).

## Permissions

The evaluation job and results dashboard inherit Unity Catalog permissions from the AI Search index. Any user with query access to the index can start an evaluation run and view the results dashboard. The user who starts the evaluation run is the owner of the job, not the owner of the index.

The evaluation runs a four-stage pipeline on your data:

1. **Generate queries**: The system samples documents from your source table and uses an LLM to generate realistic search queries. It generates a mix of natural language queries and keyword queries.
2. **Search across strategies**: Each generated query runs against your index using multiple retrieval strategies, including ANN, hybrid, and full-text. Each strategy is also evaluated with and without the [reranker](<../query_ai_search/_index.md>). This approach compares strategies side-by-side on the same query set. For more information about each retrieval strategy, see [Retrieval algorithms](<../query_ai_search/_index.md>).
3. **Score relevance**: An LLM judge evaluates every query and retrieved document pair on a 4-point relevance scale.
4. **Compute metrics and analyze**: The system computes retrieval quality metrics with confidence intervals. Results are persisted so you can view them later or compare across evaluation runs.

## Start a retrieval quality evaluation run

To start the process, click **Evaluate search quality** on the AI Search index page. No configuration is required, as default values are pre-populated based on your index metadata.

![Evaluate quality button on AI Search index page.](<../../_media/evaluate_quality_button_ac9d51_6e4531.png>)

When the run completes, click **View results** to display the results dashboard. For an overview of the dashboard, see  [Results dashboard](#dashboard).

![View results link.](<../../_media/autoeval_view_results_c847b0_b01701.png>)

To initiate a new evaluation at any time, click **Start new evaluation**.
