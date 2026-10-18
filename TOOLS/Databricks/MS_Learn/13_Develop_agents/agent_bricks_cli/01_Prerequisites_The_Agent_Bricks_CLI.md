---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_bricks_cli/01_Prerequisites_The_Agent_Bricks_CLI"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-bricks-cli"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent Bricks CLI - Prerequisites + The Agent Bricks CLI lifecycle

[← overview](<_index.md>) · [Agent Bricks CLI capabilities →](<02_Agent_Bricks_CLI_capabilities.md>) · section 1/6 of [Agent Bricks CLI](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Build and deploy custom code agents on Databricks with the Agent Bricks CLI (agentbricks): managed memory, sessions, tools, and tracing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-bricks-cli](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-bricks-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

- The [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install), installed and available on your path.
- Python 3.10 or above, with `pip`.
- Install the Agent Bricks CLI:

  ```bash
  pip install databricks-agentbricks
  ```

The Agent Bricks CLI scaffolds a local directory of deployable agent code from a framework template, with the runtime, tests, and an optional chat UI already wired up. You write the application logic (model, tools, and prompts), and the CLI handles running it locally and deploying it to Azure Databricks infrastructure.

**`agent.toml`** is the declarative source of truth for all Azure Databricks-managed resources your agent depends on: tool bindings (data sandbox, managed Model Context Protocol (MCP) services, Unity Catalog functions), and memory, session, and tracing resources. `agentbricks deploy` reads it to provision and wire everything up, so the file, not hand-written setup code, is what deploys.

The three commands that take an agent from a blank directory to production:

- **`agentbricks init`** scaffolds the project from a bundled template, optionally seeding a `.env` file with a Databricks profile so the project runs right away.
- **`agentbricks dev`** runs the agent locally against Azure Databricks model serving so you can test it before deploying.
- **`agentbricks deploy`** provisions the resources declared in `agent.toml` and rolls the agent out to the Azure Databricks agent runtime.

![Agent Bricks CLI lifecycle: init, dev, and deploy phases with their key actions](<../../_media/agent_bricks_lifecycle_eabb20_dc9439.svg>)

Note

You can also add tools and bind memory and session stores at any time, not only at init. Use `agentbricks tools add`, `agentbricks memory bind`, and `agentbricks sessions bind` to update your agent configuration between any of these steps.
