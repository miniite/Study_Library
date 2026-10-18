---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/query_openai_responses"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-openai-responses"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query with the OpenAI Responses API

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-openai-responses)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to query foundation models using the OpenAI Responses API and send those requests to a model serving endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-openai-responses](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-openai-responses); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

The OpenAI Responses API described in this article is a native passthrough for OpenAI pay per token foundation models and external models, and supports the full set of OpenAI Responses parameters and tools. For a unified Responses API across Anthropic Claude, Google Gemini, and Databricks-hosted open models, see [Query a model with the Open Responses API](<query_open_responses_models.md>). The [Chat Completions API](<query_chat_models/_index.md>) is also available across all providers.

The OpenAI Responses API is an alternative to the Chat Completions API that provides additional features for OpenAI models, including custom tools and multi-step workflows.

## Requirements

- See [Requirements](<score_foundation_models/_index.md>).
- [Install the appropriate package](<score_foundation_models/_index.md>) to your cluster based on the [querying client option](<score_foundation_models/_index.md>) you choose.

## Query examples

Note

The following examples are based on Unity Gateway and model services. If you use model serving endpoints instead of model services, replace the model service name with an endpoint name. See [Detailed list of models supported by Databricks Foundation Model APIs](<supported_models/_index.md>) for a list of available foundation models and their model service and endpoint names.

The examples in this section show how to query a Foundation Model API pay-per-token model service using the OpenAI Responses API.

### Python

To use the OpenAI Responses API, specify the model service name as the `model` input. The following example assumes you have [an Azure Databricks API token](<score_foundation_models/_index.md>) and `openai` installed on your compute. You also need your [Azure Databricks workspace instance](<../05_Workspace_UI/workspace_details.md#workspace-url>) to connect the OpenAI client to Azure Databricks.

```python
import os
import openai
from openai import OpenAI

client = OpenAI(
    api_key="dapi-your-databricks-token",
    base_url="https://example.staging.cloud.databricks.com/ai-gateway/openai/v1"
)

response = client.responses.create(
    model="system.ai.gpt-5",
    input=[
      {
        "role": "system",
        "content": "You are a helpful assistant."
      },
      {
        "role": "user",
        "content": "What is a mixture of experts model?",
      }
    ],
    max_output_tokens=256
)
```

### REST API

```bash
curl \
-u token:$DATABRICKS_TOKEN \
-X POST \
-H "Content-Type: application/json" \
-d '{
  "model": "system.ai.gpt-5",
  "input": [
    {
      "role": "system",
      "content": "You are a helpful assistant."
    },
    {
      "role": "user",
      "content": "What is a mixture of experts model?"
    }
  ],
  "max_output_tokens": 256
}' \
https://<workspace_host>.databricks.com/ai-gateway/openai/v1/responses
```

## Custom tools

Custom tools allow the model to return arbitrary string output instead of JSON-formatted function arguments. This is useful for code generation, applying patches, or other use cases where structured JSON is not required.

Note

Custom tools are only supported with GPT-5 series models (`system.ai.gpt-5`, `system.ai.gpt-5-1`, `system.ai.gpt-5-2`, `system.ai.gpt-5-4`, `system.ai.gpt-5-5`, `system.ai.gpt-5-5-pro`) through the Responses API.

```python
from databricks_openai import DatabricksOpenAI

client = DatabricksOpenAI()

response = client.responses.create(
    model="system.ai.gpt-5",
    input=[{"role": "user", "content": "Write a Python function to calculate factorial"}],
    tools=[
        {
            "type": "custom",
            "name": "code_exec",
            "description": "Executes arbitrary Python code. Return only valid Python code."
        }
    ],
    max_output_tokens=1024
)
```

## Built-in tools

Built-in tools allow the model to call platform-provided capabilities without requiring you to implement the tool backend yourself. These tools return structured outputs and are fully managed by the platform.

```python
from databricks_openai import DatabricksOpenAI

client = DatabricksOpenAI()

response = client.responses.create(
    model="system.ai.gpt-5",
    input=[{
        "role": "user",
        "content": "Add input validation to the factorial function in main.py."
    }],
    tools=[
        {
            "type": "apply_patch"
        }
    ],
    max_output_tokens=1024
)

print(response.output_text)
```

## Supported models

### External models

- OpenAI model provider
- Azure OpenAI model provider

## Supported input types

OpenAI GPT models on Azure Databricks accept text and image inputs. See [Query vision models](<query_vision_models/_index.md>) for image format and size requirements. For per-model input types, see [Detailed list of models supported by Databricks Foundation Model APIs](<supported_models/_index.md>).

## Limitations

The following limitations apply to [pay-per-token foundation models](<foundation_model_apis.md#token-foundation-apis>) only. External models support all Responses API parameters and tools.

The following parameters are not supported and return a 400 error if specified:

- `background` — Background processing is not supported.
- `store` — Stored responses is not supported.
- `previous_response_id` — Stored responses is not supported.

The `service_tier` parameter accepts `"priority"` to opt a request in to priority mode. See [Priority pay-per-token for Foundation Model APIs](<priority_mode.md>) for the supported models and regions. Set `service_tier` to `"default"` to explicitly use the default pay-per-token product. Omitting `service_tier` is equivalent to passing `"default"`. Any `service_tier` value other than `"default"` or `"priority"` returns an error.

The following tool types are supported for pay-per-token foundation models:

- `function` — Traditional structured function calling
- `custom` — Custom user-defined tools
- `apply_patch` — Code patching operations
- `shell` — Shell command execution
- `image_generation` — Image generation
- `mcp` — Model Context Protocol tools
- `web_search` — Web search

## Additional resources

- [Query a chat model](<query_chat_models/_index.md>).
- [Function calling on Azure Databricks](<function_calling/_index.md>).
- [Structured outputs on Azure Databricks](<structured_outputs.md>).
