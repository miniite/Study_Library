---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/code_interpreter_tools"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/code-interpreter-tools"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Let agents run code

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/code-interpreter-tools)

<!-- explainer:start -->
> **From Microsoft Learn** - Use the sandbox MCP to let a Python agent run code, with a complete LangGraph example and a reference for existing code interpreter integrations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/code-interpreter-tools](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/code-interpreter-tools); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

To use `system.ai.dbsql`, `system.ai.sandbox`, or `system.ai.web_search`, an account admin must enable the **Unity Gateway** beta from the account console **Previews** page. See [Manage account previews](<../25_Administration/manage_previews.md#account>).

Use the `system.ai.sandbox` MCP to let your agent run Python, SQL, or shell code in an isolated environment. This example connects a LangGraph agent to the MCP and asks it to run a calculation in Python.

## Before you start

- Use Python 3.12 and [sign in to your workspace](<use_mcp_tools/_index.md>).
- Make sure your identity has [access to the MCP](<../12_Unity_Gateway/govern_mcp_service/_index.md>).
- Choose a [model that supports tool calling](<../12_Unity_Gateway/function_calling/_index.md>). The example uses `databricks-claude-sonnet-4-5`; replace it with a model endpoint available in your workspace.

## Run code with the sandbox MCP

Install the libraries:

```bash
pip install --upgrade databricks-langchain langgraph "mcp>=1.24,<2"
```

Save the following as `code_agent.py`. `WorkspaceClient` uses your workspace sign-in to authenticate the MCP connection.

```python
import asyncio
from databricks.sdk import WorkspaceClient
from databricks_langchain import (
    ChatDatabricks,
    DatabricksMCPServer,
    DatabricksMultiServerMCPClient,
)
from langchain_core.messages import convert_to_openai_messages
from langgraph.prebuilt import create_react_agent

workspace_client = WorkspaceClient()
server_url = f"{workspace_client.config.host}/ai-gateway/mcp-services/system.ai.sandbox"

async def main():
    mcp_client = DatabricksMultiServerMCPClient([
        DatabricksMCPServer(
            name="code-interpreter",
            url=server_url,
            workspace_client=workspace_client,
        ),
    ])
    agent = create_react_agent(
        ChatDatabricks(endpoint="databricks-claude-sonnet-4-5"),
        tools=await mcp_client.get_tools(),
        prompt=lambda state: convert_to_openai_messages(state["messages"]),
    )
    result = await agent.ainvoke({
        "messages": [{
            "role": "user",
            "content": "Run Python code to calculate the mean of [12, 18, 24].",
        }],
    })
    print(result["messages"][-1].content)

asyncio.run(main())
```

Run the agent:

```bash
python code_agent.py
```

The agent discovers the MCP's tools, runs Python code, and returns a mean of `18`. The sandbox MCP does not have network egress, so use code that does not need to download packages or call external APIs.

For other frameworks, use this `server_url` with the [Python agent examples](<use_mcp_tools/_index.md>). For deployment, see [Build a custom agent](<author_agent/_index.md>).

## Use the Python function through MCP (legacy)

For an existing integration with the `system.ai.python_exec` function, use the agent example above with this URL instead:

```python
server_url = f"{workspace_client.config.host}/api/2.0/mcp/functions/system/ai/python_exec"
```

This endpoint requires the **Managed MCP Servers** workspace preview and access to the underlying function. It uses [legacy workspace endpoint permissions](<../12_Unity_Gateway/built_in_mcp_services/03_Legacy_workspace_endpoints.md#legacy-workspace-endpoints>). For agent deployment and function access, see [Agent authentication](<agent_authentication/_index.md>).

## Additional resources

- [Databricks-provided MCPs](<../12_Unity_Gateway/built_in_mcp_services/_index.md>).
- [Create tools with Unity Catalog functions](<create_custom_tool/_index.md>).
