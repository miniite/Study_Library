---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/create_custom_tool/05_Use_the_workspace_MCP_endpoint_leg"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/create-custom-tool"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create agent tools using Unity Catalog functions - Use the workspace MCP endpoint (legacy)

[← Local development](<04_Local_development.md>) · [overview ↑](<_index.md>) · section 5/5 of [Create agent tools using Unity Catalog functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Create and test a Unity Catalog function, then use UCFunctionToolkit to add it to a Python agent as a tool.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/create-custom-tool](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/create-custom-tool); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For existing MCP integrations, this LangGraph example connects to the same function through the [legacy workspace endpoint](<../../12_Unity_Gateway/uc_functions.md>). Enable the [Managed MCP Servers preview](<../../12_Unity_Gateway/built_in_mcp_services/03_Legacy_workspace_endpoints.md#legacy-workspace-endpoints>) and use an identity with access to the function.

Run `%pip install --upgrade databricks-langchain langgraph "mcp>=1.24,<2"` in a notebook cell, then restart Python. Replace `my_catalog/my_schema/add_numbers` with your function's path.

```python
from databricks.sdk import WorkspaceClient
from databricks_langchain import (
    ChatDatabricks,
    DatabricksMCPServer,
    DatabricksMultiServerMCPClient,
)
from langchain_core.messages import convert_to_openai_messages
from langgraph.prebuilt import create_react_agent

workspace_client = WorkspaceClient()
function_path = "my_catalog/my_schema/add_numbers"
mcp_client = DatabricksMultiServerMCPClient([
    DatabricksMCPServer(
        name="uc-functions",
        url=f"{workspace_client.config.host}/api/2.0/mcp/functions/{function_path}",
        workspace_client=workspace_client,
    ),
])
agent = create_react_agent(
    ChatDatabricks(endpoint="databricks-claude-sonnet-4-5"),
    tools=await mcp_client.get_tools(),
    prompt=lambda state: convert_to_openai_messages(state["messages"]),
)
result = await agent.ainvoke({
    "messages": [{"role": "user", "content": "Use the tool to add 2.0 and 3.0."}],
})
print(result["messages"][-1].content)
```

For deployment, see [Agent authentication](<../agent_authentication/_index.md>). For a function that calls an external API with `http_request`, see [Legacy REST API tools](<../rest_api_proxy.md#http-request>).
