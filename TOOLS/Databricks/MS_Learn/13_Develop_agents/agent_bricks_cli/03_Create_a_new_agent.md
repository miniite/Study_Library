---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_bricks_cli/03_Create_a_new_agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-bricks-cli"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent Bricks CLI - Create a new agent

[← Agent Bricks CLI capabilities](<02_Agent_Bricks_CLI_capabilities.md>) · [Bring an existing agent →](<04_Bring_an_existing_agent.md>) · section 3/6 of [Agent Bricks CLI](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Build and deploy custom code agents on Databricks with the Agent Bricks CLI (agentbricks): managed memory, sessions, tools, and tracing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-bricks-cli](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-bricks-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Step 1: Authenticate with OAuth and save a profile

The Agent Bricks CLI uses [Databricks CLI authentication](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/authentication). Authenticate to your workspace with OAuth (user-to-machine) and save the credentials as a named profile.

To start the OAuth flow, run the following, replacing the host with your workspace URL. The command opens a browser to complete sign-in, then writes the profile to `~/.databrickscfg`:

```bash
databricks auth login --host https://<your-workspace-url> --profile <profile>
```

To set that profile as the CLI's default so later commands can omit `--profile`, run the following:

```bash
agentbricks login --profile <profile>
```

`agentbricks login` validates the profile's credentials. If they are missing or rejected, the CLI reruns `databricks auth login` and retries.

### Step 2: Scaffold the agent project

Scaffold a new agent project, and pass `--framework` to choose the template. This example uses the LangGraph template, which includes a browser chat app:

```bash
agentbricks init --framework langgraph my-agent
cd my-agent
```

The CLI ships one bundled template per framework and `--framework` selects which one to scaffold from: `langgraph` for LangGraph or `openai` for the OpenAI Agents SDK. The CLI writes the project's managed resources and tool bindings to `agent.toml` and template provenance to `.agentbricks/project.toml`. To scaffold the API-only backend without the chat app, add `--disable-chat-app`.

### Step 3: Attach managed session and memory stores

Bind managed stores so your agent can persist conversation history and long-term memory. Each command records the store name in `agent.toml` and creates the store if it does not exist.

To bind a session store and a memory store, run the following:

```bash
agentbricks sessions bind my-agent-sessions
agentbricks memory bind my-agent-memory
```

### Step 4: View tracing

Tracing is on by default. `agentbricks init` binds a default `/Shared/agentbricks_traces/<project>` MLflow experiment, and `agentbricks dev` and `agentbricks deploy` send each run's traces to it.

To list traces after your agent has produced some, run the following:

```bash
agentbricks tracing list
```

To bind a specific MLflow experiment, run `agentbricks tracing bind --experiment-id <experiment-id>`. To turn tracing off, run `agentbricks tracing unbind`.

### Step 5: Run the agent locally

Run the agent on your machine to test it before you deploy.

```bash
agentbricks dev
```

This starts a local server on port 8000 using the same command and environment as the Azure Databricks agent runtime. The Agent Bricks CLI connects the agent to Azure Databricks model serving so it can call the model locally. The template sets a default model as the `MODEL` value in `agent/agent.py`. To use a different model, edit that value. Send requests to `http://localhost:8000` to interact with the agent.

### Step 6: Deploy the agent

Deploy the agent to the Azure Databricks agent runtime. The CLI provisions the bound stores, grants the agent's service principal access to them, and rolls out the deployment. The deployed agent is named `agent-bricks-<name>`.

```bash
agentbricks deploy my-agent
```

When the deployment finishes, the CLI returns the deployment's URL. Open that URL to interact with your live agent, which is automatically connected to Azure Databricks model serving. To manage the deployment afterward, use the `agentbricks deployments` commands, such as `agentbricks deployments logs` and `agentbricks deployments stop`.
