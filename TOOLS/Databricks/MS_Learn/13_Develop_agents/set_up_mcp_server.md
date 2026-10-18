---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/set_up_mcp_server"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/recipes/set-up-mcp-server"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up the MLflow MCP server

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/recipes/set-up-mcp-server)

<!-- explainer:start -->
> **From Microsoft Learn** - Set up the MLflow MCP server so coding agents like Claude Code, Cursor, VS Code, and OpenCode can query your traces and experiments directly from your IDE.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/recipes/set-up-mcp-server](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/recipes/set-up-mcp-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The MLflow MCP (Model Context Protocol) server gives your coding agent live access to your traces and experiments. Once configured, you can ask your agent to search for traces with errors, inspect a specific trace, or log feedback — all from your IDE, without opening the Azure Databricks UI.

Note

To also give your coding agent knowledge of MLflow's APIs so it generates accurate code, [set up a coding agent](<set_up_coding_agent.md>) with the MLflow skills.

## Prerequisites

- An MCP-compatible coding agent: Claude Code, Cursor, VS Code, or OpenCode
- MLflow 3.5.1 or later with the `databricks` and `mcp` extras:

  ```bash
  pip install 'mlflow[databricks,mcp]>=3.5.1'
  ```

## Configure your MCP client

Add the MLflow MCP server to your client's configuration file. Replace `<your-workspace-url>` with your Azure Databricks workspace URL (for example, `https://your-workspace.cloud.databricks.com`) and `<your-token>` with a personal access token.

### Claude Code

Add to `.mcp.json` in your project root:

```json
{
  "mcpServers": {
    "mlflow-mcp": {
      "command": "uv",
      "args": ["run", "--with", "mlflow[databricks,mcp]>=3.5.1", "mlflow", "mcp", "run"],
      "env": {
        "MLFLOW_TRACKING_URI": "databricks",
        "DATABRICKS_HOST": "<your-workspace-url>",
        "DATABRICKS_TOKEN": "<your-token>"
      }
    }
  }
}
```

For details, see [Claude Code MCP configuration](https://docs.claude.com/en/docs/claude-code/mcp).

### Cursor

Add to `.cursor/mcp.json` in your project:

```json
{
  "mcpServers": {
    "mlflow-mcp": {
      "command": "uv",
      "args": ["run", "--with", "mlflow[databricks,mcp]>=3.5.1", "mlflow", "mcp", "run"],
      "env": {
        "MLFLOW_TRACKING_URI": "databricks",
        "DATABRICKS_HOST": "<your-workspace-url>",
        "DATABRICKS_TOKEN": "<your-token>"
      }
    }
  }
}
```

### VS Code

Add to `.vscode/mcp.json` in your project:

```json
{
  "servers": {
    "mlflow-mcp": {
      "command": "uv",
      "args": ["run", "--with", "mlflow[databricks,mcp]>=3.5.1", "mlflow", "mcp", "run"],
      "env": {
        "MLFLOW_TRACKING_URI": "databricks",
        "DATABRICKS_HOST": "<your-workspace-url>",
        "DATABRICKS_TOKEN": "<your-token>"
      }
    }
  }
}
```

### OpenCode

Add the MLflow MCP server under the `mcp` key of your `opencode.json` (project root or `~/.config/opencode/opencode.json`):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "mlflow-mcp": {
      "type": "local",
      "command": ["uv", "run", "--with", "mlflow[databricks,mcp]>=3.5.1", "mlflow", "mcp", "run"],
      "environment": {
        "MLFLOW_TRACKING_URI": "databricks",
        "DATABRICKS_HOST": "<your-workspace-url>",
        "DATABRICKS_TOKEN": "<your-token>"
      }
    }
  }
}
```

For details, see [OpenCode MCP servers](https://opencode.ai/docs/mcp-servers/).

## What your coding agent can do

After configuration, ask your agent to:

- "Search for traces with errors from the last hour"
- "Show me the most recent traces from experiment 12345"
- "Get details for trace ID tr-abc123"
- "Add a rating of 5 to trace tr-abc123"

For the full list of available operations, see the [MLflow MCP server documentation](https://mlflow.org/docs/latest/genai/mcp/).

## Next steps

- [Set up a coding agent](<set_up_coding_agent.md>) — Install MLflow skills for your coding agent
- [Tracing overview](<overview.md>) — Instrument your agent
