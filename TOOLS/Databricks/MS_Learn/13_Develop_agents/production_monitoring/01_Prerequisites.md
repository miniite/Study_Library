---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/production_monitoring/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/production-monitoring"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up production monitoring - Prerequisites

[← overview](<_index.md>) · [Configure a SQL warehouse for Unity Catalog traces →](<02_Configure_a_SQL_warehouse_for_Unit.md>) · section 1/5 of [Set up production monitoring](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Set up automated quality monitoring in MLflow by scheduling scorers to run on a sample of production GenAI traces for continuous quality assessment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/production-monitoring](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/production-monitoring); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before setting up production monitoring, ensure you have:

- **MLflow experiment**: An MLflow experiment where traces are being logged. If no experiment is specified, the active experiment is used.
- **Instrumented production application**: Your agent must log traces using MLflow Tracing. See the [Production Tracing guide](<../overview.md>).
- **Defined scorers**: Tested [scorers](<../scorers.md>) that work with your application's trace format. If you used your production app as the `predict_fn` in `mlflow.genai.evaluate()` during development, your scorers are likely already compatible.
- **Serverless budget policy**: If your workspace does not allow the default serverless budget policy, set a policy on the MLflow experiment before registering scorers. See [Configure a serverless budget policy for an MLflow experiment](<../serverless_budget_policy.md>).

- **SQL warehouse ID (for Unity Catalog traces)**: If your traces are stored in Unity Catalog, you must configure a SQL warehouse ID for monitoring to work. See [Configure a SQL warehouse for Unity Catalog traces](#uc-sql-warehouse).
