---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/ai_functions/01_Requirements_Task_specific_and_gen"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-functions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform unstructured data using AI Functions - Requirements + Task specific and general-purpose

[← overview](<_index.md>) · [Task-specific AI functions →](<02_Task_specific_AI_functions.md>) · section 1/4 of [Transform unstructured data using AI Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn about Azure Databricks AI Functions, built-in SQL functions that allow you to access and serve large language models (LLMs) directly from SQL or Python.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-functions](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- AI Functions are not available on Classic SQL warehouses.
- Databricks Runtime 15.4 LTS or above is required. Databricks Runtime 18.2 or above is recommended for the best performance and access to the latest features.

AI Functions has task-specific and general-purpose functions:

- **Task-specific AI Functions** — Purpose-built functions optimized for a specific task, such as document parsing, entity extraction, classification, and sentiment analysis. These functions are powered by Azure Databricks-managed, research-back systems. Some functions include UI experiences. See  [Task-specific AI functions](#fmapi-functions) for supported functions and models.
- **`ai_query`** — The general-purpose function for task and model flexibility. Provide a prompt and choose any supported Foundation Model API. See [Use `ai_query`](<../ai_query/_index.md>).

![Decision tree for task-specific AI functions and ai_query](<../../_media/ai_function_decision_tree_45c003_a9aebd.svg>)

To restrict which task-specific AI Functions your organization can access, see [AI Functions Unity Catalog permissions](<../ai_functions_uc_permissions.md>).
