---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/ai_functions/03_Use_AI_Functions_in_production_wor"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-functions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform unstructured data using AI Functions - Use AI Functions in production workflows

[← Task-specific AI functions](<02_Task_specific_AI_functions.md>) · [View costs for AI Function workloads →](<04_View_costs_for_AI_Function_workloa.md>) · section 3/4 of [Transform unstructured data using AI Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn about Azure Databricks AI Functions, built-in SQL functions that allow you to access and serve large language models (LLMs) directly from SQL or Python.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-functions](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For large-scale batch inference, you can integrate task-specific AI Functions, or the general-purpose function `ai_query` into your production workflows, like Lakeflow pipelines, Databricks workflows and Structured Streaming. This enables production-grade processing at scale.

Best practices for AI functions in production:

**Let AI Functions handle your workload at scale:** AI Functions automatically manage parallelization, retries, and scaling. It is advised to submit your full dataset in a single query rather than manually splitting it into small batches. Performance may not scale linearly from very small workloads to large-scale workloads.

**Use Databricks-hosted foundation models:** When using the ai\_query AI Function, use Databricks-hosted foundation models (prefixed with databricks-), not provisioned throughput. These provisionless endpoints are fully managed and work best for batch processing.

See [Deploy batch inference pipelines](<../../15_Machine_learning/batch_inference_pipelines/_index.md>) for examples and details.

## Monitor AI Functions progress

To understand how many inferences have completed or failed and troubleshoot performance, you can monitor the progress of AI Functions using the query profile feature.

In Databricks Runtime 16.1 ML and above, from the SQL editor query window in your workspace:

1. Select the link, **Running---** at the bottom of the **Raw results** window. The **performance** window appears on the right.
2. Click **See query profile** to view performance details.
3. Click **AI Query** to see metrics for that particular query including the number of completed and failed inferences and the total time the request took to complete.
