---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/mlflow_mcp"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/mlflow-mcp"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MLflow MCP server

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/mlflow-mcp)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the MLflow MCP server to interact with traces from agents and coding assistants.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/mlflow-mcp](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/mlflow-mcp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The MLflow MCP (Model Context Protocol) server enables agents and coding assistants to interact with your traces programmatically.

The MLflow MCP server exposes all MLflow trace management operations through the MCP protocol, allowing AI assistants to:

- Search and retrieve trace data
- Analyze trace performance and behavior
- Log feedback and assessments
- Manage trace tags and metadata
- Delete traces and assessments

For complete documentation on the MLflow MCP server, including installation, configuration, and available tools, see the [open source MLflow MCP server documentation](https://mlflow.org/docs/latest/genai/mcp/).

## Prerequisites

- An MCP-compatible client such as VS Code, Cursor, or Claude.
- MLflow Python library version 3.5.1 or later with the `databricks` and `mcp` extras. The `mcp` extra provides the MCP server dependencies, and the `databricks` extra provides Azure Databricks authentication and connectivity:

  ```bash
  pip install 'mlflow[databricks,mcp]>=3.5.1'
  ```

## Configure for Azure Databricks

To use the MLflow MCP server with traces stored in Azure Databricks, configure your MCP client with the following settings:

### VS Code

Add this configuration to `.vscode/mcp.json` in your project:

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

### Cursor

Add this configuration to `.cursor/mcp.json` in your project:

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

### Claude Desktop

Add this configuration to your Claude Desktop settings file:

- **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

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

Replace `<your-workspace-url>` with your Azure Databricks workspace URL (for example, `https://your-workspace.cloud.databricks.com`) and `<your-token>` with your personal access token.

## Use the MLflow Tracing MCP server

After configuring the MCP server, your AI assistant can interact with traces stored in Azure Databricks. For example, you can ask your assistant to:

- "Search for traces from experiment ID 12345"
- "Show me the most recent traces with errors"
- "Get trace details for trace ID tr-abc123"
- "Add feedback to trace tr-abc123 with a rating of 5"

See the [open source MLflow MCP server documentation](https://mlflow.org/docs/latest/genai/mcp/) for more information.

## Next steps

- [Tracing overview](<overview.md>)
