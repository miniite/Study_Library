---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/eval_harness/02_Evaluation_modes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-harness"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Evaluate your agent - Evaluation modes

[← When to use + Quick reference](<01_When_to_use_Quick_reference.md>) · [Direct evaluation (recommended) →](<03_Direct_evaluation_recommended.md>) · section 2/6 of [Evaluate your agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Use mlflow\.genai.evaluate() to test agent quality against datasets and scorers, comparing app versions and catching regressions before release.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-harness](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-harness); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are two evaluation modes:

- [Direct evaluation (recommended)](#direct-eval). MLflow calls your app directly to generate traces for evaluation:

  1. Runs your app on test inputs, capturing [traces](<../overview.md>).
  2. Applies [scorers or LLM judges](<../scorers.md>) to assess quality, creating [feedback](<../dev_annotations/_index.md>).
  3. Stores results as traces with scorer feedback in the active MLflow experiment.
- [Answer sheet evaluation](#answer-sheet). You provide pre-computed outputs or existing traces for evaluation:

  1. Applies [scorers or LLM judges](<../scorers.md>) to assess quality on pre-computed outputs or [traces](<../overview.md>), creating [feedback](<../dev_annotations/_index.md>).
  2. Stores results as traces with scorer feedback in the active MLflow experiment.
