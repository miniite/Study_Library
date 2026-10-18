---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/external_models/11_Configure_the_provider_for_an_endp"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# External models - Configure the provider for an endpoint - Amazon Bedrock

[← Configure the provider for an endpoint - Google Cloud Vertex AI](<10_Configure_the_provider_for_an_endp.md>) · [Configure the provider for an endpoint - AI21 Labs →](<12_Configure_the_provider_for_an_endp.md>) · section 11/15 of [External models](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/15)** - This article provides an overview of external models in Model Serving, its supported models and providers, and its limitations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use Amazon Bedrock as an external model provider, customers need to make sure Bedrock is enabled in the specified AWS region, and the specified AWS key pair have the appropriate permissions to interact with Bedrock services. For more information, see [AWS Identity and Access Management](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html).

| Configuration Parameter | Description | Required | Default |
| --- | --- | --- | --- |
| `aws_region` | The AWS region to use. Bedrock has to be enabled there. | Yes |  |
| `aws_access_key_id` | The Azure Databricks secret key reference for an AWS access key ID with permissions to interact with Bedrock services. If you prefer to paste your API key directly, see `aws_access_key_id_plaintext`. | You must provide an API key using one of the following fields: `aws_access_key_id` or `aws_access_key_id_plaintext`. |  |
| `aws_access_key_id_plaintext` | An AWS access key ID with permissions to interact with Bedrock services provided as a plaintext string. If you prefer to reference your key using Azure Databricks Secrets, see `aws_access_key_id`. | You must provide an API key using one of the following fields: `aws_access_key_id` or `aws_access_key_id_plaintext`. |  |
| `aws_secret_access_key` | The Azure Databricks secret key reference for an AWS secret access key paired with the access key ID, with permissions to interact with Bedrock services. If you prefer to paste your API key directly, see `aws_secret_access_key_plaintext`. | You must provide an API key using one of the following fields: `aws_secret_access_key` or `aws_secret_access_key_plaintext`. |  |
| `aws_secret_access_key_plaintext` | An AWS secret access key paired with the access key ID, with permissions to interact with Bedrock services provided as a plaintext string. If you prefer to reference your key using Azure Databricks Secrets, see `aws_secret_access_key`. | You must provide an API key using one of the following fields: `aws_secret_access_key` or `aws_secret_access_key_plaintext`. |  |
| `bedrock_provider` | The underlying provider in Amazon Bedrock. Supported values (case insensitive) include: Anthropic, Cohere, AI21Labs, Amazon | Yes |  |

The following example demonstrates how to create an endpoint with Amazon Bedrock using access keys.

```python
client.create_endpoint(
    name="bedrock-anthropic-completions-endpoint",
    config={
        "served_entities": [
            {
                "external_model": {
                    "name": "claude-v2",
                    "provider": "amazon-bedrock",
                    "task": "llm/v1/completions",
                    "amazon_bedrock_config": {
                        "aws_region": "<YOUR_AWS_REGION>",
                        "aws_access_key_id": "{{secrets/my_amazon_bedrock_secret_scope/aws_access_key_id}}",
                        "aws_secret_access_key": "{{secrets/my_amazon_bedrock_secret_scope/aws_secret_access_key}}",
                        "bedrock_provider": "anthropic",
                    },
                }
            }
        ]
    },
)
```

Note

To use existing Amazon Bedrock guardrails with Amazon Bedrock models through AI Gateway, you may set the `X-Amzn-Bedrock-GuardrailIdentifier` header to the guardrail ARN of your choosing, and set `X-Amzn-Bedrock-GuardrailVersion` as necessary. These headers are forwarded to Amazon Bedrock.

If there are AWS permission issues, Databricks recommends that you verify the credentials directly with the [Amazon Bedrock API](https://docs.aws.amazon.com/bedrock/latest/APIReference/welcome.html).
