---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/concepts/01_Components_of_an_agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/concepts/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Agent Bricks? - Components of an agent

[← overview](<_index.md>) · [Challenges of building agents in production →](<02_Challenges_of_building_agents_in_p.md>) · section 1/5 of [What is Agent Bricks?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Agent Bricks is the Databricks agent developer platform. Learn the components of an agent and how Agent Bricks deploys, connects, observes, and governs them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/concepts/](https://learn.microsoft.com/en-us/azure/databricks/agents/concepts/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An agent is an AI system that perceives a request, decides what to do, and acts to achieve a goal. Unlike a single model call, an agent runs a loop. It reasons about the request with a model, calls tools to gather information or take actions, observes the results, and repeats until it can respond.

![Components of an agent: requests from users, apps, and agents reach the agent runtime, which runs the agent server, which keeps durable run state and wraps the agent loop built with a framework or harness. The loop reasons with a model, calls tools, and reads and writes agent state, with observability and governance around it.](<../../_media/agent_anatomy_6062d0_917a5e.svg>)

A production agent typically combines the following components:

- **Agent loop (framework or harness)**: Your code. The agent loop is built with a framework or harness such as LangGraph or the OpenAI Agents SDK, and includes the instructions and orchestration logic that define how the agent behaves.
- **Model**: The large language model (LLM) that reasons about each step and decides which action to take next.
- **Tools**: Functions that the agent calls to retrieve data, including your business data, or to change the state of another system. Examples include Model Context Protocol (MCP) servers, APIs, and sandboxes that run the code the agent writes.
- **Agent state**: What the agent keeps track of. Agent state includes the current session, which is the conversation or task in progress, and memory, which is what the agent learns and recalls across sessions.
- **Agent server**: The library that wraps the agent loop in an HTTP server. It exposes the API that clients call, manages client connections, and handles durability by keeping each run's state in a Runtime Store.
- **Agent runtime**: The managed compute that runs the agent server and handles hosting, identity, and scaling.
- **Observability**: Traces that record each step the agent takes, and evaluations that measure whether its output is good.
- **Governance**: Identity, permissions, and policies that control which models, tools, and data the agent can use.

The framework or harness, the agent server, and the agent runtime together form the agent compute stack. See [Deploy agents on Azure Databricks](<../deploy.md>).
