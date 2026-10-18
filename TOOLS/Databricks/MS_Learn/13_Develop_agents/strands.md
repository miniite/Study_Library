---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/strands"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/strands"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tracing Strands Agents SDK

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/strands)

<!-- explainer:start -->
> **From Microsoft Learn** - Tracing Strands Agents SDK
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/strands](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/strands); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Strands Agents SDK](https://github.com/awslabs/agents-strands) is an open-source SDK by AWS for creating autonomous agents that can interact with external tools and APIs.

[MLflow Tracing](<overview.md>) provides automatic tracing capability for Strands Agents SDK. By enabling auto tracing for Strands by calling the [`mlflow.strands.autolog`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.strands.html#mlflow.strands.autolog) function, MLflow will capture traces and log them to the active MLflow Experiment upon invocation of agents.

```python
import mlflow

mlflow.strands.autolog()
```

MLflow trace automatically captures the following information about Strands agent calls:

- Prompts and responses
- Latencies
- Agent metadata
- Token usage and cost
- Cache hit information
- Any exception if raised

Note

On serverless compute clusters, autologging is not automatically enabled. You must explicitly call `mlflow.strands.autolog()` to enable automatic tracing for this integration.

## Prerequisites

To use MLflow Tracing with Strands Agents SDK, you need to install MLflow, the Strands SDK, and the required dependencies.

### Development

For development environments, install the full MLflow package with Databricks extras and Strands packages:

```bash
pip install --upgrade "mlflow[databricks]>=3.14.0" strands strands-tools
```

The full `mlflow[databricks]` package includes all features for local development and experimentation on Databricks.

### Production

For production deployments, install `mlflow-tracing` and Strands packages:

```bash
pip install --upgrade mlflow-tracing strands strands-tools
```

The `mlflow-tracing` package is optimized for production use.

Note

MLflow 3 is highly recommended for the best tracing experience with Strands Agents SDK.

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

## Example Usage

The following example demonstrates how to use Strands Agents SDK with MLflow tracing. The agent uses the OpenAI model and has access to a calculator tool for performing arithmetic operations.

```python
import mlflow
from mlflow.entities.trace_location import UnityCatalog
import os

# Ensure your OPENAI_API_KEY is set in your environment
# os.environ["OPENAI_API_KEY"] = "your-openai-api-key" # Uncomment and set if not globally configured

# Enable auto tracing for Strands Agents SDK
mlflow.strands.autolog()

# Set up MLflow tracking to Databricks
mlflow.set_tracking_uri("databricks")
mlflow.set_experiment(
    experiment_name="/Shared/strands-agent-demo",
    trace_location=UnityCatalog(
        catalog_name="<UC_CATALOG_NAME>",
        schema_name="<UC_SCHEMA_NAME>",
        table_prefix="<UC_TABLE_PREFIX>",
    ),
)

from strands import Agent
from strands.models.openai import OpenAIModel
from strands_tools import calculator

# Configure the OpenAI model
model = OpenAIModel(
    client_args={"api_key": os.environ.get("OPENAI_API_KEY")},
    model_id="gpt-4o",
    params={
        "max_tokens": 2000,
        "temperature": 0.7,
    },
)

# Create an agent with the calculator tool
agent = Agent(model=model, tools=[calculator])

# Run the agent
response = agent("What is 2+2?")
print(response)
```

Warning

For production environments, use [AI Gateway or Databricks secrets](<integrations/03_Secure_API_Key_Management.md#secure-api-key-management>) instead of hardcoded values for secure API key management.

## Token Usage Tracking

MLflow automatically tracks token usage for Strands agents when using MLflow version 3.4.0 or later. Token usage information includes input tokens, output tokens, and total tokens consumed during agent execution.

```python
import mlflow

mlflow.strands.autolog()

from strands import Agent
from strands.models.openai import OpenAIModel
from strands_tools import calculator

model = OpenAIModel(
    client_args={"api_key": os.environ.get("OPENAI_API_KEY")},
    model_id="gpt-4o",
    params={
        "max_tokens": 2000,
        "temperature": 0.7,
    },
)

agent = Agent(model=model, tools=[calculator])

# Run the agent and retrieve trace information
with mlflow.start_span(name="strands_agent_run") as span:
    response = agent("Calculate the sum of 15 and 27")
    print(response)

# Token usage is automatically logged and visible in the MLflow UI
trace_info = mlflow.get_last_active_trace()
print(f"Trace ID: {trace_info.request_id}")
```

Token usage details are displayed in the MLflow tracing UI, allowing you to monitor and optimize your agent's performance and costs.

## Disable auto-tracing

Auto tracing for Strands Agents SDK can be disabled globally by calling `mlflow.strands.autolog(disable=True)` or `mlflow.autolog(disable=True)`.
