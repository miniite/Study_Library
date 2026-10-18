---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/batch_inference_pipelines"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/large-language-models/batch-inference-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy batch inference pipelines

**Learn page, split into 3 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/batch-inference-pipelines)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to deploy batch inference pipelines that use AI Functions. This article demonstrates examples for deploying pipelines as scheduled workflows and structured streaming using ai\_query and a Databricks hosted foundation model.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/large-language-models/batch-inference-pipelines](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/batch-inference-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page shows how you can integrate [Transform unstructured data using AI Functions](<../../13_Develop_agents/ai_functions/_index.md>) into other Databricks data and AI products to build complete batch inference pipelines. To learn about AI Functions, including task-specific functions and general-purpose functions, see [Transform unstructured data using AI Functions](<../../13_Develop_agents/ai_functions/_index.md>).

These pipelines can perform end-to-end workflows that include ingestion, preprocessing, inference, and post-processing. Pipelines can be authored in SQL or Python and deployed as:

- Lakeflow pipelines
- Scheduled workflows using Databricks workflows
- Streaming inference workflows using Structured Streaming

## Sections (read in order)

1. [Requirements + Perform incremental batch inference on Lakeflow pipelines](<01_Requirements_Perform_incremental_b.md>)
2. [Automate batch inference jobs using Databricks workflows](<02_Automate_batch_inference_jobs_usin.md>)
3. [AI Functions using Structured Streaming](<03_AI_Functions_using_Structured_Stre.md>)
