---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/create_foundation_model_endpoints/01_Requirements_Create_a_foundation_m"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/create-foundation-model-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create foundation model serving endpoints - Requirements + Create a foundation model serving endpoint

[← overview](<_index.md>) · [Create an external model serving endpoint →](<02_Create_an_external_model_serving_e.md>) · section 1/3 of [Create foundation model serving endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to format scoring requests for your served foundation model, and how to send those requests to the model serving endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/create-foundation-model-endpoints](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/create-foundation-model-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- A Databricks workspace in a supported region.
  - [Foundation Model APIs regions](<../../15_Machine_learning/model_serving_limits.md#regions>)
  - [External models regions](<../../15_Machine_learning/model_serving_limits.md#regions>)
- For creating endpoints using the MLflow Deployments SDK, you must install the MLflow Deployment client. To install it, run:

```python
import mlflow.deployments

client = mlflow.deployments.get_deploy_client("databricks")
```

You can create an endpoint that serves fine-tuned variants of foundation models made available using Foundation Model APIs **provisioned throughput**. See [Create your provisioned throughput endpoint using the REST API](<../deploy_prov_throughput_foundation_model_apis.md#provisioned-throughput-api>).

For foundation models that are made available using Foundation Model APIs **pay-per-token**, Databricks automatically provides specific endpoints to access the supported models in your Databricks workspace. To access them, select the **Serving** tab in the left sidebar of the workspace. The Foundation Model APIs are located at the top of the Endpoints list view.

For querying these endpoints, see [Use foundation models](<../score_foundation_models/_index.md>).
