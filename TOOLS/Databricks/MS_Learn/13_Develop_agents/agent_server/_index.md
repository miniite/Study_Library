---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_server"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/deploy/agent-server"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent Server

**Learn page, split into 7 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/deploy/agent-server)

<!-- explainer:start -->
> **From Microsoft Learn** - AgentKit is the Agent Bricks library for building agents. Its agent server serves agents through the invocation API, with background runs and crash recovery.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/deploy/agent-server](https://learn.microsoft.com/en-us/azure/databricks/agents/deploy/agent-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An agent server is the library that turns your agent code into a service. It wraps the agent loop in an HTTP server, defines the API that clients call to run the agent, manages client connections, and determines what happens when a run is interrupted. The agent server runs on the agent runtime. To learn how the layers fit together, see [Deploy agents on Azure Databricks](<../deploy.md>).

For new agents, Databricks recommends the agent server that [AgentKit](#agentkit) provides, which this page describes. To compare it with the legacy agent servers, see [Compare agent servers on Azure Databricks](#agent-servers).

## Sections (read in order)

1. [Requirements + AgentKit](<01_Requirements_AgentKit.md>)
2. [Register your agent](<02_Register_your_agent.md>)
3. [Invocation API](<03_Invocation_API.md>)
4. [Run state](<04_Run_state.md>)
5. [Crash recovery](<05_Crash_recovery.md>)
6. [Request-user authorization](<06_Request_user_authorization.md>)
7. [Compare agent servers on Azure Databricks](<07_Compare_agent_servers_on_Azure_Dat.md>)
