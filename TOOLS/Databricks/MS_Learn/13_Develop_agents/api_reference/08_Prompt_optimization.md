---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/api_reference/08_Prompt_optimization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MLflow API Reference - Prompt optimization

[← Prompt management](<07_Prompt_management.md>) · [App version tracking →](<09_App_version_tracking.md>) · section 8/9 of [MLflow API Reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Complete API reference for MLflow 3's GenAI capabilities with direct links to official documentation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/api-reference](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Automated prompt improvement using data-driven optimization algorithms:

### SDK

- [`mlflow.genai.optimize_prompts()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.optimize_prompts) - Run prompt optimization process

### Optimizers

- [`mlflow.genai.optimize.GepaPromptOptimizer`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.optimize.GepaPromptOptimizer) - Iterative optimizer that refines prompts using LLM-driven reflection
- [`mlflow.genai.optimize.MetaPromptOptimizer`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.optimize.MetaPromptOptimizer) - Single-pass optimizer that applies metaprompting
- [`mlflow.genai.optimize.BasePromptOptimizer`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.optimize.BasePromptOptimizer) - Base class for implementing a custom optimizer

### Entities

- [`mlflow.genai.optimize.PromptOptimizationResult`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.optimize.PromptOptimizationResult) - Optimization results and metrics
- [`mlflow.genai.optimize.PromptOptimizerOutput`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.optimize.PromptOptimizerOutput) - Output returned by a custom optimizer's `optimize()` method
