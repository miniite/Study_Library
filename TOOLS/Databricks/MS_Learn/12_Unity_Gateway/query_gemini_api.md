---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/query_gemini_api"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-gemini-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query with the Google Gemini API

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-gemini-api)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to query foundation models using the Google Gemini API and send those requests to a model serving endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-gemini-api](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-gemini-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

The Google Gemini API is only compatible with Gemini pay per token foundation models and external models. For a unified API that works across providers, use the [Open Responses API](<query_open_responses_models.md>) or the [Chat Completions API](<query_chat_models/_index.md>).

The Google Gemini API provides native Google AI SDK compatibility for Gemini models on Azure Databricks. Use this API when you need Gemini-specific features or are migrating existing Google AI SDK code.

## Requirements

- See [Requirements](<score_foundation_models/_index.md>).
- Install the `google-genai` package on your compute.

## Query examples

Note

The following examples are based on Unity Gateway and model services. If you use model serving endpoints instead of model services, replace the model service name with an endpoint name. See [Detailed list of models supported by Databricks Foundation Model APIs](<supported_models/_index.md>) for a list of available foundation models and their model service and endpoint names.

The following examples show how to query a Foundation Model API pay-per-token model service using the Google Gemini API.

### Python

```python
from google import genai
from google.genai import types
import os

DATABRICKS_TOKEN = os.environ.get('DATABRICKS_TOKEN')

client = genai.Client(
    api_key="databricks",
    http_options=types.HttpOptions(
        base_url="https://example.staging.cloud.databricks.com/ai-gateway/gemini",
        headers={
            "Authorization": f"Bearer {DATABRICKS_TOKEN}",
        },
    ),
)

response = client.models.generate_content(
    model="system.ai.gemini-3-1-pro",
    contents=[
        types.Content(
            role="user",
            parts=[types.Part(text="What is a mixture of experts model?")],
        ),
    ],
    config=types.GenerateContentConfig(
        max_output_tokens=256,
    ),
)

print(response.text)
```

### REST API

```bash
curl \
-u token:$DATABRICKS_TOKEN \
-X POST \
-H "Content-Type: application/json" \
-d '{
  "contents": [
    {
      "role": "user",
      "parts": [{"text": "What is a mixture of experts model?"}]
    }
  ],
  "generationConfig": {
    "maxOutputTokens": 256
  }
}' \
https://<workspace_host>.databricks.com/ai-gateway/gemini/v1beta/models/system.ai.gemini-3-1-pro:generateContent
```

## Supported models

### Databricks-hosted foundation models

- `system.ai.databricks-gemini-4-argon`
- `system.ai.gemini-3-5-flash-lite`
- `system.ai.gemini-3-8-flash`
- `system.ai.gemini-3-7-flash`
- `system.ai.gemini-3-6-flash`
- `system.ai.gemini-3-1-pro`
- `system.ai.gemini-3-1-flash-lite`
- `system.ai.gemini-3-flash`

### External models

- Google model provider

## Supported input types

Gemini models on Azure Databricks accept text and image inputs. The Pro variant (`system.ai.gemini-3-1-pro`) and the Flash variants (`system.ai.gemini-3-5-flash-lite`, `system.ai.gemini-3-1-flash-lite`, `system.ai.gemini-3-flash`) also accept video and audio inputs. See [query audio and video models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-audio-video-models) for video and audio request examples, and [Query vision models](<query_vision_models/_index.md>) for image format and size requirements. For per-model input types, see [Detailed list of models supported by Databricks Foundation Model APIs](<supported_models/_index.md>).

## Additional resources

- [Query a chat model](<query_chat_models/_index.md>).
- [Detailed list of models supported by Databricks Foundation Model APIs](<supported_models/_index.md>).
