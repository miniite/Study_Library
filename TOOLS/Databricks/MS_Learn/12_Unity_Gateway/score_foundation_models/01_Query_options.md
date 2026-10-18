---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/score_foundation_models/01_Query_options"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/score-foundation-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use foundation models - Query options

[← overview](<_index.md>) · [Requirements →](<02_Requirements.md>) · section 1/6 of [Use foundation models](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn which options are available to write query requests for supported foundation model types and how to send those requests to a model serving endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/score-foundation-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/score-foundation-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Model Serving provides the following options for sending query requests to endpoints that serve foundation models:

| Method | Details |
| --- | --- |
| OpenAI client | Query a model hosted by a Model Serving endpoint using the OpenAI client. Specify the model serving endpoint name as the `model` input. Supported for chat, embeddings, and completions models made available by Foundation Model APIs or external models. |
| AI Functions | Invoke model inference directly from SQL using the `ai_query` SQL function. See  [Example: Query a foundation model](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_query#foundation-model). |
| Serving UI | Select **Query endpoint** from the **Serving endpoint** page. Insert JSON format model input data and click **Send Request**. If the model has an input example logged, use **Show Example** to load it. |
| REST API | Call and query the model using the REST API. See [POST /serving-endpoints/{name}/invocations](https://docs.databricks.com/api/workspace/servingendpoints/query) for details. For scoring requests to endpoints serving multiple models, see [Query individual models behind an endpoint](<../../15_Machine_learning/serve_multiple_models_to_serving_endpoint.md#query>). |
| MLflow Deployments SDK | Use MLflow Deployments SDK's [predict()](https://mlflow.org/docs/latest/python_api/mlflow.deployments.html#mlflow.deployments.DatabricksDeploymentClient.predict) function to query the model. |
| Databricks Python SDK | Databricks Python SDK is a layer on top of the REST API. It handles low-level details, such as authentication, making it easier to interact with the models. |
