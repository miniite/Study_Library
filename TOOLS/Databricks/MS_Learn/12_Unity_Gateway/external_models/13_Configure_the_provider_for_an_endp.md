---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/external_models/13_Configure_the_provider_for_an_endp"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# External models - Configure the provider for an endpoint - Custom provider

[← Configure the provider for an endpoint - AI21 Labs](<12_Configure_the_provider_for_an_endp.md>) · [Configure AI Gateway on an endpoint →](<14_Configure_AI_Gateway_on_an_endpoin.md>) · section 13/15 of [External models](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/15)** - This article provides an overview of external models in Model Serving, its supported models and providers, and its limitations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

To use a custom provider model it must be OpenAI API compatible.

| Configuration Parameter | Description | Required | Default |
| --- | --- | --- | --- |
| `custom_provider_url` | The URL for where the custom provider's model lives. The URL must point to a specific API endpoint; for example, `https://api.provider.com/chat/completions`. | Yes |  |
| `bearer_token_auth` | If the custom provider utilizes bearer token authentication, specify the required fields. | You must provide an authentication method using one of the following fields: `bearer_token_auth` or `api_key_auth`. |  |
| `token` | The Azure Databricks secret key reference for the token for bearer authentication. This parameter must be nested under `bearer_token_auth`. If you prefer to paste your API key directly, see `token_plaintext`. | If using bearer authentication, you must provide an API key using one of the following fields: `token` or `token_plaintext`. |  |
| `token_plaintext` | The token for bearer authentication provided as a plaintext string. This parameter must be nested under `bearer_token_auth`. If you prefer to reference your key using Azure Databricks secrets, see `token`. | If using bearer authentication, you must provide an API key using one of the following fields: `token` or `token_plaintext`. |  |
| `api_key_auth` | If the custom provider utilizes API key authentication, specify the required fields. | You must provide an authentication method using one of the following fields: `bearer_token_auth` or `api_key_auth`. |  |
| `key` | The key for API key authentication. This parameter must be nested under `api_key_auth` | Yes, when using API key authentication. |  |
| `value` | The Azure Databricks secret key reference for the value for API key authentication. If you prefer to paste your API key directly, see `value_plaintext`. | If using API key authentication, you must provide an API key using one of the following fields: `value` or `value_plaintext`. |  |
| `value_plaintext` | The value for API key authentication provided as a plaintext string. If you prefer to reference your key using Azure Databricks secrets, see `value`. | If using API key authentication, you must provide an API key using one of the following fields: `value` or `value_plaintext`. |  |

The following example demonstrates how to create an endpoint with a custom provider using **bearer authentication**:

```python
client.create_endpoint(
    name="custom-provider-completions-endpoint",
    config={
        "served_entities": [
            {
                "external_model": {
                    "name": "custom-provider-model",
                    "provider": "custom",
                    "task": "llm/v1/chat",
                    "custom_provider_config": {
                        "custom_provider_url": "https://api.provider.com/chat/completions",
                        "bearer_token_auth": {
                            "token": "{{secrets/my_custom_provider_secret_scope/custom_provider_token}}"
                        }
                    }
                }
            }
        ]
    },
)
```

The following example demonstrates how to create an endpoint with a custom provider using **API key authentication**:

```python
client.create_endpoint(
    name="custom-provider-completions-endpoint",
    config={
        "served_entities": [
            {
                "external_model": {
                    "name": "custom-provider-model",
                    "provider": "custom",
                    "task": "llm/v1/chat",
                    "custom_provider_config": {
                        "custom_provider_url": "https://my-custom-provider.com",
                        "api_key_auth": {
                            "key": "X-API-KEY",
                            "value": "{{secrets/my_custom_provider_secret_scope/custom_provider_api_key}}"
                        }
                    }
                }
            }
        ]
    },
)
```
