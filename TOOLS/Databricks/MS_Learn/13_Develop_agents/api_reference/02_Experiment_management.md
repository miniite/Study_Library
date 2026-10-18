---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/api_reference/02_Experiment_management"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MLflow API Reference - Experiment management

[← Quick links](<01_Quick_links.md>) · [Tracing →](<03_Tracing.md>) · section 2/9 of [MLflow API Reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Complete API reference for MLflow 3's GenAI capabilities with direct links to official documentation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/api-reference](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Manage MLflow experiments and runs for tracking agent development:

### SDK

- [`mlflow.search_runs()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.client.html#mlflow.client.MlflowClient.search_runs) - Search and filter runs by criteria
- [`mlflow.set_experiment()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.set_experiment) - Set the active MLflow experiment
- [`mlflow.start_run()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.start_run) - Start a new MLflow run for tracking

### Entities

- [`mlflow.entities.Experiment`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.Experiment) - Experiment metadata and configuration
- [`mlflow.entities.Run`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.Run) - Run metadata, metrics, and parameters
