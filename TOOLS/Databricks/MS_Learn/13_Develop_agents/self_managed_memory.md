---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/self_managed_memory"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/self-managed-memory"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Self-managed agent memory (Lakebase)

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/self-managed-memory)

<!-- explainer:start -->
> **From Microsoft Learn** - Add self-managed short-term and long-term memory to your agents on Databricks using Lakebase-backed app templates.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/self-managed-memory](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/self-managed-memory); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Warning

This is a legacy approach. For new agents, use [agent memory](<managed_memory/_index.md>) and [agent sessions](<managed_sessions/_index.md>), which Azure Databricks runs on Lakebase for you. To learn more about legacy agent offerings, see [Legacy agent offerings](<legacy.md>).

Self-managed agent memory uses Databricks [Lakebase](<../08_Lakebase_Postgres/projects.md>), a fully managed Postgres OLTP database, as a durable memory store for your agents. Use this approach when you need direct SQL access to memories (for example, to integrate memory with existing data pipelines or to use a custom schema), or when you need short-term memory backed by Lakebase. This approach requires you to manage the database schema, connection setup, and access controls.

If you don't need direct SQL access or a custom schema, use [agent memory](<managed_memory/_index.md>) instead, which Azure Databricks manages for you. For a comparison of the two approaches, see [Agent memory](<stateful_agents.md>).

## Requirements

- Enable Databricks Apps in your workspace. See [Set up your Databricks Apps workspace and development environment](<../19_Apps/configure_env.md>).
- A Lakebase instance. See [Get a Postgres database](<../08_Lakebase_Postgres/get_started.md>).

## Short-term and long-term memory

Self-managed memory supports both short-term and long-term memory, and you can build your agent with either or both:

- **Short-term memory** captures context in a single conversation session using thread IDs and checkpointing. It maintains context for follow-up questions within a session.
- **Long-term memory** extracts and stores key information across multiple conversations. It personalizes interactions based on past preferences and builds a knowledge base about users that improves responses over time.

For more about how memory types work, see [Agent memory](<stateful_agents.md>).

![Agents with short-term and long-term memory](<../_media/agent_memory_16e3e5_854ca6.png>)

## Get started

To create an agent with memory on Databricks Apps, clone a pre-built app template and follow the development workflow described in [Run agents on Databricks Apps using the legacy agent server](<author_agent/_index.md>). The following templates demonstrate how to add short-term and long-term memory to agents using popular frameworks.

### LangGraph

Clone the [agent-langgraph-advanced](https://github.com/databricks/app-templates/tree/main/agent-langgraph-advanced) template to build a LangGraph agent with both short-term and long-term memory. The template uses LangGraph's built-in checkpointing with Lakebase for durable state management, including thread-based conversation context and persistent user insights across sessions.

```bash
git clone https://github.com/databricks/app-templates.git
cd app-templates/agent-langgraph-advanced
```

### OpenAI Agents SDK

Clone the [agent-openai-advanced](https://github.com/databricks/app-templates/tree/main/agent-openai-advanced) template to build an agent using the OpenAI Agents SDK with short-term memory. The template uses Lakebase for durable state management, enabling stateful multi-turn conversations with automatic conversation history management.

```bash
git clone https://github.com/databricks/app-templates.git
cd app-templates/agent-openai-advanced
```

## Background execution for long-running agents

The advanced templates [`agent-langgraph-advanced`](https://github.com/databricks/app-templates/tree/main/agent-langgraph-advanced) and [`agent-openai-advanced`](https://github.com/databricks/app-templates/tree/main/agent-openai-advanced) extend the base templates with short-term memory and long-running background execution via `LongRunningAgentServer` from `databricks-ai-bridge`. They add background and streaming modes that let agent tasks keep running past the Databricks Apps HTTP connection timeout, with support for polling or resuming a streaming connection to retrieve results. For the full client contract, see the [advanced template README](https://github.com/databricks/app-templates/tree/main/agent-openai-advanced#client-contract).

## Deploy and query your agent

After you configure your agent with memory, follow the steps in [Run agents on Databricks Apps using the legacy agent server](<author_agent/_index.md>) to run your agent locally, evaluate it, and deploy it to Databricks Apps.

## Additional resources

- [Agent memory and sessions](<stateful_agents.md>)
- [Run agents on Databricks Apps using the legacy agent server](<author_agent/_index.md>)
- [MCPs](<../12_Unity_Gateway/mcp_tools.md>)
