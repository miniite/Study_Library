---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/quickstart"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/unity-gateway/quickstart"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Gateway quickstart

**Learn page** · `get-started` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/unity-gateway/quickstart)

<!-- explainer:start -->
> **From Microsoft Learn** - Send your first request through Unity Gateway, then see the model usage, performance, and cost metrics. You can start with raw HTTP with curl, or with the Python or TypeScript SDK.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/unity-gateway/quickstart](https://learn.microsoft.com/en-us/azure/databricks/unity-gateway/quickstart); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Send your first request through Unity Gateway against the OpenAI-compatible endpoint.

## Requirements

- A Azure Databricks workspace in a [Unity Gateway supported region](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#model-serving-features-availability).
- To authenticate with OAuth, install the [Azure Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install). Alternatively, use a [personal access token](<../23_Developers/pat/_index.md>), which does not require the Azure Databricks CLI.

## Authenticate

To get started, use a personal access token. OAuth is recommended for production use cases. Set `DATABRICKS_TOKEN` to the token for your workspace.

### Personal access token

Export a [personal access token](<../23_Developers/pat/_index.md>):

```bash
export DATABRICKS_TOKEN=<your-personal-access-token>
```

### OAuth

Replace `<workspace-url>` with [your Azure Databricks workspace URL](<../05_Workspace_UI/workspace_details.md#workspace-url>). Then log in with the [Azure Databricks CLI](<../23_Developers/oauth_u2m/_index.md>) and export a short-lived OAuth token:

```bash
databricks auth login --host https://<workspace-url>
export DATABRICKS_TOKEN=$(databricks auth token --host https://<workspace-url> | jq -r .access_token)
```

## Pick a model

Azure Databricks provides ready-to-use models that you can [browse in the UI under the `system.ai` schema](<pretrained_models.md>), or see the complete list of supported models [here](<supported_models/_index.md>).

This quickstart uses `system.ai.gpt-5-2`. To query a different model, swap in its fully qualified name.

## Send your request

Replace `<workspace-url>` with [your Azure Databricks workspace URL](<../05_Workspace_UI/workspace_details.md#workspace-url>).

### Bash

```bash
curl https://<workspace-url>/ai-gateway/mlflow/v1/responses \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $DATABRICKS_TOKEN" \
  -d '{
    "model": "system.ai.gpt-5-2",
    "max_output_tokens": 256,
    "input": [
      {
        "role": "user",
        "content": [{"type": "input_text", "text": "Hello!"}]
      },
      {
        "role": "assistant",
        "content": [{"type": "output_text", "text": "Hello! How can I assist you today?"}]
      },
      {
        "role": "user",
        "content": [{"type": "input_text", "text": "What is Databricks?"}]
      }
    ]
  }'
```

### Python

```python
from openai import OpenAI
import os

client = OpenAI(
  api_key=os.environ.get("DATABRICKS_TOKEN"),
  base_url="https://<workspace-url>/ai-gateway/mlflow/v1",
)

response = client.responses.create(
  model="system.ai.gpt-5-2",
  max_output_tokens=256,
  input=[
    {"role": "user", "content": [{"type": "input_text", "text": "Hello!"}]},
    {"role": "assistant", "content": [{"type": "output_text", "text": "Hello! How can I assist you today?"}]},
    {"role": "user", "content": [{"type": "input_text", "text": "What is Databricks?"}]},
  ],
)

print(response.output)
```

### TypeScript

```typescript
import OpenAI from 'openai';

const client = new OpenAI({
  apiKey: process.env.DATABRICKS_TOKEN,
  baseURL: 'https://<workspace-url>/ai-gateway/mlflow/v1',
});

const response = await client.responses.create({
  model: 'system.ai.gpt-5-2',
  max_output_tokens: 256,
  input: [
    { role: 'user', content: [{ type: 'input_text', text: 'Hello!' }] },
    { role: 'assistant', content: [{ type: 'output_text', text: 'Hello! How can I assist you today?' }] },
    { role: 'user', content: [{ type: 'input_text', text: 'What is Databricks?' }] },
  ],
});

console.log(response.output);
```

## See your request

Open the model you queried (`system.ai.gpt-5-2`) in Catalog Explorer and select the **Metrics** tab to see the request you just sent in the usage history, along with its token usage and latency. See [Unity Gateway observability](<observability.md>).

## Next steps

- [Query foundation and embedding models](<query_model_services.md>)
- [Custom model services](<model_services/_index.md>)
- [Unity Gateway observability](<observability.md>)
