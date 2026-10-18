---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/mistral"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/mistral"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tracing Mistral

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/mistral)

<!-- explainer:start -->
> **From Microsoft Learn** - Tracing Mistral
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/mistral](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/mistral); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

![Mistral tracing using autolog](<../_media/mistral_tracing_0d045b_46bde4.png>)

MLflow Tracing ensures observability for your interactions with Mistral AI models.
When Mistral auto-tracing is enabled by calling the [`mlflow.mistral.autolog`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.mistral.html#mlflow.mistral.autolog) function,
usage of the Mistral SDK will automatically record generated traces during interactive development.

Note that only synchronous calls to the Text Generation API are supported,
and that asynchronous API and streaming methods are not traced.

Note

The example below requires MLflow 3.14 or later because it stores traces in Unity Catalog.

## Prerequisites

Before running the examples below, make sure you have:

1. **Databricks credentials configured**: If running outside of Databricks, set your environment variables:

   ```bash
   export DATABRICKS_HOST="https://your-workspace.cloud.databricks.com"
   export DATABRICKS_TOKEN="your-personal-access-token"
   ```

   Tip

   If you're running inside a Databricks notebook, these are automatically set for you.
2. **Mistral API key**: Ensure your API key is configured. For production environments, use [AI Gateway or Databricks secrets](<integrations/03_Secure_API_Key_Management.md#secure-api-key-management>) instead of hardcoded values for secure API key management:

   ```bash
   export MISTRAL_API_KEY="your-mistral-api-key"
   ```

### Example Usage

Note

On serverless compute clusters, autologging for genAI tracing frameworks is not automatically enabled. You must explicitly enable autologging by calling the appropriate `mlflow.<library>.autolog()` function for the specific integrations you want to trace.

```python
import os

from mistralai import Mistral

import mlflow
from mlflow.entities.trace_location import UnityCatalog

# Turn on auto tracing for Mistral AI by calling mlflow.mistral.autolog()
mlflow.mistral.autolog()

# Set up MLflow tracking on Databricks
mlflow.set_tracking_uri("databricks")
mlflow.set_experiment(
    experiment_name="/Shared/mistral-demo",
    trace_location=UnityCatalog(
        catalog_name="<UC_CATALOG_NAME>",
        schema_name="<UC_SCHEMA_NAME>",
        table_prefix="<UC_TABLE_PREFIX>",
    ),
)

# Configure your API key.
client = Mistral(api_key=os.environ["MISTRAL_API_KEY"])

# Use the chat complete method to create new chat.
chat_response = client.chat.complete(
    model="mistral-small-latest",
    messages=[
        {
            "role": "user",
            "content": "Who is the best French painter? Answer in one short sentence.",
        },
    ],
)
print(chat_response.choices[0].message)
```

Warning

For production environments, use [AI Gateway or Databricks secrets](<integrations/03_Secure_API_Key_Management.md#secure-api-key-management>) instead of hardcoded values for secure API key management.

## Disable auto-tracing

Auto tracing for Mistral can be disabled globally by calling `mlflow.mistral.autolog(disable=True)` or `mlflow.autolog(disable=True)`.

## Additional resources

- [Understand tracing concepts](<overview.md>) - Learn how MLflow captures and organizes trace data
- [Debug and observe your app](<observe_with_traces.md>) - Use the Trace UI to analyze your Mistral application's behavior
- [Evaluate your app's quality](<evaluate_app/_index.md>) - Set up quality assessment for your Mistral-powered application
