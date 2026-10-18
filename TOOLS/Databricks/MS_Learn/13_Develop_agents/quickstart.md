---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/quickstart"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/quickstart"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent Bricks quickstart

**Learn page** · `quickstart` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/quickstart)

<!-- explainer:start -->
> **From Microsoft Learn** - Build and deploy your first custom agent on Databricks with the Agent Bricks CLI: scaffold a project, run it locally, and deploy it to the agent runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/quickstart](https://learn.microsoft.com/en-us/azure/databricks/agents/quickstart); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). No workspace setting is required to enable it. Install the Agent Bricks CLI to get started.

This quickstart takes you from an empty directory to a deployed custom agent using the [Agent Bricks CLI](<agent_bricks_cli/_index.md>) (`databricks-agentbricks`), the Azure Databricks command-line tool for building and deploying agents. The Agent Bricks CLI manages model access, memory, sessions, tools, and tracing for you, so you can focus on your agent's logic.

## How the Agent Bricks CLI works

The Agent Bricks CLI scaffolds a local project from a framework template, with the runtime, tests, and an optional chat UI already wired up. You write the application logic (model, tools, and prompts), and the CLI runs it locally and deploys it. The declarative [`agent.toml`](<agent_bricks_cli/_index.md>) file is the source of truth for the Azure Databricks-managed resources that your agent depends on, such as tools, memory, sessions, and tracing. `agentbricks deploy` reads it to provision and wire everything up.

Three commands take an agent from a blank directory to production:

- **`agentbricks init`** scaffolds the project and writes `agent.toml`.
- **`agentbricks dev`** runs the agent locally, using the same runtime and environment that Azure Databricks uses.
- **`agentbricks deploy`** provisions the declared resources and rolls out the deployment.

![Agent Bricks CLI lifecycle: init, dev, and deploy phases with their key actions](<../_media/agent_bricks_lifecycle_eabb20_dc9439.svg>)

## Prerequisites

- The [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install), installed and on your path.
- Python 3.10 or above, with `pip`.
- Install the Agent Bricks CLI:

  ```bash
  pip install databricks-agentbricks
  ```

## Step 1: Authenticate

Authenticate to your workspace with OAuth, save a named profile, and set it as the Agent Bricks CLI's default:

```bash
databricks auth login --host https://<your-workspace-url> --profile <profile>
agentbricks login --profile <profile>
```

## Step 2: Scaffold the project

Scaffold a new agent project, choosing a framework template with `--framework`:

```bash
agentbricks init --framework langgraph my-agent
cd my-agent
```

## Step 3: Run the agent locally

Run the agent on your machine to test it before you deploy:

```bash
agentbricks dev
```

This starts a local server on port 8000 using the same command and environment as the Azure Databricks agent runtime, connected to Azure Databricks model serving. Send requests to `http://localhost:8000` to interact with the agent.

## Step 4: Deploy the agent

Deploy the agent to the Azure Databricks agent runtime:

```bash
agentbricks deploy my-agent
```

The Agent Bricks CLI provisions any bound stores, grants the agent's service principal access to them, and rolls out the deployment. When it finishes, the CLI returns the deployment's URL. Open the URL to interact with your live agent.

## Next steps

- Full command walkthrough and Agent Bricks CLI capabilities: [Agent Bricks CLI](<agent_bricks_cli/_index.md>).
- Bind managed memory and sessions: [Agent memory](<managed_memory/_index.md>).
- Add tools and MCP services: [MCPs](<../12_Unity_Gateway/mcp_tools.md>).
- View agent traces with MLflow: [Tracing overview](<overview.md>).
