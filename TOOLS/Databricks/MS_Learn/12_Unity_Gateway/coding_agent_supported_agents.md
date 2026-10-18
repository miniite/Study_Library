---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/coding_agent_supported_agents"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-supported-agents"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supported coding agents

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-supported-agents)

<!-- explainer:start -->
> **From Microsoft Learn** - Compare the coding agents supported by Unity Gateway across surfaces, Unity Gateway CLI support, models, and MCP and skills capabilities.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-supported-agents](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-supported-agents); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unity Gateway connects coding agents to models, MCP tools, and shared skills. Choose your agent below for setup, or use the [capability matrix](#capability-matrix) to compare agents.

## Connect your agent

Each guide includes setup with the Unity Gateway CLI (`ug`), manual configuration, and instructions for connecting MCP tools.

| Agent | Set up models and skills | Add MCP tools |
| --- | --- | --- |
| Claude Code | [Connect Claude Code](<coding_agent_claude/_index.md>) | [Connect an MCP](<coding_agent_claude/01_Prerequisites_Claude_Code.md#add-mcp-tools>) |
| Codex | [Connect Codex](<coding_agent_codex/_index.md>) | [Connect an MCP](<coding_agent_codex/03_Add_MCP_tools.md#add-mcp-tools>) |
| Cursor | [Connect Cursor](<coding_agent_cursor.md>) | [Add MCP tools](<coding_agent_cursor.md#add-mcp-tools>) |

## Capability matrix

| Agent | Configured via Unity Gateway CLI | Azure Databricks models | External providers | MCP servers | Skills | Setup |
| --- | --- | --- | --- | --- | --- | --- |
| Claude Code (CLI) | `ug claude` | Yes | Yes | Yes | Yes | [Claude Code](<coding_agent_claude/_index.md>) |
| Claude desktop app (Desktop) | Manual setup | Yes | — | Yes | Yes | [Claude Code](<coding_agent_claude/_index.md>) |
| Codex (CLI) | `ug codex` | Yes | Yes | Yes | Yes | [Codex](<coding_agent_codex/_index.md>) |
| ChatGPT desktop (Desktop) | `ug configure --agents codex` | Yes | Yes | Yes | Yes | [Codex](<coding_agent_codex/_index.md>) |
| Cursor (IDE) | `ug mcp add --agents cursor` (MCP only) | Yes | — | Yes | Yes | [Cursor](<coding_agent_cursor.md>) |
| Cursor Agent (CLI) | `ug cursor` (MCP only) | No | No | Yes | Yes | [Cursor](<coding_agent_cursor.md#cursor-agent-in-the-terminal>) |
| GitHub Copilot CLI (CLI) | `ug copilot` | Yes | — | Yes | Yes | [GitHub Copilot CLI](<coding_agent_copilot.md>) |
| Gemini CLI (CLI) | `ug gemini` | Yes | Yes (Gemini Enterprise) | Yes | Yes | [Gemini](<coding_agent_gemini.md>) |
| OpenCode (CLI) | `ug opencode` | Yes | — | Yes | Yes | [OpenCode](<coding_agent_opencode.md>) |
| Pi (CLI) | `ug pi` | Yes | — | No (Pi has no MCP client) | Yes | [Pi](<coding_agent_pi.md>) |

Note

Support varies by agent and version. Run `ug --help` to see supported agents. A `—` means this guide does not document setup for that capability. Follow the agent's link under **Setup** for configuration details.

## Capability definitions

- **Surface** — where the agent runs, shown in parentheses after the agent name: CLI (terminal), Desktop, or IDE.
- **MCP servers** — give your agent access to tools and data. `ug cursor` configures MCP access only; models run through your Cursor account.
- **Skills** — reusable instructions for specific tasks and workflows.

See [Add tools and skills](<coding_agent_mcp_skills/_index.md>) to add MCP servers and skills to your agent.

## Next steps

- [Quickstart](<coding_agent_quickstart.md>)
- [Add tools and skills](<coding_agent_mcp_skills/_index.md>)
- [Use MCP tools in a Python agent](<../13_Develop_agents/use_mcp_tools/_index.md>)
