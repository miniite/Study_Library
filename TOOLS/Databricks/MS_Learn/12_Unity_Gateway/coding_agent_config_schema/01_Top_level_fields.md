---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/coding_agent_config_schema/01_Top_level_fields"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-config-schema"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Coding agent configuration schema - Top-level fields

[← overview](<_index.md>) · [config →](<02_config.md>) · section 1/3 of [Coding agent configuration schema](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Reference for every field in a coding agent configuration, including agents, models, MCP servers, skills, and spend-based smart defaults.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-config-schema](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-config-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Field | Type | Description |
| --- | --- | --- |
| `default_agent` | string (enum) | Agent launched on bare `ug` when no smart-default tier is active. Must appear in [`enabled_agents`](#enabled-agents). Valid values: `CODING_AGENT_CLAUDE_CODE`, `CODING_AGENT_CODEX`. An active [`smart_defaults`](#smart-defaults) tier overrides it. |
| `enabled_agents` | array of objects | The agents available through `ug` and their per-agent configuration. Each agent can appear at most once. See [`enabled_agents[]`](#enabled-agents). |
| `mcp_servers` | object | MCP servers to make available to the enabled agents. See [`mcp_servers`](#mcp-servers). |
| `skills` | object | Skills to make available to the enabled agents. See [`skills`](#skills). |
| `smart_defaults` | object | Spend-based recommendations that switch the default agent and model as the budget is consumed. See [`smart_defaults`](#smart-defaults). |

## enabled\_agents

| Field | Type | Description |
| --- | --- | --- |
| `agent` | string (enum) | The coding agent this entry configures. Valid values: `CODING_AGENT_CLAUDE_CODE`, `CODING_AGENT_CODEX`. |
| `config` | object | Per-agent configuration for this agent. See [`config`](#config). |
