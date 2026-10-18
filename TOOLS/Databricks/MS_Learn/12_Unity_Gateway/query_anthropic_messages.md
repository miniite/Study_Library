---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/query_anthropic_messages"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-anthropic-messages"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query with the Anthropic Messages API

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-anthropic-messages)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to query foundation models using the Anthropic Messages API and send those requests to a model serving endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-anthropic-messages](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-anthropic-messages); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

The Anthropic Messages API is only compatible with Anthropic pay per token foundation models and external models. For a unified API that works across providers, use the [Open Responses API](<query_open_responses_models.md>) or the [Chat Completions API](<query_chat_models/_index.md>).

The Anthropic Messages API provides native Anthropic SDK compatibility for Claude models on Azure Databricks. Use this API when you need Anthropic-specific features or are migrating existing Anthropic SDK code.

Note

To constrain Claude output to a JSON schema with the Anthropic Messages API, use the `format` field of `output_config`. This is supported for `databricks-claude-opus-5-5`, `databricks-claude-sonnet-5-5`, and `databricks-claude-haiku-5-5`. These models, and `databricks-claude-fable-5-1`, do not support the `response_format` parameter of the [Chat Completions API](<query_chat_models/_index.md>), which returns an HTTP `400` error. For supported models and constraints, see [Structured outputs on Azure Databricks](<structured_outputs.md>).

Tip

[Genie Code](<../11_Genie/genie_code.md>) can do this for you. Try this example prompt:

```
Query the system.ai.claude-sonnet-4-5 model using the Anthropic Messages API with Bearer token auth and the workspace's anthropic base URL. Send a user message and print the response text.
```

## Requirements

- See [Requirements](<score_foundation_models/_index.md>).
- Install the `anthropic` package on your compute.

## Query examples

Note

The following examples are based on Unity Gateway and model services. If you use model serving endpoints instead of model services, replace the model service name with an endpoint name. See [Detailed list of models supported by Databricks Foundation Model APIs](<supported_models/_index.md>) for a list of available foundation models and their model service and endpoint names.

The following examples show how to query a Foundation Model API pay-per-token model service using the Anthropic Messages API.

### Python

```python
import anthropic
import os

DATABRICKS_TOKEN = os.environ.get('DATABRICKS_TOKEN')

client = anthropic.Anthropic(
    api_key="unused",
    base_url="https://example.staging.cloud.databricks.com/ai-gateway/anthropic",
    default_headers={
        "Authorization": f"Bearer {DATABRICKS_TOKEN}",
    },
)

message = client.messages.create(
    model="system.ai.claude-sonnet-4-5",
    max_tokens=256,
    messages=[
        {"role": "user", "content": "What is a mixture of experts model?"},
    ],
)

print(message.content[0].text)
```

### REST API

```bash
curl \
-u token:$DATABRICKS_TOKEN \
-X POST \
-H "Content-Type: application/json" \
-d '{
  "model": "system.ai.claude-sonnet-4-5",
  "max_tokens": 256,
  "messages": [
    {
      "role": "user",
      "content": "What is a mixture of experts model?"
    }
  ]
}' \
https://<workspace_host>.databricks.com/ai-gateway/anthropic/v1/messages
```

## Supported models

### Databricks-hosted foundation models

- `system.ai.claude-opus-5-5`
- `system.ai.claude-fable-5-1`
- `system.ai.claude-opus-5`
- `system.ai.claude-sonnet-5-5`
- `system.ai.claude-sonnet-5`
- `system.ai.claude-opus-4-8`
- `system.ai.claude-opus-4-7`
- `system.ai.claude-opus-4-6`
- `system.ai.claude-sonnet-4-6`
- `system.ai.claude-sonnet-4-5`
- `system.ai.claude-haiku-5-5`
- `system.ai.claude-haiku-4-5`
- `system.ai.claude-opus-4-5`
- `system.ai.claude-opus-4-1`

### External models

- Anthropic model provider
- Bedrock Anthropic model provider

## Supported input types

Anthropic Claude models on Azure Databricks accept text and image inputs. See [Query vision models](<query_vision_models/_index.md>) for image format and size requirements. For per-model input types, see [Detailed list of models supported by Databricks Foundation Model APIs](<supported_models/_index.md>).

## Additional resources

- [Query a chat model](<query_chat_models/_index.md>).
- [Detailed list of models supported by Databricks Foundation Model APIs](<supported_models/_index.md>).
