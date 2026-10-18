---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/llm_serving_intro"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/large-language-models/llm-serving-intro"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started querying LLMs on Databricks

**Learn page** · `get-started` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/llm-serving-intro)

<!-- explainer:start -->
> **From Microsoft Learn** - Get started querying LLMs on Databricks with system-provided model services in Unity Gateway. Send requests to system.ai foundation models with no setup.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/large-language-models/llm-serving-intro](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/llm-serving-intro); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Account admins can control access to this feature from the account console **Previews** page. See [Manage Azure Databricks previews](<../25_Administration/manage_previews.md>).

Query LLMs on Azure Databricks with [model services](<../12_Unity_Gateway/model_services/_index.md>) in [Unity Gateway](<../28_AI_governance/ai_gateway.md>).

The easiest way to get started is by querying a system-provided [model service](<../12_Unity_Gateway/model_services/_index.md>) in `system.ai`. System-provided model services are available to all account users by default, so you can start sending requests without any additional setup. See [Custom model services](<../12_Unity_Gateway/model_services/_index.md>).

You can also test out and chat with these models using the AI Playground. See [Chat with LLMs and prototype AI apps using AI Playground](<../13_Develop_agents/ai_playground.md>).

## Requirements

- A [Azure Databricks workspace](<../05_Workspace_UI/workspace.md>) in a [Unity Gateway supported region](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#model-serving-features-availability).
- A Databricks [personal access token](<../23_Developers/pat/_index.md>) to query model services using the OpenAI client.

Important

As a security best practice for production scenarios, Databricks recommends that you use [machine-to-machine OAuth tokens](<../23_Developers/oauth_m2m/_index.md>) for authentication during production.

For testing and development, Databricks recommends using a personal access token belonging to [service principals](<../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../25_Administration/manage_service_principals/_index.md>).

## Get started using model services

The following example is meant to be run in a Azure Databricks notebook. The code example queries the system-provided model service `system.ai.claude-sonnet-4-5`, served natively by Azure Databricks. For other available models, see [model services](<../12_Unity_Gateway/model_services/_index.md>).

In this example, you use the OpenAI client to query the model by populating the `model` field with the fully qualified name of the model service you want to query. Use your personal access token to populate the `DATABRICKS_TOKEN` and your [Databricks workspace instance](<../05_Workspace_UI/workspace_details.md#workspace-url>) to connect the OpenAI client to Databricks.

```python
from openai import OpenAI
import os

DATABRICKS_TOKEN = os.environ.get("DATABRICKS_TOKEN")

client = OpenAI(
  api_key=DATABRICKS_TOKEN, # your personal access token
  base_url="https://<workspace-url>/ai-gateway/mlflow/v1", # your Databricks workspace instance
)

chat_completion = client.chat.completions.create(
  messages=[
    {
      "role": "system",
      "content": "You are an AI assistant",
    },
    {
      "role": "user",
      "content": "What is a mixture of experts model?",
    }
  ],
  model="system.ai.claude-sonnet-4-5",
  max_tokens=256
)

print(chat_completion.choices[0].message.content)
```

Note

If you encounter the following message `ImportError: cannot import name 'OpenAI' from 'openai'`, upgrade your `openai` version using `!pip install -U openai`. After you install the package, run `dbutils.library.restartPython()`.

Expected output:

```bash
{
  "id": "xxxxxxxxxxxxx",
  "object": "chat.completion",
  "created": "xxxxxxxxx",
  "model": "system.ai.claude-sonnet-4-5",
  "choices": [
    {
      "index": 0,
      "message":
        {
          "role": "assistant",
          "content": "A Mixture of Experts (MoE) model is a machine learning technique that combines the predictions of multiple expert models to improve overall performance. Each expert model specializes in a specific subset of the data, and the MoE model uses a gating network to determine which expert to use for a given input."
        },
      "finish_reason": "stop"
    }
  ],
  "usage":
    {
      "prompt_tokens": 123,
      "completion_tokens": 23,
      "total_tokens": 146
    }
}
```

## Next steps

- Use the [AI playground](<../13_Develop_agents/ai_playground.md>) to try out different models in a familiar chat interface.
- [Query foundation and embedding models](<../12_Unity_Gateway/query_model_services.md>).
- [Discover and govern access to model services](<../12_Unity_Gateway/govern_model_services.md>).
- [Create a custom model service](<../12_Unity_Gateway/model_services/_index.md>) .
- [Explore methods to monitor model quality and endpoint health](<monitor_diagnose_endpoints.md>).
