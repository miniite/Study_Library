---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_bricks_cli/04_Bring_an_existing_agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-bricks-cli"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent Bricks CLI - Bring an existing agent

[← Create a new agent](<03_Create_a_new_agent.md>) · [Add MCP tools →](<05_Add_MCP_tools.md>) · section 4/6 of [Agent Bricks CLI](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Build and deploy custom code agents on Databricks with the Agent Bricks CLI (agentbricks): managed memory, sessions, tools, and tracing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-bricks-cli](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-bricks-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you already built an agent with LangGraph or the OpenAI Agents SDK, use the `--existing` flag to move it to the Agent Bricks CLI and [`DurableAgentServer`](<../agent_server/_index.md>). The CLI doesn't rewrite your code. Instead, it prepares migration instructions that a coding agent, such as Claude Code or Codex, follows to convert the project.

### Step 1: Prepare the migration

From the agent's project directory, prepare the migration. Pass the framework that the agent uses: `langgraph` for LangGraph or `openai` for the OpenAI Agents SDK.

```bash
agentbricks init --framework langgraph --existing .
```

The CLI writes an `agent-bricks-migrate/` directory that contains the migration instructions, a prompt for your coding agent, and a reference project generated from the CLI's templates. It also adds skills in `.claude/skills/` and `.agent/skills/` that point coding agents to the instructions. The command doesn't change your application code, dependencies, or `.env` file, and doesn't create any resources in your workspace.

### Step 2: Convert the project with your coding agent

Paste the prompt from `agent-bricks-migrate/` into your coding agent. The coding agent converts the project to use `agent.toml` and a `DurableAgentServer` entrypoint, and verifies the conversion.

### Step 3: Check the conversion

Run `agentbricks doctor` in the project directory:

```bash
agentbricks doctor .
```

`agentbricks doctor` inspects the project's files without running its code or contacting Azure Databricks. It succeeds when the project has a valid `agent.toml`, starts `DurableAgentServer` with an invoke handler, and calls the adapter for its framework. A failed report means that the conversion isn't finished.

### Step 4: Clean up, run, and deploy

Delete `agent-bricks-migrate/` and the two skills that point to it, and keep them out of your commits. Then run the agent with `agentbricks dev` and deploy it with `agentbricks deploy`.

### Considerations

- `--existing` supports LangGraph and the OpenAI Agents SDK with `DurableAgentServer`. It doesn't support `--server custom`.
- Switching the agent to a managed session store doesn't move its existing conversation history. The migration instructions ask you to decide how to handle earlier conversations.
- The `--disable-chat-app`, `--memory-store`, and `--session-store` options shape the reference project. They don't create resources.
