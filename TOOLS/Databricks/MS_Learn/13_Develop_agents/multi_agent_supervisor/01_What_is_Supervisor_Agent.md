---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/multi_agent_supervisor/01_What_is_Supervisor_Agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/multi-agent-supervisor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Supervisor Agent to create a coordinated multi-agent system (legacy) - What is Supervisor Agent?

[← overview](<_index.md>) · [Requirements →](<02_Requirements.md>) · section 1/8 of [Use Supervisor Agent to create a coordinated multi-agent system (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Learn how to create a supervisor agent to orchestrate a multi-agent system using Supervisor Agent.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/multi-agent-supervisor](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/multi-agent-supervisor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use Supervisor Agent to create a supervisor system that coordinates Genie Agents, agent endpoints, Unity Catalog functions, MCP servers, and custom agents to work together to complete complex tasks across different, specialized domains. Supervisor Agent uses advanced AI orchestration patterns to manage agent interactions, task delegation, and result synthesis to deliver comprehensive solutions. It supports multiple languages.

Supervisor Agent builds the system for you and lets you improve it over time with human feedback. It is ideal for supporting the following use cases:

- Provide market analysis and insights by searching across research reports and usage data.
- Answer questions about internal processes and automate a ticket backlog for it.
- Speed up customer service by answering policy, FAQ, account, and other questions.

Supervisor Agent enables you to improve the supervisor's coordination quality and adjust agent behavior based on natural language feedback from your subject matter experts. Provide examples and guidelines to optimize the system's performance.

Supervisor Agent creates a comprehensive endpoint you can use downstream for your applications. For example, you can interact with the endpoint by submitting prompts in Playground or build a chat application using Databricks Apps. The supervisor has built-in access controls, so that its end users only access the subagents and data they have access to.

Supervisor Agent uses [default storage](<../../25_Administration/default_storage.md>) to store temporary data transformations, model checkpoints, and internal metadata that power each agent. On agent deletion, all data associated with the agent is removed from default storage.
