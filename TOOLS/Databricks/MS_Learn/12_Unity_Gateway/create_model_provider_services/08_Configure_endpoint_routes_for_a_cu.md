---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/create_model_provider_services/08_Configure_endpoint_routes_for_a_cu"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/create-model-provider-services"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage providers with Model Provider Services - Configure endpoint routes for a custom provider

[← Configure features](<07_Configure_features.md>) · [Update a model provider service →](<09_Update_a_model_provider_service.md>) · section 8/10 of [Create and manage providers with Model Provider Services](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/10)** - Create and manage a model provider service in Unity Catalog. Register an external provider, store credentials, grant access, and configure AI Gateway.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/create-model-provider-services](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/create-model-provider-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Endpoint routes are optional. Use them when a custom provider hosts different models at different paths under the same `base_url`. A model can support multiple API types. Each model has one endpoint route shared by its supported API types.

To configure a route, set `endpoint_route` on the target to a relative path, not a full URL. Unity Gateway appends the route to the end of `base_url`, after any path that `base_url` already contains.

### UI

1. Open the **Create model provider service** dialog as described in [Create a model provider service](#create-mps), and select **Custom** in the **Provider** section.
2. In the **Models** section, enter a model name, select the **API types** that model serves, and enter a relative path in **Endpoint route (optional)**.
3. Click **Add model**. Repeat for each model.
4. Click **Create**.

### REST API

The following request configures separate routes for a chat model and an embedding model:

```bash
databricks api post \
  "/api/2.1/unity-catalog/model-provider-services?parent=schemas/main.default&model_provider_service_id=my_provider" \
  --json '{
  "config": {
    "provider_type": "EXTERNAL_MODEL_PROVIDER_TYPE_CUSTOM",
    "targets": [
      {
        "model": "chat-model",
        "native_api_types": ["openai/v1/chat/completions"],
        "endpoint_route": "serve/openai/chat"
      },
      {
        "model": "embedding-model",
        "native_api_types": ["openai/v1/embeddings"],
        "endpoint_route": "serve/openai/embed"
      }
    ],
    "custom": {
      "direct": {
        "base_url": "https://api.example.com/gateway",
        "api_key": { "plaintext": "placeholder-api-key" }
      }
    }
  }
}'
```

With this `base_url`, requests use the following upstream URLs:

- `chat-model`: `https://api.example.com/gateway/serve/openai/chat`
- `embedding-model`: `https://api.example.com/gateway/serve/openai/embed`

If you omit `endpoint_route` or set it to an empty string, Unity Gateway uses the `base_url` unchanged.

`native_api_types` selects the API translation for each model. It doesn't select or change the upstream route.
