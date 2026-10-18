---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/claude_code"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/claude-code"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tracing Claude Code

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/claude-code)

<!-- explainer:start -->
> **From Microsoft Learn** - Trace Claude Code conversations with automatic capture of prompts, responses, tool usage, and session metadata
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/claude-code](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/claude-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[MLflow Tracing](<overview.md>) automatically traces Claude Code conversations and agents authored using Claude Agent SDK, capturing user prompts, AI responses, tool usage, timing, and session metadata.

MLflow supports two approaches for Claude Code tracing:

- **CLI tracing**: Configure tracing through the MLflow CLI to automatically trace interactive Claude Code sessions (MLflow 3.14+)
- **SDK tracing**: Enable tracing programmatically for Python applications using the Claude Agent SDK (MLflow 3.14+)

## Requirements

### SDK tracing

Claude Agent SDK tracing requires:

- [Claude Agent SDK](https://docs.claude.com/en/api/agent-sdk/overview) 0.1.0 or later
- MLflow 3.14 or later with Databricks extras

```bash
pip install --upgrade "mlflow[databricks]>=3.14.0" "claude-agent-sdk>=0.1.0"
```

### CLI tracing

Claude Code CLI tracing requires:

- [Claude Code CLI](https://claude.com/product/claude-code) installed and available on your `PATH` as `claude`
- MLflow 3.14 or later with Databricks extras

```bash
pip install --upgrade "mlflow[databricks]>=3.14.0"
```

## Trace Claude Code to Databricks

### SDK tracing

1. Set Databricks and Anthropic environment variables:

   ```bash
   export DATABRICKS_HOST="https://your-workspace.cloud.databricks.com"
   export DATABRICKS_TOKEN="your-personal-access-token"
   export ANTHROPIC_API_KEY="your-anthropic-api-key"
   ```

   For production environments, use [AI Gateway or Databricks secrets](<integrations/03_Secure_API_Key_Management.md#secure-api-key-management>) for secure API key management.
2. Enable autologging for Claude Agent SDK to trace all Claude Agent SDK interactions:

   Note

   MLflow does not support tracing direct calls to `query`. MLflow only supports tracing interactions that use `ClaudeSDKClient`.

   ```python
   import asyncio
   import mlflow.anthropic
   from mlflow.entities.trace_location import UnityCatalog
   from claude_agent_sdk import ClaudeSDKClient

   # Enable autologging
   mlflow.anthropic.autolog()

   # Optionally configure MLflow experiment
   mlflow.set_tracking_uri("databricks")
   mlflow.set_experiment(
      experiment_name="my_claude_app",
      trace_location=UnityCatalog(
         catalog_name="<UC_CATALOG_NAME>",
         schema_name="<UC_SCHEMA_NAME>",
         table_prefix="<UC_TABLE_PREFIX>",
      ),
   )

   async def main():
      async with ClaudeSDKClient() as client:
         await client.query("What is the capital of France?")

         async for message in client.receive_response():
               print(message)

   if __name__ == "__main__":
      asyncio.run(main())
   ```

   To disable autologging, call `mlflow.anthropic.autolog(disable=True)`.
3. View your traces in the [MLflow experiment UI](<observe_with_traces.md>) in your Databricks workspace.

### CLI tracing

1. Run `mlflow autolog claude` to install the MLflow Claude Code plugin and write MLflow configuration into `.claude/settings.json`:

   ```bash
   # Set up tracing in the current directory, targeting Databricks
   mlflow autolog claude -u databricks -e <experiment-id>

   # Or target a different project directory
   mlflow autolog claude -d ~/my-project -u databricks -e <experiment-id>

   # Specify an experiment by name instead of ID
   mlflow autolog claude -u databricks -n "/Users/your-email@company.com/my-claude-traces"
   ```

   The command installs the `mlflow-tracing` Claude Code plugin and writes the MLflow environment variables (`MLFLOW_CLAUDE_TRACING_ENABLED`, `MLFLOW_TRACKING_URI`, `MLFLOW_EXPERIMENT_ID`) into the `env` block of `.claude/settings.json`. The plugin captures traces automatically. You do not have to configure hooks manually.

   Note

   To check the current status, run `mlflow autolog claude --status`. To disable tracing, run `mlflow autolog claude --disable`. To write the configuration to `.claude/settings.local.json` instead of the shared `settings.json`, add the `--local` flag.
2. Add Databricks credentials. The Claude Code plugin reads `DATABRICKS_HOST` and `DATABRICKS_TOKEN` from the shell environment, `.claude/settings.local.json`, or `.claude/settings.json` (in that precedence order). Add them to the `env` block of `.claude/settings.json` if you don't already export them in your shell:

   ```json
   {
     "env": {
       "MLFLOW_CLAUDE_TRACING_ENABLED": "true",
       "MLFLOW_TRACKING_URI": "databricks",
       "MLFLOW_EXPERIMENT_ID": "123456789",
       "DATABRICKS_HOST": "https://your-workspace.cloud.databricks.com",
       "DATABRICKS_TOKEN": "your-databricks-token"
     }
   }
   ```

   Replace `your-workspace.cloud.databricks.com` with your Databricks workspace URL and `your-databricks-token` with your [personal access token](<../23_Developers/pat/_index.md>).
3. Go to your project directory and use Claude Code normally. Your conversations are automatically traced to Databricks:

   ```bash
   cd ~/my-project
   claude "help me refactor this Python function to be more efficient"
   ```
4. View your traces in the [MLflow experiment UI](<observe_with_traces.md>) in your Databricks workspace.

## Advanced: SDK tracing with evaluation

You can use SDK tracing with [MLflow's GenAI evaluation framework](<eval_harness/_index.md>):

```python
import asyncio
import os
import pandas as pd
from claude_agent_sdk import ClaudeSDKClient

import mlflow.anthropic
from mlflow.entities.trace_location import UnityCatalog
from mlflow.genai import evaluate, scorer
from mlflow.genai.judges import make_judge

os.environ["MLFLOW_TRACING_SQL_WAREHOUSE_ID"] = "<SQL_WAREHOUSE_ID>"

mlflow.anthropic.autolog()

async def run_agent(query: str) -> str:
   """Run Claude Agent SDK and return response"""
   async with ClaudeSDKClient() as client:
      await client.query(query)

      response_text = ""
      async for message in client.receive_response():
            response_text += str(message) + "\n\n"

      return response_text

def predict_fn(query: str) -> str:
   """Synchronous wrapper for evaluation"""
   return asyncio.run(run_agent(query))

relevance = make_judge(
   name="relevance",
   instructions=(
      "Evaluate if the response in {{ outputs }} is relevant to "
      "the question in {{ inputs }}. Return either 'pass' or 'fail'."
   ),
   model="openai:/gpt-4o",
)

# Create evaluation dataset
eval_data = pd.DataFrame(
   [
      {"inputs": {"query": "What is machine learning?"}},
      {"inputs": {"query": "Explain neural networks"}},
   ]
)

# Run evaluation with automatic tracing
mlflow.set_tracking_uri("databricks")
mlflow.set_experiment(
    experiment_name="claude_evaluation",
    trace_location=UnityCatalog(
        catalog_name="<UC_CATALOG_NAME>",
        schema_name="<UC_SCHEMA_NAME>",
        table_prefix="<UC_TABLE_PREFIX>",
    ),
)
evaluate(data=eval_data, predict_fn=predict_fn, scorers=[relevance])
```

## Troubleshooting

### SDK tracing

**Missing traces:**

- Verify `mlflow.anthropic.autolog()` is called before creating the `ClaudeSDKClient`
- Check that the environment variables (`DATABRICKS_HOST`, `DATABRICKS_TOKEN`) are set correctly
- Verify your Databricks token has not expired

### CLI tracing

Verify that CLI tracing is enabled for your project:

```bash
mlflow autolog claude --status
```

This displays the current tracing configuration and whether it's active for the Claude Code CLI.

**Tracing not working:**

- Verify you're in the configured directory
- Check that `.claude/settings.json` exists and contains the `MLFLOW_CLAUDE_TRACING_ENABLED`, `MLFLOW_TRACKING_URI`, and `MLFLOW_EXPERIMENT_ID` keys in the `env` block
- Confirm the `mlflow-tracing` plugin is installed: `claude plugin list`
- Review logs in `.claude/mlflow/claude_tracing.log`

**Missing traces:**

- Check that `MLFLOW_CLAUDE_TRACING_ENABLED` is `true` in your configuration
- Verify the tracking URI is accessible
- Review logs in `.claude/mlflow/claude_tracing.log`

**Databricks connection issues:**

- Verify that `MLFLOW_TRACKING_URI`, `DATABRICKS_HOST`, and `DATABRICKS_TOKEN` are set, either in your shell environment or in the `env` block of `.claude/settings.json` (or `.claude/settings.local.json`)
- Check that your Databricks token has not expired
- Verify your workspace URL is correct (for example, `https://your-workspace.cloud.databricks.com`)
