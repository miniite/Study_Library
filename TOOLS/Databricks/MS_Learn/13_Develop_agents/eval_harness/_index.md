---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/eval_harness"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-harness"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Evaluate your agent

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-harness)

<!-- explainer:start -->
> **From Microsoft Learn** - Use mlflow\.genai.evaluate() to test agent quality against datasets and scorers, comparing app versions and catching regressions before release.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-harness](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-harness); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Evaluate your agent against the test cases in an evaluation dataset using the [`mlflow.genai.evaluate()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.evaluate) function. Instead of manually running your agent and checking outputs one by one, MLflow Evaluation provides a structured way to feed in test data, run your agent, and automatically score the results. This makes it easier to compare versions, track improvements, and share results across teams.

MLflow Evaluation connects offline testing with production monitoring. That means the same evaluation logic you use in development can also run in production, giving you a consistent view of quality across the entire AI lifecycle.

The [`mlflow.genai.evaluate()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.evaluate) function systematically tests GenAI agent quality by running it against test data ([evaluation datasets](<../core_concepts/_index.md>)) and applying [scorers](<../scorers.md>).

If you are new to evaluation, start with [Evaluate and improve](<../eval_monitor.md>).

## Sections (read in order)

1. [When to use + Quick reference](<01_When_to_use_Quick_reference.md>)
2. [Evaluation modes](<02_Evaluation_modes.md>)
3. [Direct evaluation (recommended)](<03_Direct_evaluation_recommended.md>)
4. [Answer sheet evaluation](<04_Answer_sheet_evaluation.md>)
5. [View results in UI](<05_View_results_in_UI.md>)
6. [Parameters for `mlflow.genai.evaluate()`](<06_Parameters_for_mlflow_genai_evalua.md>)
