---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/use_mcp_tools/02_Step_2_Connect_to_your_server"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/use-mcp-tools"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use MCP tools in a Python agent - Step 2: Connect to your server

[← Prerequisites](<01_Prerequisites.md>) · [Step 3: Run an agent with these tools →](<03_Step_3_Run_an_agent_with_these_too.md>) · section 2/4 of [Use MCP tools in a Python agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Use MCP tools from a Python agent with LangGraph, the OpenAI Agents SDK, or the OpenAI client. Sign in, discover tools, and make a first call.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/use-mcp-tools](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/use-mcp-tools); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Save the following code as `mcp_agent.py`. Replace `<mcp-server-url>` with your server's URL:

- **Databricks-provided or registered MCP:** `https://<workspace-hostname>/ai-gateway/mcp-services/<catalog>.<schema>.<service>`.
- **Server on Databricks Apps:** Copy the app URL from its overview page and append `/mcp`.

```python
from databricks_mcp import DatabricksMCPClient
from databricks.sdk import WorkspaceClient

workspace_client = WorkspaceClient()
server_url = "<mcp-server-url>"
mcp_client = DatabricksMCPClient(
    server_url=server_url,
    workspace_client=workspace_client,
)

tools = mcp_client.list_tools()
for tool in tools:
    print(tool.name, tool.description, tool.inputSchema, sep="\n")
```

Run the script:

```bash
python mcp_agent.py
```

You should see your server's tools, with descriptions and input schemas. Choose a read-only task that one of these tools supports for the next step. If the list is empty or the connection fails, see [MCP authentication and networking](<../../12_Unity_Gateway/authentication_networking.md>).

### Use another server

- For a [built-in MCP](<../../12_Unity_Gateway/built_in_mcp_services/_index.md>), use its full name in the MCP URL, such as `system.ai.github`.
- For an existing integration with a [legacy workspace MCP server](<../../12_Unity_Gateway/built_in_mcp_services/03_Legacy_workspace_endpoints.md#legacy-workspace-endpoints>), replace `server_url` with its legacy endpoint URL.

To find MCPs you can access in a catalog and schema, run:

```bash
databricks ai-gateway list-mcp-services --parent schemas/system.ai
```

Replace `system.ai` with your `<catalog>.<schema>` to list registered MCPs. The CLI handles pagination.
