---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/api_reference/09_App_version_tracking"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MLflow API Reference - App version tracking

[← Prompt optimization](<08_Prompt_optimization.md>) · [overview ↑](<_index.md>) · section 9/9 of [MLflow API Reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Complete API reference for MLflow 3's GenAI capabilities with direct links to official documentation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/api-reference](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Track and manage agent versions in production:

### SDK

- [`mlflow.set_active_model()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.set_active_model) - Set the active model for version tracking
- [`mlflow.clear_active_model()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.clear_active_model) - Clear the active model context
- [`mlflow.get_active_model_id()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.get_active_model_id) - Get the current active model ID
- [`mlflow.create_external_model()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.create_external_model) - Register an external model deployment
- [`mlflow.delete_logged_model_tag()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.delete_logged_model_tag) - Remove a tag from logged model
- [`mlflow.finalize_logged_model()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.finalize_logged_model) - Finalize a logged model
- [`mlflow.get_logged_model()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.get_logged_model) - Retrieve logged model by ID
- [`mlflow.initialize_logged_model()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.initialize_logged_model) - Initialize a new logged model
- [`mlflow.last_logged_model()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.last_logged_model) - Get the most recently logged model
- [`mlflow.search_logged_models()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.search_logged_models) - Search for logged models
- [`mlflow.set_logged_model_tags()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.set_logged_model_tags) - Add tags to logged model
- [`mlflow.log_model_params()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.log_model_params) - Log parameters for a model

### Entities

- [`mlflow.entities.LoggedModel`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.LoggedModel) - Logged model metadata and information
- [`mlflow.entities.LoggedModelStatus`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.LoggedModelStatus) - Logged model status enum
- [`mlflow.ActiveModel`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.ActiveModel) - Active model context manager
