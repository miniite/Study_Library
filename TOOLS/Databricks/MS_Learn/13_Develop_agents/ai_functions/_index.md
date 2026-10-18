---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/ai_functions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-functions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform unstructured data using AI Functions

**Learn page, split into 4 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-functions)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about Azure Databricks AI Functions, built-in SQL functions that allow you to access and serve large language models (LLMs) directly from SQL or Python.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-functions](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

AI Functions are built-in functions that you can use to apply LLMs or state-of-the-art research techniques on data stored on Azure Databricks for data transformation and analysis. They can be run from Databricks SQL, notebooks, Lakeflow pipelines, and Workflows.

AI Functions are simple to use, fast, and scalable. Analysts can use them to apply data intelligence to their proprietary data, while data engineers, data scientists, and machine learning engineers can use them to build production-grade batch pipelines.

When you call an AI Function, your query runs on the compute you submit it from, such as a SQL warehouse, notebook, cluster, or pipeline. Depending on the function, the model inference may run on separate Databricks-managed infrastructure that is billed in addition to that compute. See  [View costs for AI Function workloads](<_index.md>).

## Sections (read in order)

1. [Requirements + Task specific and general-purpose](<01_Requirements_Task_specific_and_gen.md>)
2. [Task-specific AI functions](<02_Task_specific_AI_functions.md>)
3. [Use AI Functions in production workflows](<03_Use_AI_Functions_in_production_wor.md>)
4. [View costs for AI Function workloads](<04_View_costs_for_AI_Function_workloa.md>)
