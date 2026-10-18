---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/api_reference/05_Evaluation_datasets"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MLflow API Reference - Evaluation datasets

[← Evaluation and monitoring](<04_Evaluation_and_monitoring.md>) · [Human labeling and review app (Databricks only) →](<06_Human_labeling_and_review_app_Data.md>) · section 5/9 of [MLflow API Reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - Complete API reference for MLflow 3's GenAI capabilities with direct links to official documentation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/api-reference](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create and manage versioned test datasets for systematic evaluation:

### SDK

- [`mlflow.genai.create_dataset()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.create_dataset) - Create a new evaluation dataset
- [`mlflow.genai.delete_dataset()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.delete_dataset) - Delete an evaluation dataset
- [`mlflow.genai.get_dataset()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.get_dataset) - Retrieve an existing evaluation dataset

### Entities

- [`mlflow.genai.datasets.EvaluationDataset`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.datasets.EvaluationDataset) - Versioned test data container
  - [`merge_records()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.datasets.EvaluationDataset.merge_records) - Combine records from multiple sources
  - [`set_profile()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.datasets.EvaluationDataset.set_profile) - Configure dataset profile settings
  - [`to_df()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.datasets.EvaluationDataset.to_df) - Convert dataset to pandas DataFrame
  - [`to_evaluation_dataset()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.datasets.EvaluationDataset.to_evaluation_dataset) - Convert to evaluation dataset format
