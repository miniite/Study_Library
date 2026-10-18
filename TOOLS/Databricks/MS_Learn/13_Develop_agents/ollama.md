---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/ollama"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/ollama"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tracing Ollama

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/ollama)

<!-- explainer:start -->
> **From Microsoft Learn** - Tracing Ollama
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/ollama](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/ollama); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

![Ollama Tracing via autolog](<../_media/ollama_tracing_a0253b_f6142d.png>)

[Ollama](https://ollama.com/) is an open-source platform that enables users to run large language models (LLMs) locally on their devices, such as Llama 3.2, Gemma 2, Mistral, Code Llama, and more.

Since the local LLM endpoint served by Ollama is compatible with the OpenAI API, you can query it via OpenAI SDK and enable tracing for Ollama with [`mlflow.openai.autolog()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.openai.html#mlflow.openai.autolog). Any LLM interactions via Ollama will be recorded to the active MLflow Experiment.

```python
import mlflow

mlflow.openai.autolog()
```

Note

On serverless compute clusters, autologging for genAI tracing frameworks is not automatically enabled. You must explicitly enable autologging by calling the appropriate `mlflow.<library>.autolog()` function for the specific integrations you want to trace.

Note

The example below requires MLflow 3.14 or later because it stores traces in Unity Catalog.

### Example Usage

1. Run the Ollama server with the desired LLM model.

```bash
ollama run llama3.2:1b
```

2. Enable auto-tracing for OpenAI SDK.

```
import mlflow
from mlflow.entities.trace_location import UnityCatalog

# Enable auto-tracing for OpenAI
mlflow.openai.autolog()

# Set up MLflow tracking on Databricks
mlflow.set_tracking_uri("databricks")
mlflow.set_experiment(
    experiment_name="/Shared/ollama-demo",
    trace_location=UnityCatalog(
        catalog_name="<UC_CATALOG_NAME>",
        schema_name="<UC_SCHEMA_NAME>",
        table_prefix="<UC_TABLE_PREFIX>",
    ),
)
```

3. Query the LLM and see the traces in the MLflow UI.

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:11434/v1",  # The local Ollama REST endpoint
    api_key="dummy",  # Required to instantiate OpenAI client, it can be a random string
)

response = client.chat.completions.create(
    model="llama3.2:1b",
    messages=[
        {"role": "system", "content": "You are a science teacher."},
        {"role": "user", "content": "Why is the sky blue?"},
    ],
)
```

### Disable auto-tracing

Auto tracing for Ollama can be disabled globally by calling `mlflow.openai.autolog(disable=True)` or `mlflow.autolog(disable=True)`.

## Additional resources

- [Understand tracing concepts](<overview.md>) - Learn how MLflow captures and organizes trace data
- [Debug and observe your app](<observe_with_traces.md>) - Use the Trace UI to analyze your locally-run Ollama models
- [Evaluate your app's quality](<evaluate_app/_index.md>) - Set up quality assessment for your Ollama-powered application
