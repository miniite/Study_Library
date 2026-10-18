---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/coding_agent_quickstart"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-quickstart"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started with coding agents

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-quickstart)

<!-- explainer:start -->
> **From Microsoft Learn** - Run your first coding agent through Unity Gateway with the Unity Gateway CLI, then confirm that governed traffic appears in usage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-quickstart](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-quickstart); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unity Gateway connects coding agents such as Claude Code, Codex, and OpenCode to models from multiple providers, MCP tools, and shared skills. Choose a model for the task, give your agent access to company data, and use your team's workflows.

You can connect in two ways:

- **Use `ug` (recommended):** Install the Unity Gateway CLI, sign in, and launch your preferred agent. `ug` handles the agent-specific connection settings and applies your organization's configuration, so you can start coding without editing config files or writing setup scripts.
- **Set up the connection yourself:** Enter the gateway endpoint and authentication settings in your agent. See [Supported coding agents](<coding_agent_supported_agents.md>) to choose your agent and open its guide for desktop and CLI setup.

This guide walks you through using `ug`.

Note

If your admin has already installed `ug` and configured your device, go straight to launching your agent.

## Prerequisites

You need:

- Your Azure Databricks workspace URL and access to the models you want to use. Ask your admin if you don't have these.
- Python 3.12 or later and [`uv`](https://docs.astral.sh/uv/getting-started/installation/).
- A workspace entitlement: Workspace access or Consumer access. See [Manage entitlements](<../26_Security_compliance/entitlements.md>).

## Set up and run your agent

### Install ug

In your terminal, run:

```bash
uv tool install git+https://github.com/databricks/unity-gateway
```

To check the installation, run:

```bash
ug --version
```

You should see the installed version number.

### Launch your agent

Open a terminal in your project directory. Run the command for the agent you want to use:

#### Claude Code

```bash
ug claude
```

#### Codex

```bash
ug codex
```

#### Gemini CLI

```bash
ug gemini
```

#### OpenCode

```bash
ug opencode
```

#### GitHub Copilot CLI

```bash
ug copilot
```

#### Pi

```bash
ug pi
```

On first use, follow the prompts to select your workspace and sign in. `ug` handles the connection to Unity Gateway, then opens your chosen agent with the same interface and workflow you already know. You can start using it right away.

To switch models during a session, use `/model` to choose from those available through your organization.

### Add tools and skills

In your terminal, run:

```bash
ug mcp add
ug skills add
```

Choose the MCP servers and skills you want to add from those you have access to. MCP tools connect your agent to data and services; skills provide instructions for specific tasks.

Then launch or restart your agent to use what you added:

| Command inside your agent | What you can do |
| --- | --- |
| `/mcp` | View the MCP servers you added and their connection status. |
| `/skills` | Browse the skills you added and select one for your task. |

Slash commands vary by agent. Check its help menu for model, MCP, and skill commands. See [Add tools and skills](<coding_agent_mcp_skills/_index.md>) for more setup options.

### Check your usage

In your terminal, run:

```bash
ug usage
```

You'll see how much you've spent and how much of your budget you've used.

## Next steps

- [ug CLI reference](<coding_agent_ug_cli.md>)
- [Supported coding agents](<coding_agent_supported_agents.md>)
