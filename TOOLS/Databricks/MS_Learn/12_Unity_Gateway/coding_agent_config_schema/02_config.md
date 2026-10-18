---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/coding_agent_config_schema/02_config"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-config-schema"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Coding agent configuration schema - config

[← Top-level fields](<01_Top_level_fields.md>) · [smart\_defaults →](<03_smart_defaults.md>) · section 2/3 of [Coding agent configuration schema](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Reference for every field in a coding agent configuration, including agents, models, MCP servers, skills, and spend-based smart defaults.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-config-schema](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-config-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Each [`enabled_agents`](#enabled-agents) entry has a `config` object that sets the per-agent model source, default models, and Unity Gateway features.

| Field | Type | Description |
| --- | --- | --- |
| `models` | object | The agent's model source. Set exactly one source. See [`models`](#model-source). |
| `default_models` | map | The default model or models the agent launches. See [`default_models`](#default-models). |
| `smart_routing` | object | Opts the agent into [Smart Routing](<../coding_agent_costs.md#understand-smart-routing>), where supported. Takes a single `enabled` boolean. |
| `http_headers` | map | Headers attached to every gateway request from this agent, as key-value string pairs. |
| `tracing` | object | Per-agent client-side tracing. Takes a single `enabled` boolean. |
| `agent_native_settings` | object | The agent's own settings, which `ug` writes as-is into the agent's machine-wide managed settings file. Supported for some agents only. See [`agent_native_settings`](#agent-native-settings). |

### models

`models` can contain one of the following. For examples, see [Choose model sources for each agent](<../coding_agent_configure_govern.md#choose-model-sources-for-each-agent>).

| Field | Type | Description |
| --- | --- | --- |
| `model_services` | array of strings | Static list of full Unity Catalog model service names to make available. |
| `model_provider_service` | string | Full Unity Catalog name of a model provider service. All of its models become available. |
| `unity_catalog_location` | string | A catalog and schema (`catalog.schema`). All model services there that a developer has `EXECUTE` on become available. |

### default\_models

`default_models` is a map of default-model keys to model names. `default_model` sets the overall default for any agent. The per-family keys (`default_opus_model`, `default_sonnet_model`, `default_haiku_model`, and `default_fable_model`) apply to Claude Code only. Model names are model IDs when the source is a model provider service, or full Unity Catalog model service names otherwise. With a static `model_services` list, every default must also appear in that list.

| Key | Applies to | Description |
| --- | --- | --- |
| `default_model` | All agents | Overall default model to launch. |
| `default_opus_model` | Claude Code only | Default for the Opus family. |
| `default_sonnet_model` | Claude Code only | Default for the Sonnet family. |
| `default_haiku_model` | Claude Code only | Default for the Haiku family. |
| `default_fable_model` | Claude Code only | Default for the Fable family. |

### agent\_native\_settings

`agent_native_settings` passes an agent's own managed settings to developers' machines. When a developer runs `ug configure` in an interactive terminal, `ug` writes each key into the agent's machine-wide managed settings file, which takes precedence over the developer's own settings for that agent. Keys and values use the agent's own format, so see the agent's documentation for what each setting does.

Only the agents and keys in the following table are accepted. A configuration that sets `agent_native_settings` for another agent, or uses another key, is rejected when you save it.

| Agent | Managed settings file | Accepted keys | Reference |
| --- | --- | --- | --- |
| Claude Code | `/etc/claude-code/managed-settings.json` (Linux), `/Library/Application Support/ClaudeCode/managed-settings.json` (macOS) | `allowManagedMcpServersOnly`, `allowedMcpServers`, `deniedMcpServers`, `enableAllProjectMcpServers`, `enabledMcpjsonServers`, `disabledMcpjsonServers` | [Claude Code managed MCP configuration](https://code.claude.com/docs/en/managed-mcp) |

If you remove a key, or a developer switches to a workspace whose configuration doesn't set it, `ug` removes it from the managed settings file the next time it runs, unless someone edited the value by hand after `ug` wrote it. To remove the settings that `ug` wrote, run `ug revert`.

If you set Claude Code's `allowedMcpServers`, `ug` adds the MCP servers it registers from this configuration to the list, so they stay available. To block one of them, remove it from [`mcp_servers`](#mcp-servers).

## mcp\_servers

`mcp_servers` can contain one of the following:

| Field | Type | Description |
| --- | --- | --- |
| `names` | array of strings | Exact Unity Catalog resource names. |
| `unity_catalog_location` | string | A catalog and schema (`catalog.schema`). Includes every resource under it. |

## skills

`skills` can contain one of the following:

| Field | Type | Description |
| --- | --- | --- |
| `names` | array of strings | Exact Unity Catalog resource names. |
| `unity_catalog_location` | string | A catalog and schema (`catalog.schema`). Includes every resource under it. |
