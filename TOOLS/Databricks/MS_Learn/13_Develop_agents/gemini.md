---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/gemini"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/gemini"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tracing Gemini

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/gemini)

<!-- explainer:start -->
> **From Microsoft Learn** - Tracing Gemini
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/gemini](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/gemini); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

![OpenAI Tracing using autolog](<../_media/gemini_tracing_ca5770_725fbe.png>)

[MLflow Tracing](<overview.md>) provides automatic tracing capability for Google Gemini. By enabling auto tracing
for Gemini by calling the [`mlflow.gemini.autolog`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.gemini.html#mlflow.gemini.autolog) function, MLflow will capture nested traces and log them to the active MLflow Experiment upon invocation of Gemini Python SDK.

```python
import mlflow

mlflow.gemini.autolog()
```

MLflow trace automatically captures the following information about Gemini calls:

- Prompts and completion responses
- Latencies
- Model name
- Additional metadata such as `temperature`, `max_tokens`, if specified.
- Function calling if returned in the response
- Any exception if raised

Note

On serverless compute clusters, autologging is not automatically enabled. You must explicitly call `mlflow.gemini.autolog()` to enable automatic tracing for this integration.

Note

Currently, MLflow Gemini integration only supports tracing of synchronous calls for text interactions. Async APIs are not traced and full inputs may not be recorded for multi-modal inputs.

Note

The example below requires MLflow 3.14 or later because it stores traces in Unity Catalog.

### Basic Example

```python
import mlflow
from mlflow.entities.trace_location import UnityCatalog
import google.genai as genai
import os

# Turn on auto tracing for Gemini
mlflow.gemini.autolog()

# Set up MLflow tracking on Databricks
mlflow.set_tracking_uri("databricks")
mlflow.set_experiment(
    experiment_name="/Shared/gemini-demo",
    trace_location=UnityCatalog(
        catalog_name="<UC_CATALOG_NAME>",
        schema_name="<UC_SCHEMA_NAME>",
        table_prefix="<UC_TABLE_PREFIX>",
    ),
)

# Configure the SDK with your API key.
client = genai.Client(api_key=os.environ["GEMINI_API_KEY"])

# Use the generate_content method to generate responses to your prompts.
response = client.models.generate_content(
    model="gemini-1.5-flash", contents="The opposite of hot is"
)
```

### Multi-turn chat interactions

MLflow support tracing multi-turn conversations with Gemini:

```
import mlflow

mlflow.gemini.autolog()

chat = client.chats.create(model='gemini-1.5-flash')
response = chat.send_message("In one sentence, explain how a computer works to a young child.")
print(response.text)
response = chat.send_message("Okay, how about a more detailed explanation to a high schooler?")
print(response.text)
```

### Embeddings

MLflow Tracing for Gemini SDK supports embeddings API:

```python
result = client.models.embed_content(model="text-embedding-004", contents="Hello world")
```

### Disable auto-tracing

Auto tracing for Gemini can be disabled globally by calling `mlflow.gemini.autolog(disable=True)` or `mlflow.autolog(disable=True)`.

## Additional resources

- [Understand tracing concepts](<overview.md>) - Learn how MLflow captures and organizes trace data
- [Debug and observe your app](<observe_with_traces.md>) - Use the Trace UI to analyze your Gemini application's behavior
- [Evaluate your app's quality](<evaluate_app/_index.md>) - Set up quality assessment for your Gemini-powered application
