---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/api_reference/06_Human_labeling_and_review_app_Data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MLflow API Reference - Human labeling and review app (Databricks only)

[← Evaluation datasets](<05_Evaluation_datasets.md>) · [Prompt management →](<07_Prompt_management.md>) · section 6/9 of [MLflow API Reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - Complete API reference for MLflow 3's GenAI capabilities with direct links to official documentation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/api-reference](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Human feedback collection and review workflows for systematic quality assessment:

### Labeling session SDK

- [`mlflow.genai.create_labeling_session()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.create_labeling_session) - Create a new labeling session
- [`mlflow.genai.delete_labeling_session()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.delete_labeling_session) - Delete a labeling session
- [`mlflow.genai.get_labeling_session()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.get_labeling_session) - Retrieve labeling session by ID
- [`mlflow.genai.get_labeling_sessions()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.get_labeling_sessions) - List all labeling sessions
- [`mlflow.genai.get_review_app()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.get_review_app) - Retrieve review app instance

### Label schema types

- [`mlflow.genai.label_schemas.InputCategorical`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.label_schemas.InputCategorical) - Categorical input field type
- [`mlflow.genai.label_schemas.InputCategoricalList`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.label_schemas.InputCategoricalList) - Multi-select categorical input
- [`mlflow.genai.label_schemas.InputNumeric`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.label_schemas.InputNumeric) - Numeric input field type
- [`mlflow.genai.label_schemas.InputText`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.label_schemas.InputText) - Text input field type
- [`mlflow.genai.label_schemas.InputTextList`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.label_schemas.InputTextList) - Multi-text input field type
- [`mlflow.genai.label_schemas.LabelSchema`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.label_schemas.LabelSchema) - Label schema definition
- [`mlflow.genai.label_schemas.LabelSchemaType`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.label_schemas.LabelSchemaType) - Schema type enum
  - [`mlflow.genai.label_schemas.LabelSchemaType.EXPECTATION`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.label_schemas.LabelSchemaType.EXPECTATION) - Expectation schema type
  - [`mlflow.genai.label_schemas.LabelSchemaType.FEEDBACK`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.label_schemas.LabelSchemaType.FEEDBACK) - Feedback schema type

### Label schema SDK

- [`mlflow.genai.label_schemas.create_label_schema()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.label_schemas.create_label_schema) - Create a new label schema
- [`mlflow.genai.label_schemas.delete_label_schema()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.label_schemas.delete_label_schema) - Delete an existing label schema
- [`mlflow.genai.label_schemas.get_label_schema()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.label_schemas.get_label_schema) - Retrieve label schema by name

### Entities

- [`mlflow.genai.Agent`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.Agent) - Agent configuration for review app testing
- [`mlflow.genai.LabelingSession`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.LabelingSession) - Human labeling workflow manager

  - [`add_dataset()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.LabelingSession.add_dataset) - Add evaluation dataset to labeling session
  - [`add_traces()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.LabelingSession.add_traces) - Add traces for human review
  - [`set_assigned_users()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.LabelingSession.set_assigned_users) - Assign reviewers to session
  - [`sync()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.LabelingSession.sync) - Synchronize session state
- [`mlflow.genai.ReviewApp`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.ReviewApp) - Interactive review application

  - [`add_agent()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.ReviewApp.add_agent) - Add agent for testing
  - [`remove_agent()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.ReviewApp.remove_agent) - Remove agent from review app
