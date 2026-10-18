---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/swarm"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/swarm"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tracing OpenAI Swarm

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/swarm)

<!-- explainer:start -->
> **From Microsoft Learn** - Tracing Swarm
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/swarm](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/swarm); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Warning

OpenAI Swarm integration has been deprecated because the library is being replaced by the
new [OpenAI Agents SDK](<openai_agent.md>). Please consider migrating to the new SDK for the latest features and support.

![OpenAI Tracing via autolog](<../_media/openai_swarm_tracing_3a4c73_3ebb82.png>)

[MLflow Tracing](<overview.md>) provides automatic tracing capability for [OpenAI Swarm](https://github.com/openai/swarm), a multi-agent framework developed by OpenAI. By enabling auto tracing
for OpenAI by calling the [`mlflow.openai.autolog`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.openai.html#mlflow.openai.autolog) function, MLflow will capture nested traces and log them to the active MLflow Experiment upon invocation of OpenAI SDK.

```python
import mlflow

mlflow.openai.autolog()
```

Note

On serverless compute clusters, autologging for genAI tracing frameworks is not automatically enabled. You must explicitly enable autologging by calling the appropriate `mlflow.<library>.autolog()` function for the specific integrations you want to trace.

In addition to the basic LLM call tracing for OpenAI, MLflow captures the intermediate steps that the Swarm agent operates and all tool-calling by the agent.

## Prerequisites

To use MLflow Tracing with OpenAI Swarm, you need to install MLflow, the OpenAI SDK, and the `openai-swarm` library.

### Development

For development environments, install the full MLflow package with Databricks extras, `openai`, and `openai-swarm`:

```bash
pip install --upgrade "mlflow[databricks]>=3.14.0" openai openai-swarm
```

The full `mlflow[databricks]` package includes all features for local development and experimentation on Databricks.

### Production

For production deployments, install `mlflow-tracing`, `openai`, and `openai-swarm`:

```bash
pip install --upgrade mlflow-tracing openai openai-swarm
```

The `mlflow-tracing` package is optimized for production use.

Note

MLflow 3 is highly recommended. Note that OpenAI Swarm itself has been deprecated in favor of the OpenAI Agents SDK.

Before running the examples, you'll need to configure your environment:

**For users outside Databricks notebooks**: Set your Databricks environment variables:

```bash
export DATABRICKS_HOST="https://your-workspace.cloud.databricks.com"
export DATABRICKS_TOKEN="your-personal-access-token"
```

**For users inside Databricks notebooks**: These credentials are automatically set for you.

**API Keys**: Ensure your OpenAI API key is configured. For production environments, use [AI Gateway or Databricks secrets](<integrations/03_Secure_API_Key_Management.md#secure-api-key-management>) instead of hardcoded values for secure API key management.

```bash
export OPENAI_API_KEY="your-openai-api-key"
```

### Basic Example

```python
import mlflow
from mlflow.entities.trace_location import UnityCatalog
from swarm import Swarm, Agent
import os

# Ensure your OPENAI_API_KEY is set in your environment
# os.environ["OPENAI_API_KEY"] = "your-openai-api-key" # Uncomment and set if not globally configured

# Calling the autolog API will enable trace logging by default.
mlflow.openai.autolog()

# Set up MLflow tracking to Databricks
mlflow.set_tracking_uri("databricks")
mlflow.set_experiment(
    experiment_name="/Shared/openai-swarm-demo",
    trace_location=UnityCatalog(
        catalog_name="<UC_CATALOG_NAME>",
        schema_name="<UC_SCHEMA_NAME>",
        table_prefix="<UC_TABLE_PREFIX>",
    ),
)

# Define a simple multi-agent workflow using OpenAI Swarm
client = Swarm()

def transfer_to_agent_b():
    return agent_b

agent_a = Agent(
    name="Agent A",
    instructions="You are a helpful agent.",
    functions=[transfer_to_agent_b],
)

agent_b = Agent(
    name="Agent B",
    instructions="Only speak in Haikus.",
)

response = client.run(
    agent=agent_a,
    messages=[{"role": "user", "content": "I want to talk to agent B."}],
)
```

Warning

For production environments, use [AI Gateway or Databricks secrets](<integrations/03_Secure_API_Key_Management.md#secure-api-key-management>) instead of hardcoded values for secure API key management.

### Disable auto-tracing

Auto tracing for OpenAI Swarm can be disabled globally by calling `mlflow.openai.autolog(disable=True)` or `mlflow.autolog(disable=True)`.

## Additional resources

- [Understand tracing concepts](<overview.md>) - Learn how MLflow captures and organizes multi-agent trace data
- [Debug and observe your app](<observe_with_traces.md>) - Use the Trace UI to analyze your multi-agent application's behavior
- [Evaluate your app's quality](<evaluate_app/_index.md>) - Set up quality assessment for your agent-based application
