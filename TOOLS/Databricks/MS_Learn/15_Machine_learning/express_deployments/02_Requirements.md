---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/express_deployments/02_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/express-deployments"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Express deployments for model serving endpoints - Requirements

[← What are express deployments? + Standard vs express deployments](<01_What_are_express_deployments_Stand.md>) · [Deploy a reranker on GPU →](<03_Deploy_a_reranker_on_GPU.md>) · section 2/4 of [Express deployments for model serving endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to use express deployments to speed up the model serving deployment process.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/express-deployments](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/express-deployments); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Express deployment endpoints have the same requirements as a model serving endpoint. See [Requirements](<../create_manage_serving_endpoints/_index.md>).

In addition:

- The model must be a [custom model](<../custom_models/_index.md>)
- The model must be logged and registered in a [Serverless Notebook](<../../18_Compute/notebooks.md>) using [version](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/) 3 or later
- The model must be logged and registered with `mlflow>=3.12` and `databricks-sdk>=0.102.0`
- The model must be registered in Unity Catalog. Serving compute must match the compute the model was registered from. You can register from a regular serverless notebook to serve on CPU, or from [serverless GPU compute](<../ai_runtime.md>) to serve on GPU.
- The model's max environment size is 200GB

Note

To serve a custom LLM on GPU compute using express deployments, see [Serve custom LLMs with Custom Model Serving](<../serve_custom_llms/_index.md>).
