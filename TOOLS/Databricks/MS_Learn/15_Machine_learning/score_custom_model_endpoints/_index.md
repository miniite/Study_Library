---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/score_custom_model_endpoints"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/score-custom-model-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query serving endpoints for custom models

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/score-custom-model-endpoints)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to format scoring requests for a served custom model and how to send those requests to the endpoint that serves your model.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/score-custom-model-endpoints](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/score-custom-model-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this page, learn how to format scoring requests for your served model, and how to send those requests to the model serving endpoint. The guidance is relevant to serving [custom models](<../custom_models/_index.md>), which Databricks defines as traditional ML models or customized Python models packaged in the MLflow format. Register the models in Unity Catalog or in the workspace model registry. Examples include scikit-learn, XGBoost, PyTorch, and Hugging Face transformer models. See [Deploy models using Model Serving](<../model_serving/_index.md>) for more information about this functionality and supported model categories.

For query requests for AI and LLM workloads, see [Use foundation models](<../../12_Unity_Gateway/score_foundation_models/_index.md>).

Warning

If your endpoint has **route optimization** enabled, the authentication flow and invocation URL described in this page do not apply. Route-optimized endpoints only accept OAuth tokens (not personal access tokens) and must be queried at a dedicated URL. See [Query route-optimized serving endpoints](<../query_route_optimization/_index.md>) for the full flow, including an end-to-end recipe that you can copy and paste, and troubleshooting.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Querying methods and examples](<02_Querying_methods_and_examples.md>)
3. [Supported scoring formats](<03_Supported_scoring_formats.md>)
