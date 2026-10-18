---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/external_models/09_Configure_the_provider_for_an_endp"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# External models - Configure the provider for an endpoint - Azure OpenAI

[← Configure the provider for an endpoint - Anthropic](<08_Configure_the_provider_for_an_endp.md>) · [Configure the provider for an endpoint - Google Cloud Vertex AI →](<10_Configure_the_provider_for_an_endp.md>) · section 9/15 of [External models](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/15)** - This article provides an overview of external models in Model Serving, its supported models and providers, and its limitations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure OpenAI has distinct features as compared with the direct OpenAI service. For an overview, please see [the comparison documentation](https://learn.microsoft.com/en-us/azure/cognitive-services/openai/how-to/switching-endpoints).

| Configuration Parameter | Description | Required | Default |
| --- | --- | --- | --- |
| `openai_api_key` | The Azure Databricks secret key reference for an OpenAI API key using the Azure service. If you prefer to paste your API key directly, see `openai_api_key_plaintext`. | You must provide an API key using one of the following fields: `openai_api_key` or `openai_api_key_plaintext`. |  |
| `openai_api_key_plaintext` | The OpenAI API key using the Azure service provided as a plaintext string. If you prefer to reference your key using Azure Databricks Secrets, see `openai_api_key`. | You must provide an API key using one of the following fields: `openai_api_key` or `openai_api_key_plaintext`. |  |
| `openai_api_type` | Use `azure` for access token validation. | Yes |  |
| `openai_api_base` | The base URL for the Azure OpenAI API service provided by Azure. | Yes |  |
| `openai_api_version` | The version of the Azure OpenAI service to utilize, specified by a date. | Yes |  |
| `openai_deployment_name` | The name of the deployment resource for the Azure OpenAI service. | Yes |  |
| `openai_organization` | An optional field to specify the organization in OpenAI. | No |  |

If you are using Azure OpenAI with Microsoft Entra ID, use the following parameters in your endpoint configuration. Databricks passes `https://cognitiveservices.azure.com/` as the default scope for the Microsoft Entra ID token.

| Configuration Parameter | Description | Required | Default |
| --- | --- | --- | --- |
| `microsoft_entra_tenant_id` | The tenant ID for Microsoft Entra ID authentication. | Yes |  |
| `microsoft_entra_client_id` | The client ID for Microsoft Entra ID authentication. | Yes |  |
| `microsoft_entra_client_secret` | The Azure Databricks secret key reference for a client secret used for Microsoft Entra ID authentication. If you prefer to paste your client secret directly, see `microsoft_entra_client_secret_plaintext`. | You must provide an API key using one of the following fields: `microsoft_entra_client_secret` or `microsoft_entra_client_secret_plaintext`. |  |
| `microsoft_entra_client_secret_plaintext` | The client secret used for Microsoft Entra ID authentication provided as a plaintext string. If you prefer to reference your key using Azure Databricks Secrets, see `microsoft_entra_client_secret`. | You must provide an API key using one of the following fields: `microsoft_entra_client_secret` or `microsoft_entra_client_secret_plaintext`. |  |
| `openai_api_type` | Use `azuread` for authentication using Microsoft Entra ID. | Yes |  |
| `openai_api_base` | The base URL for the Azure OpenAI API service provided by Azure. | Yes |  |
| `openai_api_version` | The version of the Azure OpenAI service to utilize, specified by a date. | Yes |  |
| `openai_deployment_name` | The name of the deployment resource for the Azure OpenAI service. | Yes |  |
| `openai_organization` | An optional field to specify the organization in OpenAI. | No |  |

The following example demonstrates how to create an endpoint with Azure OpenAI:

```python
client.create_endpoint(
    name="openai-chat-endpoint",
    config={
        "served_entities": [{
            "external_model": {
                "name": "gpt-3.5-turbo",
                "provider": "openai",
                "task": "llm/v1/chat",
                "openai_config": {
                    "openai_api_type": "azure",
                    "openai_api_key": "{{secrets/my_openai_secret_scope/openai_api_key}}",
                    "openai_api_base": "https://my-azure-openai-endpoint.openai.azure.com",
                    "openai_deployment_name": "my-gpt-35-turbo-deployment",
                    "openai_api_version": "2023-05-15"
                }
            }
        }]
    }
)
```
