---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/query_model_provider_services"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/query-model-provider-services"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query external model providers (model provider services)

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/query-model-provider-services)

<!-- explainer:start -->
> **From Microsoft Learn** - Query external model providers (OpenAI, Anthropic, Bedrock) through Unity Gateway using your stored provider keys, without exposing the secret to callers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/query-model-provider-services](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/query-model-provider-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Query models through a Model Provider Service in Unity Gateway, which supplies stored credentials and routes the request to the external provider, so callers don't handle the provider secret.

## Requirements

- Workspace entitlement to query: Workspace access or Consumer access. See [Manage entitlements](<../26_Security_compliance/entitlements.md>).
- The following permissions are needed. See [Discover and govern access to external model providers (model provider services)](<govern_model_provider_services.md>).
  - `EXECUTE` on the model provider service
  - `USE CATALOG` on the catalog
  - `USE SCHEMA` on the schema

## Identify a model provider service

You select a model provider service for a request with the `Databricks-Model-Provider-Service` header, set to the service's three-part name:

```text
Databricks-Model-Provider-Service: main.default.openai_prod
```

Authenticate with your Azure Databricks token, not the provider's credential. The base URL is your workspace URL followed by `/ai-gateway`.

## Query Supported APIs

Managed paths make available each provider's API under a stable Unity Gateway path. Unity Gateway translates between the request and the provider, applies governance such as guardrails and rate limits, and records usage. This is the recommended way to query a model provider service.

The following example sends a chat completion through an OpenAI model provider service using the managed OpenAI path. Because the request uses the OpenAI Chat Completions API, you can point the OpenAI client at the Unity Gateway base URL.

### Python

```python
from openai import OpenAI

client = OpenAI(
    api_key="<databricks-token>",
    base_url="https://<workspace-url>/ai-gateway/openai/v1",
    default_headers={"Databricks-Model-Provider-Service": "main.default.openai_prod"},
)

response = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "Say hello in exactly 3 words."}],
)
print(response.choices[0].message.content)
```

### REST

```bash
curl https://<workspace-url>/ai-gateway/openai/v1/chat/completions \
  -H "Authorization: Bearer $DATABRICKS_TOKEN" \
  -H "Databricks-Model-Provider-Service: main.default.openai_prod" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o-mini",
    "messages": [{"role": "user", "content": "Say hello in exactly 3 words."}]
  }'
```

The managed path you call depends on the provider's API:

| Provider API | Managed path |
| --- | --- |
| OpenAI (chat completions) | `/ai-gateway/openai/v1/chat/completions` |
| OpenAI (responses) | `/ai-gateway/openai/v1/responses` |
| OpenAI (embeddings) | `/ai-gateway/openai/v1/embeddings` |
| Anthropic (messages) | `/ai-gateway/anthropic/v1/messages` |
| Gemini (generate content) | `/ai-gateway/gemini/v1beta/models/<model>:generateContent` |
| Gemini (generate content with streaming responses) | `/ai-gateway/gemini/v1beta/models/<model>:streamGenerateContent` |

The model in the request body (or the Gemini path segment) must be a model the model provider service allows.

For Amazon Bedrock Mantle, select its model provider service with the `Databricks-Model-Provider-Service` header and use Mantle model IDs. An Amazon Bedrock provider uses `bedrock-runtime`. Changing the client API path or model ID does not switch it to Mantle.

## Query Other APIs (Passthrough)

If a managed path does not cover a provider endpoint, such as an OpenAI file or batch endpoint, you can pass the request through to the provider unchanged. Unity Gateway strips the `/ai-gateway` prefix, attaches the stored credential, and forwards the remaining path to the provider.

To enable unmanaged passthrough, select **Forward all URL paths** under **Advanced options** when you create or update the model provider service in the UI.

Note

Usage token and cost tracking, token-based rate limits, model access control, and service policies do not apply to passthrough requests.

After you enable passthrough, call the provider's native path under `/ai-gateway`. For example, list files on the OpenAI files endpoint:

```bash
curl https://<workspace-url>/ai-gateway/files \
  -H "Authorization: Bearer $DATABRICKS_TOKEN" \
  -H "Databricks-Model-Provider-Service: main.default.openai_prod"
```

## Headers and query parameters forwarding

By default, Unity Gateway does not pass the client's request headers or query parameters to the upstream provider. Two service-configuration flags change this, and they apply to both managed and unmanaged paths:

- `forward_headers`: When `true`, Unity Gateway forwards client request headers to the provider. Enable this when a provider requires a header that Unity Gateway does not set for you, such as `OpenAI-Organization`.
- `forward_query_parameters`: When `true`, Unity Gateway forwards client query parameters to the provider.

Set them on the model provider service like any other configuration field:

```bash
curl https://<workspace-url>/api/2.1/unity-catalog/model-provider-services/main.default.openai_prod \
  -X PATCH \
  -H "Authorization: Bearer $DATABRICKS_TOKEN" \
  -H "Content-Type: application/json" \
  -G \
  --data-urlencode "update_mask=config.forward_headers,config.forward_query_parameters" \
  --data '{ "config": { "forward_headers": true, "forward_query_parameters": true } }'
```

## Next steps

- [Discover and govern access to external model providers (model provider services)](<govern_model_provider_services.md>)
- [Track model usage](<usage_tracking/_index.md>)
- [Request tagging](<request_tagging.md>)
- [Model providers external to Databricks](<model_provider_services.md>)
