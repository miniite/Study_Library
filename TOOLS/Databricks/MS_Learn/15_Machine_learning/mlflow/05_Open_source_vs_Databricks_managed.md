---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/mlflow/05_Open_source_vs_Databricks_managed"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MLflow on Databricks - Open source vs. Databricks-managed MLflow features

[← ML model development](<04_ML_model_development.md>) · [overview ↑](<_index.md>) · section 5/5 of [MLflow on Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn about MLflow on Databricks. MLflow is the largest open source AI engineering platform for agents, LLMs, and ML models.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/](https://learn.microsoft.com/en-us/azure/databricks/mlflow/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For general MLflow concepts, APIs, and features shared between open source and Databricks-managed versions, refer to [MLflow documentation](https://mlflow.org/docs/latest/index.html). For features exclusive to Databricks-managed MLflow, see Databricks documentation.

The following table highlights the key differences between open source MLflow and Databricks-managed MLflow and provides documentation links to help you learn more:

| Feature | Availability on open source MLflow | Availability on Databricks-managed MLflow |
| --- | --- | --- |
| Security | User must provide their own security governance layer | [Databricks enterprise-grade security](<../../26_Security_compliance/security.md>) |
| Disaster recovery | Unavailable | [Databricks disaster recovery](<../../25_Administration/disaster_recovery/_index.md>) |
| Experiment tracking | [MLflow Tracking API](https://mlflow.org/docs/latest/tracking.html) | MLflow Tracking API integrated with [Databricks advanced experiment tracking](<../tracking/_index.md>) |
| Model Registry | [MLflow Model Registry](https://mlflow.org/docs/latest/model-registry.html) | [MLflow Model Registry integrated with Databricks Unity Catalog](<../manage_model_lifecycle/_index.md>) |
| Unity Catalog integration | Open source integration with Unity Catalog | [Databricks Unity Catalog](<../manage_model_lifecycle/_index.md>) |
| Model deployment | User-configured integrations with external serving solutions (SageMaker, Kubernetes, container services, and so on) | [Databricks Model Serving](<../model_serving/_index.md>) and external serving solutions |
| Agents | [MLflow LLM development](https://mlflow.org/docs/2.10.2/llms/index.html) | MLflow LLM development integrated with [Custom Agents](<../../13_Develop_agents/agents.md>) and [Agent Evaluation](<../../13_Develop_agents/eval_monitor.md>) |
| Encryption | Unavailable | Encryption using [customer-managed keys](<../../26_Security_compliance/keys.md>) |
