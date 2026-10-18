---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/request_tagging"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/request-tagging"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Request tagging

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/request-tagging)

<!-- explainer:start -->
> **From Microsoft Learn** - Add custom tags to model requests for usage tracking, cost attribution, and filtering in Databricks AI Gateway.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/request-tagging](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/request-tagging); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Attach custom key-value tags to individual requests using the `Databricks-Ai-Gateway-Request-Tags` HTTP header. Unity Gateway logs request tags to the `request_tags` column in both the [usage tracking](<usage_tracking/_index.md>) system table and [inference tables](<inference_tables.md>), enabling you to track costs, attribute usage, and filter analytics by project, team, environment, or another dimension.

On requests where service policies run, custom policies can also evaluate these tags as `event:context.request_tags`. For example, a policy can require a tag to be present before allowing a request. See [Request tags in service policies](<../27_Unity_Catalog/policy_function_reference.md#request-tags>).

The header value must be a JSON object mapping string keys to string values. For example:

```json
{ "project": "chatbot", "team": "ml-platform", "environment": "production" }
```

## Tag a model service request

Use the `extra_headers` parameter (Python) or pass the header directly (REST API) to attach tags to a model service request:

### Python (OpenAI SDK)

```python
from openai import OpenAI
import json
import os

DATABRICKS_TOKEN = os.environ.get('DATABRICKS_TOKEN')

client = OpenAI(
  api_key=DATABRICKS_TOKEN,
  base_url="https://<workspace-url>/ai-gateway/mlflow/v1"
)

request_tags = {"project": "chatbot", "team": "ml-platform"}

chat_completion = client.chat.completions.create(
  messages=[
    {"role": "user", "content": "What is Databricks?"},
  ],
  model="<model-service>",
  max_tokens=256,
  extra_headers={
    "Databricks-Ai-Gateway-Request-Tags": json.dumps(request_tags)
  }
)
```

### Python (Anthropic SDK)

```python
import anthropic
import json
import os

DATABRICKS_TOKEN = os.environ.get('DATABRICKS_TOKEN')

request_tags = {"project": "chatbot", "team": "ml-platform"}

client = anthropic.Anthropic(
  api_key="unused",
  base_url="https://<workspace-url>/ai-gateway/anthropic",
  default_headers={
    "Authorization": f"Bearer {DATABRICKS_TOKEN}",
    "Databricks-Ai-Gateway-Request-Tags": json.dumps(request_tags),
  },
)

message = client.messages.create(
  model="<model-service>",
  max_tokens=256,
  messages=[
    {"role": "user", "content": "What is Databricks?"},
  ],
)
```

### REST API

```bash
curl \
  -u token:$DATABRICKS_TOKEN \
  -X POST \
  -H "Content-Type: application/json" \
  -H 'Databricks-Ai-Gateway-Request-Tags: {"project": "chatbot", "team": "ml-platform"}' \
  -d '{
    "model": "<model-service>",
    "max_tokens": 256,
    "messages": [
      {"role": "user", "content": "What is Databricks?"}
    ]
  }' \
  https://<workspace-url>/ai-gateway/mlflow/v1/chat/completions
```

Replace `<workspace-url>` with your Azure Databricks workspace URL and `<model-service>` with the fully qualified name of your model service.

## Tag a model provider service request

When you query a model provider service directly, send the tags header alongside the `Databricks-Model-Provider-Service` header:

### Python

```python
from openai import OpenAI
import json

client = OpenAI(
    api_key="<databricks-token>",
    base_url="https://<workspace-url>/ai-gateway/openai/v1",
    default_headers={"Databricks-Model-Provider-Service": "main.default.openai_prod"},
)

request_tags = {"project": "chatbot", "team": "ml-platform"}

response = client.chat.completions.create(
    model="gpt-5.5",
    messages=[{"role": "user", "content": "What is Databricks?"}],
    extra_headers={"Databricks-Ai-Gateway-Request-Tags": json.dumps(request_tags)},
)
```

### REST

```bash
curl https://<workspace-url>/ai-gateway/openai/v1/chat/completions \
  -H "Authorization: Bearer $DATABRICKS_TOKEN" \
  -H "Databricks-Model-Provider-Service: main.default.openai_prod" \
  -H "Content-Type: application/json" \
  -H 'Databricks-Ai-Gateway-Request-Tags: {"project": "chatbot", "team": "ml-platform"}' \
  -d '{
    "model": "gpt-5.5",
    "messages": [{"role": "user", "content": "What is Databricks?"}]
  }'
```
