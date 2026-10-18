---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/evaluate_app/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-app"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Evaluate and improve an agent - Prerequisites

[← overview](<_index.md>) · [Step 1: Create your application →](<02_Step_1_Create_your_application.md>) · section 1/10 of [Tutorial: Evaluate and improve an agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/10)** - Evaluate and improve an agent in MLflow using evaluation datasets and LLM judges to assess quality, detect regressions, and compare app versions with `mlflow.genai.evaluate()`.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-app](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-app); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Install required packages:

   ```python
   %pip install -q --upgrade "mlflow[databricks]>=3.14.0" openai
   dbutils.library.restartPython()
   ```

   The examples on this page access traces stored in Unity Catalog. Configure a SQL warehouse before you run them:

   ```python
   import os

   os.environ["MLFLOW_TRACING_SQL_WAREHOUSE_ID"] = "<SQL_WAREHOUSE_ID>"
   ```
2. Create an MLflow experiment. If you are using a Databricks notebook, you can skip this step and use the default notebook experiment. Otherwise, follow the [environment setup quickstart](<../agent_observability_and_quality.md>) to create the experiment and connect to the MLflow Tracking server.
3. To create an evaluation dataset, you must have `CREATE TABLE` permissions on a schema in Unity Catalog.

Note

Running a complex agent can take a long time. To configure parallelization, see [(Optional) Configure parallelization](<../eval_harness/_index.md>).
