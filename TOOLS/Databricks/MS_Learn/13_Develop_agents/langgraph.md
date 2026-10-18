---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/langgraph"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/langgraph"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tracing LangGraph

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/langgraph)

<!-- explainer:start -->
> **From Microsoft Learn** - Tracing LangGraph
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/langgraph](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/langgraph); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->



[LangGraph](https://www.langchain.com/langgraph) is an open-source library for building stateful, multi-actor applications with LLMs, used to create agent and multi-agent workflows.

[MLflow Tracing](<overview.md>) provides automatic tracing capability for LangGraph, as a extension of its LangChain integration. By enabling auto-tracing for LangChain by calling the [`mlflow.langchain.autolog`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.langchain.html#mlflow.langchain.autolog) function, MLflow will
automatically capture the graph execution into a trace and log it to the active MLflow Experiment.

```python
import mlflow

mlflow.langchain.autolog()
```

Note

On serverless compute clusters, autologging is not automatically enabled. You must explicitly call `mlflow.langchain.autolog()` to enable automatic tracing for this integration.

Warning

Do not use `@mlflow.trace` on individual nodes as a substitute for autolog. Applying `@mlflow.trace` to each node function separately, without calling `mlflow.langchain.autolog()`, creates one independent root trace per node instead of a single unified graph trace. Call `mlflow.langchain.autolog()` once before invoking the graph. To add custom child spans inside a node, see [Adding spans within a node or a tool](#child-spans-node-tool).

## Prerequisites

To use MLflow Tracing with LangGraph, you need to install MLflow and the relevant LangGraph and LangChain packages (e.g., `langgraph`, `langchain_core`, `langchain_openai`).

### Development

For development environments, install the full MLflow package with Databricks extras and LangGraph/LangChain packages:

```bash
pip install --upgrade "mlflow[databricks]>=3.14.0" langgraph langchain_core langchain_openai
# Add other langchain packages if needed by your graph
```

The full `mlflow[databricks]` package includes all features for local development and experimentation on Databricks.

### Production

For production deployments, install `mlflow-tracing` and LangGraph/LangChain packages:

```bash
pip install --upgrade mlflow-tracing langgraph langchain_core langchain_openai
# Add other langchain packages if needed by your graph
```

The `mlflow-tracing` package is optimized for production use.

Note

MLflow 3 is highly recommended for the best tracing experience with LangGraph, as it relies on the LangChain autologging integration.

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

### Usage

Running the following code will generate a trace for the graph as shown in the above video clip.

```python
from typing import Literal
import os
import mlflow
from mlflow.entities.trace_location import UnityCatalog

from langchain_core.messages import AIMessage, ToolCall
from langchain_core.outputs import ChatGeneration, ChatResult
from langchain_core.tools import tool
from langchain_openai import ChatOpenAI
from langgraph.prebuilt import create_react_agent

# Ensure your OPENAI_API_KEY (or other LLM provider keys) is set in your environment
# os.environ["OPENAI_API_KEY"] = "your-openai-api-key" # Uncomment and set if not globally configured

# Enabling tracing for LangGraph (LangChain)
mlflow.langchain.autolog()

# Set up MLflow tracking to Databricks
mlflow.set_tracking_uri("databricks")
mlflow.set_experiment(
    experiment_name="/Shared/langgraph-tracing-demo",
    trace_location=UnityCatalog(
        catalog_name="<UC_CATALOG_NAME>",
        schema_name="<UC_SCHEMA_NAME>",
        table_prefix="<UC_TABLE_PREFIX>",
    ),
)

@tool
def get_weather(city: Literal["nyc", "sf"]):
    """Use this to get weather information."""
    if city == "nyc":
        return "It might be cloudy in nyc"
    elif city == "sf":
        return "It's always sunny in sf"

llm = ChatOpenAI(model="gpt-4o-mini")
tools = [get_weather]
graph = create_react_agent(llm, tools)

# Invoke the graph
result = graph.invoke(
    {"messages": [{"role": "user", "content": "what is the weather in sf?"}]}
)
```

### Adding spans within a node or a tool

By combining auto-tracing with the [manual tracing APIs](<manual_tracing/_index.md>), you can add child spans inside a node or tool, to get more detailed insights for the step.

Let's take LangGraph's [Code Assistant](https://langchain-ai.github.io/langgraph/tutorials/code_assistant/langgraph_code_assistant/#graph) tutorial for example. The `check_code` node actually consists of two different validations for the generated code. You may want to add span for each validation to see which validation were executed. To do so, simply create manual spans inside the node function.

```python
def code_check(state: GraphState):
    # State
    messages = state["messages"]
    code_solution = state["generation"]
    iterations = state["iterations"]

    # Get solution components
    imports = code_solution.imports
    code = code_solution.code

    # Check imports
    try:
        # Create a child span manually with mlflow.start_span() API
        with mlflow.start_span(name="import_check", span_type=SpanType.TOOL) as span:
            span.set_inputs(imports)
            exec(imports)
            span.set_outputs("ok")
    except Exception as e:
        error_message = [("user", f"Your solution failed the import test: {e}")]
        messages += error_message
        return {
            "generation": code_solution,
            "messages": messages,
            "iterations": iterations,
            "error": "yes",
        }

    # Check execution
    try:
        code = imports + "\n" + code
        with mlflow.start_span(name="execution_check", span_type=SpanType.TOOL) as span:
            span.set_inputs(code)
            exec(code)
            span.set_outputs("ok")
    except Exception as e:
        error_message = [("user", f"Your solution failed the code execution test: {e}")]
        messages += error_message
        return {
            "generation": code_solution,
            "messages": messages,
            "iterations": iterations,
            "error": "yes",
        }

    # No errors
    return {
        "generation": code_solution,
        "messages": messages,
        "iterations": iterations,
        "error": "no",
    }
```

This way, the span for the `check_code` node will have child spans, which record whether the each validation fails or not, with their exception details.

![LangGraph Child Span](<../_media/langgraph_child_span_fab31d_8523ec.png>)

Warning

For production environments, use [AI Gateway or Databricks secrets](<integrations/03_Secure_API_Key_Management.md#secure-api-key-management>) instead of hardcoded values for secure API key management.

### Disable auto-tracing

Auto tracing for LangGraph can be disabled globally by calling `mlflow.langchain.autolog(disable=True)` or `mlflow.autolog(disable=True)`.
