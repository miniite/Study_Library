---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/coding_agent_config_schema/03_smart_defaults"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-config-schema"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Coding agent configuration schema - smart\_defaults

[← config](<02_config.md>) · [overview ↑](<_index.md>) · section 3/3 of [Coding agent configuration schema](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Reference for every field in a coding agent configuration, including agents, models, MCP servers, skills, and spend-based smart defaults.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-config-schema](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-config-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Field | Type | Description |
| --- | --- | --- |
| `budget_id` | string (UUID) | The budget's `budget_configuration_id`. |
| `tiers` | array of objects | Spend tiers. The highest tier whose threshold is reached applies. |

### tiers

Each entry in `tiers` can contain the following:

| Field | Type | Description |
| --- | --- | --- |
| `spending_percentage` | number | Fraction of the budget (0–1) at which this tier activates. For example, `0.8` is 80%. |
| `recommended_agent` | string (enum) | Agent to switch the default to. Must appear in [`enabled_agents`](#enabled-agents). Valid values: `CODING_AGENT_CLAUDE_CODE`, `CODING_AGENT_CODEX`. |
| `recommended_model` | string | Model to switch the default to while this tier is active. |

The API also returns read-only or server-managed fields that you don't set, including `name`, `workspace_id`, `create_time`, `created_user_id`, `update_time`, `updated_user_id`, and `retrieved_time`.
