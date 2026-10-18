---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/author_agent/01_How_this_approach_compares_to_Agen"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/author-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run agents on Databricks Apps using the legacy agent server - How this approach compares to Agent Server and Agent Runtime

[← overview](<_index.md>) · [Step 1. Clone the agent app template →](<02_Step_1_Clone_the_agent_app_templat.md>) · section 1/9 of [Run agents on Databricks Apps using the legacy agent server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Deploy an agent to Databricks Apps with the legacy MLflow AgentServer, and see how it compares to the Agent Bricks CLI, DurableAgentServer, and Agent Runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/author-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/author-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A deployed agent has three layers: a framework or harness, an agent server, and an agent runtime. See [Deploy agents on Azure Databricks](<../deploy.md>). The approach on this page runs on Databricks Apps, the same compute that Agent Runtime uses, but with a different agent server and a deployment that you configure yourself.

| Layer | This page | Agent Bricks CLI |
| --- | --- | --- |
| Framework or harness | Any framework, wrapped in the MLflow `ResponsesAgent` interface | Any framework, with templates for LangGraph and the OpenAI Agents SDK |
| Agent server | MLflow `AgentServer`, or `LongRunningAgentServer` in the advanced templates | `DurableAgentServer` |
| Agent runtime | Databricks Apps. You configure the app, its resources, and its permissions. | Agent Runtime on Databricks Apps. `agentbricks deploy` provisions memory, session, and run state stores, grants access to them, and configures tracing. |
| Client API | OpenAI Responses API at `/responses` | Invocation API at `/api/invocations` |

The MLflow `AgentServer` doesn't provide the persistent run state, crash recovery, idempotent invocations, or ordered sessions that `DurableAgentServer` provides. `LongRunningAgentServer` adds background runs, stream resumption, and crash recovery, using a Lakebase database that you configure. To compare the agent servers, see [Compare agent servers on Azure Databricks](<../agent_server/_index.md>).

Use this page to build or maintain an agent from the [app templates](https://github.com/databricks/app-templates). For new agents, see:

- [Deploy agents on Azure Databricks](<../deploy.md>)
- [Agent Bricks CLI](<../agent_bricks_cli/_index.md>)
- [Agent Bricks quickstart](<../quickstart.md>)

## Build from the app templates

Build an agent and deploy it using Databricks Apps. Databricks Apps gives you full control over the agent code, server configuration, and deployment workflow. This approach is ideal when you need custom server behavior, git-based versioning, or local IDE development.



Every conversational [agent template](https://github.com/databricks/app-templates) includes a built-in chat UI (shown above) with no additional setup required. The chat UI supports streaming responses, markdown rendering, Databricks authentication, and optional persistent chat history.

## Requirements

Enable Databricks Apps in your workspace. See [Set up your Databricks Apps workspace and development environment](<../../19_Apps/configure_env.md>).
