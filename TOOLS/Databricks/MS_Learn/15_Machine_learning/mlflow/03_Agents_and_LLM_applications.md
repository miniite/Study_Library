---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/mlflow/03_Agents_and_LLM_applications"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MLflow on Databricks - Agents and LLM applications

[← MLflow 3](<02_MLflow_3.md>) · [ML model development →](<04_ML_model_development.md>) · section 3/5 of [MLflow on Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn about MLflow on Databricks. MLflow is the largest open source AI engineering platform for agents, LLMs, and ML models.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/](https://learn.microsoft.com/en-us/azure/databricks/mlflow/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

MLflow on Databricks provides a complete platform for developing, evaluating, and monitoring agents and LLM applications.

- **Observability:** [MLflow Tracing](https://mlflow.org/docs/latest/llms/tracing/index.html) records the inputs, outputs, and metadata associated with each intermediate step of a request, letting you quickly find the source of unexpected behavior in agents.
- **Evaluation:** Use [Agent Evaluation](<../../13_Develop_agents/eval_monitor.md>) to measure and improve agent quality, powered by MLflow evaluation.
- **Prompt management:** Version, manage, and iterate on prompt templates used across your AI applications.
- **Agent development:** Use [Custom Agents](<../../13_Develop_agents/agents.md>) to create agents, which rely on MLflow to track agent code, performance metrics, and traces.
- **Interactive debugging:** Use [Genie Code for agent observability and evaluation](<../../11_Genie/genie_code_25e92e.md>) for natural language access to traces, evaluation runs, scorers, and more within your MLflow experiment.
