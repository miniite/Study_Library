---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/manual_tracing/05_Combine_automatic_and_manual_traci"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/manual-tracing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manual and custom tracing - Combine automatic and manual tracing

[← Node.js / TypeScript](<04_Node_js_TypeScript.md>) · [Advanced: low-level client API →](<06_Advanced_low_level_client_API.md>) · section 5/9 of [Manual and custom tracing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - Instrument agents manually with @mlflow\.trace, mlflow\.start\_span, or the TypeScript SDK for precise control when automatic tracing needs supplementing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/manual-tracing](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/manual-tracing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Automatic tracing](<../automatic_tracing/_index.md>) and manual tracing compose. Enable `autolog()` for each framework your agent uses and MLflow captures those calls in one trace; add `@mlflow.trace` to group them under a single parent span or to instrument your own functions — pre/post-processing, business logic, routing — that autolog doesn't see.

### Trace multiple frameworks in one trace

Enable autolog for each framework and MLflow stitches their calls into a single cohesive trace. Use this when your agent combines direct LLM calls with an orchestration layer:

```python
import mlflow

mlflow.openai.autolog()
mlflow.langchain.autolog()

# All OpenAI and LangChain calls in the same execution appear in one trace
```

To group calls from multiple frameworks under a single parent span, wrap the workflow with `@mlflow.trace`:

```python
import mlflow
import openai
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate

mlflow.openai.autolog()
mlflow.langchain.autolog()

client = openai.OpenAI()

@mlflow.trace
def multi_provider_workflow(query: str):
    # Direct OpenAI call — auto-traced as a child span
    topics = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {"role": "system", "content": "Extract key topics from the query."},
            {"role": "user", "content": query},
        ],
    ).choices[0].message.content

    # LangChain chain — also auto-traced as a child span
    chain = ChatPromptTemplate.from_template(
        "Topics: {topics}\nRespond to: {query}"
    ) | ChatOpenAI(model="gpt-4o-mini")
    return chain.invoke({"topics": topics, "query": query})

multi_provider_workflow("Explain quantum computing")
```

### Add manual spans alongside autolog

Add `@mlflow.trace` to your own functions to capture logic that autolog doesn't cover. MLflow merges these spans with the auto-captured ones into a single trace:

```python
import mlflow
import openai

mlflow.openai.autolog()
client = openai.OpenAI()

@mlflow.trace
def run(question):
    messages = build_messages(question)
    response = client.chat.completions.create(  # auto-traced by autolog
        model="gpt-4o-mini", max_tokens=100, messages=messages,
    )
    return parse_response(response)

@mlflow.trace
def build_messages(question):
    return [
        {"role": "system", "content": "You are a helpful chatbot."},
        {"role": "user", "content": question},
    ]

@mlflow.trace
def parse_response(response):
    return response.choices[0].message.content

run("What is MLflow?")
```

This produces one trace: a `run` parent span with `build_messages` and `parse_response` children, plus the OpenAI span captured automatically.

![Mix of auto and manual tracing](<../../_media/tracing_auto_manual_mix_3e5a68_473a96.png>)

## Deploy outside Databricks

Tracing an agent deployed outside Databricks uses the same instrumentation. Set the following environment variables before starting the agent process, then instrument your code with any of the methods above:

```bash
export DATABRICKS_HOST="https://your-workspace.cloud.databricks.com"
export DATABRICKS_TOKEN="your-databricks-token"
export MLFLOW_TRACKING_URI=databricks
export MLFLOW_EXPERIMENT_NAME="/Shared/production-genai-agent"
```

For production deployments, prefer the lightweight `mlflow-tracing` package (`pip install mlflow-tracing`) over the full `mlflow[databricks]`. For Docker, Kubernetes, and UC storage setup, see [Trace agents deployed outside of Databricks](<../otel_export.md>).
