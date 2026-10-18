---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/external_models/04_Endpoint_configuration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# External models - Endpoint configuration

[← Supported models](<03_Supported_models.md>) · [Configure the provider for an endpoint →](<05_Configure_the_provider_for_an_endp.md>) · section 4/15 of [External models](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/15)** - This article provides an overview of external models in Model Serving, its supported models and providers, and its limitations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To serve and query external models you need to configure a serving endpoint. See [Create an external model serving endpoint](<../create_foundation_model_endpoints/_index.md>)

For an external model serving endpoint, you must include the `external_model` field and its parameters in the `served_entities` section of the endpoint configuration. If you [configure multiple external models](<../../15_Machine_learning/serve_multiple_models_to_serving_endpoint.md#multiple-ext-models>) in a serving endpoint, you must provide a `traffic_config` to define the traffic routing percentage for each external model.

The `external_model` field defines the model to which this endpoint forwards requests. When specifying a model, it is critical that the provider supports the model you are requesting. For instance, `openai` as a provider supports models like `text-embedding-ada-002`, but other providers might not. If the model is not supported by the provider, Databricks returns an HTTP 4xx error when trying to route requests to that model.

The below table summarizes the `external_model` field parameters. See [POST /api/2.0/serving-endpoints](https://docs.databricks.com/api/workspace/servingendpoints/create) for endpoint configuration parameters.

| Parameter | Descriptions |
| --- | --- |
| `name` | The name of the model to use. For example, `gpt-3.5-turbo` for OpenAI's `GPT-3.5-Turbo` model. This is passed in as part of the request body with the corresponding key: `"model"`. |
| `provider` | Specifies the name of the provider for this model. This string value must correspond to a supported external model [provider](#provider). For example, `openai` for OpenAI's `GPT-3.5` models. |
| `task` | The task corresponds to the type of language model interaction you desire. Supported tasks are “llm/v1/completions”, “llm/v1/chat”, “llm/v1/embeddings”. |
| `<provider>_config` | Contains any additional configuration details required for the model. This includes specifying the API base URL and the API key. See [Configure the provider for an endpoint](#configure-provider). If you are using `custom` provider, specify this parameter as `custom_provider_config`. |

The following is an example of creating an external model endpoint using the `create_endpoint()` API. In this example, a request sent to the completion endpoint is forwarded to the `claude-2` model provided by `anthropic`.

```python
import mlflow.deployments

client = mlflow.deployments.get_deploy_client("databricks")

client.create_endpoint(
    name="anthropic-completions-endpoint",
    config={
        "served_entities": [
            {
                "name": "test",
                "external_model": {
                    "name": "claude-2",
                    "provider": "anthropic",
                    "task": "llm/v1/completions",
                    "anthropic_config": {
                        "anthropic_api_key": "{{secrets/my_anthropic_secret_scope/anthropic_api_key}}"
                    }
                }
            }
        ]
    }
)
```
