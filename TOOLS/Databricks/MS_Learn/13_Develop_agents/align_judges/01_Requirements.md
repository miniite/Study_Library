---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/align_judges/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/align-judges"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Align LLM judges with human feedback - Requirements

[← overview](<_index.md>) · [Step 1: Set up the judge and generate traces →](<02_Step_1_Set_up_the_judge_and_genera.md>) · section 1/6 of [Align LLM judges with human feedback](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Align MLflow LLM judges with human evaluation standards to create domain-specific evaluators.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/align-judges](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/align-judges); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- MLflow 3.14.0 or above to use judge alignment features

  ```python
  %pip install --upgrade "mlflow[databricks]>=3.14.0" databricks_openai dspy
  dbutils.library.restartPython()
  ```
- A judge to align. This can be a [built-in judge](<../judges.md>) (for example, `RelevanceToQuery` or `Correctness`) or a [custom judge](<../custom_judge.md>) created with [`make_judge()`](<../custom_judge.md>).
- The human feedback assessment name must exactly match the judge's `name` attribute. For built-in judges, this is the default snake\_case name (for example, `relevance_to_query` for `RelevanceToQuery`) unless you override it by passing `name=` when instantiating the class. For custom judges, it's the `name` you passed to `make_judge()` (for example, `product_quality`).
- Alignment is not supported for session-level (multi-turn) judges such as `ConversationCompleteness`.

The examples on this page access traces stored in Unity Catalog. Configure a SQL warehouse before you run them:

```python
import os

os.environ["MLFLOW_TRACING_SQL_WAREHOUSE_ID"] = "<SQL_WAREHOUSE_ID>"
```
