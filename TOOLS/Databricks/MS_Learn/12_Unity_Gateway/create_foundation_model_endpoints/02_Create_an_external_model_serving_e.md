---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/create_foundation_model_endpoints/02_Create_an_external_model_serving_e"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/create-foundation-model-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create foundation model serving endpoints - Create an external model serving endpoint

[← Requirements + Create a foundation model serving endpoint](<01_Requirements_Create_a_foundation_m.md>) · [Update model serving endpoints →](<03_Update_model_serving_endpoints.md>) · section 2/3 of [Create foundation model serving endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to format scoring requests for your served foundation model, and how to send those requests to the model serving endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/create-foundation-model-endpoints](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/create-foundation-model-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following describes how to create an endpoint that queries a foundation model made available using Databricks external models.

### Serving UI

1. In the **Name** field provide a name for your endpoint.
2. In the **Served entities** section
   1. Click into the **Entity** field to open the **Select served entity** form.
   2. Select **Foundation models**.
   3. In the **Select a foundation model** field, select the model provider you want to use from those listed under **External model providers**. The form dynamically updates based on your model provider selection.
   4. Click **Confirm**.
   5. Provide the configuration details for accessing the selected model provider. This is typically the secret that references the [personal access token](<../../26_Security_compliance/tokens/_index.md>) you want the endpoint to use to access this model.
   6. Select the task. Available tasks are chat, completion, and embeddings.
   7. Select the name of the external model you want to use. The list of models dynamically updates based on your task selection. See the [available external models](<../foundation_model_endpoints_legacy.md#external-model>).
3. Click **Create**. The **Serving endpoints** page appears with **Serving endpoint state** shown as Not Ready.

![Create a model serving endpoint](<../../_media/create_endpoint_bc3906_36571e.png>)

### REST API

Important

The REST API parameters for creating serving endpoints that serve external models are in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

The following example creates an endpoint that serves the first version of the `text-embedding-ada-002` model provided by OpenAI.

See [POST /api/2.0/serving-endpoints](https://docs.databricks.com/api/workspace/servingendpoints/create) for endpoint configuration parameters.

```json
{
  "name": "openai_endpoint",
  "config": {
    "served_entities": [
      {
        "name": "openai_embeddings",
        "external_model": {
          "name": "text-embedding-ada-002",
          "provider": "openai",
          "task": "llm/v1/embeddings",
          "openai_config": {
            "openai_api_key": "{{secrets/my_scope/my_openai_api_key}}"
          }
        }
      }
    ]
  },
  "rate_limits": [
    {
      "calls": 100,
      "key": "user",
      "renewal_period": "minute"
    }
  ],
  "tags": [
    {
      "key": "team",
      "value": "gen-ai"
    }
  ]
}
```

The following is an example response.

```json
{
  "name": "openai_endpoint",
  "creator": "user@email.com",
  "creation_timestamp": 1699617587000,
  "last_updated_timestamp": 1699617587000,
  "state": {
    "ready": "READY"
  },
  "config": {
    "served_entities": [
      {
        "name": "openai_embeddings",
        "external_model": {
          "provider": "openai",
          "name": "text-embedding-ada-002",
          "task": "llm/v1/embeddings",
          "openai_config": {
            "openai_api_key": "{{secrets/my_scope/my_openai_api_key}}"
          }
        },
        "state": {
          "deployment": "DEPLOYMENT_READY",
          "deployment_state_message": ""
        },
        "creator": "user@email.com",
        "creation_timestamp": 1699617587000
      }
    ],
    "traffic_config": {
      "routes": [
        {
          "served_model_name": "openai_embeddings",
          "traffic_percentage": 100
        }
      ]
    },
    "config_version": 1
  },
  "tags": [
    {
      "key": "team",
      "value": "gen-ai"
    }
  ],
  "id": "69962db6b9db47c4a8a222d2ac79d7f8",
  "permission_level": "CAN_MANAGE",
  "route_optimized": false
}
```

### MLflow Deployments SDK

The following creates an endpoint for embeddings with OpenAI `text-embedding-ada-002`.

For external model endpoints, you must provide API keys for the model provider you want to use. See [POST /api/2.0/serving-endpoints](https://docs.databricks.com/api/workspace/servingendpoints/create) in the REST API for request and response schema details. For a step-by-step guide, see [Tutorial: Create external model endpoints to query OpenAI models](<../../15_Machine_learning/external_models_tutorial/_index.md>).

You can also create endpoints for completions and chat tasks, as specified by the `task` field in the `external_model` section of the configuration. See [External models](<../external_models/_index.md>) for supported models and providers for each task.

```python
from mlflow.deployments import get_deploy_client

client = get_deploy_client("databricks")
endpoint = client.create_endpoint(
    name="chat",
    config={
        "served_entities": [
            {
                "name": "completions",
                "external_model": {
                    "name": "gpt-4",
                    "provider": "openai",
                    "task": "llm/v1/chat",
                    "openai_config": {
                        "openai_api_key": "{{secrets/scope/key}}",
                    },
                },
            }
        ],
    },
)
assert endpoint == {
    "name": "chat",
    "creator": "alice@company.com",
    "creation_timestamp": 0,
    "last_updated_timestamp": 0,
    "state": {...},
    "config": {...},
    "tags": [...],
    "id": "88fd3f75a0d24b0380ddc40484d7a31b",
}
```
