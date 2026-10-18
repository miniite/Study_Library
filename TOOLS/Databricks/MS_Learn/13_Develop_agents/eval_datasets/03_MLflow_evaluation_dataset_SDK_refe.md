---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/eval_datasets/03_MLflow_evaluation_dataset_SDK_refe"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-datasets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Evaluation dataset reference - MLflow evaluation dataset SDK reference

[← MLflow evaluation dataset UI](<02_MLflow_evaluation_dataset_UI.md>) · [overview ↑](<_index.md>) · section 3/3 of [Evaluation dataset reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Evaluation datasets in MLflow store test inputs and ground-truth expectations for GenAI evaluation, with a defined schema and built-in lineage tracking.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-datasets](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-datasets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The evaluation datasets SDK provides programmatic access to create, manage, and use datasets for agent evaluation. For details, see the API reference: [`mlflow.genai.datasets`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#module-mlflow.genai.datasets). Some of the most frequently used methods and classes are the following:

- [`mlflow.genai.datasets.create_dataset`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.datasets.create_dataset)
- [`mlflow.genai.datasets.get_dataset`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.datasets.get_dataset)
- [`mlflow.genai.datasets.delete_dataset`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.datasets.delete_dataset)
- [`EvaluationDataset`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.datasets.EvaluationDataset). This class provides methods to interact with and modify evaluation datasets.

**Next step:** [Evaluate and improve](<../eval_monitor.md>)
