---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/semantic_kernel"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/semantic-kernel"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tracing Semantic Kernel

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/semantic-kernel)

<!-- explainer:start -->
> **From Microsoft Learn** - Automatically trace Semantic Kernel prompts, functions, plugins, and model calls using MLflow.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/semantic-kernel](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/semantic-kernel); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Semantic Kernel](https://learn.microsoft.com/en-us/semantic-kernel/overview/) is a lightweight, open source SDK that acts as AI middleware for C#, Python, and Java. It abstracts model interactions and composes prompts, functions, and plugins across providers.

[MLflow Tracing](<overview.md>) integrates with Semantic Kernel to automatically instrument kernel callbacks and capture comprehensive execution traces. No changes to your app logic are required—enable it with [`mlflow.semantic_kernel.autolog`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.semantic_kernel.html#mlflow.semantic_kernel.autolog).

The integration provides a complete view of:

- Prompts and completion responses
- Chat history and messages
- Latencies
- Model name and provider
- Kernel functions and plugins
- Template variables and arguments
- Token usage information
- Any exceptions if raised

Note

Streaming is not currently traced.

## Prerequisites

To use MLflow Tracing with Semantic Kernel, you need to install MLflow and the relevant Semantic Kernel packages.

### Development

For development environments, install the full MLflow package with Databricks extras and Semantic Kernel:

```bash
pip install --upgrade "mlflow[databricks]>=3.1" semantic_kernel openai
```

The full `mlflow[databricks]` package includes all features for local development and experimentation on Databricks.

### Production

For production deployments, install `mlflow-tracing` and Semantic Kernel:

```bash
pip install --upgrade mlflow-tracing semantic_kernel openai
```

The `mlflow-tracing` package is optimized for production use.

Note

MLflow 3 is recommended for the best tracing experience.

Before running the examples, you'll need to configure your environment:

**For users outside Databricks notebooks**: Set your Databricks environment variables:

```bash
export DATABRICKS_HOST="https://your-workspace.cloud.databricks.com"
export DATABRICKS_TOKEN="your-personal-access-token"
```

**For users inside Databricks notebooks**: These credentials are automatically set for you.

**API Keys**: Ensure your LLM provider API keys are configured. For production environments, use [AI Gateway or Databricks secrets](<integrations/03_Secure_API_Key_Management.md#secure-api-key-management>) instead of hardcoded values for secure API key management.

```bash
export OPENAI_API_KEY="your-openai-api-key"
# Add other provider keys as needed
```

## Example usage

Semantic Kernel primarily uses async patterns. In notebooks, you can `await` directly; in scripts, wrap with `asyncio.run()`.

```python
import mlflow

mlflow.semantic_kernel.autolog()
```

Note

On serverless compute clusters, autologging for genAI tracing frameworks is not automatically enabled. You must explicitly enable autologging by calling the appropriate `mlflow.<library>.autolog()` function for the specific integrations you want to trace.

```python
import openai
from semantic_kernel import Kernel
from semantic_kernel.connectors.ai.open_ai import OpenAIChatCompletion

openai_client = openai.AsyncOpenAI()

kernel = Kernel()
kernel.add_service(
    OpenAIChatCompletion(
        service_id="chat-gpt",
        ai_model_id="gpt-4o-mini",
        async_client=openai_client,
    )
)

answer = await kernel.invoke_prompt("Is sushi the best food ever?")
print("AI says:", answer)
```

## Token usage tracking

MLflow 3.2.0+ records token usage per LLM call and aggregates totals in the trace info.

```python
import mlflow

last_trace_id = mlflow.get_last_active_trace_id()
trace = mlflow.get_trace(trace_id=last_trace_id)

print(trace.info.token_usage)
for span in trace.data.spans:
    usage = span.get_attribute("mlflow.chat.tokenUsage")
    if usage:
        print(span.name, usage)
```

## Disable auto-tracing

Disable Semantic Kernel auto-tracing with [`mlflow.semantic_kernel.autolog(disable=True)`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.semantic_kernel.html#mlflow.semantic_kernel.autolog) or disable all with [`mlflow.autolog(disable=True)`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.autolog).
