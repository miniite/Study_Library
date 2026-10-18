---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/custom_scorer_reference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-scorer-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Code-based scorer reference

**Learn page, split into 7 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-scorer-reference)

<!-- explainer:start -->
> **From Microsoft Learn** - Reference for custom code-based scorers in MLflow GenAI evaluation: function and class signatures, inputs, outputs, metric naming, error handling, and accessing secrets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-scorer-reference](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-scorer-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Define [custom code-based scorers](<../custom_scorers.md>) in MLflow using the `@scorer` decorator or the `Scorer` class. This reference covers their function and class signatures, inputs, outputs, metric naming, error handling, and how to access secrets.

## Sections (read in order)

1. [`@scorer` decorator](<01_scorer_decorator.md>)
2. [Inputs](<02_Inputs.md>)
3. [Outputs](<03_Outputs.md>)
4. [Metric naming behavior](<04_Metric_naming_behavior.md>)
5. [Access secrets in scorers](<05_Access_secrets_in_scorers.md>)
6. [Error handling](<06_Error_handling.md>)
7. [`Scorer` class](<07_Scorer_class.md>)
