---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/deploy_prov_throughput_foundation_model_apis"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/deploy-prov-throughput-foundation-model-apis"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# On-demand provisioned throughput Foundation Model APIs

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/deploy-prov-throughput-foundation-model-apis)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to deploy Foundation Model APIs with on-demand provisioned throughput.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/deploy-prov-throughput-foundation-model-apis](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/deploy-prov-throughput-foundation-model-apis); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page demonstrates how to deploy models using [Foundation Model APIs](<foundation_model_apis.md>) on-demand provisioned throughput.

## What is on-demand provisioned throughput?

When you create a provisioned throughput model serving endpoint on Azure Databricks, you allocate dedicated inference capacity to ensure consistent throughput for the foundation model you want to serve. Model serving endpoints that serve foundation models can be provisioned in chunks of [model units](<model_units.md>). The number of model units you allocate allows you to purchase exactly the throughput required to reliably support your production AI application.

On-demand provisioned throughput has no term commitment. You pay for the capacity you allocate and can change or remove it at any time.

For a list of supported model architectures for provisioned throughput endpoints, see [Model availability by region](<model_region_availability.md>).

If you do not need dedicated capacity, Databricks recommends [Priority pay-per-token for Foundation Model APIs](<priority_mode.md>).

## Requirements

See [Requirements](<foundation_model_apis.md#required>).

## [Recommended] Deploy foundation models from Unity Catalog

Databricks recommends using the foundation models that are pre-installed in Unity Catalog. You can find these models under the catalog `system` in the schema `ai` (`system.ai`).

Note

If your organization uses [foundation model Unity Catalog permissions](<model_uc_permissions.md>) to restrict model access, provisioned throughput endpoints for disallowed models must be deleted manually.

To deploy a foundation model:

1. Navigate to `system.ai` in Catalog Explorer.
2. Click on the name of the model to deploy.
3. On the model page, click the **Serve this model** button.
4. The **Create serving endpoint** page appears. See [Create your provisioned throughput endpoint using the UI](#provisioned-throughput-endpoint-ui).

Note

To deploy a Meta Llama model from `system.ai` in Unity Catalog, you must choose the applicable **Instruct** version. Base versions of the Meta Llama models are not supported for deployment from `system.ai` in Unity Catalog. See  [Foundation models hosted on Databricks](<model_region_availability.md#azure-models>) supported Meta Llama model variants.

## Create your provisioned throughput endpoint using the UI

After the logged model is in Unity Catalog, create a provisioned throughput serving endpoint with the following steps:

1. Navigate to the **Serving UI** in your workspace.
2. Select **Create serving endpoint**.
3. In the **Entity** field, select your model from Unity Catalog. For eligible models, the UI for the served entity shows the **Provisioned Throughput** screen.
4. In the **Up to** dropdown you can configure the maximum tokens per second throughput for your endpoint.
   1. Provisioned throughput endpoints automatically scale, so you can select **Modify** to view the minimum tokens per second your endpoint can scale down to.

![Provisioned Throughput](<../_media/create_provisioned_throughput_ui_400897_e1e47f.png>)

## Create your provisioned throughput endpoint using the REST API

The REST API request to create a provisioned throughput endpoint depends on whether the foundation model measures capacity in throughput bands or model units. To determine which measure applies to your model, see [Model units in provisioned throughput](<model_units.md>).

If you prefer Python, you can also [create an endpoint using the MLflow Deployment SDK](https://mlflow.org/docs/latest/python_api/mlflow.deployments.html#mlflow.deployments.DatabricksDeploymentClient).

The following example creates an endpoint for a foundation model that uses **throughput bands**. For these models, you must specify the `min_provisioned_throughput` and `max_provisioned_throughput` fields in your request. To identify the suitable range of provisioned throughput for your model, see [Get provisioned throughput in increments](#get-increments).

```python
import requests
import json

# Set the name of the MLflow endpoint
endpoint_name = "prov-throughput-endpoint"

# Name of the registered MLflow model
model_name = "ml.llm-catalog.foundation-model"

# Get the latest version of the MLflow model
model_version = 3

# Get the API endpoint and token for the current notebook context
API_ROOT = "<YOUR-API-URL>"
API_TOKEN = "<YOUR-API-TOKEN>"

headers = {"Content-Type": "text/json", "Authorization": f"Bearer {API_TOKEN}"}

optimizable_info = requests.get(
  url=f"{API_ROOT}/api/2.0/serving-endpoints/get-model-optimization-info/{model_name}/{model_version}",
  headers=headers).json()

if 'optimizable' not in optimizable_info or not optimizable_info['optimizable']:
  raise ValueError("Model is not eligible for provisioned throughput")

chunk_size = optimizable_info['throughput_chunk_size']

# Minimum desired provisioned throughput
min_provisioned_throughput = 2 * chunk_size

# Maximum desired provisioned throughput
max_provisioned_throughput = 3 * chunk_size

# Send the POST request to create the serving endpoint
data = {
  "name": endpoint_name,
  "config": {
    "served_entities": [
      {
        "entity_name": model_name,
        "entity_version": model_version,
        "min_provisioned_throughput": min_provisioned_throughput,
        "max_provisioned_throughput": max_provisioned_throughput,
      }
    ]
  },
}

response = requests.post(
  url=f"{API_ROOT}/api/2.0/serving-endpoints", json=data, headers=headers
)

print(json.dumps(response.json(), indent=4))
```

The following example creates an endpoint for a foundation model that uses **model units**. For these models, you specify the `provisioned_model_units` field in your request and send the POST request to the `/api/2.0/serving-endpoints/pt` endpoint.

```python
import requests
import json

# Set the name of the provisioned throughput endpoint
endpoint_name = "prov-throughput-endpoint"

# Name of the foundation model
model_name = "system.ai.gpt-oss-120b"

# Get the latest version of the foundation model
model_version = 1

# Get the API endpoint and token for the current notebook context
API_ROOT = "<YOUR-API-URL>"
API_TOKEN = "<YOUR-API-TOKEN>"

headers = {"Content-Type": "text/json", "Authorization": f"Bearer {API_TOKEN}"}

optimizable_info = requests.get(
  url=f"{API_ROOT}/api/2.0/serving-endpoints/get-model-optimization-info/{model_name}/{model_version}",
  headers=headers).json()

if 'optimizable' not in optimizable_info or not optimizable_info['optimizable']:
  raise ValueError("Model is not eligible for provisioned throughput")

chunk_size = optimizable_info['model_unit_chunk_size']

# Desired provisioned throughput
desired_model_units = 2 * chunk_size

# Send the POST request to create the serving endpoint
data = {
  "name": endpoint_name,
  "config": {
    "served_entities": [
      {
        "entity_name": model_name,
        "entity_version": model_version,
        "provisioned_model_units": desired_model_units,
      }
    ]
  },
}

response = requests.post(
  url=f"{API_ROOT}/api/2.0/serving-endpoints/pt", json=data, headers=headers
)

print(json.dumps(response.json(), indent=4))
```

### Log probability for chat completion tasks

For chat completion tasks, you can use the `logprobs` parameter to provide the log probability of a token being sampled as part of the large language model generation process. You can use `logprobs` for a variety of scenarios including classification, assessing model uncertainty, and running evaluation metrics. See [Chat Completions API](<api_reference/_index.md>) for parameter details.

### Get provisioned throughput in increments

Provisioned throughput is available in increments of tokens per second with specific increments varying by model. To identify the suitable range for your needs, Databricks recommends using the model optimization information API within the platform.

```bash
GET api/2.0/serving-endpoints/get-model-optimization-info/{registered_model_name}/{version}
```

The following is an example response from the API:

```json
{
  "optimizable": true,
  "model_type": "llama",
  "throughput_chunk_size": 1580
}
```

## Limitation

- Model deployment might fail due to GPU capacity issues, which results in a timeout during endpoint creation or update. Reach out to your Databricks account team to help resolve.
