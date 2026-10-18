---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/overview"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/overview"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tracing overview

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/overview)

<!-- explainer:start -->
> **From Microsoft Learn** - Instrument your agent with MLflow Tracing: add one line, run your agent, and see a multi-step trace in the MLflow UI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/overview](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Tip

Using a coding agent? Paste this prompt:

```
Read the documentation at https://docs.databricks.com/aws/en/mlflow3/genai/tracing/overview and set up MLflow tracing for my agent.
```

Optionally, install [mlflow/skills](https://github.com/mlflow/skills) for a deeper integration with MLflow.

MLflow Tracing is the observability foundation for GenAI development on Azure Databricks. AI agents run complex, multi-step workflows that combine components such as LLMs, retrievers, tools, and sub-agents. Tracing records the inputs, outputs, latency, token usage, and cost of every intermediate step, mapping the full execution flow so you can see exactly how your agent behaves and identify causes for issues. Tracing is the foundational data layer for agent quality. Debugging, evaluation, and production monitoring all build on the evidence your traces capture.



Tracing lets you:

- Debug and understand your agent.
- Monitor performance and optimize cost.
- Monitor production agents.
- Evaluate and improve agent quality.
- Use natural language with Genie Code to analyze, debug, and explore trace data.

## Why MLflow Tracing on Azure Databricks

- **The same open-source MLflow, fully managed.** You use the standard MLflow SDK and OpenTelemetry — with no tracking server to run and no version to maintain yourself.
- **Unity Catalog-native storage and governance.** Store traces as Unity Catalog Delta tables with schema- and table-level access control, no per-experiment limit, and direct SQL access. See [Store OpenTelemetry traces in Unity Catalog](<trace_unity_catalog/_index.md>).
- **Natural-language analysis with Genie Code.** Ask questions of your trace data and explore failures without writing SQL.
- **One platform from development to production.** The same traces power debugging, evaluation, and production monitoring, and plug into the rest of the Lakehouse — AI/BI dashboards, alerts, and Lakeflow pipelines.

## Get your first trace

Install MLflow and the libraries for the example agent:

```python
%pip install --upgrade "mlflow[databricks]>=3.1.0" "langgraph" "langchain-openai"
dbutils.library.restartPython()
```

Set an `OPENAI_API_KEY` so the agent can call a model (or point the agent at [Databricks Foundation Model APIs](<../12_Unity_Gateway/foundation_model_apis.md>) to avoid an external key):

```python
import os

os.environ["OPENAI_API_KEY"] = "your-api-key"
```

Run this agent. Autologging captures a trace with a span for each step:

```python
import mlflow
from langchain_core.tools import tool
from langchain_openai import ChatOpenAI
from langgraph.prebuilt import create_react_agent

mlflow.langchain.autolog()  # LangGraph uses LangChain's autolog
mlflow.set_tracking_uri("databricks")
mlflow.set_experiment("/Shared/my-first-trace")

@tool
def get_weather(city: str):
    """Get weather for a city."""
    return f"It might be cloudy in {city}"

agent = create_react_agent(ChatOpenAI(model="gpt-4o-mini"), [get_weather])
agent.invoke({"messages": [("user", "What is the weather in SF?")]})
# Trace appears in the MLflow UI automatically
```

To view the trace:

1. In your workspace, go to **Experiments**.
2. Find the experiment — here, the one set by `mlflow.set_experiment("/Shared/my-first-trace")`.
3. Click the **Traces** tab to see the trace.
4. Open the trace to see the full span tree (agent → LLM call → tool call).



## Next steps

- [Automatic tracing and integrations](<automatic_tracing/_index.md>) — Trace 30+ frameworks with one line.
- [Manual and custom tracing](<manual_tracing/_index.md>) — Add custom spans when autolog doesn't cover your code.
- [Observe and find issues](<observe_with_traces.md>) — Explore your traces, find issues, and query trace data.
