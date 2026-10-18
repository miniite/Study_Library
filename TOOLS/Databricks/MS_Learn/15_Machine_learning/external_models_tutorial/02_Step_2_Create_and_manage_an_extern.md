---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/external_models_tutorial/02_Step_2_Create_and_manage_an_extern"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Create external model endpoints to query OpenAI models - Step 2: Create and manage an external model endpoint

[← Requirements](<01_Requirements.md>) · [Step 3: Send requests to an external model endpoint →](<03_Step_3_Send_requests_to_an_externa.md>) · section 2/4 of [Tutorial: Create external model endpoints to query OpenAI models](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - This tutorial provides step-by-step instructions for configuring and querying an external model endpoint that serves OpenAI models.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models-tutorial](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

The code examples in this section demonstrate usage of the [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types) MLflow Deployments CRUD SDK.

To create an external model endpoint for a large language model (LLM), use the `create_endpoint()` method from the MLflow Deployments SDK. You can also [create external model endpoints in the Serving UI](<../../12_Unity_Gateway/create_foundation_model_endpoints/_index.md>).

The following code snippet creates a completions endpoint for OpenAI `gpt-3.5-turbo-instruct`, as specified in the `served_entities` section of the configuration. For your endpoint, be sure to populate the `name` and `openai_api_key` with your unique values for each field.

```python
import mlflow.deployments

client = mlflow.deployments.get_deploy_client("databricks")
client.create_endpoint(
    name="openai-completions-endpoint",
    config={
        "served_entities": [{
            "name": "openai-completions",
            "external_model": {
                "name": "gpt-3.5-turbo-instruct",
                "provider": "openai",
                "task": "llm/v1/completions",
                "openai_config": {
                    "openai_api_key": "{{secrets/my_openai_secret_scope/openai_api_key}}"
                }
            }
        }]
    }
)
```

The following code snippet shows how you can provide your OpenAI API key as a plaintext string for an alternative way to create the same completions endpoint as above.

```python
import mlflow.deployments

client = mlflow.deployments.get_deploy_client("databricks")
client.create_endpoint(
    name="openai-completions-endpoint",
    config={
        "served_entities": [{
            "name": "openai-completions",
            "external_model": {
                "name": "gpt-3.5-turbo-instruct",
                "provider": "openai",
                "task": "llm/v1/completions",
                "openai_config": {
                    "openai_api_key_plaintext": "sk-yourApiKey"
                }
            }
        }]
    }
)
```

If you are using Azure OpenAI, you can also specify the Azure OpenAI deployment name, endpoint URL, and API version in the
`openai_config` section of the configuration.

```python
client.create_endpoint(
    name="openai-completions-endpoint",
    config={
        "served_entities": [
          {
            "name": "openai-completions",
            "external_model": {
                "name": "gpt-3.5-turbo-instruct",
                "provider": "openai",
                "task": "llm/v1/completions",
                "openai_config": {
                    "openai_api_type": "azure",
                    "openai_api_key": "{{secrets/my_openai_secret_scope/openai_api_key}}",
                    "openai_api_base": "https://my-azure-openai-endpoint.openai.azure.com",
                    "openai_deployment_name": "my-gpt-35-turbo-deployment",
                    "openai_api_version": "2023-05-15"
                },
            },
          }
        ],
    },
)
```

To configure rate limits, usage tracking, payload logging, or guardrails on the endpoint, use AI Gateway (legacy). Configuring rate limits through AI Gateway (legacy) supports both query-based (QPM) and token-based (TPM) limits and lets you set per-user, per-group, and endpoint-wide limits.

See [Configure governance on model serving endpoints (legacy)](<../../12_Unity_Gateway/configure_ai_gateway_endpoints/_index.md>) for a programmatic example that updates an endpoint to add rate limits and other AI Gateway (legacy) features.

Note

The previously documented `client.update_endpoint()` pattern with a top-level `rate_limits` field is deprecated. Use the AI Gateway (legacy) configuration on the endpoint instead.
