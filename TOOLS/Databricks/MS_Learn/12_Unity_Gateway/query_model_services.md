---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/query_model_services"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/query-model-services"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query foundation and embedding models

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/query-model-services)

<!-- explainer:start -->
> **From Microsoft Learn** - Query models through one unified API by using model services in Unity Catalog with OpenAI-compatible SDKs, native provider APIs, or ai\_query in SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/query-model-services](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/query-model-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks provides several ways to query foundation models. Choose an interface based on whether you need a provider-independent API, provider-specific features, or batch inference.

## Ways to query a model

| Approach | When to use it |
| --- | --- |
| [Unified APIs](#query-model-services-with-unified-apis) | Use interfaces compatible with OpenResponses and OpenAI Chat Completions. Databricks translates each request to the downstream model's native format, so you can switch models across providers without changing client code. |
| [Provider-native APIs](<provider_native_apis.md>) | Use provider-specific features or existing OpenAI, Anthropic, or Google SDK code. |
| [`ai_query`](#ai-query) | Run batch inference from SQL or Python. |

## Quickstart

Query a model service in two steps:

### Step 1: Pick a model

Azure Databricks provides models out of the box, such as `claude-sonnet-4-5` or `gpt-5-6-sol`. Azure Databricks-provided models are registered in Unity Catalog under `system.ai`.

### Step 2: Send a request using the unified OpenAI-compatible API

Use the MLflow Chat Completions API with the OpenAI Python SDK:

```python
from openai import OpenAI
import os

DATABRICKS_TOKEN = os.environ.get('DATABRICKS_TOKEN')

client = OpenAI(
  api_key=DATABRICKS_TOKEN,  # your personal access token
  base_url="https://<workspace-url>/ai-gateway/mlflow/v1"  # your Databricks workspace instance
)

chat_completion = client.chat.completions.create(
  messages=[
    {"role": "user", "content": "What is Databricks?"},
  ],
  model="system.ai.claude-sonnet-4-5",
  max_tokens=256
)

print(chat_completion.choices[0].message.content)
```

## Requirements

- A Azure Databricks workspace in a [Unity Gateway supported region](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#model-serving-features-availability).
- Unity Catalog enabled for your workspace. See [Enable a workspace for Unity Catalog](<../27_Unity_Catalog/enable_workspaces.md>).
- Workspace entitlement to query: Workspace access or Consumer access. See [Manage entitlements](<../26_Security_compliance/entitlements.md>).

## Query model services with unified APIs

Unified APIs offer an OpenAI-compatible interface to query models on Azure Databricks. Use unified APIs to seamlessly switch between models from different providers without changing your code.

**Unified Responses API**

### Unified Responses API

The Unified Responses API (`/mlflow/v1/responses`) is an [OpenResponses](https://www.openresponses.org/)-compatible, provider-agnostic API for querying models on Azure Databricks. Databricks recommends it over the MLflow Chat Completions API. Pick the best model for your use case across providers, without changing your code.

#### Python

```python
from openai import OpenAI
import os

DATABRICKS_TOKEN = os.environ.get('DATABRICKS_TOKEN')

client = OpenAI(
  api_key=DATABRICKS_TOKEN,
  base_url="https://<workspace-url>/ai-gateway/mlflow/v1"
)

response = client.responses.create(
  model="<model-service>",
  input=[{"role": "user", "content": "What is Databricks?"}]
)

print(response.output_text)
```

#### REST API

```bash
curl \
  -u token:$DATABRICKS_TOKEN \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "model": "<model-service>",
    "input": [
      {"role": "user", "content": "What is Databricks?"}
    ]
  }' \
  https://<workspace-url>/ai-gateway/mlflow/v1/responses
```

Replace `<workspace-url>` with your Azure Databricks workspace URL and `<model-service>` with the fully qualified name of your model service.

**MLflow Chat Completions API**

### MLflow Chat Completions API

#### Python

```python
from openai import OpenAI
import os

DATABRICKS_TOKEN = os.environ.get('DATABRICKS_TOKEN')

client = OpenAI(
  api_key=DATABRICKS_TOKEN,
  base_url="https://<workspace-url>/ai-gateway/mlflow/v1"
)

chat_completion = client.chat.completions.create(
  messages=[
    {"role": "user", "content": "Hello!"},
    {"role": "assistant", "content": "Hello! How can I assist you today?"},
    {"role": "user", "content": "What is Databricks?"},
  ],
  model="system.ai.gpt-5-6-sol",
  max_tokens=256
)

print(chat_completion.choices[0].message.content)
```

#### REST API

```bash
curl \
  -u token:$DATABRICKS_TOKEN \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "model": "system.ai.gpt-5-6-sol",
    "max_tokens": 256,
    "messages": [
      {"role": "user", "content": "Hello!"},
      {"role": "assistant", "content": "Hello! How can I assist you today?"},
      {"role": "user", "content": "What is Databricks?"}
    ]
  }' \
  https://<workspace-url>/ai-gateway/mlflow/v1/chat/completions
```

Replace `<workspace-url>` with your Azure Databricks workspace URL.

**MLflow Embeddings API**

### MLflow Embeddings API

#### Python

```python
from openai import OpenAI
import os

DATABRICKS_TOKEN = os.environ.get('DATABRICKS_TOKEN')

client = OpenAI(
  api_key=DATABRICKS_TOKEN,
  base_url="https://<workspace-url>/ai-gateway/mlflow/v1"
)

embeddings = client.embeddings.create(
  input="What is Databricks?",
  model="<model-service>"
)

print(embeddings.data[0].embedding)
```

#### REST API

```bash
curl \
  -u token:$DATABRICKS_TOKEN \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "model": "<model-service>",
    "input": "What is Databricks?"
  }' \
  https://<workspace-url>/ai-gateway/mlflow/v1/embeddings
```

Replace `<workspace-url>` with your Azure Databricks workspace URL and `<model-service>` with the fully qualified name of your model service.

## Query model services with `ai_query`

You can use the [`ai_query`](<../13_Develop_agents/ai_query/_index.md>) function to query model services directly from SQL or Python. This allows you to capture [usage tracking](<usage_tracking/_index.md>) information for your batch inference workloads.

To query a model service with `ai_query`, run `ai_query` against a model service:

```sql
SELECT ai_query(
  'system.ai.claude-sonnet-4-5',
  'Summarize the following text: ' || text_column
) AS summary
FROM my_table
LIMIT 10
```

The [usage tracking](<usage_tracking/_index.md>) system table (`system.ai_gateway.usage`) captures requests made through `ai_query` to model services. These requests also appear in the [built-in usage dashboard](<usage_tracking/02_Built_in_usage_dashboard.md#built-in-usage-dashboard>).

For full `ai_query` syntax and parameter reference, see [`ai_query` function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_query). For best practices and supported models, see [Use `ai_query`](<../13_Develop_agents/ai_query/_index.md>).

### Limitations

- `ai_query` support for Unity Gateway is only available for Azure Databricks-provided models. Pass the `system.ai` model service name (for example, `system.ai.claude-sonnet-4-5` or `system.ai.gpt-5-6-sol`). Model services that you create in Unity Gateway are not yet supported.
- Only [usage tracking](<usage_tracking/_index.md>) applies to `ai_query` batch inference workloads. Other Unity Gateway features such as rate limits, guardrails implemented with [service policies](<../27_Unity_Catalog/service_policies/_index.md>), inference tables, and fallbacks do not apply.

## Query model services with native APIs

[Native APIs](<provider_native_apis.md>) offer provider-specific interfaces to query models on Azure Databricks. Use native APIs to access the latest provider-specific features.

Each native API works only with model services whose underlying model uses the matching API format:

- Use the [OpenAI Responses API](<query_openai_responses.md>) to query model services backed by OpenAI (GPT) models.
- Use the [Anthropic Messages API](<query_anthropic_messages.md>) to query model services backed by Claude models.
- Use the [Google Gemini API](<query_gemini_api.md>) to query model services backed by Gemini models.

To query a model service regardless of its underlying model, use the [unified APIs](<query_model_services.md#query-model-services-with-unified-apis>) instead.

## Next steps

- [Discover and govern access to model services](<govern_model_services.md>)
- [Integrate with coding agents](<coding_agent_quickstart.md>)
