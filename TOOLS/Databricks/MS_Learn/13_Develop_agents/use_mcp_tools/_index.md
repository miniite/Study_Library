---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/use_mcp_tools"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/use-mcp-tools"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use MCP tools in a Python agent

**Learn page, split into 4 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/use-mcp-tools)

<!-- explainer:start -->
> **From Microsoft Learn** - Use MCP tools from a Python agent with LangGraph, the OpenAI Agents SDK, or the OpenAI client. Sign in, discover tools, and make a first call.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/use-mcp-tools](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/use-mcp-tools); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Connect to an MCP server, discover its tools, and run a Python agent that uses them. Use the URL from a [Databricks-provided MCP](<../../12_Unity_Gateway/built_in_mcp_services/_index.md>), [your registered MCP](<../../12_Unity_Gateway/register_mcp_service.md>), or [your server on Databricks Apps](<../../12_Unity_Gateway/custom_mcp.md>).

To use MCPs from Claude Code, Codex, or another coding agent, choose your client in [Supported coding agents](<../../12_Unity_Gateway/coding_agent_supported_agents.md#connect-your-agent>). For other assistants and MCP clients, see [Other MCP clients](<../../12_Unity_Gateway/coding_agent_mcp_skills/02_Other_MCP_clients.md#other-mcp-clients>).

For an Agent Bricks CLI project, [add MCP tools with the CLI](<../agent_bricks_cli/05_Add_MCP_tools.md#add-mcp-tools>). The examples below show how to connect from your own Python code.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Step 2: Connect to your server](<02_Step_2_Connect_to_your_server.md>)
3. [Step 3: Run an agent with these tools](<03_Step_3_Run_an_agent_with_these_too.md>)
4. [Deploy and share when you're ready](<04_Deploy_and_share_when_you_re_ready.md>)
