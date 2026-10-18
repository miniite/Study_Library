---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/guidelines/01_Ways_to_use_guidelines_judges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/judges/guidelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a guidelines LLM judge - Ways to use guidelines judges

[← overview](<_index.md>) · [How guidelines work →](<02_How_guidelines_work.md>) · section 1/7 of [Create a guidelines LLM judge](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Guidelines judges in MLflow evaluate GenAI outputs against pass/fail natural-language criteria for compliance, tone, and accuracy, with no evaluation code required.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/judges/guidelines](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/judges/guidelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

MLflow provides the following guidelines judges:

1. **[Built-in `Guidelines()` judge](#prebuilt-guidelines-scorer)**: Apply global guidelines uniformly to all rows. Evaluates app inputs and outputs only. Works in both offline evaluation and production monitoring.
2. **[Built-in `ExpectationsGuidelines()` judge](#prebuilt-expectationsguidelines-scorer)**: Apply per-row guidelines labeled by domain experts in an evaluation dataset. Evaluates app inputs and outputs only. For offline evaluation only.

For API details, see the MLflow documentation:

- [`Guidelines`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.Guidelines)
- [`ExpectationsGuidelines`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ExpectationsGuidelines)
