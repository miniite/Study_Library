---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/groq"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/groq"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tracing Groq

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/groq)

<!-- explainer:start -->
> **From Microsoft Learn** - Tracing Groq
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/groq](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/groq); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

![Groq tracing using autolog](<../_media/groq_tracing_e1fa9f_8747f3.png>)

MLflow Tracing provides automatic tracing capability when using Groq.
When Groq auto-tracing is enabled by calling the [`mlflow.groq.autolog`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.groq.html#mlflow.groq.autolog) function,
usage of the Groq SDK will automatically record generated traces during interactive development.

Note

On serverless compute clusters, autologging is not automatically enabled. You must explicitly call `mlflow.groq.autolog()` to enable automatic tracing for this integration.

Note that only synchronous calls are supported, and that asynchronous API and streaming methods are not traced.

Note

The example below requires MLflow 3.14 or later because it stores traces in Unity Catalog.

### Example Usage

```python
import groq

import mlflow
from mlflow.entities.trace_location import UnityCatalog

# Turn on auto tracing for Groq by calling mlflow.groq.autolog()
mlflow.groq.autolog()

# Set up MLflow tracking on Databricks
mlflow.set_tracking_uri("databricks")
mlflow.set_experiment(
    experiment_name="/Shared/groq-demo",
    trace_location=UnityCatalog(
        catalog_name="<UC_CATALOG_NAME>",
        schema_name="<UC_SCHEMA_NAME>",
        table_prefix="<UC_TABLE_PREFIX>",
    ),
)

client = groq.Groq()

# Use the create method to create new message
message = client.chat.completions.create(
    model="llama-3.3-70b-versatile",
    messages=[
        {
            "role": "user",
            "content": "Explain the importance of low latency LLMs.",
        }
    ],
)

print(message.choices[0].message.content)
```

## Disable auto-tracing

Auto tracing for Groq can be disabled globally by calling `mlflow.groq.autolog(disable=True)` or `mlflow.autolog(disable=True)`.

## Additional resources

- [Understand tracing concepts](<overview.md>) - Learn how MLflow captures and organizes trace data
- [Debug and observe your app](<observe_with_traces.md>) - Use the Trace UI to analyze your Groq application's behavior
- [Evaluate your app's quality](<evaluate_app/_index.md>) - Set up quality assessment for your Groq-powered application
