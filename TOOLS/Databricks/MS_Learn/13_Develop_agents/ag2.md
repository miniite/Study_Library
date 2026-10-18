---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/ag2"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/ag2"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tracing AG2

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/ag2)

<!-- explainer:start -->
> **From Microsoft Learn** - Automatically trace AG2 multiagent runs using MLflow
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/ag2](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/ag2); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[MLflow Tracing](<overview.md>) integrates with [AG2](https://github.com/ag2ai/ag2) (formerly AutoGen 0.2) to capture unified traces of multiagent conversations and workflows. The integration automatically instruments agent loops and tool execution—just call [`mlflow.ag2.autolog`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.ag2.html#mlflow.ag2.autolog).

```python
import mlflow

mlflow.ag2.autolog()
```

Note

On serverless compute clusters, autologging is not automatically enabled. You must explicitly call `mlflow.ag2.autolog()` to enable automatic tracing for this integration.

The integration provides comprehensive visibility into:

- Which agent is called at different turns
- Messages passed between agents
- LLM and tool calls made by each agent, organized per an agent and a turn
- Latencies
- Any exception if raised

## Prerequisites

To use MLflow Tracing with AG2, you need to install MLflow and the relevant AG2 (AutoGen) packages.

### Development

For development environments, install the full MLflow package with Databricks extras and AutoGen:

```bash
pip install --upgrade "mlflow[databricks]>=3.14.0" pyautogen
```

The full `mlflow[databricks]` package includes all features for local development and experimentation on Databricks.

### Production

For production deployments, install `mlflow-tracing` and AutoGen:

```bash
pip install --upgrade mlflow-tracing pyautogen
```

The `mlflow-tracing` package is optimized for production use.

Note

MLflow 3 is recommended for the best tracing experience with AG2.

Before running the examples, you'll need to configure your environment:

**For users outside Databricks notebooks**: Set your Databricks environment variables:

```bash
export DATABRICKS_HOST="https://your-workspace.cloud.databricks.com"
export DATABRICKS_TOKEN="your-personal-access-token"
```

**For users inside Databricks notebooks**: These credentials are automatically set for you.

## Basic example

```python
import os
from typing import Annotated, Literal

from autogen import ConversableAgent
import mlflow
from mlflow.entities.trace_location import UnityCatalog

# Enable auto-tracing for AG2
mlflow.ag2.autolog()

# Track to Databricks (optional if already configured)
mlflow.set_tracking_uri("databricks")
mlflow.set_experiment(
    experiment_name="/Shared/ag2-tracing-demo",
    trace_location=UnityCatalog(
        catalog_name="<UC_CATALOG_NAME>",
        schema_name="<UC_SCHEMA_NAME>",
        table_prefix="<UC_TABLE_PREFIX>",
    ),
)

# Define a simple multi-agent workflow using AG2 (AutoGen 0.2)
config_list = [
    {
        "model": "gpt-4o-mini",
        # Requires OPENAI_API_KEY in env for this example
        "api_key": os.environ.get("OPENAI_API_KEY"),
    }
]

Operator = Literal["+", "-", "*", "/"]

def calculator(a: int, b: int, operator: Annotated[Operator, "operator"]) -> int:
    if operator == "+":
        return a + b
    elif operator == "-":
        return a - b
    elif operator == "*":
        return a * b
    elif operator == "/":
        return int(a / b)
    else:
        raise ValueError("Invalid operator")

assistant = ConversableAgent(
    name="Assistant",
    system_message=(
        "You are a helpful AI assistant. You can help with simple calculations. "
        "Return 'TERMINATE' when the task is done."
    ),
    llm_config={"config_list": config_list},
)

user_proxy = ConversableAgent(
    name="Tool Agent",
    llm_config=False,
    is_termination_msg=lambda msg: msg.get("content") is not None and "TERMINATE" in msg["content"],
    human_input_mode="NEVER",
)

assistant.register_for_llm(name="calculator", description="A simple calculator")(calculator)
user_proxy.register_for_execution(name="calculator")(calculator)

response = user_proxy.initiate_chat(
    assistant, message="What is (44231 + 13312 / (230 - 20)) * 4?"
)
```

## Track token usage

MLflow 3.2.0+ supports token usage tracking for AG2. Per‑call usage is recorded in the `mlflow.chat.tokenUsage` span attribute; total usage appears in the trace info.

```python
import os
import mlflow

os.environ["MLFLOW_TRACING_SQL_WAREHOUSE_ID"] = "<SQL_WAREHOUSE_ID>"

last_trace_id = mlflow.get_last_active_trace_id()
trace = mlflow.get_trace(trace_id=last_trace_id)

total = trace.info.token_usage
print("Input:", total["input_tokens"], "Output:", total["output_tokens"], "Total:", total["total_tokens"])

for span in trace.data.spans:
    usage = span.get_attribute("mlflow.chat.tokenUsage")
    if usage:
        print(span.name, usage)
```

## Disable auto-tracing

Disable AG2 auto-tracing with [`mlflow.ag2.autolog(disable=True)`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.ag2.html#mlflow.ag2.autolog) or disable all autologging with [`mlflow.autolog(disable=True)`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.autolog).
